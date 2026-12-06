# The 3B Rung Run Spec (Phase-4 First Transfer) (PINNED OCT 15 2026)

Status: STAMPED Oct 15 2026. The bytes of this sheet pin at the stamp and are never
edited after (the recorded act of the development record precedent; the stamp itself lives in the
record). Amendments ride the record as the stamp's own.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated. That law rides every section of this sheet.

## S0. Purpose and lineage

This is the master one-sheet of the 3B RUNG -- the Phase-4 first
transfer of the model ladder (Llama-3.2-3B-Instruct), authorized by the
stamped sequencing ruling of record (the recorded act of the development record) and opened by
the host's word (the recorded acts of the development record: the 1B 17-AP family closed honestly
per R-AP4; the install verified green; the lane waited only on this
spec). The ruling's own words carry the scope: per-model re-
measurement -- new corpus walks, new baselines, constants re-derived,
FORMS port; individual component tests first, the full evaluate-
triadic integration run LAST; the already-adjudicated constraint
areas verified functionally the same, MEASURED never assumed.

THE HYPOTHESIS THIS RUNG TESTS, pre-named by the ruling: depth
sharpens signal -- the 1B baselines of record are the comparison
basis, recorded and frozen:

- The 17-AP join of record (the recorded act of the development record): M-AP4 the healthy-walk
  envelope early 0.621 +/- 0.138 -> middle 0.519 +/- 0.151 -> late
  0.514 +/- 0.153; the headline S3 (B vs D) F1 +1.06 sigma, AUC
  0.774; the strongest read anywhere early-band S3 F1 +1.71 sigma,
  AUC 0.902 -- all sub-2.0-sigma, no separation, no witness, no
  Gate 7 candidate, no corroborator.
- The state-channel closure reading (the recorded act of the development record): the 1B failure is
  REPRESENTATION-LEVEL (the loop-floor overlap 81.2%/31%/52.8%/36.5%
  of clean docs), never threshold-level -- no third refinement lap at
  1B; the candidate table closed.
- The detector-channel ceilings of record (the shape/commitment
  ceiling 0.62 sigma / AUC 0.678 + the two RW-17 kills).

The 3B rung measures whether depth moves any of these. It is built to
measure, never to rescue: a 3B sub-bar read is as honest an outcome as
a pass, and the ladder below reports either without comment.

## S1. The model and environment of record

THE MODEL: meta-llama/Llama-3.2-3B-Instruct. Every fact below is
verified receipt, not assumption (the recorded acts of the development record):

- Weights snapshot 0cb88a4f764b7a12671c53f0838cd831a0843b95 == the
  repo's current main revision (verified against the hub API).
- Shard checksums (the recorded disk-state reference line):
  model-00001-of-00002.safetensors SHA-256
  13cbd6d16e927a0c5bad54102514e6e18b4a47b3a6eb911e39d678d328d19f55
  (4,965,799,096 B); model-00002-of-00002.safetensors SHA-256
  7b770216613ac5c34d7c54bdff1fa616bc4e338a9d0b20af6303e48c295ee23c
  (1,459,729,952 B). Asserted at every banking run: drift = hard
  exit, never a guess.
- Verified on the machine (the recorded act of the development record load receipt): 28 layers
  (vs the 1B's 16), hidden 3072, vocab 128256 (the same tokenizer
  family -- the stop-id resolution path unchanged), native bf16,
  eager attention load green on MPS, 254/254 tensors, ZERO decode
  executed.

THE ENVIRONMENT (the recorded line, unchanged from the 1B record plus
the recorded act of the development record amendment): torch 2.13.0; transformers 5.13.1 (the
decode-path pin -- the torch_dtype deprecation in 5.13.1 is
functional, not removed; the `dtype` form is named for any NEW 3B
fork code; no recorded byte is edited ahead of a stamp); lm_eval @ git
d6de81643928d653435c431bae19945d41d32520; huggingface-hub >=1.5.0
,<2.0 (the restored range -- hub is a NAMED recorded pin from the recorded act of the development record
forward; the exact version rides the envline tee; the record line
closes on it); macOS 27.2 Build 26B5091g. The item-46 pre-run
free-check ritual stands at the door of EVERY banking run (uptime,
memory pressure, swap, the environment line including hub, install
history): any change vs the last recorded 3B run = a NEW RECORD LINE --
the standing rule fires (fresh discriminator before anything else
records; the planned run does not proceed on the old basis).

## S2. The port law: FORMS vs CONSTANTS (the audit of record)

Measured on the recorded instrument bytes, this session -- the audit
results, not intentions:

PORTED AS FORM (model-independent by design; carried unchanged):
- The statistics of record: the 2.0 sigma bar, the +/-0.02 jitter
  band, AUC, the >=5 population guard, WRONG-DIRECTION never a pass.
- The normalized depth bands (early/middle/late thirds of whatever
  the layer count is -- the pinned 17-AP pre-reg's portability
  choice; the band aggregation is DERIVED at the offline join, never
  in the capture instrument).
- The feature definitions F1-F4; the census typing rules; the
  grouping law D/B/U/C (both sensitivities always reported, U never
  forced); the walk-parity law; the loop law and the within-set
  fixture byte-identity receipts; the streaming-keep law.
- The window constants W_r=16, g9_wr=16, sink_n=4, gen_sink_n=2 --
  window SIZES and sink positions, never layer counts; they carry.

LAYER-DYNAMIC (verified, zero code change needed for the transfer):
- The capture/walk instrument triadic_telemetry_t2_v32.3.0.py
  (8b4250f3...2e18) reads n_layers from model.config everywhere
  (AP17_FRAME, the per-layer loops, the export records carry the
  model's own value; the last-layer holder is
  config-derived). The 24-attention/8-KV GQA shape rides the
  transformers eager path; the capture hook reads the attention
  matrices as delivered. The 3B call is --model
  meta-llama/Llama-3.2-3B-Instruct (or the checksummed snapshot
  path). NOTHING else in the call changes: eager, bf16, greedy,
  tiers, batch 1, per-leg budgets.

RE-DERIVED AS CONSTANTS (per-model; MEASURED never assumed; each
derivation rides its own sub-spec lane below):
- The join tool's N_LAYERS pin: 16 -> 28 (the 3B join amendment; the
  1B join's 16-pin stays frozen on the 1B bytes).
- The Tier D Gaussian envelope: mu=8 was the 16-layer midpoint; the
  28-layer midpoint candidate mu=14 (the same form); sigma_min,
  sigma_max, omega re-measured from the 3B's own baseline walks --
  never carried from 1B.
- Every detector or gate constant that was derived from 1B
  measurements re-derives at 3B from 3B measurements.

the datum entry of record is NOT ported, NOT re-derived here, NOT touched: it is
the 1B Tier C datum of record, unmoved in every branch of this
spec. Any 3B Tier C datum is its own future pre-reg + stamp; wiring
only ever happens on a PASS, which has never occurred.

## S3. The corpus and baseline lanes

THE CORPUS LANE -- PRE-COMMITTED RECOMMENDATION (the stamp decides):
the 3B RE-WALKS THE ADJUDICATED MANIFESTS OF RECORD -- the SAME doc
populations (the RW-17 fresh1 corpora, the ap17 capture manifest of
record, the fixture suites' prompt sets), new walks on the 3B, new
caches, new pins. Rationale: the depth test wants the model as the
ONLY variable; new corpus BUILD generations would confound doc
selection with the transfer, and the adjudicated selections stand as
the populations of record. The comparison against the recorded 1B
baseline is then clean: same docs, same features, different model.
The alternative is named honestly -- a 3B-fresh adjudication
generation (the fresh1->fresh3 precedent, new seeded corpora) buys
doc-selection freshness at the cost of confounding the depth test;
recommended only AFTER the same-manifest transfer read, if wanted
at all; it would be its own pre-reg.

THE BASELINE LANE: the 3B's FIRST banking run creates the 3B RECORD
LINE -- a new line of record by definition; the 1B lines stay
FROZEN as recorded, never re-run on the new line, never overwritten.
The re-baseline within-session law carries inside the 3B program: any drift
mid-3B-session fires the standing rule. M-AP1 at 3B joins the 3B
capture walks to the 3B's OWN fresh caches -- never cross-model
parity (the 1B caches are the 1B walks).

## S4. The vehicle lane

- THE WALK/CAPTURE INSTRUMENT: the recorded v32.3.0 bytes, UNTOUCHED
  (verified layer-dynamic, S2). The 3B corpus-mode walks write the
  3B caches under their own names + pins (the naming and pin lane
  defined in the 3B corpus build spec -- its own one-sheet).
- THE JOIN TOOL: the 3B JOIN AMENDMENT (its own build spec +
  acceptance, the recorded act of the development record discipline): the N_LAYERS pin 28, the
  four 3B cache pins, the class-census pin, the EOS@step0 expected
  census -- all measured at the 3B walk lane, pinned fail-loud; the
  loop law, the receipts, and every 1B hard exit discipline port
  verbatim. The 1B join of record (cca1da5e...b9b0) stays frozen.
- THE SMOKE-FIRST LAW: the FIRST 3B decode anywhere is the smallest
  run (T0-scale); the eager-memory line is MEASURED there -- 28
  layers at hidden 3072 is roughly 2.6x the 1B attention state; a
  measurement, never an assumption. The O-1 memory lanes and the
  recorded OOM lesson ride: no long run launches before the smoke's
  memory line is recorded.

## S5. The measurement lanes and the component ladder

The ruling's order is the law: individual component tests FIRST,
the full evaluate-triadic integration run LAST. The ladder, cheapest
and most-gating first; every rung presents its readings for the
stamps before the next rung launches; each rung's SPECIFICS ride
their own sub-spec (pre-register-before-build -- this sheet names
the order and the law, never the details):

1. THE T0-SCALE DIVERGENCE SMOKE + THE MEMORY LINE (the first
   decode; the 20-prompt class; the eager-memory measurement).
2. THE 3B RECORD-LINE ANCHOR RUN (the free-discriminator ritual; the
   anchor walk; the baseline sweep shape per the re-baseline sequence's RB
   lane -- the 3B's own g3/anchor baselines recorded here).
3. THE STATE-CHANNEL D-FAMILY FRESH ADJUDICATION AT 3B (fresh
   walks; the recorded RW-17 readout re-pinned to the 3B caches; the
   same pre-committed statistics; the depth hypothesis's
   representation-level question: does the loop-floor overlap
   shrink at depth?).
4. THE 17-AP CAPTURE + JOIN AT 3B (the ALREADY-PINNED pre-reg's
   portable measurements re-read on the 3B populations -- no new
   readings invented; the 3B join amendment; M-AP1-M-AP6 + R-AP0-
   R-AP5 at 3B; THE DEPTH-SHARPENS-SIGNAL TEST: the 3B M-AP4
   envelope + S3 vs the recorded 1B numbers, pre-named in S0).
5. THE ORACLE ARMS ON 3B OUTPUTS (17-A/C/P offline passes re-run on
   the 3B generations -- the content channel is layer-free; the
   adjudicated constraint areas verified functionally the same,
   MEASURED never assumed).
6. THE FIXTURE SUITES REPLAYED AT 3B (arith-*/code-*/prose-*: the
   same typed rows, zero suite-byte changes, the 3B walks; the
   fails-open census re-typed on 3B emissions).
7. THE TIER C STRUCTURAL-LOOP DETECTOR + THE STEP-32 BASELINE AT 3B
   (the live-instrument detector re-measured; the mask-reserved-
   stubborn baseline re-derived).
8. THE FULL EVALUATE-TRIADIC INTEGRATION RUN, LAST (rewritten as
   needed to carry the 3B constants and the ladder's green gates;
   runs only after every component above is green on its own --
   the stated basis carried verbatim by the ruling).

## S6. The guards

- The B6-class boundary: builder-side ZERO decodes; every 3B run
  is host-side, tee'd, uploaded; the integrity gates adjudicate on
  receipt.
- The item-46 ritual at every record line (S1); drift = a new record
  line, never a silent basis change.
- The loop law, the within-set fixture byte-identity receipts, the
  streaming-keep law, the population guard -- all carried verbatim.
- The determinism law: same-path runs byte-identical or named.
- The memory guard: the O-1 lanes; the smoke's memory line gates
  every longer run.
- the datum constant of the program unmoved in every branch; no thresholds set, moved, or
  adjudicated; no actuation; no consumer wiring; restoration stays
  behind detector separation (the ruling's own law).

## S7. What this spec does NOT do

It drafts no new readings (the 17-AP measurements re-read under the
already-pinned pre-reg; the D-family under its recorded readout). It
sets no thresholds, moves no theta, wires nothing, actuates nothing.
It builds nothing -- every build rides a stamped sub-spec. It edits
no recorded byte: the 1B record (instruments, caches, pins, specs,
consoles, verdicts) stays frozen as recorded; the 3B is a new line of
record. It opens no restoration lane.

## S8. The sequencing

THE STAMP on this sheet -> the 3B sub-spec drafting order (each its
own one-sheet, each stamped before its build): (1) the corpus/caches
build spec; (2) the join amendment spec; (3) the evaluate-triadic
rework spec -> the builds + acceptances (builder-side, the
the recorded act of the development record patterns) -> delivery via the artifacts lane -> the
runs in ladder order (the smoke first) -> the readings presented
for the stamps at each gate.

## S9. The honest risk register

- MEMORY: 28 layers eager at hidden 3072 -- the smoke measures the
  line; if the line does not fit the machine, the capture lane
  fails loud at the smoke, never mid-run (the recorded OOM lesson).
- DEPTH MAY NOT SHARPEN: a 3B sub-bar read is the honest outcome;
  the ladder measures, never rescues; no re-shopping on this model
  family transfers up the ladder as a finding, not a failure.
- THE CORPUS-SELECTION CONFOUND: named in S3; the same-manifest
  recommendation carries; the stamp decides.
- THE DEPRECATION ARC: transformers 5.13.1 deprecations (torch_dtype
  -> dtype) are named and held; a future transformers bump is a new
  record line + a stamped env change, never a casual upgrade (the
  the recorded act of the development record lesson, range-not-pin, in both directions).
- THE TIME COST: 28-layer walks at 3072 hidden re-derive the
  per-step cost (the T1 profile lane); per-leg budgets re-derived
  from the measured cost, never assumed from 1B timings.

## S10. The pin block

This sheet's bytes pin at the stamp of record: the SHA-256 and size are recorded
in the record item that carries the stamp; never edited after;
amendments ride the record.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated.
