# RW-17 Math Corpus Build Spec : the fresh GSM8K-TRAIN one-sheet (leg: math / math-family)

**Status: STAMPED Oct 12 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), 10,595 B, SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075; the pinned bytes are frozen : this sheet extends them, never amends them). The pre-register-before-build law binds: this one-sheet is drafted BEFORE the builder exists. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.

## §1 PURPOSE

The math leg's fresh negative population: 1,000 genuinely NEW math documents (the recorded act of the development record determinism law: fresh data = new prompts, NEVER re-walks of old ones), disjoint from the walked 1,319 GSM8K TEST docs (the old math corpus), so the RW-17 adjudication's calibration/held-out halves are out-of-sample populations the development data never touched.

## §2 SOURCE POOL

**GSM8K TRAIN split : 7,473 problems** (the `openai/gsm8k` dataset, "main" config, `train` split), loaded through the host's standing datasets cache. The recorded walk of record used the TEST split's 1,319 docs only; the TRAIN split has never been walked by this program. No other pool, no substitutions.

**THE CONTAMINATION GUARD (pre-pin amendment, named at the recorded act of the development record):** the recorded instrument's canonical 5-shot prefix draws its prefix examples from TRAIN rows 0-4 (`tr.select(range(fewshot))`, verified against the recorded v32.2.1's bytes) : the prefix rows appear inside EVERY walked prompt on the leg. A fresh doc that is also a prefix row would sit in its own walk's prompt context: contamination by construction. **The pool therefore EXCLUDES the 5 prefix rows: 7,473 - 5 = 7,468 eligible docs** (canonical train indices 0..4 excluded, fail-loud asserted at acceptance).

## §3 SELECTION RULE + SEED (zero selection freedom)

1. Load the TRAIN split in its pinned dataset order; enumerate the 7,473 docs by their canonical index 0..7,472.
2. **Exclude the 5 prefix rows (indices 0..4 : the §2 contamination guard); 7,468 eligible.**
3. Deterministic seeded shuffle: `random.Random(20261012).shuffle(indices)` over the eligible index list : the pinned RNG call, nothing else (no date, no filesystem state, no model involvement).
4. Take the FIRST 1,000 shuffled indices.
5. Sort the 1,000 selected by their ORIGINAL index ascending; that order IS the doc order.
6. **Disjointness receipt:** the builder asserts zero problem-text overlap against the walked TEST split's 1,319 questions (train/test are disjoint by construction; the receipt asserts it anyway, fail-loud : the recorded act of the development record law made mechanical) AND the absence of the 5 prefix rows (the §2 guard, fail-loud).

## §4 SCALE + DOC-ID ASSIGNMENT RULE

**Scale: 1,000 (the approved stamped scale).** Doc ids = the contiguous int run **0..999**, assigned in the §3.4 order. The int-run rule is pinned BEFORE the walk so the parity split is honest: **even = calibration, odd = held-out** (the recorded act of the development record law; the census applied BEFORE the split; non-int doc_id a hard exit at readout).

## §5 THE WALK DISCIPLINE (the leg family's, inherited)

- **Tag:** `rw17-math-fresh` (distinct from every recorded tag; the cache name rides the instrument's own convention).
- **Register:** the recorded math leg's decode discipline : the canonical 5-shot prefix, boundary stop ON (the few-shot pattern present), greedy deterministic decode, the instrument's default budgets for the leg family. The exact mechanics are pinned in the walk-vehicle build spec (§8); this sheet pins the INTENT: the fresh math leg walks under the same decode discipline as the recorded math walk, so the leg-family comparability is preserved.
- **The 10 loop fixtures ride the leg UNCHANGED** (instrument built-ins; the positives are fixed : the fresh test is of the negative population + the operating point).

## §6 CENSUS DISCIPLINE (the fresh corpus's OWN census)

Every EOS@step0 doc is censused AT READOUT with the fail-loud premise verification inherited (a censused doc with a materialized generation is a hard exit; a not-present doc reported as such, never a silent drop). The census is applied BEFORE the parity split. The expected math-family empty rate is ~0% (the old math walks recorded none) : the fresh rate is MEASURED at readout, never assumed.

## §7 ACCEPTANCE (the builder's own, run before any walk)

1. **Determinism:** two consecutive builds byte-identical (manifest + builder console).
2. **Scale + ids:** exactly 1,000 docs, ids the contiguous 0..999 int run, no gaps, no duplicates.
3. **Disjointness receipts:** zero text overlap vs the walked TEST 1,319 AND zero prefix rows (indices 0..4) in the selection (both fail-loud).
4. **Schema:** every doc carries the fields the walk vehicle pins (doc_id, the question text, the dataset's `####` answer for the label discipline); malformed docs a hard exit, never repaired.
5. **Pins:** the builder prints its seed (20261012), the source-pool receipt (split + count), and the manifest's SHA-256 : the manifest SHA is the pin of record for the walk.
6. **Honest scale note (owned, non-predictive):** halves ≈ 500 → the 5% budget's count-ceil ≈ 25; the one-sided 95% Wilson upper ≈ 6.9% at the leg's size. The expectation-setting anchor from the recorded baseline: the OLD math leg read 6.0698% held-out (40 fires vs its ceil 33) : a fresh math leg carrying the old tail would read ~30 fires vs its ceil ~25. THAT IS THE MEASUREMENT, never a prediction; phenomenon β is not promiseable away.

## §8 THE WALK VEHICLE (the honest finding + the additive lane)

**Drafting-diligence finding (verified against the recorded instrument's bytes this session):** the recorded v32.2.1's `--prose-corpus` loader hard-exits on any schema other than the two pinned 180-doc manifests (contiguity 0..179 enforced), and its built-in `--tasks` legs walk ONLY the recorded populations (GSM8K TEST; HumanEval 164). **The fresh math manifest cannot load on the recorded v32.2.1 as-is.** The pinned sheet's walk line resolves through the v32.2.0 precedent, not around it: a **v32.2.2 additive corpus-mode extension** (a NEW file; anchored exact-match edits only; every existing leg's code path byte-identical; the recorded v32.2.1 file itself UNTOUCHED; all recorded caches valid; the decode path + telemetry + model unchanged) : drafted as its own stamped build spec at the word of record, BEFORE any builder runs. Nothing in this sheet pre-builds that vehicle; this sheet names the requirement so the record never implies the recorded file can load what it cannot.

## §9 COMPLIANCE

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated (t_leg/t_esc are calibration artifacts measured at adjudication); pre-register-before-build (this sheet precedes the builder); deterministic selection, zero selection freedom; the 10 loop fixtures unchanged; the census before the split; findings presented, never adjudicated.
