# Amendment E-7: how our model will be compared with the official TAF (protocol declared before any comparison)

Declared **2026-12-02**, before day 0 (2026-12-03) of the prospective window and before any TAF has been compared with anything.
The SHA-256 of this exact file is given in plan v4, section 20, line E-7, and sealed in `awr-receipts`; a file cannot carry its own hash.
This amendment adds a comparison. It changes no frozen choice, no window date, no family of tests and no opening of plan v4 (sections 9.1 and 9.2).

**What the author has seen.** One snapshot of the API on 2026-12-02 (15 UTC), to check the format. No observation was paired with any TAF and no number below was tuned on data.

## 1. Data and the capture

* Source: Aviation Weather Center public API, `GET https://aviationweather.gov/api/data/taf?ids=<12 ids>&format=json`, checked on 2026-12-02.
  Terms stated on its page: no key; at most 100 requests per minute and 400 entries per query; a custom User-Agent is requested; "keep requests limited in scope and frequency"; the database keeps 30 days; no licence text beyond that.
  We make **one request per hour** with all twelve ids, a generic User-Agent (no name, no e-mail).
* The response carries, per report, `icaoId`, `issueTime`, `validTimeFrom/To` (epoch s) and `rawTAF` (the full text, one line). The decoded `fcsts` give visibility in statute miles, rounded (a 350 m TEMPO appears as 0.22 sm) and leave elements a group does not state empty, so **the text `rawTAF` is the only input that is decoded**; `fcsts` is used for a cross-check only.
* The 12 airports: LEMD, LEMG, LEBL, LEPA, LEAL, GCLP, GCTS, GCXO, LEVC, LEZL, LEBB, LEIB. An airport with no TAF in force in a capture is simply absent from it.
* Files: `$AWR_DATA_DIR/taf/YYYY/MM/DD/HH.json` (body as received, retrieval time UTC, SHA-256), `lost.jsonl` (lost hours and cause) and `manifest.json` (SHA-256 of each file). A lost hour is never filled in afterwards.
* The capture runs from 2026-12-02 and **must keep running until 2028-03-31**, the end of the fog window; otherwise the fog comparison is limited to the captured dates and says so.

## 2. What is compared

* **Cases and observations: those of the sealed arms, unchanged.** The manifests of each pass already fix the keys (airport, pass day D, lead or night), the arms A0, B, C and the METAR labels (same archive, same event, same completeness rules: wind `observed_labels` with >= 4 reports in (t - 3 h, t]; fog nights `night_table` with its 80 % completeness rule). A case without a label does not exist for the model and does not exist for the TAF.
* **Wind.** Valid time t = D 00 UTC + lead, leads 9 to 72 h every 3 h; the observation event is "any report in W = (t - 3 h, t] meets the event". Event per airport: the one the sealed arms use, `E3` (AIP criterion) and `E2_20` at LEMD and LEMG, the effective event E4 (`results/phase7/g0/event_assignment.csv`) at the ten new airports. The TAF is judged with the same function (`awr.crosswind_spain.indicator`, same runway file, same headings, same operators and the same local window of LEBL), fed with the wind of the TAF: speed g = max(gust, mean wind) in kt, direction as reported, VRB = the conservative rule of plan 4.2 (xw = tw = g).
* **Fog.** Night N1 (00 to 12 UTC of R + 1, emission R 07:40 UTC, leads 24 to 36 h) and event V800: **prevailing visibility < 800 m** at any time of the night. The TAF forecasts the event if, in any group, the visibility **written in the text** is below 800 m (`0800` is not an event; `CAVOK` and `9999` are not). Vertical visibility (VV) alone is not an event. The LVP of LEMD is not compared (it has no B in the manifest, `prospective_sites`).
* **Availability, as in the model: the TAF in force at the moment of our emission, and nothing later.** Our emission is D 07:40 UTC (wind) or R 07:40 UTC (fog night). The TAF of the case is the entry of the **last hourly capture whose retrieval time is <= that moment** and not older than 2 h. Amendments, corrections or new TAF issued after are never looked at, even if a newer one would be better informed; an AMD or COR already in force at that moment is the TAF. If that capture is lost, or the airport is absent from it, or the report is NIL or CNL, the case has **no TAF** and is dropped from the paired comparison (counted and reported by airport).
* **Horizon.** A case is comparable only if its whole target period lies inside the validity of that TAF: wind, W inside [validTimeFrom, validTimeTo]; fog, the whole night 00 to 12 UTC of R + 1 inside it. On the TAF seen on 2026-12-02 (to be confirmed with the first captures): the peninsular and Balearic TAF in force at 07:40 UTC is the one issued at about 05 UTC, valid 24 h (to 06 UTC of D + 1, lead 30) or, at LEMD, 30 h (to 12 UTC, lead 36); the Canarian one is issued at about 02 UTC and ends at lead 27. Hence: wind headline pools the comparable leads 9 to 30 h; leads 33 and 36 are descriptive; fog N1 is comparable **only where the TAF is a 30 h one**, and nights covered by a 24 h TAF are excluded (their coverage is reported, not imputed). We expect few comparable fog nights outside LEMD.

## 3. TAF to probability (declared now; it is a convention, not the forecaster's probability)

Decode the text into groups: the initial group; `FM` (from that time, replaces every element); `BECMG a/b` (changes the stated elements gradually, new state from b); `TEMPO a/b` and `PROBnn [TEMPO] a/b` (overlay on the prevailing state during a/b). **Elements a group does not state are inherited** from the prevailing state at each instant (a TEMPO with only a visibility keeps the prevailing wind).
A group **counts for a period W** (3 h window, or the night) if it is in force for **>= 30 min** of it. During the BECMG transition (a to b) an event in the old **or** the new state counts.

| Group | Weight w |
|---|---|
| Initial, FM, BECMG (once started) | **1** |
| PROB30 (with or without TEMPO) | **0.3** |
| PROB40 (with or without TEMPO) | **0.4** |
| TEMPO without PROB | **0.5** (proposal below) |

**p_TAF(W)** = the largest w among the groups that count for W and whose resulting state meets the event; 0 if none. (Maximum, not a union: the weights are not independent chances, and a union would invent a precision.)

**Why TEMPO = 0.5.** ICAO Annex 3 defines TEMPO as fluctuations lasting < 1 h each and < half the stated period in total. Two effects pull in opposite ways: as a fraction of time the condition is at most 0.5 (so, on average, less, about 0.25); but our events are "any report in the window or night", which a short fluctuation can hit more easily than its time fraction (about 0.75 or more). 0.5 is the middle of those two readings and the bound the definition itself gives. Sensitivity, declared now and reported next to the primary: TEMPO = 0.3 and TEMPO = 0.7.

## 4. Scores

1. **Probabilistic (the TAF as a probability).** Brier score of p_TAF, of A0 and of B, and of the frozen climatology C, on the **same** cases. BSS = 1 - Brier / Brier_C for each. Paired difference per case d = (p_model - y)^2 - (p_TAF - y)^2, for A0 and for B.
2. **Contingency (the TAF as the forecaster wrote it).** TAF = "yes" if p_TAF > 0 (any group, TEMPO and PROB included, as asked); strict variant: "yes" only if p_TAF = 1 (initial, FM, BECMG). Hits a, false alarms b, misses c, correct negatives d: POD = a/(a + c); FAR = b/(a + b); CSI = a/(a + b + c); HSS = 2(ad - bc) / ((a + c)(c + d) + (a + b)(b + d)); frequency bias (a + b)/(a + c). The model is made categorical as "yes" if p >= tau, with **tau fixed in advance**: for each airport, event and arm, the tau in {0.05, 0.10, ..., 0.95} that maximises HSS on the arm's out-of-sample predictions of the 2024 validation year (ties: the higher tau), pooled over the leads (or nights) being compared. The table of taus is written to `results/taf/thresholds.json` **before the opening, from no window label and no TAF**, and its SHA-256 is sealed in `awr-receipts`; an arm with fewer than 20 event hours or nights in 2024 has no fixed tau and is reported only with the equal-alarm-rate reading below. Second reading, with no tuning: tau chosen so that the model's alarm rate equals the TAF's on the same cases (closest rate; ties: the higher tau).
3. **Uncertainty.** Block bootstrap, **7-day blocks** (the plan's blocks by initialisation date, anchored at day 0, block = floor((D - day0)/7)), **10 000 resamples**, `numpy.random.default_rng(20261201)`, blocks resampled with replacement and cases kept whole; statistic = case-weighted mean of d (or the score) of the resampled blocks; 95 % percentile interval. Differences of CSI and HSS are paired in the same resamples.
4. **How a conclusion is drawn (fixed now, to prevent a choice after seeing data).** "Our model is better than the TAF" in a cell only if the 95 % interval of the Brier difference is entirely below 0 **and** the interval of the HSS difference (fixed tau) is entirely above 0. Both entirely on the other side: "the TAF is better". Anything else: "no difference shown", including when the two disagree. A and B are two comparisons per cell; Holm at 5 % within each risk across airports x {A0 - TAF, B - TAF}. Everything else (leads bands 9-15, 18-24, 27-30; TEMPO sensitivities; the strict variant; the equal-alarm-rate reading; E2_20 at LEMD and LEMG) is descriptive.
5. **Reportable cell:** plan 4.5 applied to the **comparable** cases (>= 20 distinct event hours or nights, >= 20 without, >= 10 weeks with event and >= 10 without, >= 30 usable blocks of the 46, a block being usable with >= 5 of its 7 days holding a comparable case). If not: **n/r**, shown as descriptive with its counts.

## 5. When

Wind, at the wind opening (not before the date fixed in plan 9.1); fog, at the fog opening (not before 2028-04-03); each inside the same opening order that authorises the model's evaluation, never before, and with no look at labels earlier. The decoder and the comparison script are written and tested on synthetic TAF before the opening, and are not run on window labels until then. Any change to this text is a new numbered amendment dated before the opening and is published as a deviation.

## 6. Limitations (to be published with the result)

* The TAF covers 24 to 30 h; the comparison says nothing beyond. Leads 33 to 72 h of the model are not compared.
* Fog N1 needs a 30 h TAF; most airports will have few or no comparable nights. **GCTS** (and any small aerodrome) can have no TAF, or a short one, at the moment; airports with no TAF or short TAF are reported as coverage, not scored.
* The two forecasts do not share information: the TAF is a human forecast with local knowledge, issued about 2.7 to 5.7 h before our emission, and updated by amendments we ignore; our model uses the 00 UTC ensembles. Availability is matched at the moment of emission, not in information.
* The conversion of a categorical TAF to a probability is a convention (section 3); the Brier of the TAF is not the forecaster's skill as a probabilist. That is why the contingency reading is part of the decision rule.
* The comparison covers one winter, one spring, one summer and one autumn at most; wind in about 8 airports can be reportable, fog in very few (7 of 9 new airports are already not reportable for lack of events).
* The window was not blind for the author (E-4, live scoreboard); this comparison inherits that.
