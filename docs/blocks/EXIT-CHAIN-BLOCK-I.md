# The Exit Chain Block: Block I

Block I is the testing program's first block, and it earns the most consequential actuation in the set first: Tier C's exit chain, the gate that ends a walk, together with its restoration half. An exit is the one actuation that cannot be taken back, so nothing else in the program runs ahead of the block that earns it: the offline instrument, the ground truth, the pre-registration, the live walks, and the live chain validation all come before any other block trusts a single exit.

The block runs in two phases, and its acts are numbered continuously within the block, ACT-1 through ACT-10. Phase 1, the offline era, is complete end to end. Phase 2, the live era, is under way, its walk act complete.

This file carries two faces: the white paper for the December 2026 live testing block below, and the block map at the end.

---

## White Paper: The December 2026 Live Testing Block

### The question this block answers

The offline era proved the detector on banked bytes. This block asked what happens when the same machinery rides inside live forward passes, and whether each walk's own recorded telemetry separates clean walks from each kind of undesirable walk without any calibration fitting. Two questions, stated before any numbers printed: does the detector and the exit chain hold their behavior live, and do the within-walk raw functionals separate the clean cohort from each labeled failure class, lane by lane, calibration-free.

### The material: 336 recorded walks

The program recorded 336 raw continuation walks at the 4096-token horizon: 96 capture walks and 240 evaluation walks, split evenly across code and prose prompts (168 each) and across greedy and sampled decode (168 each). Every walk carries a sidecar of its within-walk telemetry, the per-step channel values over the walk's own lawful serial, recorded live with the walk.

Every walk was then labeled under a frozen label law, minted before the read and never refit: 10 clean walks and 326 undesirable walks across five failure classes: lock/stutter (208), drift/nonfulfillment (105), syntax/schema failure (8), quiet semantic bug (4), and bound runaway (1). Stop reasons: 300 walks hit the context bound at the horizon, 36 ended on the model's own end-of-sequence stop. A clean index of 10 walks was selected from the capture set (5 capture, 5 evaluation; 3 code, 7 prose), every selected walk untilted.

### The calibration-free read

The read consumed the 336 walks and their own sidecars alone: no calibration file, no external corpus, no pool, no standardization, no threshold applied anywhere, zero adjudication. The functionals are within-walk only: mean, spread, excursion, early-versus-late drift, low run, plateau run, floor run, min, max, last, plus walk-level ratios. Separation was scored with the area under the curve and both-tail exceedances against the clean cohort, pooled per lane and per cell, with leg, regime, and cohort meta-pooled views beside them.

### The joined runs

Alongside the capture, the program ran the joined (governed) runs: 20-seat code and prose runs at the 4096 horizon over a 400-document code prompt corpus, across instrument editions from the ungoverned baseline (v43) through the governed editions (v43 armed, then v44, then v45), each edition under one of two grid standards for the composite read. Every run wrote per-walk receipts: trip records, walk receipts, row sidecars, event logs, and crossing logs, plus a run console, and the closing edition was run twice for the determinism read.

### Timeline

- December 1: the walk-stat baselines cut, the input corpora pinned by SHA-256 (410 code records, 630 prose records) under the pooling law of record.
- December 2: the desk batteries run (17 checks each, all pass); the 336 labels minted; the seat-2 baselines console.
- December 3: the rewind-executor controls; the ungoverned baseline joined run; the armed editions through the day and evening; the clean index selected.
- December 4: the calibration-free readout; the closing editions' code and prose runs under both grid standards; the repeat run.

### Baselines of record

Two kinds of baseline anchor the block. The input baselines: the code and prose prompt corpora, pinned by SHA-256, and the pooling law that sets the reference moments per horizon cell from them. The behavioral baseline: the ungoverned v43 run, in which the trip detector first-tripped on one seat at step 36 and walks ended context-bound.

### Results

**The separation readout.** Pooled across lanes, the drift/nonfulfillment class separates strongly upward on the content-channel excursion (AUC 0.991, best lane 0.995, mean 0.959) and on the low-run functional (AUC 0.985). The lock/stutter class separates strongly downward (mean AUC 0.125, worst lane 0.314, low-run 0.853). The syntax/schema class sits mid (0.75 to 0.83). The quiet semantic class is weak (0.2 to 0.64) and the runaway class is a singleton. In-band, 322 of the 326 undesirable walks (98.77%) separate from the clean cohort.

**The run census.** Across the four closing governed runs (80 walks), every walk ended contained at the spin cap after 4 to 7 rewinds, and zero of the 80 completed a usable output on this material. In the closing code edition the trip detector first-tripped zero times and the composite standard tripped zero times across all 20 seats; in the paired edition under the denser grid, two code walks tripped the composite at the 128-token checkpoint and four prose walks tripped it, while the ungoverned baseline had first-tripped the detector on one seat.

**Determinism.** The repeat of the closing run reproduced every telemetry line byte-for-byte; only timing cosmetics differed. The before/after comparison this block enables is exact, with zero run-to-run noise on the same instrument.

**Compute shape.** The failure walks burn about eight times the tokens of the clean walks (3,837 versus 465 mean tokens) and 300 of the 336 end context-bound, so degenerate paths are both the dominant waste and the dominant length confound on this material.

### What the block gained

1. The rewind mechanism performs on real bytes, not just in design.
2. The wiring battery passes 32 of 32, including the disarmament law: a clean walk is bit-identical when the controller never fires. The desk batteries pass 17 of 17 each.
3. Determinism is proven run-to-run, so any output delta in a paired comparison is caused by the change under test, never by run noise.
4. The composite standard trips live on real walks, and the trip actuates cleanly in measurement mode.
5. The confounds are separated and named: a genuine instrument difference between editions, a grid artifact in where the first trips fired, and a still-open missing cell (one edition under the sparser grid).
6. The calibration reality is mapped: the shallow cells calibrate on 2 to 7 surviving baseline walks, and the deep cells are empty, so the composite's live firing surface today is the shallow checkpoints only.
7. The containment census is measured: the interdiction fires constantly, bounds the burn, and every walk is contained early.

### Honest limits

- The 97.02% undesirable rate (326 of 336) is a capture-bank rate on failure-rich prompts, never a population accuracy figure for the model.
- The quiet semantic class (4 walks, 1.23% of failures) is non-degenerate wrong output and is largely invisible to the bars.
- The deep horizon cells carry no calibrated moments, so the composite cannot fire there yet; longer horizons require longer-horizon baseline walks first.
- The first composite trips fired at a checkpoint present only in the denser grid, so part of that signal is a grid artifact rather than an instrument effect, and the discriminating cell remains open.
- Containment is not conversion: on this material the interdiction fails fast and caps the burn, and no walk converts to a clean completion. Whether the rewind converts walks on other prompt families is the open question the paired arm measures.

### What is withheld, and how to read the receipts

The staged cohort publishes under `telemetry/v45/`: the 336 walks with their generated token sequences, the labels under the frozen law, the clean index, and the per-walk functionals the calibration-free read consumed, so every count and every headline number above recomputes from published data. The run-receipt class of the raw bundle (trip records, walk receipts, run consoles) is development data and does not publish. Every derivative that publishes carries its original SHA-256 in the lane's hash manifest, so each number traces to banked bytes, and the numbers in this file are quoted from those receipts. The program spine and the legacy-name mapping live in [Program Structure](../PROGRAM_STRUCTURE.md).

---

## The Map at a Glance

| Act | What it is | Status |
| :--- | :--- | :--- |
| ACT-1 | The paper closers and the operating designations | Complete |
| ACT-2 | The offline detector stack | Complete |
| ACT-3 | The mixed-regime ground truth and the cross-domain probe | Complete |
| ACT-4 | The live pre-registration and the offline builds | Complete |
| ACT-5 | The walk act: the fresh walks minted | Complete |
| ACT-6A | The live chain validation | Current |
| ACT-6B | The pilot walks | Pending |
| ACT-7 | The cohort sessions | Pending |
| ACT-8 | The composite standard door | Pending |
| ACT-9 | The ladder live, the intervention act | Pending |
| ACT-10 | The interpretation and the Block I close | Pending |

The legacy names for these acts ride as receipt aliases per the mapping table in [Program Structure](../PROGRAM_STRUCTURE.md). A landed act migrates into the record as a new chapter, so the map stays open. The forward act for every finding in this repository remains the held-out measurement on a live environment.
