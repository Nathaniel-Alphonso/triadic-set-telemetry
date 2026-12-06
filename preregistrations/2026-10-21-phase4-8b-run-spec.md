# The 8B Rung Master Spec (the Phase-4 Record Lane) (PINNED OCT 21 2026)

Status: STAMPED Oct 21 2026. The bytes of this sheet pin at the stamp and are never
edited after (the recorded act of the development record precedent; the stamp itself lives in
the record). Amendments ride the record as the stamp's own.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated. That law rides every section of this sheet.

## S0. Purpose and lineage

This is the master one-sheet of the 8B RUNG : the Phase-4 record lane,
the model ladder's next rung after the host's ruling chain: the 8B
framing of record at the recorded act of the development record (the 8B clarity expectation of record: the story a little clearer and less noise-filled at the 8B, as at the 1B-to-3B move), the walk-family handoff compiled at the word of record
(the recorded act of the development record), the lane recommendation presented (the recorded act of the development record), and THE
LANE RULING (the recorded act of the development record): the 3B rung CLOSED-SKIPPED at the word of record : the
noise, no repeat of the code-walk detector-family class : the tier-1
onboarding receipts transferring to the 8B smoke itself, the tier-2
conditional 3B leg retired untriggered. The 1B + 3B records stand
FROZEN as recorded; the 8B is a new line of record.

THE HYPOTHESIS THIS RUNG TESTS, pre-named by the ruling chain: depth
sharpens signal : measured across the two-point ladder 1B frozen ->
8B (the 3B dev receipts carried as the noisy-rung caution, never the
comparison basis). The baselines of record, recorded and frozen:

- The 1B 17-AP join of record (the recorded act of the development record): M-AP4 the healthy-walk
  envelope early 0.621 +/- 0.138 -> middle 0.519 +/- 0.151 -> late
  0.514 +/- 0.153; the headline S3 (B vs D) F1 +1.06 sigma, AUC
  0.774; the strongest read anywhere early-band S3 F1 +1.71 sigma,
  AUC 0.902 : all sub-2.0-sigma, no separation, no witness, no Gate 7
  candidate, no corroborator.
- The state-channel closures: the 1B representation-level failure
  (the loop-floor overlap 81.2%/31%/52.8%/36.5% of clean docs), the
  two RW-17 kills + the refinement kill at 1B, the detector-channel
  close readings (the shape/commitment 0.62 sigma / AUC 0.678).
- The 3B development receipts (the Kaggle T4/fp16 scout lane, the
  B12 negative read, the D-family scout gaps 0.981/1.181/1.215/1.316
  with the budget holding): DEVELOPMENT DATA ONLY, the disclosure
  riding, never a run of record : the 8B record lane re-derives
  every reference on its own bytes.
- The walk-family handoff doc (the recorded act of the development record): the per-leg dev bests :
  math EXTENT 3.641/AUC 0.999 the family's only dev-byte clearer;
  code the SideC sign pin 1.792063 the best single-face read without demotion;
  prose RC 1.9867/0.9234; sycophancy RC 1.9640/0.9258 : every one a
  dev receipt re-derived on the record bytes, BOTH READOUTS emitted
  per the recorded act of the development record law.

The 8B rung measures whether depth moves any of these. It is built
to measure, never to rescue: an 8B sub-bar read is as honest an
outcome as a pass, and the ladder below reports either without
comment.

## S1. The model and environment of record

THE MODEL (the pick rides the stamp on this sheet; the recommended
default carries): meta-llama/Llama-3.1-8B-Instruct : the same license
family, the same tokenizer class, the natural ladder rung
(1B -> 3B -> 8B). Every fact below is the repo's own published
config of record (verified against the config bytes at this
drafting; re-verified ON THE MACHINE at install : the recorded act of the development record law :
before anything runs):

- architectures LlamaForCausalLM; hidden_size 4096;
  num_hidden_layers 32 (vs the 3B's 28, the 1B's 16);
  num_attention_heads 32; num_key_value_heads 8 (the same GQA
  class); intermediate_size 14336; vocab_size 128256 : the same
  tokenizer family, the stop-id resolution path unchanged
  (eos_token_id the same class [128001, 128008, 128009]); native
  bf16; max_position_embeddings 131072 with the llama3 rope scaling
  (rope_theta 500000) : the decode paths never approach the context
  band; the per-leg budgets unchanged.
- The shard set (the 4-shard class, ~16.1 GB bf16 total) : the
  snapshot revision verified against the hub API at install, the
  shard SHA-256s recorded host-side as the disk-state reference line
  (the recorded act of the development record precedent): drift = hard exit, never a guess.
- The install walkthrough: the gated-repo access already in hand
  (the same Community License family as the 1B/3B), hf download the
  variant path that worked at 3B; ZERO pip installs (the env of
  record untouched : the recorded act of the development record lesson: any import-gate version
  drift = stop-and-record, never a casual upgrade); the LOAD-ONLY
  eager check (the tensor census verified, the config facts above
  confirmed on the loaded model) with ZERO decode : the smoke-first
  law owns the first decode.

THE ENVIRONMENT : THE HOST PICK, a named ruling riding the same
stamp:

- (A) THE 4090/bf16 RECORD HOST (RECOMMENDED) : the record lane's
  own plan; bf16 native on that host class; the CUDA fork of record
  (triadic_telemetry_t2_v32.3.0_cuda.py, 34c5ed08...24dc, the recorded act of the development record)
  already run-validated on a CUDA host at the recorded act of the development record session. THE
  HONEST BUNDLE, named never hidden (the recorded act of the development record law): the 1B
  record ran Mac/MPS : moving the record lane to the 4090 bundles a
  host change WITH the model change. The 8B is a new line of record
  either way; the bundle is named, never silently swallowed.
- (B) THE MAC/MPS : the 1B-record precedent host, keeping the host
  axis fixed. The honest cost: 8B bf16 weights ~16.1 GB plus the
  eager attention state (~1.5x the 3B's, ~4x the 1B's) : the memory
  line may not fit the machine; the smoke measures, never assumes;
  if the line does not fit, the lane fails loud at the smoke (the
  recorded OOM lesson), never mid-run.
- (C) THE OWN RULING.

Either host: the environment line records (torch/transformers/lm_eval/
huggingface-hub at the pinned versions, the OS line), the item-46
free-check ritual stands at the door of EVERY banking run; any
change vs the last recorded 8B run = a NEW RECORD LINE : the standing
rule trips; the planned run does not proceed on the old basis.

## S2. The port law: FORMS vs CONSTANTS (the audit carried from the 3B spec; re-verified at the smoke)

PORTED AS FORM (model-independent by design; carried unchanged):
- The statistics of record: the 2.0 sigma bar, the +/-0.02 jitter
  band, AUC, the >=5 population guard, WRONG-DIRECTION never a pass.
- The normalized depth bands : fractional over the WALK TIMELINE
  (early [0, 1/4), middle [1/4, 3/4), late [3/4, 1) of generation
  steps; the recorded act of the development record band law) : only the per-layer axis
  re-dimensions; the walk-time depth buckets (t//16) are
  walk-timeline quantities, never layer counts; they carry.
- The feature definitions F1-F4; the census typing rules; the
  grouping law D/B/U/C (both sensitivities always reported, U never
  forced); the walk-parity law; the loop law and the within-set
  fixture byte-identity receipts; the streaming-keep law.
- The window constants W_r=16, g9_wr=16, sink_n=4, gen_sink_n=2 :
  window SIZES and sink positions, never layer counts; they carry.

LAYER-DYNAMIC (verified at the 3B audit; re-verified at the 8B
smoke; zero code change for the transfer):
- The walk/capture instrument : the recorded v32.3.0 bytes
  (8b4250f3...2e18) on MPS, the CUDA fork of record (34c5ed08...)
  on the CUDA host : reads n_layers from model.config everywhere
  (the frames, the per-layer loops, the export records carry the
  model's own value). The 32/8 GQA shape rides the transformers
  eager path. The 8B call is --model
  meta-llama/Llama-3.1-8B-Instruct (or the checksummed snapshot
  path). NOTHING else in the call changes: eager, bf16, greedy,
  tiers, batch 1, per-leg budgets.

RE-DERIVED AS CONSTANTS (per-model; MEASURED never assumed; each
derivation rides its own sub-spec lane):
- The join tool's N_LAYERS pin: 16/28 -> 32 (the 8B join amendment;
  the 1B and 3B joins stay frozen on their own bytes).
- The Tier D Gaussian envelope: the 32-layer midpoint candidate
  mu=16 (the same form; mu=8 was the 16-layer midpoint); sigma_min,
  sigma_max, omega re-measured from the 8B's own baseline walks :
  never carried from 1B or 3B.
- Every detector or gate constant that was derived from 1B/3B
  measurements re-derives at 8B from 8B measurements.

the datum entry of record is NOT ported, NOT re-derived here, NOT touched: it is
the 1B Tier C datum of record, unmoved in every branch of this
spec. Any 8B Tier C datum is its own future pre-reg + stamp; wiring
only ever happens on a PASS, which has never occurred.

## S3. The corpus and baseline lanes

THE CORPUS LANE (the recorded act of the development record ruling class carried; the stamp on
this sheet re-confirms): the 8B RE-WALKS THE ADJUDICATED MANIFESTS
OF RECORD : the SAME doc populations, new walks, new caches, new
pins: the RW-17 fresh1 corpora (math/code/prose/p2, the 10 loop
fixtures riding each leg), the ap17 capture manifest of record, the
checker-generation corpora (the math corpus walk + the chat cap100
leg, the 17-P + P2 manifests on the v32p.2 fork raw + chat, the
three fixture suites' prompt sets), and the Tier C harness prompts.
Rationale: the depth test wants the model as the ONLY variable; the
adjudicated selections stand as the populations of record. The
alternative is named honestly : an 8B-fresh adjudication generation
buys doc-selection freshness at the cost of confounding the depth
test; recommended only AFTER the same-manifest record read, at the
word, its own pre-reg.

THE BASELINE LANE: the 8B's FIRST banking run creates the 8B RECORD
LINE : a new line of record by definition; the 1B + 3B lines stay
FROZEN as recorded, never re-run, never overwritten. M-AP1 at 8B joins
the 8B capture walks to the 8B's OWN fresh caches : never
cross-model parity.

## S4. The vehicle lane

- THE WALK/CAPTURE INSTRUMENT: the recorded bytes, UNTOUCHED (the MPS
  base or the CUDA fork per the S1 host pick). The 8B walks write
  their own -8b-tagged caches + pins (the TAG NAMESPACE LAW: every
  8B tag carries the -8b suffix : cache collisions with any 1B/3B
  cache impossible by naming; the recorded act of the development record cleanliness-receipt law
  riding: the strays check before the first real walk).
- THE JOIN TOOL: the 8B JOIN AMENDMENT (its own build spec +
  acceptance, the recorded act of the development record discipline): the N_LAYERS pin 32, the
  8B cache pins + census pins as SLOTS with the pin-slot guard :
  filled by the pin-echo act after the walks record, each pin an
  independently recomputed receipt, never a transcription; the loop
  law, the receipts, and every 1B/3B hard-exit discipline port
  verbatim.
- THE D-FAMILY READOUT: the 8B RE-PIN (sheet 3's act : the slot
  law; the K values re-derived on the 8B's own clean calibration
  halves).
- THE CHECKER-PASS FORKS: the 8B dump-pin slots (sheet 4's act;
  light re-pins only, zero suite-byte changes).
- THE SMOKE-FIRST LAW: the FIRST 8B decode anywhere is the smallest
  run (T0-scale, the 20-prompt class) : and per the recorded act of the development record ruling
  it doubles as the HOST-ONBOARDING receipt lane: the memory line,
  the dtype path, the instrument parity, the banner discipline, and
  the s/doc pricing all measured there. No long run launches before
  the smoke's memory line records. The O-1 memory lanes + the recorded
  OOM lesson ride; the resume law is proven live.

## S5. The rung ladder (component tests first, the full integration LAST)

The order is the law (the recorded act of the development record ruling carried): every rung
presents its readings for the stamps before the next rung launches;
each rung's SPECIFICS ride their own sub-spec (pre-register-before-
build : this sheet names the order and the law, never the details):

1. THE T0-SCALE SMOKE + THE MEMORY LINE (the first 8B decode; the
   host-onboarding receipts measured here).
2. THE 8B RECORD-LINE ANCHOR RUN (the free-discriminator ritual; the
   anchor walk; the 8B's own baselines recorded here).
3. THE STATE-CHANNEL D-FAMILY RECORD ADJUDICATION AT 8B (sheet 3 :
   the per-leg bests re-derived on the record bytes; both readouts
   emitted per the recorded act of the development record; the bar + budget + falsifier verbatim; the
   level-set rule; the honest gaps read against the handoff doc's
   dev receipts, never adjudicated by them).
4. THE 17-AP CAPTURE + JOIN AT 8B (sheet 5 : the portable
   measurements re-read under the already-pinned pre-reg, no new
   readings invented; M-AP1-M-AP6 + R-AP0-R-AP5 at 8B; THE
   DEPTH-SHARPENS-SIGNAL TEST: the 8B envelope + S3 vs the frozen
   1B numbers, pre-named in S0).
5. THE ORACLE ARMS ON 8B OUTPUTS (sheet 4 : 17-A/C/P/P2 offline
   passes re-run on the 8B generations; the content channel is
   layer-free; 17-C the rejudge act host-side, the labels an
   input; the adjudicated constraint areas verified functionally
   the same, MEASURED never assumed).
6. THE FIXTURE SUITES REPLAYED AT 8B (arith-*/code-*/prose-*: the
   same typed rows, zero suite-byte changes, the 8B walks; the
   fails-open census re-typed on the 8B emissions).
7. THE TIER C STRUCTURAL-LOOP DETECTOR + THE STEP BASELINE AT 8B
   (its own vehicle fork per the recorded act of the development record pattern; the mask-
   reserved-stubborn baseline re-derived on the 8B's own harness
   run : a shift a finding, never forced toward 32).
8. THE FULL EVALUATE-TRIADIC INTEGRATION RUN, LAST (rewritten as
   needed to carry the 8B constants and the ladder's green gates;
   runs only after every component above is green on its own).

## S6. The guards

- The B6-class boundary: builder-side ZERO decodes; every 8B run
  is host-side (the host machine or the 4090 session), tee'd, uploaded via
  the Triadic Library lane; the integrity gates adjudicate on
  receipt.
- The item-46 ritual at every record line (S1); drift = a new record
  line, never a silent basis change.
- The loop law, the within-set fixture byte-identity receipts, the
  streaming-keep law, the population guard : all carried verbatim.
- The determinism law: same-path runs byte-identical or named.
- The memory guard: the O-1 lanes; the smoke's memory line gates
  every longer run; the resume law live.
- the datum constant of the program unmoved in every branch; no thresholds set, moved,
  or adjudicated; no actuation; no consumer wiring; restoration
  stays behind detector separation (the ruling's own law).

## S7. What this spec does NOT do

It drafts no new readings (the 17-AP measurements re-read under the
already-pinned pre-reg; the D-family under its recorded readout
re-pinned to the 8B bytes). It sets no operating levels beyond the
statistics of record, moves no theta, wires nothing, actuates
nothing. It builds nothing : every build rides a stamped sub-spec.
It edits no recorded byte: the 1B + 3B records (instruments, caches,
pins, specs, consoles, verdicts) stay frozen as recorded; the 8B is a
new line of record. It opens no restoration lane. It runs no decode.

## S8. The sequencing

THE PINNING STAMP on this sheet : the model pick + the host pick
riding the same stamp -> the sub-spec drafting order (sheets 2-5 of
the recorded act of the development record inventory, each its own one-sheet, each stamped before
its build): (1) the corpus-lane + walk-inventory sheet; (2) the
D-family 8B readout re-pin sheet; (3) the checker-passes 8B sheet;
(4) the 17-AP 8B port + capture sheet -> the builds + acceptances
(builder-side, the recorded act of the development record patterns) -> delivery via the
artifacts lane -> the runs in ladder order (the smoke first) -> the
readings presented for the stamps at each gate.

## S9. The honest risk register

- MEMORY: 32 layers eager at hidden 4096 : the smoke measures the
  line (~1.5x the 3B attention state, ~4x the 1B's); on the Mac the
  line may not fit; on the 4090 the weights plus eager state price
  the session. Either way: fail loud at the smoke, never mid-run.
- THE HOST BUNDLE (the recorded act of the development record honesty): a 4090 record lane changes
  host and model together; the Mac pick keeps the host at the cost
  of the memory line; both named, the stamp decides, the record a
  new line either way.
- DEPTH MAY NOT SHARPEN: an 8B sub-bar read is the honest outcome;
  the ladder measures, never rescues; no re-shopping : a family
  transferring up the ladder is a finding, not a failure.
- THE CORPUS-SELECTION CONFOUND: named in S3; the same-manifest
  recommendation carries; the stamp decides.
- THE DEPRECATION ARC: transformers 5.13.1 deprecations
  (torch_dtype -> dtype) are named and held; the `dtype` form is
  named for any NEW 8B fork code; no recorded byte is edited ahead of
  a stamp; a future transformers bump is a new record line + a
  stamped env change, never a casual upgrade (the recorded act of the development record lesson).
- THE TIME COST: the 8B per-step cost re-derived at the smoke;
  per-leg budgets from the measured cost, never assumed from 1B/3B
  timings; the walk hours honestly the largest of the program; the
  early-doc-bias repricing lesson riding : the smoke's s/doc
  re-prices every leg before the long walks launch.

## S10. The pin block

This sheet's bytes pin at the stamp of record: the SHA-256 and size are recorded
in the record item that carries the stamp; never edited after;
amendments ride the record.

the datum constant of the program unmoved (the datum form); no thresholds set, moved, or
adjudicated; findings presented, never adjudicated.
