# The 3B Corpus and Caches Build Spec (Phase-4 First Transfer, Sub-Spec 1 of 3) (PINNED OCT 15 2026)

Status: STAMPED Oct 15 2026. This sheet rides under the PINNED 3B run spec of
record (phase4-3b-run-spec.md, the recorded act of the development record : the bytes 9a44ce18...
verified unchanged at the stamp of record) and carries the S8 drafting order's
FIRST sub-spec: the corpus and caches build lane. The bytes of this
sheet pin at the stamp of record and are never edited after (the recorded act of the development record
precedent; the stamp lives in the record; amendments ride the record
as the stamp's own).

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated. That law rides every section of this sheet.

## S0. Purpose and lineage

This is the WALK-LANE one-sheet of the 3B rung: WHICH populations the
3B walks, at WHICH tags, producing WHICH caches -- the naming and pin
lane the master sheet's S4 delegated here. The master sheet's laws
carry verbatim and are never restated as new rulings: the ladder order
(smoke first, evaluate-triadic last); the corpus ruling of record
(the recorded act of the development record: the recommendation pick of record -- the 3B
RE-WALKS the adjudicated manifests of record, the model the ONLY
variable); the B6-class boundary (every walk host-side, tee'd,
uploaded; builder-side ZERO decodes); pre-register-before-build.

THE CENTRAL HONESTY OF THIS SUB-SPEC: THERE IS NOTHING TO BUILD. The
adjudicated manifests of record already exist, checksummed and recorded
-- the same-manifest ruling means NO corpus builders, NO new manifests,
NO selection acts, ZERO selection freedom reintroduced by the back
door. The only build products of this lane are WALKS and CACHES, and
they are all the. What this sheet pins is the INVENTORY, the TAG LAW,
the command forms, and the receipt discipline.

## S1. The vehicle and the model of record

THE INSTRUMENT: triadic_telemetry_t2_v32.3.0.py (8b4250f3...2e18), the
recorded bytes UNTOUCHED -- verified layer-dynamic (the master sheet S2:
n_layers read from model.config everywhere; the 24-attn/8-KV GQA shape
rides the transformers eager path). The 3B call is THE --model SWAP
ONLY:

  --model meta-llama/Llama-3.2-3B-Instruct

(or the checksummed snapshot path -- shard pins 13cbd6d1...9f55 +
7b770216...e23c, snapshot 0cb88a4f...3b95). NOTHING else changes: eager,
bf16, greedy, tiers, batch 1, the per-leg budget classes, the
boundary-stop and marker laws, the loop fixtures riding every leg, the
banner-first integrity gate, the leg-keyed resumable caches, the
EOS@step0 full-form records -- all the recorded v32.3.0 behaviors
byte-identical.

THE ENVIRONMENT: the recorded line of record (torch 2.13.0;
transformers 5.13.1; lm_eval @ git d6de8164...2520; huggingface-hub
>=1.5.0,<2.0 restored; macOS 27.2 Build 26B5091g) plus the item-46
pre-run free-check ritual at the door of EVERY banking run (uptime,
memory pressure, swap, the environment line including hub, install
history): any drift vs the last recorded 3B run = a NEW RECORD LINE -- the
standing rule fires; the planned walk does not proceed on the old
basis. The FIRST 3B banking run (the smoke, W1) CREATES the 3B record
line of record; the 1B lines stay FROZEN as recorded.

## S2. The tag law and the cache naming lane

- EVERY 3B TAG CARRIES THE -3b SUFFIX. The tags of this lane:
  rw17-{leg}-3b-smoke (the four per-leg smokes), the anchor/baseline
  tags per the W2 lane below, rw17-{leg}-fresh-3b (the four fresh1
  re-walks), rw17-{leg}-fresh3-3b (the four fresh3 re-walks),
  ap17-capture-3b-v1 (the capture re-walk), and the rung-lane tags
  (the fixture suites, the Tier C detector, the step-32 baseline) at
  their own rung presentations. EVERY tag is distinct from every
  recorded 1B tag by construction -- the suffix IS the namespace.
- THE CACHE FILENAMES DERIVE FROM THE TAGS by the recorded convention:
  triadic_t2_cache_<tag>_bfloat16_bos.jsonl. No 3B cache name collides
  with any recorded 1B cache name; the 1B caches are never opened for
  write by any 3B run (the resume law's guard: a same-named cache
  would resume -- the naming law makes the collision impossible before
  it is a risk).
- THE CLEANLINESS RECEIPT (the recorded act of the development record lesson, standing): before each
  walk set, the host checks `ls triadic_t2_cache_*3b* triadic_t2_*3b*` in
  the Triadic_Evaluation folder -- a stray cache from a premature
  attempt is DELETED, never edited; the resume law must never carry a
  stray into a walk of record.

## S3. The walk inventory (the ladder order governs; cheapest first)

W1. THE T0-SCALE DIVERGENCE SMOKE + THE MEMORY LINE -- THE FIRST 3B
DECODE ANYWHERE (master rung 1). Per-leg smokes at --limit 20 on the
four v1 manifests, tags rw17-{leg}-3b-smoke, the FRESH-SCHEMA banner
verified FIRST per leg (the R-BC1 law). The smoke MEASURES: the eager
attention memory line at 28 layers / hidden 3072 (the recorded act of the development record load
receipt proved the weights load; the smoke proves the CAPTURE-STATE
line under decode -- the honest unknown, ~2.6x the 1B attention
state); the per-doc wall-clock (never assumed from the 1B's ~17
s/doc); the decode-path health (the walk records, the stop
accounting, the banner census). THE SMOKE GATES EVERY LONGER RUN: no
W3-W7 walk launches before the smoke's memory line and per-doc cost
are recorded. If the line does not fit the machine, the lane fails loud
HERE, never mid-run (the O-1 lanes and the recorded OOM lesson).

W2. THE 3B RECORD-LINE ANCHOR + THE BASELINE SWEEP (master rung 2). The
item-46 ritual receipt; the anchor walk and the g3/anchor baseline
sweep in the recorded RB-lane command forms of record with the --model
swap + the -3b tags. The 3B's OWN g3/anchor baselines record here --
never carried from 1B (the per-leg empirical baselines law: every
baseline from the 3B's own clean docs). The exact command forms issue
at this rung's presentation with the recorded forms as their basis
(the recorded act of the development record roadmap pattern: commands issue with the real
pinned names at each rung, never before).

W3. THE FOUR FRESH1 RE-WALKS (the v1 manifests of record -- the S3
ruling's own populations). The SAME adjudicated corpora, the SAME
manifest bytes, pinned: triadic_rw17_math_prompts_v1.json,
triadic_rw17_code_prompts_v1.json,
triadic_rw17_prose_prompts_v1.json (654135d0...a7bc),
triadic_rw17_p2_prompts_v1.json (f4508493...5045) -- the loader's own
census gates enforce them; the banner carries each manifest's
SHA-256. Scales unchanged: math 1,000 / code 400 / prose 620 / p2
750; the 10 loop fixtures ride every leg (the positives' emissions
are the 3B's own, recorded as measured). THE COMMAND FORM (the recorded
1B form verbatim, the vehicle and tag swapped):

  python3 triadic_telemetry_t2_v32.3.0.py --model
  meta-llama/Llama-3.2-3B-Instruct --prose-corpus
  triadic_rw17_math_prompts_v1.json --tag rw17-math-fresh-3b

(and code/prose/p2 at their v1 manifests, tags rw17-{leg}-fresh-3b).
Expected cache shapes: 1,010 / 410 / 630 / 760 records (corpus + the
10 riding fixtures), the censuses VERIFIED at banking, never assumed.
THESE CACHES ARE THE 3B CALIBRATION POPULATIONS (the D-family's
calibration half at 3B) AND THE M-AP1 PARITY POPULATIONS (the 3B
capture walks join to the 3B's OWN fresh caches -- never cross-model
parity).

W4. THE FOUR FRESH3 RE-WALKS (the v2 manifests of record -- the
D-family fresh test populations, the depth question's own legs:
does the loop-floor overlap shrink at depth?). The same command form
at the _v2 manifests, tags rw17-{leg}-fresh3-3b. The 1B fresh3
adjudication of record (the stamped CANDIDATE-KILLED-FALSE-ALARM-
BUDGET verdict, the recorded act of the development record) is the comparison basis, frozen; the 3B
re-measures the same populations under the recorded RW-17 readout
re-pinned to the 3B caches (the readout amendment its own zero-GPU
build + acceptance, presented at its rung -- never this sheet's job).

W5. THE AP17 CAPTURE RE-WALK (master rung 4). The manifest of record
triadic_ap17_capture_manifest_v1.json (15c681dc...e85a, 106 entries)
re-walked with --attention-capture + the --capture-* flags of the
recorded command of record, the vehicle and tag swapped: tag
ap17-capture-3b-v1; the export under its own 3B name; the depth bands
DERIVE at the offline join (early/middle/late thirds of 28 -- never
in the capture instrument); the hook-side scalar reductions
unchanged; the export's pin recorded on upload. The 17-AP pre-reg's
already-pinned measurements re-read on these populations -- no new
readings invented. The join itself is SUB-SPEC 2 (the 3B join
amendment: N_LAYERS 28, the four 3B cache pins, the re-measured
census pins).

W6. THE FIXTURE SUITES REPLAYED (master rung 6): arith-* / code-* /
prose-* -- the same typed rows, ZERO suite-byte changes, the 3B walks
at -3b tags; the fails-open census re-typed on the 3B emissions. The
oracle passes on the 3B generations (master rung 5) consume these
walks' outputs -- the content channel is layer-free, verified
functionally the same, MEASURED never assumed. The exact command
forms issue at the rung (the recorded suite-walk forms with the swap).

W7. THE TIER C DETECTOR + THE STEP-32 BASELINE AT 3B (master rung 7):
the live-instrument detector re-measured on the 3B; the
mask-reserved-stubborn baseline re-derived from the 3B's own walks;
the capture budget and command forms of record with the swap + the
-3b tags. the datum entry of record NOT touched here: the 1B Tier C datum of
record stands unmoved; any 3B Tier C datum is its own future pre-reg
+ stamp.

## S4. The receipt and banking discipline (every walk, verbatim)

- The the recorded act of the development record console discipline: the mode banner verified FIRST
  (the FRESH-SCHEMA line per leg carrying schema + filename +
  SHA-256 + census + register + budget); the console tee'd; the
  console checksum lines recorded.
- Every upload batch lands with its receipts verified against the
  expected shapes (the record counts, the census lines, the stop
  accounting) -- the cache pins recorded per walk in the record.
- THE CENSUSES ARE MEASUREMENTS, NEVER ASSUMPTIONS: the EOS@step0
  census, the fails-open floors, the divergence accounting -- all
  re-measured on the 3B and recorded as the 3B's own numbers. The 1B
  censuses (math 0 / code 1 / prose 3 / p2 95 EOS@step0) are the 1B
  record, frozen; the 3B's will differ where the model differs, and
  the difference is a FINDING recorded, never a defect. The join
  amendment's expected-census pins take their values from THESE walks,
  measured, never copied from 1B.
- The thin-extract lane stays OPTIONAL and at the call of record (the recorded act of the development record
  storage lesson: the full caches are host-side the real record; the
  thins regenerable; the library never the record).
- The O-1 memory lanes standing: caffeinate -i, headroom first; the
  resume law zero-lost; the wall-clock cost MEASURED at the smoke and
  re-stated per rung -- the walks split across nights at the call of record.

## S5. The guards (carried, never new)

- The B6-class boundary: builder-side ZERO decodes; every run
  host-side, tee'd, uploaded; nothing here executes anything.
- The determinism law: same-path runs byte-identical or named.
- Drift = a new record line, never a silent basis change (the item-46
  ritual, S1).
- The 1B record FROZEN: no 3B run opens a 1B cache for write; no 1B
  manifest, instrument, pin, or verdict is edited, re-walked, or
  superseded by this lane. The 3B is a NEW line of record.
- No cross-model parity: the 3B caches join to the 3B walks; the 1B
  caches are never a 3B run's parity basis.
- the datum constant of the program unmoved; no thresholds set, moved, or adjudicated; no
  actuation; no consumer wiring; restoration stays behind detector
  separation.

## S6. What this spec does NOT do

It builds nothing (no builders exist for this lane -- the manifests
of record are the populations of record). It edits no recorded byte.
It sets no thresholds, moves no theta, wires nothing, actuates
nothing. It drafts no readings -- the rungs' measurements read under
their own recorded pre-regs (the RW-17 readout re-pin at W3/W4; the
17-AP pre-reg at W5; the suite acceptance gates at W6; the Tier C
discipline at W7), each presented for the stamps at its gate. It does
not touch the join (sub-spec 2) or evaluate-triadic (sub-spec 3).

## S7. The honest risk register

- THE COST, UNKNOWN UNTIL MEASURED: 28 layers at hidden 3072 re-derive
  the per-step cost; the smoke measures; the walk ETAs are then
  honest, never assumed from the 1B (~17 s/doc math, ~48 s/doc code
  raw). The fresh1+fresh3 inventory is ~5,540 corpus docs + fixtures
  and the capture's 106 -- the nights are the call, the resume law
  zero-lost.
- THE MEMORY LINE: the honest unknown of the lane; the smoke owns it;
  fail-loud at the smoke, never mid-run.
- THE CENSUS SHIFTS: expected (a different model emits differently);
  every shift is recorded as the 3B's own measurement, never forced
  toward the 1B numbers.
- THE STRAY-CACHE RISK: the recorded act of the development record lesson; the S2 cleanliness
  receipt before each walk set.
- THE CONFound RISK, CLOSED BY THE RULING: the same-manifest ruling
  holds the model as the only variable; this sheet reintroduces zero
  selection acts.

## S8. The sequencing

THE STAMP on this sheet pins the walk lane's inventory, tag law, and
receipt discipline; the lane then moves in the master ladder order
(smoke first, each rung's readings presented for the stamps before
the next launches). The join amendment spec (sub-spec 2) drafts next
at the word of record; the evaluate-triadic rework spec (sub-spec 3) after it.
Nothing walks before the smoke's record line exists; nothing here runs
builder-side, ever.

## S9. The pin block

This sheet's bytes pin at the stamp of record: the SHA-256 and size recorded in
the record item that carries the stamp; never edited after;
amendments ride the record.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated.
