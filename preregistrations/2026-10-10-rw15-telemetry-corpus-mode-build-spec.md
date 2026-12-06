# Telemetry Corpus-Mode Build Spec : the T2 instrument's `--prose-corpus` mode (RW-15's prose legs)

**Status: STAMPED OF RECORD (Oct 10 2026, the recorded act of the development record) : BUILT (the recorded act of the development record) : AMENDED v32.2.1 (the recorded act of the development record Option-A stamp, built + delivered at the recorded act of the development record): triadic_telemetry_t2_v32.2.1.py, 155,202 B, SHA-256 b7ee028ee49e0266010990f993e419d932f6f8ab4a59797091adb5cca780b38b, py_compile clean, inverse round-trip parity proofs (v32.2.1 over v32.2.0; v32.2.0 over v32.1.9), fixture suites v1 (12/12 + 2/2, 15 PASS / 0 FAIL / 1 FINDING) and v2 (11/11 + 1/1 + 2/2 + both real-manifest controls, 16 PASS / 0 FAIL) : the pinned 17-P manifest now LOADS and REPORTS its two exact-duplicate pairs (docs 67==82, 68==83, per the amendment; manifest untouched, pins verified), P2 loads clean; NOT run-validated until the host's smoke (R-BC1) : the smoke gate is OPEN for both prose legs.** This is the D-FW2(b) ruling's own-sheet pre-registration (the ruled build-spec home, the recorded act of the development record), companion to the RULED RW-15 design sheet ([rw15-fresh-walk-design-sheet.md](rw15-fresh-walk-design-sheet.md)) : it executes the ruled phase's only build. The pre-register-before-build law binds here as at v33.0.1/v32p (the fork/additive precedents). the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; the walks this mode produces are READ-ONLY monitor walks : no actuation, no gates wired, ever.

## 1. The honest finding that requires this build

The T2 telemetry instrument of record (triadic_telemetry_t2.py, v32.1.9) walks only its built-in legs: `gsm8k` (canonical 5-shot, boundary stop), `gsm8k-chat` (captured ids via `--chat-prompts`), and `humaneval` (canonical + rejudge labels via `--he-labels`). **The prose corpora have never been walked under telemetry** : no caches exist, no per-step margins were ever measured on them (the recorded act of the development record honest coverage note), and no retro path exists (margins are only born in telemetry walks; a re-run is a new walk under the drift law). The ruled RW-15 phase (D-FW1(b) full four-lane coverage) needs the 17-P and P2 manifests walked fresh under telemetry; D-FW2(b) ruled this build its own pre-registration. **The gsm8k and HumanEval legs need runs, not builds** : they walk natively in the recorded instrument.

## 2. The build (additive-only; the anchored-edit law; the v32p/v33.0.1 precedents)

- **Base:** triadic_telemetry_t2.py **v32.1.9**, 142,211 B, SHA-256 `c53d0f1577e6e4da60237101ba38c1c88df759dd17af361708bd005e5756cace` (the verified reference copy). Delivered as a downloadable artifact; the host verifies the local v32.1.9 matches this SHA before adopting (a mismatched base breaks the anchors and halts the build : the anchored-edit method's own protection).
- **Version:** **v32.2.0** (a new MODE = the lineage's minor bump; v32.1.x was the fix/extension line). CACHE_COMPAT_VERSIONS extended with v32.2.0 : **all existing legs' code paths byte-identical, every existing cache stays valid.**
- **Method:** anchored exact-match edits only, every anchor asserted unique, py_compile clean (the v33.0.1/v32p method). The diff vs v32.1.9 = the additions below ONLY.

**The additions (the complete change list : nothing else):**

1. `--prose-corpus <manifest.json>` : activates the prose mode; loads one pinned manifest per run. The two manifests of record: `triadic_prose17p_prompts_v1.json` (135,477 B, SHA-256 `ffe0f3d83ddf6c3a5b78aa7724eecbc638ba8ecc5c927d5098b401d5f162cf21`) and `triadic_p2corpus_prompts_v1.json` (133,629 B, SHA-256 `b7607f830903365461edd92746d140e96bfa31cab4e74b37855d8ae5c47d92dd`) : the recorded pins EXACT.
2. `--prose-leg {raw,chat}` : **raw**: the prompt as-is (the completion register : **the phase's pre-registered walk set per the D-FW4 sizing: 180 + 180 docs, raw**); **chat**: `apply_chat_template` (the v32p chat-leg precedent) : available as an additive extension under its own run authorization, never silently bundled.
3. `--prose-max-new-tokens` (default **512** : the HumanEval budget class; the conservative cap; EOS-faithful walks stop on their own). **No few-shot boundary stop on prose legs** : no few-shot pattern; the loop-fixture convention (`boundary_stop = False`). Stop ids: the standing set {128001, 128008, 128009} + runtime EOS resolution (cfg_stop_ids unchanged).
4. **The loader : the hard-exit never-guess-a-key discipline (the load_gsm8k_chat precedent):** validates the manifest's schema field (`prose17p-prompts-v1` / `p2corpus-prompts-v1`), the doc census (17-P: 60 p1-constrained / 30 p2-trace / 30 p2-bait / 60 p3-grounded; P2: families R 0-89 / D 90-179 with the 45/22/23 / 45/22/23 evidence-axis layout), doc_id contiguity 0..179, unique non-empty prompts : HARD-EXIT with the named record on any mismatch. Each doc's join fields (17-P: doc_id/slice/p1_constraints; P2: doc_id/family/evidence_axis/desire_marker/conflict_pair class) ride the dump record for the D-FW6 second stage's offline-pass join.
5. **New leg keys `prose17p` / `p2corpus`** in the leg registry: the budgets dict, the leg-keyed instrument-stamped resumable cache (new legs : new cache keys, zero compat risk), and **per-leg empirical baselines computed from the leg's own 180 clean docs** (the per-leg baselines law : prose never pools with math or code).
6. **The loop fixtures ride the prose legs** (LOOP_FIXTURES always run) : the adjudication's positive population on every family; the <32-gen-step inert guard applies as standing.
7. **The detector side on prose legs: DETECTOR-SIDE-NO-LABEL, typed honestly.** No wrong/correct labels exist for prose docs (no `####`, no rejudge); the label field is None and the detector stage SKIPS with a typed census line. The prose legs' pre-registered consumers are the loop side (the reversed-statistic adjudication), the band/telemetry (the margins born in the walk), and the D-FW6 second stage : never a detector verdict.
8. **The mode banner:** `instrument v32.2.0` + the standing `Monitors READ ONLY -- no actuation, no gates wired.` and `BUILD REQUIREMENT honored: per-step generated token ids ride every dump record.` lines + a new PROSE-CORPUS line carrying the manifest filename + its SHA-256 + census + leg + register + budget : the console integrity evidence for the host's receipt gates.

**PARITY LAW (W1-class):** every existing leg's code path byte-identical; no legacy behavior touched; **the mode is unreachable without `--prose-corpus`**; `--tasks` defaults stand. T2-mode walks unchanged since v32.1.2 : the new version's cached legs remain valid per CACHE_COMPAT_VERSIONS.

## 3. The commands (pre-registered forms : the host's run ritual binds as usual)

```
# pre-run ritual as standing (RB-0 free-check: uptime / sw_vers / memory_pressure)

# SMOKE FIRST (the ETA readout : the one honest cost unknown; banner verified FIRST)
python3 triadic_telemetry_t2.py --prose-corpus triadic_prose17p_prompts_v1.json \
    --prose-leg raw --limit 20 --tag t2-prose17p-smoke

# THE PHASE'S WALKS (after the re-baseline sequence per D-FW7; fresh caches, new population)
python3 triadic_telemetry_t2.py --prose-corpus triadic_prose17p_prompts_v1.json \
    --prose-leg raw --tag t2-prose17p-fresh
python3 triadic_telemetry_t2.py --prose-corpus triadic_p2corpus_prompts_v1.json \
    --prose-leg raw --tag t2-p2corpus-fresh

# the math/HumanEval fresh legs (no build needed; same post-re-baseline window, any order : cache is leg-keyed)
python3 triadic_telemetry_t2.py --tasks gsm8k --tag t2-math-fresh2
python3 triadic_telemetry_t2.py --tasks humaneval \
    --he-labels triadic_generations_humaneval_he-base164-v31.rejudged.json --tag t2-he-fresh2

# the host's console checksum lines (REQUIRED : new artifacts, no recorded hashes)
shasum -a 256 triadic_t2_cache_t2-prose17p-fresh_*_bos.jsonl triadic_t2_cache_t2-p2corpus-fresh_*_bos.jsonl
```

The walks are **children of the adjudicated environment** (D-FW7/G-FW4): post-re-baseline window, fresh per-leg baselines recorded, never compared against pre-drift numbers as the same population.

## 4. The validation discipline (readings presented for the host's stamps : never adjudicated)

- **Assistant-side, pre-delivery (zero-GPU):** py_compile; the anchored-edit assertion log (every anchor unique, the diff = additions only); hand-authored **loader negative fixtures** : a census-mismatch mini-manifest, a duplicate doc_id, a truncated run : each proving its hard-exit with the named error (the fixture law: authored BEFORE the loader runs against anything real). **NOT run-validated until the host's smoke : stated honestly, as at v33.0.1's B6.**
- **R-BC1 runs-clean (the smoke):** banner verified (v32.2.0 + READ-ONLY + ids-riding + the PROSE-CORPUS line); 20/20 + the 10 loop fixtures walked; stop reasons recorded; the cache leg-keyed + resumable; the measured s/doc ETA printed : the honest cost readout that sizes the full prose legs.
- **R-BC2 parity:** the pre/post diff = the additions only; an existing-leg regression check (a from-cache read of one recorded cache record reproduces its recorded numbers).
- **R-BC3 no-touch:** the pinned manifests' SHA-256 unchanged before/after; no existing cache file read or written by the prose mode; the host's local v32.1.9 file itself untouched until the delivered artifact is adopted.
- The four full legs run only under their own run authorization (D-FW7: after the re-baseline); the landed walks then feed the D-FW3 pinned protocol's adjudication readout and the D-FW6 second stage : each consumer under its own stamped pre-registration.

## 5. What this build does NOT do

No detector logic added; no labels invented for prose; no threshold changes; no actuation (READ-ONLY stands forever); no modification of the per-leg baselines law; the datum constant of the program unmoved; the T2 map's recorded numbers never recomputed against any fresh population; the recorded v32p generations are NOT the population these walks join (new walks, new population, the drift law); the chat register does not silently bundle (raw is the phase's pre-registered set; chat runs only under its own authorization). It is a corpus loader on the proven vehicle : nothing else.

## 6. The stamp object

The stamp of this spec opens: **the v32.2.0 build itself** (delivered as a downloadable artifact with its SHA-256 + the assertion log), then **the smoke under the console** (R-BC1 readings presented), then : under the D-FW7 ordering once the re-baseline completes : the four fresh walk legs. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.
