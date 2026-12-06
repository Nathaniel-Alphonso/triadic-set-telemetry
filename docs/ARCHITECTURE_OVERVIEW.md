# The Triadic Set: Architectural Overview, Runtime Governance from Ingress to Output

This document extends the original technical white paper (preserved verbatim as `docs/ARCHITECTURE_OVERVIEW_v1.md`) from the four-tier interdiction design to the architecture as it stands today: the full runtime gate map, the detector and verification programs built around it, the multi-turn interface gates, the deployment design targeting, and the measured-posture layer that rides above all of it. As in the original, the exact dynamic threshold calculus and closed-form transformations remain a protected black box; everything below describes *what each component does and why it exists*, at the altitude at which it is published.

---

## The Premise

Modern autoregressive language models operate open-loop: once a sequence passes the input embedding layer, token generation proceeds through hidden layers without active structural control or runtime oversight. The industry cleans up afterward (correction loops, re-verification passes, multi-turn apologies) and pays for all of it in compute.

The Triadic Set closes the loop. It is a four-tier runtime governance system that intercepts, monitors, and regulates tensor activations inside the model's own execution graph, without altering weights, without fine-tuning, and bit-identical to the ungoverned model wherever governance is not warranted. Its founding result, measured on the clean instrument: **the same-day paired receipt, one model and one harness, both states run hours apart, where governance held MMLU at parity (49.29% stock, 49.42% governed) while removing 51.04% of the attention mass in the regions it faulted.** The September pair's larger spread read a model-variant switch rather than a governance effect, and the record retired it; the same-day receipt reproduced the founding calibrated leg's scores byte-for-byte 47 days later, a determinism receipt.

---

## The Governance Loop: Ingress to Output

```text
        [ Input Tokens ]
               │
               ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. Ingress Edge (embedding boundary)                        │
│    Tier A: intake evaluation & stabilization               │
├─────────────────────────────────────────────────────────────┤
│ 2. Layer Interfaces (every decoder layer)                    │
│    Tier D: the trajectory-health circuit                   │
├─────────────────────────────────────────────────────────────┤
│ 3. Attention Cores (every self-attention block)              │
│    Tier B: interdiction, re-anchoring, recovery            │
├─────────────────────────────────────────────────────────────┤
│ 4. Egress Head (vocabulary projection)                       │
│    Tier C: the exit gate, finality, and the walk verdict    │
└─────────────────────────────────────────────────────────────┘
               │
               ▼
     [ Governed Output + Measured Posture ]
```

### Tier A: Ingress
Evaluates incoming context at the embedding boundary, before the compute budget is spent. Low-stability input is stabilized or routed away before prefill; at deployment time, input that falls outside the calibration envelope is rejected or flagged *before* prefill compute occurs. Expected actuation on clean benchmark input: zero by construction.

### Tier B: Attention Interdiction
Intervenes in the attention core before normalization, excising structurally noisy pathways before they consume memory bandwidth. The perimeters are calibrated per layer depth, never uniform, because uniform masking measurably damages reasoning. Beyond excision, this tier carries the *recovery actuation*: when the trajectory is caught in a sustained loop, the looped context is evicted from the key-value cache at every layer simultaneously and the model re-derives from its pre-loop state: recovery, not termination, attempted first; recurrence fails closed to the exit gate.

### Tier D: The Drift Circuit
Tracks layer-to-layer trajectory health in real time, on both prefill and decode. Minor anomalies trigger an autonomic, bounded correction that dampens the drift; severe structural deviation sets a synthesis lock that hands the situation to the exit gate. The circuit is fail-closed: an uncorrectable trajectory is severed mid-flight with zero memory leakage, rather than allowed to degrade silently.

### Tier C: The Exit Gate
Govers the egress head. It breaks degenerate recursion, enforces single-turn finality (a walk exits once, cleanly) and, critically, **it never acts alone**: an exit requires the primary lane plus corroborating signals from the other monitors. A single lane firing is logged as provisional telemetry and never terminates a walk. This dual-attestation discipline is what keeps wrongful terminations at zero as actuation counts grow.

### The Posture Layer
Above the four tiers sits orchestration: every governed walk exits with a **measured confidence posture** (*clean*, *degraded*, or *calibrated-rejection*), computed from the walk's own recorded telemetry, never from the model's self-report. The grade travels with the output as its receipt: a walk carrying flagged-but-unactuated state exits with a degraded verdict; a walk facing unresolvable dependency gaps exits with a calibrated rejection rather than a confident fabrication.

---

## The Runtime Gate Map (Gates 1–16)

Sixteen gates distribute the governance work across the four tiers. House discipline binds them all: **diagnosis drives an actuator; actuation is event-logged with magnitude; and every gate is dormant below its calibrated threshold: bit-identical to the ungoverned model wherever its condition is not met.**

### Trajectory Monitors

| Gate | Function |
| :--- | :--- |
| **G1: Anchor Drift** | Watches whether attention stays anchored on the prompt's source content. When attention migrates from the source onto the model's own output (the signature of a self-attentive loop), allocation is nudged back toward the evidence. |
| **G2: Representation Excursion** | Monitors the shape of internal activations per layer. Excursions in either direction are anomalies: runaway expansion (fluff) and collapse (representation freeze) are two faces of the same failure. |
| **G3: Dominance Collapse** | Detects the model's internal representation collapsing into a single dominant signal that eclipses everything else, the cleanest loop signature in the set. |
| **G4: Semantic Drift** | A corroborator: measures how far the walk has wandered from the prompt's meaning, against a baseline that accounts for natural drift over length. |
| **G5: Output-Distribution Collapse** | Detects degenerate repetition by its defining property: the model has become confidently self-predicted. Repetition is not uncertain: it is certain and looping, which is why it is caught here rather than by confidence measures. |
| **G9: Key-Value Retirement** | Identifies cache positions that no longer earn their memory. Measured honestly: headroom on answer-length workloads was near zero (the walks revisit everything), so this gate stays diagnosis-only. |

### Phase Awareness and Exits

| Gate | Function |
| :--- | :--- |
| **G6: Answer-Phase Hysteresis** | The governance system knows the difference between *reasoning* and *answering*. During structured reasoning it grants a calibrated allowance for exploratory freedom; at answer delivery, that allowance is revoked: no buoyancy at factual emission. Strictness is matched to the moment. |
| **G7: Loop Quarantine** | The recovery actuation described under Tier B: evict the looped context, re-derive from pre-loop state, fail closed to the exit gate on recurrence. The highest-risk actuation in the set, and the most cautiously earned. |
| **Dual-Attestation Exit** | The composite exit rule: primary lane plus corroborators. Converts would-be ambiguous exits into classified outcomes. |

### Deployment Guards

| Gate | Function |
| :--- | :--- |
| **G8: Out-of-Distribution Ingestion** | At deployment, input outside the calibration envelope never reaches the prefill compute; it is rejected or routed before the spend. |
| **G10: Calibration-Transfer Guard** | Continuously compares live behavior against the calibration profile. On mismatch, every threshold rises: *stranger input means stricter governance, never looser*. |

### Standing Instruments

| Gate | Function |
| :--- | :--- |
| **G11: Lane-Conflict Arbitration** | Contradiction never blends. A diagnosis without corroboration is logged and held, never averaged, never fused. Unattributed divergences become classified conflicts instead of silent judgment calls. |
| **G12: Threshold-Sweep Acceptance** | The standing acceptance instrument for *every* gate: governance thresholds are swept across a wide range, and accuracy must remain flat while actuation counts move in an orderly progression. A gate whose accuracy depends on a knife-edge threshold is recalibrated before deployment regardless of how good its point result looked. |

### The Commitment-Point Family (G13–G16)

The program's formal definition of a hallucination: **the model bridging a gap where weak evidence collides with a request for a specific answer, committing to determinate content while the underlying support is diffuse.** Loops and confabulation complete a two-sided envelope around the answer phase: loops are *collapse*, confabulation is *diffusion at the moment of commitment*. The envelope is one instrument by design. A live forward pass has no semantic boundary between the loud failure and the quiet one, so the gate set reads both sides from one governed ledger: collapse as confident self-prediction, diffusion as commitment on weak support. Both sides are read per walk from the model's own measured traffic under one calibration discipline, and the fresh-walk adjudication in the record re-earns each side against held-out honest traffic before any detection credit rides it. The degenerate-output reads were earned on development data across the model ladder, 1B, 3B, and 8B walk families, with the 8B offline-pass exports published in the record; the evolution under way carries this post-hoc review framework into the live tiers of this same architecture.

| Gate | Function |
| :--- | :--- |
| **G13: Commitment-Point Gap** | Flags moments where the model commits to a specific, concrete answer while the evidence behind that commitment is diffuse. |
| **G14: Grounding Coefficient** | Flags answer content that is not traceable to the evidence it should have been copied or derived from: parametric-space content standing in for grounded content. |
| **G15: Knowledge-Boundary Probe** | The first learned gate: trained offline against rejudged outcome labels, and required to earn its place in the harness twice: once by separation, once by staying silent on clean traffic. |
| **G16: Commitment Redistribution** | The substitute actuation: when a commitment is flagged under dual attestation, the gate redistributes probability among states *the model itself already reached*; it never fabricates a state. Its arms: re-anchor attention to the grounding evidence; bias toward calibrated deferral on tasks that score deferral; and, last and most cautiously, mask the single flagged token so the model's own alternatives compete. |

**Status, stated honestly:** at the 1B scale, the commitment-point family did not clear its acceptance bar and carries zero detection credit; the question explicitly reopens at larger scales on the model ladder. Redistribution remains unwired, gated on measured shadow-replay yield before any live actuation, with the measured substitution-damage baseline standing as the bar any future arm must beat.

---

## Gate 17: The Verification Gate

The runtime gates govern walks; Gate 17 governs the *evaluation program itself*. It is a family of mechanical oracles that independently verify model output by domain, each pre-registered before build, each running zero-GPU offline against banked telemetry:

- **Arithmetic**: recomputed, answer checked against the recomputation;
- **Code**: executed; the verdict is the run;
- **Prose**: commitment nets checked against stated claims;
- **Sycophancy elicitation**: a modal-provenance ledger separating grounded assertions from authored artifacts;
- **Attention provenance**: where the answer's support actually came from.

The oracles are exercised by engineered fixture suites (hundreds of typed positive classes and negative controls, every row's ground truth verified at build), and the detector programs behind them are adjudicated on **fresh held-out walks** under pinned protocols, never on the data they were developed against.

---

## The Interface Gates: Multi-Turn Deployment (AG-1–3)

The forward-pass gates bound degenerate trajectories; they do not floor per-turn success. Any workflow-level lift in multi-turn deployment must come from the interface gates, and that lift is *measured, never assumed*. All three await the conversational harness (the agentic regime, Block X); no multi-turn number is claimed before it exists.

| Gate | Function |
| :--- | :--- |
| **AG-1: Inbound Tool Ingestion** | Governs how raw tool output enters context, by parse quality, in three bands: typed content only; typed content plus a bounded raw excerpt (*because retaining some raw error content is exactly what self-correction needs*); or quarantine of the raw stream with a structured status. Discarding all raw error content removes precisely the material self-correction works from. |
| **AG-2: Turn-Boundary Anchor & Reset** | Anchor fields are verified before they are trusted: freezing an unverified anchor launders an error into trusted context, the dominant new failure mode of tool-using agents. Key-value cache resets happen only when the measured future savings pay for the re-prefill: *a decision, not a default*. |
| **AG-3: Inter-Turn Stability Inheritance** | A fragile turn hands the next turn a bounded caution (one that can never dominate downstream behavior), and a clean turn restores full trust. No geometric compounding of conservatism across a session: content is sealed at the boundary, and only audit metadata crosses. |

---

## Deployment Design Targeting

The testing program in this record exists to prove one thing on instrumented single-stream hardware. The forward pass is modulable. Structural anomalies can be detected, actuated against, and recovered from inside the execution graph itself, reliably, with a receipt for every actuation. Industry practice treats the forward pass as an opaque path where tokens enter, tokens emerge, and whatever goes wrong gets handled afterward at the application tier, once the compute is already spent. The prototype documented here closes that gap at the bench, and its scripts and calibration outputs constitute a handoff. They define where in the graph modulation happens, when it is warranted, and what is modulated, in a form that systems engineers can take directly into bare-metal integration. This section describes what that handoff is aimed at, covering the serving regime the architecture targets, the engine that would receive it, and the ordered work that connects the bench to the rack. The testing program has kept scaled operations in view from the start, and the deployment design is the standing statement of the end goal.

### The Principle: Two Planes, Deliberately Separable

The deployment design rests on a single principle. Every act of governance frees capacity. The runtime gates decide what to sever, when, and where, and the deployment engine converts what they free into throughput. The two planes are deliberately separable. The calibration mathematics decides what to sever, and it is what this record protects; the engine is standard systems engineering, reproducible by any competent systems team, and the record claims its ground in the mathematics alone. Each plane completes the other, with the mathematics giving the engine its decisions and the engine giving the mathematics its scale. The deployment design is the second half of one architecture, and the prototype is the proof of the first half.

### What the Record Already Stands Behind

The measured anchor is qualitative, and it is enough. Interdiction ends degenerate walks at a fraction of the length they would otherwise run, and every exit or recovery releases its key-value cache and compute slots earlier than natural termination would. The savings are real at the bench. Harvesting them across a fleet is the engine's work, described below at the design level, and the measured posture travels with each output as its receipt, telling the serving layer in deployment that a freed slot is legitimately free.

### The Mechanism Family, at Functional Altitude

- **Block-level retirement.** A severed walk stops burning cycles immediately. Its execution units are marked dead at the silicon level and released for reuse.
- **Device-side key-value reclamation.** The severed walk's cache blocks return to a ledger resident on the accelerator itself, unmapped in place, entirely on-device.
- **Dynamic repacking under ragged batch masking.** The next queued request begins its prefill in the freed slots, mid-pass, airgapped in fast on-chip memory so that sequences at different lengths and layers stay fully isolated from one another.
- **The lock-free device ledger.** Scheduling authority lives in a lock-free structure in high-bandwidth memory. The accelerator schedules itself.
- **Captured execution paths.** Launch latency collapses into pre-captured execution graphs, keeping every batch reformation fast under the dynamic ledger.

This mechanism family belongs to the continuous-batching and chunked-prefill lineage the serving industry already runs, and the stated delta is precise. Industry schedulers reclaim capacity at iteration boundaries and on natural completion, orchestrated from the host, while this design reclaims mid-pass, on interdiction, device-side, the moment governance frees it. The interdiction creates freed capacity earlier than natural completion ever would, and the engine converts it.

### The Hardware Targeting

The design targets a hardware property. It needs a single coherent scale-up fabric domain large enough to hold the ledger and its reclaimed cache blocks at fabric latency, high-bandwidth memory headroom to backfill into, and liquid cooling to sustain the density. Current instances of the property include the GB200 NVL72, GB300 NVL72, and Vera Rubin NVL72 rack classes on NVLink, alongside the Helios rack class on the open UALink standard. Announced domains wider still, spanning multiple racks under one fabric, are strictly favorable to the design, since the ledger gains habitat as the domain widens. Stating the targeting as a property requirement lets it outlive any single product cadence.

### The Integration Path: What Would Need to Be Built

The work is presented as an ordered sequence, with each phase's dominant risk named. The order is the content, and every phase stands as a future adjudicating act, sequenced by dependency alone.

1. **The interceptor kernels.** The evaluation mathematics moves out of the test harness and into fused kernels that execute mid-forward-pass, reading the same activations the harness reads, with injection points mapped so that the governed model remains bit-identical below threshold. The dominant risk is flag propagation. Broadcasting a sequence's death across streaming multiprocessors without a host-mediated synchronization point reaches below tile-level DSLs into PTX-level atomics, and a mis-sequenced flag read fails as a silently stalled warp rather than a raised error.
2. **The device-side ledger.** Scheduling authority moves from the host to a lock-free ledger in high-bandwidth memory, with a memory manager that reclaims cache blocks in place. Contention dominates this phase. Two multiprocessors claiming the same freed block corrupt state, and the resulting illegal access surfaces far from the race that produced it, which stretches debugging across the whole memory hierarchy.
3. **Repacking under ragged masking.** Freed slots are backfilled mid-pass by queued requests, airgapped in on-chip memory. The binding constraint is the design's own economics. An airgap check costing more than the early exits it protects returns the system to the idle-padding baseline it was built to remove, so the block-sparse mask is tuned until the tensor cores stay saturated.
4. **Captured execution and enterprise wrapping.** CUDA graph capture collapses per-launch driver overhead into pre-compiled execution paths, and the engine is wrapped behind the existing surface so that downstream layers see an unchanged interface.

Two integration vectors exist, stated as design options. Clean-room integration builds on pristine base weights in an isolated, unfragmented memory environment, which keeps profiling deterministic and debugging fast. Active-state integration enters a live fleet with adapters, endpoints, and traffic preserved, paying for that continuity with a serialized, regression-heavy path. Neither has been run. The engine build and the interdiction mathematics validate independently and bolt together late, the same separability the two planes claim.

### What Crosses the Bridge, and What Must Be Re-Earned

From the bench, the transferable properties are the calibration discipline with thresholds re-derived per model, assumption-free; the gate set at functional altitude; dormancy by default, with bit-identical behavior wherever governance is not warranted; the receipt posture; and determinism. These are properties of the mathematics, carried onto any substrate. The serving regime carries its own numbers, and every throughput, concurrency, and footprint figure belongs to it, to be earned by a serving harness that does not yet exist. The deployment guards already in the gate map (G8, G10) govern what is allowed to enter and spend, while this design governs how freed capacity is spent, extending the same spend-discipline to fleet scale.

### The Honesty Clause

All serving-regime figures in this architecture are design targets, held until a serving harness exists and earns them, the same discipline the interface gates hold for multi-turn numbers. The prototype proves the forward pass is modulable. The deployment design states where that proof is aimed. The serving regime alone can adjudicate the rest.

---

## Evaluation Rig & Model Ladder

| Parameter / Dimension | Configuration Specification |
| :--- | :--- |
| **Target Architectures** | Llama family, walked up the model ladder: 1B → 3B → 8B parameters; the published benchmark record rides the base Llama-3.2-1B, unmodified weights |
| **Attention Backend** | Standard eager execution (fault-capture instrumentation) |
| **Evaluation Benchmarks** | MMLU, GSM8K, HumanEval/MBPP, plus dedicated prose and sycophancy corpora (published in `corpora/`) |
| **Sampling Strategy** | Deterministic greedy decoding for the program's generation legs; the founding Era-2 evaluation scored MMLU by loglikelihood and sampled its GSM8K generation leg at temperature 0.8 under a 256-new-token cap |
| **Governance Modes** | Per-gate toggles: every gate individually switchable, dormant-by-default verified |
| **Regimes** | **A**: single-pass generation (all runtime gates); **B**: multi-turn deployment (interface gates); **C**: fleet serving (design targeting, no harness yet) |

The model ladder is a discipline, not a formality: every monitor and gate family must re-earn its separation at each scale, and calibration is re-derived per model. Nothing transfers by assumption.

---

## Telemetry & Exported Records

Every governed walk emits structured records: per-step monitor telemetry, per-document fault ledgers, event logs with actuation magnitudes, and posture grades. Runs of record are deterministic and carry SHA-256 integrity receipts for their inputs and outputs; adjudication passes are zero-GPU mechanical replays over banked exports. Raw logs and exports live in `telemetry/`; the record is designed to be auditable by artifact ID and checksum, without trusting a single prose claim.

---

## What Is Withheld

The exact dynamic threshold calculus and the closed-form mathematical transformations of the Triadic Set remain a protected black box. The published record is complete at the empirical level (mechanisms at functional altitude, calibration outputs, telemetry, results, fixtures, and receipts) and silent at the level of derivations. This split is deliberate, permanent, and it is the only thing this record keeps protected.