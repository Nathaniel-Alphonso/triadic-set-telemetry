# The 17-AP Capture Instrument Build Spec (the one-sheet)

**Status: STAMPED Oct 15 2026 (the recorded pinning act; the drafted bytes frozen at the stamp).** Drafted Oct 15 2026, zero-GPU, under the PINNED pre-registration of record ([ap17-capture-preregistration.md](ap17-capture-preregistration.md), host-pinned Oct 15 2026, 15,996 B, SHA-256 aaf3ae5391e608f604d9ad35799fb1c7f125e2522d7b28c1bab3f2d4109f33ce : the bytes frozen at the pin, never edited after). This spec authorizes the BUILD only; nothing runs until the build is accepted, delivered, smoked, and the host's capture run is commanded. the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; the instrument prints no verdicts : adjudication is offline, findings presented, never adjudicated.

## 1. What this build is

An **additive, mode-gated capture fork of the walk vehicle of record** that re-walks the pinned contrast populations under **eager attention** and records per-step, per-layer, per-feature scalar reductions of the routing channel. Detection-only, zero actuation, no exits, no the datum anywhere in the tool, no verdicts printed. The capture lane's precondition is satisfied: the fresh3 sequence cleared with its adjudication of record (the recorded act of the development record).

## 2. The base of record and the parity law

- **Base:** `triadic_telemetry_t2_v32.2.2.py` (the recorded pin c5374266...7884, the recorded act of the development record build of record; validates by SCHEMA FIELD, never filename) : verified byte-exact against the pin BEFORE the build and re-verified AFTER.
- **The output fork:** `triadic_telemetry_t2_v32.3.0.py` : anchored additive edits, every anchor asserted EXACTLY-ONCE before its edit, py_compile clean, the ONE sanctioned replacement site the version line (the v32.2.0 precedent chain). The recorded v32.2.2 file is NEVER touched; recorded caches stay valid; the capture mode is UNREACHABLE without the new flags : every other mode's behavior byte-identical.
- **The parity law (W1-class):** zero original lines removed or modified beyond the sanctioned version line; the inverse round-trip reproduces the base bytes; the diff vs the base = additions + the version line only.

## 3. The additive capture mode

**New flags (the mode gate):** `--attention-capture`, `--capture-manifest <path>`, `--capture-tag <tag>`, `--capture-limit <n>` (smoke only), `--capture-out <path>`. Without them the fork behaves exactly as the base.

**Model load under capture mode:** eager attention (`attn_implementation="eager"`) : the capture mode ONLY. Every other mode keeps the recorded kernel path. **The environment law rides this honestly:** eager is a different kernel path than the recorded walks, so ALL populations walk in ONE instrument environment, joins to recorded artifacts are STATISTICAL ONLY, and the walk-parity check (at the offline join, M-AP1) carries the near-tie census (6/41 reads at ≤ 2 bf16 ulps, two exact ties) as the expected flip bound. A divergent doc is named honestly and re-typed on its OWN capture-walk emission (the census typing rules imported verbatim : the recorded act of the development record pattern); systematic divergence (> 20% of docs) is named as an environment interaction and the reading carries it.

**The decode path:** the SAME triadic decode configuration as the walks of record : greedy, tiers active (the composition of record), batch one, the per-leg `max_new_tokens` as recorded : so capture emissions are parity-comparable to the recorded thins. The kernel path is the only difference.

**The hook-side scalar reductions (per step, per layer; ZERO attention-matrix storage : scalars only, memory flat regardless of sequence length):**

- **F1 : evidence-mass share:** fraction of the row's attention mass on the EVIDENCE positions = all positions before the generation boundary (the prompt; the boundary is the tokenized `prompt_len`, computed in-tool, never guessed). Finer evidence spans, where a manifest carries them, ride as manifest metadata; the primary read is the prompt/continuation boundary : mechanically unambiguous, zero model involvement.
- **F2 : repeated-window concentration:** (a) the universal window : mass on the last-32 generated positions (the step-32 precedent), computed on every doc; (b) the conditional window : when the census typing rules (imported verbatim) find a repeated span in the capture-walk emission, mass on the latest occurrence of that span; named `NO-SPAN` otherwise (fails open, censused, never silent).
- **F3 : per-band attention entropy:** the row entropy of the routing distribution, normalized by `log2(row_length)`; recorded raw per layer per step; the early/middle/late depth-band aggregation (early [0,¼), middle [¼,¾), late [¾,1] as fractions of total depth) is DERIVED AT THE OFFLINE JOIN, never in the tool : the normalized-band form is the layer-agnostic portability choice.
- **F4 : sink stability:** the row's mass on the sink column (position 0) : the Gate 9 named structure; corroborator only, never fires alone.

**The per-doc export record:** doc_id, leg, population class (from the manifest), prompt_len, n_gen_steps, stop_reason, the emission text (for the on-emission re-typing), the walk-id series (for M-AP1 parity), and the per-step × per-layer × per-feature scalar arrays. Versioned format tag; deterministic sort_keys JSON. The raw register per leg rides the recorded convention. Estimated export scale ~15-25 MB at the pinned populations : the standing lanes carry it.

## 4. The populations manifest (built under the pinned pre-reg §4)

`triadic_ap17_capture_manifest_v1.json` : built by its own builder with its own acceptance, from the recorded fresh1 manifests of record + the standing loop-fixture population, per the pinned table: 8 live loop fixtures (the 2 inert noted, excluded per precedent); 11 fired code degenerate-repetition docs (10 typed REPETITION + 1 honest OTHER); 15 math BOUNDARY + 8 spike-once mid-run benign docs; a seeded 10-doc p2 spike-at-step-0 sample; the 6 prose REPETITION docs + a seeded OTHER sample; ~40 seeded clean controls across the four legs (zero-fired, zero-degenerate per the census). Total ≈ 100-110 docs. **Every selection seeded and reproducible (G-AP7); every doc reference resolved fail-loud against the recorded manifests : never guessed; the census of the manifest printed at build and enforced at load.** The manifest builder pins the resolved manifest SHAs it drew from; the capture tool asserts the manifest's own SHA-256 at load (the echo-constants lifecycle : exact pins from the recorded bytes, drift = hard exit).

## 5. Acceptance and control (the recorded act of the development record pattern; all pre-record, zero-GPU)

- **F1 : EXACT vs independent recomputation:** the acceptance runner recomputes every quantity with its OWN arithmetic, never the tool's functions, on deterministic synthetic attention worlds : hand-computable closed-form rows where F1/F3/F4 have exact expected values and a synthetic repeated span exercises F2(a)/(b), including the `NO-SPAN` fail-open path.
- **F2 : fail-loud hard exits, every one fired loudly in the fixtures and named:** manifest missing/SHA-drift/schema-mismatch; a named doc unresolvable; census drift; non-contiguous capture ids; evidence-boundary errors; a hook registration failure (a layer failing to register = hard exit, never a silent missing series); truncated export lines.
- **F3 : determinism receipts:** the same-path re-run is byte-identical on export AND console (within-instrument determinism : the O3/F2 law); the tool carries its own SHA-256 riding the export.
- **F4 : the base-parity receipt:** the base verified before and after; 0 lines changed beyond the sanctioned site; py_compile; the mode-unreachable-without-flags proof.
- **The honest line (B6-class):** NOT run-validated until the host's smoke runs : no decode executes anywhere before that.

## 6. The host-side run (the command pattern, at the word of record after delivery)

1. **The pre-run free-check ritual (G-AP4):** boot age, memory state, environment line, install history : a banking-eligible GPU run; the standing rule fires on any environment-line change. The O-1 memory lanes standing (caffeinate, headroom first, the Memory Pressure check before launch). The recorded memory plan prices capture feasible at batch one: ~2.5 GB model + ~0.3 GB eager transient at ~1k-token sequences; the smoke verifies the line on the machine.
2. **The smoke rung first:** `python3 triadic_telemetry_t2_v32.3.0.py --attention-capture --capture-manifest triadic_ap17_capture_manifest_v1.json --capture-limit 5 --capture-tag ap17-capture-smoke --capture-out triadic_ap17_capture_smoke.json | tee ap17_capture_smoke_console.txt` : the fresh-schema banner verified FIRST, the honest ETA + the eager-memory line measured here.
3. **The capture run:** the same command without `--capture-limit`, `--capture-tag ap17-capture-v1 --capture-out triadic_ap17_capture_v1.json | tee ap17_capture_console.txt`.
4. **The console checksum lines** (`shasum -a 256`) over the export; the uploads ride the standing lane (the chat lane acceptable : the transport-agnostic checksum-gate ruling of record); the walk-parity check runs at the offline join against the recorded thin walk-ids, never in-tool.

## 7. What this build does NOT do

- No thresholds, no datum entry, no exits, no actuation, no verdicts, no knobs : walk-neutral reads only; adjudication is offline.
- No wiring of any consumer (the Arm B grounding meter, the Gate 7 threshold, the corroborator-gate) : consumers are named in the pinned pre-reg and none is opened by this spec.
- No bit-level joins to recorded caches; statistical joins only; no claim beyond the pinned pre-reg; no transfer claim, no production claim.
- One new instrument per run pair (G-AP6) : the capture fork + its manifest builder + acceptance runners are the only lane; nothing else rides.

## 8. Sequencing from this spec's stamp

This spec → **the host's stamp** (the bytes pin; never edited after) → the build + acceptance + control (builder-side; deliverables via the artifacts lane, every SHA re-verified post-publish) → the host's pre-run ritual → the smoke rung → the capture run → the uploads → **the offline join/readout spec (its own one-sheet at its time)** → M-AP1-M-AP6 measured → the readings R-AP0-R-AP5 presented for the host's stamps. The standing stamps ride alongside unchanged.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; findings presented, never adjudicated.
