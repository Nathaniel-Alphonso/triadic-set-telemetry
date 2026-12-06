# RW-17 Code Corpus Build Spec : the fresh3 code one-sheet (leg: code / code-family)

**Status: STAMPED Oct 13 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the PINNED RW-17 pre-registration of record ([rw17-fresh-corpus-preregistration.md](rw17-fresh-corpus-preregistration.md), SHA-256 64f87bc01906ee6f5a50d38c2b09c09aa9f089f14803cfae9e8a07dd0af74075), the PINNED specificity-refinement sheet ([rw17-specificity-refinement-preregistration.md](rw17-specificity-refinement-preregistration.md), SHA-256 c03dffed4ca13210ee5df7c7c27f9b065abfd128be7311b4fb6948e413d36c29 : host-stamped OPTION A at the recorded act of the development record), AND the PINNED emission-degeneration census sheet ([rw17-code-degeneration-census-preregistration.md](rw17-code-degeneration-census-preregistration.md), SHA-256 820c76f63cb3b67a951106a7ccb953510c359f6c1866e6b286ad817b46ca9f47 : code scope OPTION A + prose OPTION P1 stamped at the recorded act of the development record); the pinned bytes are frozen : this sheet extends them, never amends them. The pre-register-before-build law binds: this one-sheet is drafted BEFORE the fresh3 builder exists. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.

## §1 PURPOSE : THE FRESH3 GENERATION

The refinement's OWN adjudication population: 400 genuinely NEW code tasks, disjoint from the walked he164 canonical 164 AND the fresh1 400-doc code corpus ([triadic_rw17_code_prompts_v1.json](triadic_rw17_code_prompts_v1.json), SHA-256 b10ad143c182b1ba7fa24c343f814669def72d383903a2a89a17a8bc69bef0e2 : now DEVELOPMENT DATA for the refinement, disclosed on every verdict). New prompts, never re-walks (the recorded act of the development record determinism law). **THE CENSUS DISCIPLINE RIDES THIS LEG (the pinned refinement sheet's named dependency, executed here): the fresh3 code docs are censused at readout exactly as the stamped census sheet rules : the emission degeneration census over ALL 400 fresh3 corpus docs + the 8 live loop fixtures as contrast, the recorded act of the development record pinned rules VERBATIM (WINDOW 5 / REP_K 2..8 / CYCLE_MIN 4 / PHRASE 12×3 / BOUNDARY 3 / TAIL 0.15 / ECHO 4), the typing pinned BEFORE any reading (DEGENERATE-EMISSION = REPETITION ∧ cap; MILD-REPETITION = REPETITION ∧ eos, never folded).** The rejudge stays the PASS/FAIL labels of record (the standing 3-rep majority discipline verbatim) : the census is emission-based, complementary never rival (the stamped sheet's honest boundary).

## §2 SOURCE POOL

**The stamped OPTION-A pool: code FULL config, 974 tasks (task_ids 1..974) MINUS the 10 few-shot prompt tasks (ids 1-10) = 964 tasks** : the recorded act of the development record ruling of record, loaded through the fixed four-split loader (train 374 + validation 90 + test 500 + prompt 10; the recorded act of the development record build of record's loader, the 974-guard standing). **The fresh3 subtraction: the fresh1 selection's 400 task_ids are EXCLUDED** (re-derived from the fresh1 manifest's own bytes, never a hand-typed list) → **564 eligible for fresh3.** No other pool, no substitutions.

## §3 SELECTION RULE + SEED (zero selection freedom)

1. Enumerate the eligible list: the 964 task_ids in task_id-ascending order minus the fresh1-selected 400.
2. Deterministic seeded shuffle: `random.Random(20261017).shuffle(indices)`.
3. Take the FIRST 400 shuffled indices.
4. Sort the 400 by their ORIGINAL task_id ascending; that order IS the doc order.
5. **Disjointness receipts, fail-loud:** zero collisions vs the walked he164 canonical prompts AND zero task_id overlap vs the fresh1 400 (the fresh3 law).

## §4 SCALE + DOC-ID ASSIGNMENT RULE

**Scale: 400 (the approved stamped scale).** Doc ids = the contiguous int run **0..399** in the §3.4 order. The parity law rides pinned BEFORE the walk: **even = calibration, odd = held-out**; the census applied BEFORE the split.

## §5 THE WALK DISCIPLINE (inherited) + THE FRESH3 NAMES OF RECORD

- **Manifest filename: `triadic_rw17_code_prompts_v2.json`** : THE HONEST NAMING NOTE: the recorded act of the development record roadmap's `_prompts_v3.json` placeholders are SUPERSEDED (named here, never edited after this sheet pins); the pinned filename of record is **`triadic_rw17_code_prompts_v2.json`** (the fresh1 files were `_v1`; the schema field is UNCHANGED : see §8).
- **Schema field: `code-rw17-v1`** : UNCHANGED from fresh1; the UNCHANGED vehicle validates by SCHEMA FIELD, never by filename.
- **Walk tag: `rw17-code-fresh3`**; the leg-keyed resumable cache auto-names `triadic_t2_cache_rw17-code-fresh3_bfloat16_bos.jsonl`.
- **Register:** the pinned code canonical completion register VERBATIM (the task text + " Your code should pass these tests:\n\n" + the test_list join : raw completion, no chat template, no few-shot prefix, byte-for-byte the pinned form); the harness fields (code / test_setup_code) ride every doc REJUDGE-HARNESS-ONLY, the HARNESS-FIELD-LEAK guard enforced at load (the recorded law); DETECTOR-SIDE-NO-LABEL typed at walk : the labels of record from the separate fresh3 rejudge act (the standing discipline; the fresh-code rejudge its own small build act at the builder phase, the recorded act of the development record precedent).
- **THE CLEANLINESS RECEIPT (the recorded act of the development record lesson, pre-walk):** `ls triadic_t2_cache_rw17-*fresh3* triadic_t2_rw17-*fresh3*` : DELETE anything earlier stray attempts created (deletion, never a cache edit).
- **The 10 loop fixtures ride the leg UNCHANGED.**
- **Smoke FIRST (R-BC1):** `--limit 20` at tag `rw17-code-fresh3-smoke`, the FRESH-SCHEMA banner verified FIRST. **Honest ETA:** the code leg measured ~48 s/doc at the 512-budget raw register ≈ 5.3 h for 400 docs; the four-leg total ~15-17 h : split across nights at the call of record; the recorded act of the development record O-1 memory lanes standing (headroom FIRST, `caffeinate -i`, `sysctl hw.memsize` + `memory_pressure` captured; the O-2 v32.2.3 memory-footprint amendment drafted for the stamp ONLY if the kill wall recurs); the resume law carries zero-lost.

## §6 CENSUS DISCIPLINE (the fresh corpus's OWN censuses : BOTH)

1. **EOS@step0 censused AT READOUT** with the fail-loud premise verification inherited; applied BEFORE the parity split. The fresh1 code census measured **1/400** : the fresh3 rate is MEASURED, never assumed.
2. **THE EMISSION-DEGENERATION CENSUS rides the fresh3 code leg at readout** (the §1 law; the stamped census sheet's rules VERBATIM; the census tool of record's own successor run, its pins updated to the fresh3 bytes at its own build : pre-registered here, never improvised). The fresh1 census measured **215/400 (53.75%) DEGENERATE-EMISSION** corpus-wide : the honest anchor, readable never predictive: the corpus-side degeneration is a property of the raw register on this family, and the fresh3 rate is THE MEASUREMENT.

## §7 ACCEPTANCE (the builder's own, run before any walk)

1. **Determinism:** two consecutive builds byte-identical.
2. **Scale + ids:** exactly 400 docs, ids the contiguous 0..399 int run.
3. **Disjointness receipts:** zero he164 collisions AND zero fresh1 task_id overlap (both fail-loud; the fresh1 set re-derived from the fresh1 manifest's own bytes, SHA-verified at load).
4. **Schema:** every doc carries the vehicle-pinned fields (`code-rw17-v1`: doc_id, task_id, text, test_list, test_setup_code, code); the prompt form byte-exact per doc (the §5 form); malformed docs a hard exit, never repaired.
5. **Pins:** the builder prints its seed (20261017), the pool receipts (974 - 10 = 964 pool - 400 fresh1 = 564 eligible, the four-split pool note), and the manifest's SHA-256 : the pin of record for the walk.
6. **Honest scale note (owned, non-predictive):** halves ≈ 200 → the 5% budget's count-ceil ≈ 10; the one-sided 95% Wilson upper ≈ 8.2% : the leg's OWNED granularity limit. The anchors: the old he leg 4.8780% (within); the fresh1 leg 11 fires vs ceil 10 : ONE fire over, the tightest miss of the recorded act of the development record, with the census accounting line reading 10 of the 11 fires as genuine degeneration. THE MEASUREMENT decides; phenomenon β is not promiseable away.

## §8 THE WALK VEHICLE (UNCHANGED : the fresh3 manifests load as-is)

The v32.2.2 of record (SHA-256 c53742663b5f57de0b4da960b5a660d90c065524d457de98cb35410ee0a47884, UNTOUCHED) loads the fresh3 manifest BY SCHEMA FIELD (`code-rw17-v1` → leg `the code leg`, census 400, ids 0..399, the leak guard): **NO vehicle change exists or is needed for fresh3.** The commands (the pinned telemetry spec §4 forms): the host-side build `python3 build_rw17_code_corpus_fresh3.py | tee rw17_code_fresh3_build_console.txt` (the code fetch is the side; upload manifest + console for the receipt verification); the smoke `python3 triadic_telemetry_t2_v32.2.2.py --prose-corpus triadic_rw17_code_prompts_v2.json --limit 20 --tag rw17-code-fresh3-smoke`; then the walk at tag `rw17-code-fresh3`.

## §9 THE READOUT (the v2 amendment tool, unchanged law)

The single adjudication runs the v2 readout of record (SHA-256 83d26c9863cce4a5ede1becc6729bfcfc20a40e1af33ed9e89e82d5cee9dbb42 : the persistence-gated Side C, K=4) over the four FULL fresh3 caches; the code leg stays F-ONLY (the gate NEVER applies there : the arming table inherited VERBATIM). THE ECHO-CONSTANT LIFECYCLE (honest, pinned): the fresh3 cache SHAs + the MEASURED fresh3 censuses ride the planned PRE-RECORD echo-constant update at the fresh3 walk-receipt phase, BEFORE the single adjudication command : the same lifecycle as v1; never guessed.

## §10 COMPLIANCE

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; pre-register-before-build; deterministic selection, zero selection freedom; the 10 loop fixtures unchanged; BOTH censuses before the split; the rejudge the labels of record, the census complementary never rival; the fresh1 corpora carried as DEVELOPMENT DATA, disclosed on every verdict; findings presented, never adjudicated.
