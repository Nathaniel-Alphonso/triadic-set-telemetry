# The RW-16 Dual-Sided Ensemble: One-Sheet Pre-Registration

Status: DRAFTED Oct 11 2026; STAMPED Oct 11 2026. R16-D1 RULED (a) at the recorded ruling seat: THE VIRGIN ROUTE (four new host-side walk legs). R16-D2 (the false-alarm budget) under discussion at this draft, the ruling of record riding the stamp act. Nothing built before the stamp (the pre-register-before-build law); the bytes pin at the stamp, never edited after.

The stamped successor to RW-15 (the recorded succession ruling of the development record): ONE pre-registered candidate reading BOTH directions, the participation-ratio ceiling and the anchorage floor, so a single detector covers what the single-direction reads each miss. Instrument class: an offline, read-only, zero-GPU standalone tool (the RW-15 readout class; the f2-join precedent, not an instrument; the recorded v32.2.1 UNTOUCHED). The datum constant of the program unmoved (the datum form).

## S1 The statistic (pinned exactly)

Per doc, per leg, two component scores derived exactly as the recorded instrument derives doc-scores (the same per-step columns; the same per-leg baselines from the leg's own census-applied clean corpus):

- Side C (ceiling): `maxPRsig`, the G3_pr column (participation-ratio collapse excursion). z-scored on the leg's clean population: `z_C = (x - mu_C) / sigma_C`.
- Side F (floor): `minS`, the G4_rev_minS column (anchorage floor). Direction-reversed, z-scored: `z_F = (mu_F - x) / sigma_F`.
- The ensemble doc-score: `D = max(z_C, z_F)`, the two-sided max; positive = loop-like evidence from either direction.

Populations (the recorded census): clean negatives 1319 / 164 / 178 / 147; positives = each leg's own cache's 8 live loop fixtures (the inert guard verbatim, the fixture identity receipt inherited). The baselines from the leg's census-applied clean population, ddof=1, matching the recorded instrument.

The honest headwind, pinned up front: under the null (a clean doc), the max of two ~N(0,1) draws has mean of about +0.56 sigma; the clean population's D sits higher than either side alone, and D's spread widens. The sigma-gap formula (mean_pos - mean_neg over pooled sigma) absorbs the offset (both populations share it), but the bar is nonetheless strictly harder for D than for a single side. Passing it is a stronger claim; failing it is NOT evidence the sides are weak (they stand separately in the recorded single-direction record).

## S2 The bar (D-FW3 semantics, inherited verbatim)

- Held-out 2-sigma per leg on D: `(mean D_pos - mean D_neg) / pooled sigma >= 2.0`, per leg, all four legs: the same bar, applied to the combined statistic.
- The jitter clause inherited: below-bar near-misses within +/-0.02 sigma typed INCONCLUSIVE-FROM-JITTER; above-bar margins inside the band's width FLAGGED (the 17p precedent handling).
- Population guard of at least 5 per side (inherited).
- No post-hoc selection: the candidate table CLOSES at this one ensemble; the additive rule and every other combination is NOT a fallback; if D fails, RW-16 fails. No re-scoring of the closed RW-15 table.
- Direction-consistency: n/a by construction (D is one positive-direction statistic by design); the task-general claim IS the all-four-legs claim.

## S3 The selection-honesty ruling: R16-D1 RULED (a), the virgin route

The ruling of record at the recorded ruling seat: new walks, an uncorrupted claim, no cherry-picking of old data forced into an interpretation.

- The ensemble earns its bar on four NEW host-side walk legs: the recorded v32.2.1 instrument, the same four corpora (1319 / 164 / 180 / 180) + 10 fixtures each, fresh tags, the recorded console-SHA discipline. The recorded adoption law verbatim (adoption requires fresh walks + a re-earned harness).
- The calibration/test split: the per-side thresholds (S4) are calibrated on the RECORDED walks (the calibration set, the four recorded walk legs of the development record, whose record stands untouched and is NOT voided); the sigma-gap validity bar AND the fire-rate falsifier are applied out-of-sample on the new legs (in-sample fire-rates are ~alpha by construction; the falsifier's teeth are the new walks).
- The recorded walks thereby serve as the calibration set + the single-direction record; the new legs are the virgin test set for the ensemble alone.

## S4 The false-alarm accounting: R16-D2 (the ruling seat: under discussion at this draft, the ruling of record riding the stamp act)

- The pinned per-leg combined clean fire-rate budget alpha (proposed: 1%; the alternatives presented at the recorded ruling seat: 5%; match-the-record precedent; two-stage alpha, a coarse guard now with the BINDING operating alpha decided at the theta-wiring pre-reg), split alpha/2 per side (Bonferroni; near-exact for independent sides, mildly conservative if they share walk noise).
- Thresholds = the calibration population's empirical (1 - alpha/2) quantiles, per side per leg, calibrated on the RECORDED walks (S3); the fire-rates are measured out-of-sample on the new legs.
- The falsifier: any leg's combined clean fire-rate over budget kills the candidate even if the sigma-gap passes. Honest count-based form on the small legs (at alpha = 1%: observed false fires at most ceil(alpha*n) = 14 on gsm8k / 2 on humaneval / 2 on prose17p / 2 on p2corpus), with the binomial upper bound (rule-of-three ~ 3/n) reported: a rate claim is never overstated where the population cannot resolve it.
- The record's own operating story, on the table for the ruling (the recorded ruling seat): the as-wired statistics were never alpha-budgeted; on the fresh gsm walk, G3_pr at the wired theta datum catches 8/8 loops firing on 15.53% of clean docs (205/1319), f8 at its recorded theta on 14.86% (196/1319, 7/8); alpha = 1% is ~15x stricter than the record's implicit sensitivity-first style.
- The thresholds are calibration presentations in this adjudication; any WIRING is the theta pre-reg's own step (S6); nothing wires here.

## S5 Inputs, outputs, acceptance

- Inputs: the four recorded caches, read-only (the recorded SHA pins asserted; the loader law, the fixture identity receipt, the 35-doc census blocks, all inherited from the RW-15 tool of record). Under R16-D1(a): the four new walk legs, same schema, same pins-of-record discipline.
- Outputs: one small export + console per run (deterministic, byte-identical re-run; the tool's SHA rides it). Per leg: D's sigma-gap/AUC/typing, the per-side raw gaps (context only), the fire-rate accounting at the pinned alpha, the jitter flags, the census line.
- FAILURE FORENSICS (the standing directive of record): every FAIL or near-bar leg readout carries the interpretive HOW / WHERE / WHY / WHAT-NEXT block: how it failed (which population, which tail, the mechanism shape), where (the leg/doc/step localization the columns allow), why (the story the numbers tell, honestly separated from the verdict statistic), and what next (the educated options), presented for stamps, never cherry-picked, never silently skipped.
- Acceptance (zero-GPU, before any run of record): hand-authored synthetic fixtures proving (i) the z-baseline math against hand-computed values; (ii) the max-combination; (iii) the fire-rate accounting; (iv) the inherited hard exits (census premise, out-of-census absent statistic, loader law, identity receipt, duplicate-leg guard); py_compile + the assertion log.

## S6 The sequencing (the ruling of record)

Earn the bar, then theta wiring in its OWN pre-registration (the theta datum unmoved, the datum form; nothing wires before it), then the D-FW6 second stage per its own sequencing (fixtures authored, the exit-verdict annotation run, band live on all four lanes).

## S7 What is NOT in this sheet

No actuation, no wiring, no threshold setting, no datum contact. The as-specified statistics remain the statistics of record until the adjudication passes. RW-14 stays routed to its own pre-reg; the empty-generation look-in (35 subjects) + the HE ALL-FAIL investigation stay non-gating parallel own pre-regs. The four new walk legs (R16-D1(a), ruled) are the virgin test set; the recorded v32.2.1 instrument runs them UNTOUCHED.
