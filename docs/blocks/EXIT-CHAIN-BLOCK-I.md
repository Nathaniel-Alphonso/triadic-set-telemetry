# The Exit Chain Block: Block I

Block I is the first of the program's eleven blocks, each a self-contained testing ground governing one aspect of forward-pass modulation. This one holds Tier C's exit chain, the gate that ends a walk, together with its restoration half, and it runs first because every other block's actuation eventually terminates in an exit: nothing downstream trusts a single exit until this block has measured the chain live.

The block's goal, in one breath: earn the one actuation that cannot be taken back. An exit ends a walk permanently, so the block exists to prove the chain that grants it, that degenerate trajectories are detectable inside the pass on the model's own measured statistics, that a detected trajectory can be recaptured rather than discarded at bounded cost, that the intervention itself is contained and receipted, and that a clean walk is untouched wherever nothing fires. Everything in the block, the instrumentation, the 336 walks, the runs, the ladder, serves that single earning.

The block runs in two phases, and its acts are numbered continuously within the block, ACT-1 through ACT-10. Phase 1, the offline era, is complete end to end. Phase 2, the live era, is under way, its walk act complete.

This file carries two faces: the December 2026 live testing block below, and the block map at the end.

---

## The December 2026 Live Testing Block

### Introduction

This document reports the December 2026 live testing block, the block's live era: the recorded walk cohort, the calibration-free separation read, the joined governed runs, and the receipts that make every number recomputable. Its sections run in the order a reader needs them: the block's hypothesis and its routing, the instrumentation, the prior research with the deltas, the testing parameters, the method of the read, the timeline, the baselines of record, the results, what the block gained, the honest limits, and what is withheld. The map at the end carries the act-by-act status of the whole block.

### The Block's Hypothesis and Its Routing

The block's hypothesis is scoped to the block: degenerate trajectories are detectable inside the pass, on the model's own measured statistics, and a detected trajectory is recapturable at bounded cost. The offline era proved the detector on banked bytes; this block asked what happens when the same machinery rides inside live forward passes, and whether each walk's own recorded telemetry separates clean walks from each kind of undesirable walk without any calibration fitting. The hypothesis, declared before any numbers printed, decomposes into two claims.

**First claim (the chain holds live).** The detector and the exit chain hold their behavior live: the separations earned offline transfer to live forward passes, the gate actuates cleanly when tripped in measurement mode, and a clean walk is bit-identical when the controller never fires.

**Second claim (the separation is calibration-free).** The within-walk raw functionals separate the clean cohort from each labeled failure class, lane by lane, calibration-free: no calibration file, no external corpus, no pool, no standardization, no threshold applied anywhere.

The block's hypothesis is distinct from the program's macro-hypothesis, that compute falls and accuracy rise on the same pass, and connected to it by explicit routing. The block discharges the mechanism half, the detection and recapture receipts; the two horns of the macro-hypothesis are adjudicated where the routing sends them, the paired arm and the ladder. Every forward-looking number in this document is named as another act's to measure.

The falsifier is symmetrical: if the live walks show the detector drifting from its offline behavior, or the functionals failing to separate the labeled classes without calibration, or the recapture failing to contain its interventions, the hypothesis fails and the gate goes back for redesign under the universal fail rule. The sections below report what the runs printed against these two claims.

### The Instrumentation

The December block runs the 8B model on the record lane: 32 decoder layers, 291 weight shards, a Llama-family egress id, on a single RTX 4090 at CUDA 13.2, torch 2.15, and transformers 5.24. The full tier stack is mounted in-band: Tier B is armed via an eager-registry override across all 32 layers, dormant until a nonzero fault registers, and dormant means stock bit-identical, the disarmament law the wiring battery receipts at 32 of 32. The historical eras ran the 1B model and then the 3B transfer; the live era's 8B seat places the block scale-comparable with the published probing lines it is differenced against in the prior reading below.

### Prior Reading

The research lines below are the block's nearest neighbors, and each can be located on four seats: where the sensor sits, where the actuator sits, what triggers the intervention, and whether the loop closes. The seat choices price the costs. The program-level comparison, including the attention and cache selection family this block does not touch, lives in the repository's Related Work section; the accounting below is the block's own, and it earns its place by being a delta against costs the cited lines state themselves.

**Where the sensor sits.** Out-of-band sensors read only what the pass already emitted, text judges, step verifiers, n-gram screens: blind to internals, late by at least a full pass. In-band readers tap activations inside the pass, the probe lines: timely, but the interpretation is a classifier trained on labeled cohorts. The exit chain's sensors are the pass's own channel statistics, computed at commit close from the computation the pass already performed, calibrated against the model's own clean-walk reference: the sensor and the sensed share one calibration lineage, and no external model ever enters the loop.

**Where the actuator sits.** The penalty lines act at the logit boundary, egress-adjacent, inside the decode loop but outside the transformer's computation. The loop-eviction line reaches one seat deeper, editing the KV cache the attention actually attends to, but destructively, evicting tail spans. The activation-intervention lines write deepest of all, into the residual stream itself. The server-rewind line actuates from the orchestration layer, canceling and re-issuing the request against the prefix cache. The exit chain actuates at the decode path with a full state restore: the KV state and the token stream roll back together to the last clean checkpoint, the degenerate span is banned at the egress, and the pass re-runs from a coherent prior state. The rollback-consistency paper is the published receipt that this seat is the one that matters: actuate the rewind anywhere else and the attended state goes stale, flipping downstream effects in 25 of 63 audited cells (Aborted but Not Forgotten, arXiv:2608.15939).

**The trigger discipline.** The penalties have no trigger at all, they run always-on and pay collateral on every clean token. The probe lines trigger from fitted classifiers that their own papers say trail LLM judges. The server line triggers from an external judge, a second model in the loop. The exit chain triggers from measured trips, the walk's own channels crossing calibrated bars under dual attestation, and the disarmament law is the receipt that no cost is paid anywhere the trigger never fires.

**The loop closure.** This is the seat no published line occupies. The probes sense and never act. The penalties act and never sense. The loop-eviction line senses output-level signals and edits cache state, but with no calibrated reference, no receipts, and no answer to the re-entry its own paper predicts (LoopGuard, arXiv:2604.10044). The server line senses with judges and rewinds with cache continuation, unreceipted (Dynamic Processing During Generation, arXiv:2612.00779). The exit chain closes the whole loop inside the pass: sense at commit close, adjudicate under attestation and the escalation ladder, actuate the restore and the ban, receipt the fire, all before the next token exists.

**The in-pass rewind line.** The server-systems work builds quality checking and rewind into inference serving, with external judges and step verifiers as the checkers and the prefix cache making the rewind cheap (Dynamic Processing During Generation, arXiv:2612.00779). The delta is the checker and the receipt: the block's alarm is internal statistics calibrated on the model's own clean walks, no second model, no judge, zero fitted constants, and every rewind carries its fire cause, rollback point, span ban, and ladder rung in the events ledger. The rollback-consistency paper is not a competitor at all, it is the published statement of the law the rewind executor already enforces by construction, that an abort must restore the attended KV state and not just the transcript (Aborted but Not Forgotten, arXiv:2608.15939); it is cited here as independent validation of the design constraint.

**The loop-intervention line.** LoopGuard detects loop onset online and breaks self-reinforcing attention loops by pruning the repetitive tail spans out of the KV cache (arXiv:2604.10044). The delta is the direction of the fix: pruning evicts the symptom from history, where the exit chain rewinds to the last clean checkpoint and recaptures, with the ban fighting the face, the penalty fighting re-entry, and the retreat fighting the basin. The residual-stream work intervenes on activations directly to suppress repetition (Residual Stream Dynamics, arXiv:2609.38802); the delta there is the steering-class cost, vectors added to activations with the collateral flips that line's own audits report, versus drawing on the model's own computation through rollback and redraw.

**The in-pass sensing line.** MISO and the probing libraries read activations the forward pass already computes, per request, per step (MISO, arXiv:2612.03021; Undercurrent, SSRN 7723918). Two deltas: their sensors are classifiers trained on labeled cohorts, where the block's channels are calibrated against the model's own clean reference under frozen laws; and they monitor without actuating, where the block closes the loop from sensing to actuation to receipt. Their own papers state the first cost plainly, probes trail LLM judges in accuracy (Monitoring Activations, arXiv:2611.37857).

**The exit line.** DEER and the early-stopping family terminate reasoning when a stopping signal fires, buying compute at accuracy risk, with the exit as the goal (DEER, arXiv:2504.15895; the stopping audit, arXiv:2611.00166). The delta is the object and the back half: the exit gate's object is degenerate recursion at the egress head, never compute savings; the exit never acts alone, dual attestation means a single lane never closes a walk; and behind the exit sits restoration, the rewind and recapture the early-exit line does not carry.

**The penalty line.** The repetition-penalty family descends from CTRL's frequency penalty, always on and global; the LZ penalty refines the line information-theoretically (arXiv:2504.20131); RPG comes closest to the block's intent by decaying only the critical tokens a grammar identifies as repetition drivers (arXiv:2505.10402). The delta is the trigger and the scope: the published penalties run always-on and pay the collateral cost of penalizing legitimate repetition, where the down-weighing seats the weight only on a detector trip, scopes it to the previously rewound-from span, keys it to the rollback point, and receipts it per fire. The disarmament law is the sharpest statement of the difference: bit-identical output wherever nothing fires.

Three accountings hold across every line, and they are the answer to the reinventing-the-wheel charge:

**Dormancy by default.** Every published intervention is either always-on (penalties, pruning) or always-running (probes, judges). The exit chain's disarmament law is the one guarantee none of them state: bit-identical to the ungoverned model wherever no condition is met. The always-on lines pay their collateral cost on every clean walk; the block pays it on none.

**Bounded, receipted intervention.** The industry's failure handler is the retry loop, and the production record states its cost plainly: retries multiply inference cost (the Dharma-AI production study of text degeneration). The block caps the ladder, 3 doorstep hits or 6 rewinds, the walk contained, the run continuing, and receipts every rung with cause, onset, rollback point, and span. No published line receipts its own interventions this way.

**Exact attribution.** The byte-identical repeat means any output delta in a paired comparison is caused by the change under test, never run noise. The probe and steering lines cannot say that: their own evaluations fight non-determinism and collateral flips, which is why their results read in ranges. The block's paired comparison is exact by receipt.

**Where the wheel is genuinely not reinvented.** Two things keep this accounting honest. First, the block's accounted-for costs are mechanism-level, not result-level: the loop-intervention and activation lines report measured loop-rate reductions today, 90.9 to 99.6 percent, and the block reports containment, zero of 80 walks converted, with the conversion question explicitly routed to the paired arm. The gain claimed is that the costs are accounted for by construction and every act is receipted, never that the numbers beat theirs, because that comparison is exactly what the queued head-to-head lanes exist to run. Second, the scale seat: the historical eras ran the 1B model, and the December block runs the 8B model on the record lane, scale-comparable with the probing lines that publish at 7B to 8B; the serving-grade cost of the server line remains unmeasured here, and the ladder and the paired arm carry the results when they land.

The one-sentence version of the whole delta: every published line either senses without actuating, actuates without calibrated sensing, or intervenes always-on rather than on a measured trip; none combines detection calibrated on the model's own clean statistics, restorative in-pass actuation, a receipted escalation ladder, and dormancy by default. That is the block's claim stated honestly, a combination rather than a superiority, and it keeps the queued comparison lanes intact.

### Testing Parameters

**The walk material.** The program recorded 336 raw continuation walks at the 4096-token horizon: 96 capture walks and 240 evaluation walks, split evenly across code and prose prompts (168 each) and across greedy and sampled decode (168 each). Every walk carries a sidecar of its within-walk telemetry, the per-step channel values over the walk's own lawful serial, recorded live with the walk.

**The label law.** Every walk was labeled under a frozen label law, minted before the read and never refit: 10 clean walks and 326 undesirable walks across five failure classes: lock/stutter (208), drift/nonfulfillment (105), syntax/schema failure (8), quiet semantic bug (4), and bound runaway (1). Stop reasons: 300 walks hit the context bound at the horizon, 36 ended on the model's own end-of-sequence stop. A clean index of 10 walks was selected from the capture set (5 capture, 5 evaluation; 3 code, 7 prose), every selected walk untilted.

**The joined runs.** Alongside the capture, the program ran the joined (governed) runs: 20-seat code and prose runs at the 4096 horizon over a 400-document code prompt corpus, across instrument editions from the ungoverned baseline (v43) through the governed editions (v43 armed, then v44, then v45), each edition under one of two grid standards for the composite read. Every run wrote per-walk receipts: trip records, walk receipts, row sidecars, event logs, and crossing logs, plus a run console, and the closing edition was run twice for the determinism read.

**Where the full parameter sets live.** The sheets of record behind these parameters, each pre-registered before compute, publish with the telemetry lane; the polished per-lane protocol summaries live in the repository's protocols folder.

### The Calibration-Free Read

The read consumed the 336 walks and their own sidecars alone: no calibration file, no external corpus, no pool, no standardization, no threshold applied anywhere, zero adjudication. The functionals are within-walk only: mean, spread, excursion, early-versus-late drift, low run, plateau run, floor run, min, max, last, plus walk-level ratios. Separation was scored with the area under the curve and both-tail exceedances against the clean cohort, pooled per lane and per cell, with leg, regime, and cohort meta-pooled views beside them.

### Timeline

- December 1: the walk-stat baselines cut, the input corpora pinned by SHA-256 (410 code records, 630 prose records) under the pooling law of record.
- December 2: the desk batteries run (17 checks each, all pass); the 336 labels minted; the seat-2 baselines console.
- December 3: the rewind-executor controls; the ungoverned baseline joined run; the armed editions through the day and evening; the clean index selected.
- December 4: the calibration-free readout; the closing editions' code and prose runs under both grid standards; the repeat run.

### Baselines of Record

Two kinds of baseline anchor the block. The input baselines: the code and prose prompt corpora, pinned by SHA-256, and the pooling law that sets the reference moments per horizon cell from them. The behavioral baseline: the ungoverned v43 run, in which the trip detector first-tripped on one seat at step 36 and walks ended context-bound.

### Results

**The separation readout.** Pooled across lanes, the drift/nonfulfillment class separates strongly upward on the content-channel excursion (AUC 0.991, best lane 0.995, mean 0.959) and on the low-run functional (AUC 0.985). The lock/stutter class separates strongly downward (mean AUC 0.125, worst lane 0.314, low-run 0.853). The syntax/schema class sits mid (0.75 to 0.83). The quiet semantic class is weak (0.2 to 0.64) and the runaway class is a singleton. In-band, 322 of the 326 undesirable walks (98.77%) separate from the clean cohort.

**The run census.** Across the four closing governed runs (80 walks), every walk ended contained at the spin cap after 4 to 7 rewinds, and zero of the 80 completed a usable output on this material. In the closing code edition the trip detector first-tripped zero times and the composite standard tripped zero times across all 20 seats; in the paired edition under the denser grid, two code walks tripped the composite at the 128-token checkpoint and four prose walks tripped it, while the ungoverned baseline had first-tripped the detector on one seat.

**Determinism.** The repeat of the closing run reproduced every telemetry line byte-for-byte; only timing cosmetics differed. The before/after comparison this block enables is exact, with zero run-to-run noise on the same instrument.

**Compute shape.** The failure walks burn about eight times the tokens of the clean walks (3,837 versus 465 mean tokens) and 300 of the 336 end context-bound, so degenerate paths are both the dominant waste and the dominant length confound on this material.

### What the Block Gained

1. The rewind mechanism performs on real bytes, not just in design.
2. The wiring battery passes 32 of 32, including the disarmament law: a clean walk is bit-identical when the controller never fires. The desk batteries pass 17 of 17 each.
3. Determinism is proven run-to-run, so any output delta in a paired comparison is caused by the change under test, never by run noise.
4. The composite standard trips live on real walks, and the trip actuates cleanly in measurement mode.
5. The confounds are separated and named: a genuine instrument difference between editions, a grid artifact in where the first trips fired, and a still-open missing cell (one edition under the sparser grid).
6. The calibration reality is mapped: the shallow cells calibrate on 2 to 7 surviving baseline walks, and the deep cells are empty, so the composite's live firing surface today is the shallow checkpoints only.
7. The containment census is measured: the interdiction fires constantly, bounds the burn, and every walk is contained early.

### Honest Limits

- The 97.02% undesirable rate (326 of 336) is a capture-bank rate on failure-rich prompts, never a population accuracy figure for the model.
- The quiet semantic class (4 walks, 1.23% of failures) is non-degenerate wrong output and is largely invisible to the bars.
- The deep horizon cells carry no calibrated moments, so the composite cannot fire there yet; longer horizons require longer-horizon baseline walks first.
- The first composite trips fired at a checkpoint present only in the denser grid, so part of that signal is a grid artifact rather than an instrument effect, and the discriminating cell remains open.
- Containment is not conversion: on this material the interdiction fails fast and caps the burn, and no walk converts to a clean completion. Whether the rewind converts walks on other prompt families is the open question the paired arm measures.

### What Is Withheld, and How to Read the Receipts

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
