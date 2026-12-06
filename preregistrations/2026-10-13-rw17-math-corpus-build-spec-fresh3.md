# RW-17 Math Corpus Build Spec : the fresh3 GSM8K-TRAIN one-sheet (leg: math / math-family)

**Status: STAMPED Oct 13 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075) and the PINNED specificity-refinement sheet ([rw17-specificity-refinement-preregistration.md](rw17-specificity-refinement-preregistration.md), SHA-256 c03dffed4ca13210ee5df7c7c27f9b065abfd128be7311b4fb6948e413d36c29 : host-stamped OPTION A at the recorded act of the development record); the pinned bytes are frozen : this sheet extends them, never amends them. The pre-register-before-build law binds: this one-sheet is drafted BEFORE the fresh3 builder exists. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.

## §1 PURPOSE : THE FRESH3 GENERATION

The refinement's OWN adjudication population (the pinned refinement sheet's disjoint-adjudication law): 1,000 genuinely NEW math documents, disjoint from EVERY population the development data touched : the walked 1,319 GSM8K TEST docs (the old math corpus) AND the fresh1 1,000-doc math corpus ([triadic_rw17_math_prompts_v1.json](triadic_rw17_math_prompts_v1.json), SHA-256 c88313a3950a126b6af958e45d48e42433670f44e1d5a5f51feb33d62442172e : now DEVELOPMENT DATA for the refinement, disclosed on every verdict). New prompts, never re-walks (the recorded act of the development record determinism law). The fresh1 caches/exports feed NO fresh3 selection decision : the disjointness receipts are the only mechanical contact, fail-loud.

## §2 SOURCE POOL

**GSM8K TRAIN split : 7,473 problems** (`openai/gsm8k`, "main" config, `train` split), the host's standing datasets cache, loaded in pinned dataset order, enumerated by canonical index 0..7,472. **The contamination guard rides UNCHANGED (the pinned v1 math sheet §2):** the canonical 5-shot prefix draws from TRAIN rows 0-4, so the pool EXCLUDES the 5 prefix rows : 7,473 - 5 = 7,468 eligible. **The fresh3 subtraction: the fresh1 selection's 1,000 problems are EXCLUDED by their canonical indices** (the fresh1 manifest carries the selected docs; the builder re-derives the fresh1 index set from the fresh1 manifest's own bytes, never from a hand-typed list) → **6,468 eligible for fresh3.** No other pool, no substitutions.

## §3 SELECTION RULE + SEED (zero selection freedom)

1. Enumerate the eligible index list: canonical indices 5..7,472 minus the fresh1-selected index set (re-derived from the fresh1 manifest's bytes; the 5 prefix rows already excluded).
2. Deterministic seeded shuffle: `random.Random(20261016).shuffle(indices)` : the pinned RNG call, nothing else (no date, no filesystem state, no model involvement).
3. Take the FIRST 1,000 shuffled indices.
4. Sort the 1,000 selected by their ORIGINAL canonical index ascending; that order IS the doc order.
5. **Disjointness receipts, fail-loud:** zero overlap vs the walked TEST 1,319 (asserted anyway, train/test disjoint by construction); zero prefix rows (indices 0..4); zero overlap vs the fresh1 1,000 (the fresh3 law : the adjudication population is out-of-sample to the development data).

## §4 SCALE + DOC-ID ASSIGNMENT RULE

**Scale: 1,000 (the approved stamped scale).** Doc ids = the contiguous int run **0..999** in the §3.4 order. Pinned BEFORE the walk so the parity split is honest: **even = calibration, odd = held-out** (the recorded act of the development record law; the census applied BEFORE the split; non-int doc_id a hard exit at readout).

## §5 THE WALK DISCIPLINE (inherited) + THE FRESH3 NAMES OF RECORD

- **Manifest filename: `triadic_rw17_math_prompts_v2.json`** : THE HONEST NAMING NOTE: the recorded act of the development record roadmap's command forms carried `_prompts_v3.json` placeholders; that naming is SUPERSEDED here (named honestly, never edited after this sheet pins) : the pinned filename of record is **`triadic_rw17_math_prompts_v2.json`** (the fresh1 files were `_v1`; the schema field is UNCHANGED : see §8).
- **Schema field: `gsm8k-rw17-v1`** : UNCHANGED from fresh1. The UNCHANGED walk vehicle validates by SCHEMA FIELD, never by filename.
- **Walk tag: `rw17-math-fresh3`** (distinct from every recorded tag incl. fresh1's `rw17-math-fresh`); the leg-keyed resumable cache auto-names `triadic_t2_cache_rw17-math-fresh3_bfloat16_bos.jsonl`.
- **Register:** the recorded math leg's decode discipline verbatim (the canonical 5-shot prefix, boundary stop ON, greedy deterministic decode, the math budget class); the labels = the recorded `####` FREE exact-match discipline.
- **THE CLEANLINESS RECEIPT (the recorded act of the development record lesson, pre-walk):** before the real fresh3 lane runs, `ls triadic_t2_cache_rw17-*fresh3* triadic_t2_rw17-*fresh3*` in the walk folder : DELETE anything earlier stray attempts created (the resume law would otherwise resume a mis-seeded cache into the real walk; the fix is deletion, never a cache edit).
- **The 10 loop fixtures ride the leg UNCHANGED** (instrument built-ins; the positives are fixed : the fresh test is of the negative population + the operating point under the v2 refinement).
- **Smoke FIRST (R-BC1):** `--limit 20` at tag `rw17-math-fresh3-smoke`, the FRESH-SCHEMA banner verified FIRST : before the walk. **Honest ETA:** the math leg's budget class ≈ the ~17 s/doc estimate; the four-leg total ~15-17 h at the code leg's measured ~48 s/doc : split across nights at the call of record; the recorded act of the development record O-1 memory lanes standing (headroom first, `caffeinate -i`; the O-2 v32.2.3 amendment drafted for the stamp ONLY if the kill wall recurs).

## §6 CENSUS DISCIPLINE (the fresh corpus's OWN census)

Every EOS@step0 doc is censused AT READOUT with the fail-loud premise verification inherited. The census is applied BEFORE the parity split. The fresh1 math census measured **0/1,000** : the fresh3 rate is MEASURED, never assumed; a materially-off fresh census shrinks the halves and THAT IS THE MEASUREMENT, never a defect.

## §7 ACCEPTANCE (the builder's own, run before any walk)

1. **Determinism:** two consecutive builds byte-identical (manifest + builder console).
2. **Scale + ids:** exactly 1,000 docs, ids the contiguous 0..999 int run, no gaps, no duplicates.
3. **Disjointness receipts:** zero overlap vs the TEST 1,319 AND the fresh1 1,000 AND the 5 prefix rows (all fail-loud; the fresh1 set re-derived from the fresh1 manifest's own bytes, SHA-verified at load).
4. **Schema:** every doc carries the fields the vehicle pins (`gsm8k-rw17-v1`: doc_id, the question text, the `####` answer for the label discipline); malformed docs a hard exit, never repaired.
5. **Pins:** the builder prints its seed (20261016), the pool receipts (TRAIN 7,473 - 5 prefix - 1,000 fresh1 = 6,468 eligible), and the manifest's SHA-256 : the manifest SHA is the pin of record for the walk.
6. **Honest scale note (owned, non-predictive):** halves ≈ 500 → the 5% budget's count-ceil ≈ 25; the one-sided 95% Wilson upper ≈ 6.9% at this size. The anchors, readable never predictive: the OLD math leg read 6.0698% held-out; the fresh1 leg read 4.6000% (23/500, WITHIN bar AND budget : the one clean leg of the recorded act of the development record). THE MEASUREMENT decides; phenomenon β is not promiseable away.

## §8 THE WALK VEHICLE (UNCHANGED : the fresh3 manifests load as-is)

The v32.2.2 walk vehicle of record ([triadic_telemetry_t2_v32.2.2.py](triadic_telemetry_t2_v32.2.2.py), SHA-256 c53742663b5f57de0b4da960b5a660d90c065524d457de98cb35410ee0a47884, UNTOUCHED) loads the fresh3 manifest BY SCHEMA FIELD (`gsm8k-rw17-v1` → leg `the math leg`, census 1,000, ids 0..999 enforced at load): **NO vehicle change exists or is needed for fresh3** : the four RW17_FRESH_SCHEMAS stand; the fresh1 walks proved the loader on real bytes (the recorded act of the development record banner receipts + the four clean walks). The smoke/walk commands (the pinned telemetry spec §4 forms): `python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_math_prompts_v2.json --limit 20 --tag rw17-math-fresh3-smoke` (banner FIRST), then the walk at tag `rw17-math-fresh3`. THE HOST-SIDE BUILD: `python3 build_rw17_math_corpus_fresh3.py | tee rw17_math_fresh3_build_console.txt` (the datasets cache is the side; upload manifest + console for the recorded act of the development record receipt verification).

## §9 THE READOUT (the v2 amendment tool, unchanged law)

The single adjudication runs the v2 readout of record ([triadic_rw17_readout_v2.py](triadic_rw17_readout_v2.py), SHA-256 83d26c9863cce4a5ede1becc6729bfcfc20a40e1af33ed9e89e82d5cee9dbb42 : the persistence-gated Side C, K=4) over the four FULL fresh3 caches; the bar/budget/falsifier/arming inherited VERBATIM. THE ECHO-CONSTANT LIFECYCLE (honest, pinned): PINNED_CACHE_SHA + EXPECTED_FRESH_CENSUS carry the fresh1 values today; the fresh3 pins (the four fresh3 cache SHAs + the MEASURED fresh3 censuses) ride a planned PRE-RECORD echo-constant update at the fresh3 walk-receipt phase, its own acceptance, BEFORE the single adjudication command : the same lifecycle as v1 (built after its walks landed); never guessed.

## §10 COMPLIANCE

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; pre-register-before-build (this sheet precedes the fresh3 builder); deterministic selection, zero selection freedom; the 10 loop fixtures unchanged; the census before the split; the fresh1 corpora carried as DEVELOPMENT DATA, disclosed on every verdict; findings presented, never adjudicated.
