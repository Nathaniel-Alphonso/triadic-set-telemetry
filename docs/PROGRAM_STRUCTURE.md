# The Triadic Set Testing Program: Structure and Naming

This document is the overview of how the testing program is structured and named: the three layers the program works across, the naming law that keeps the structure legible, the qualification arc the blocks carry, and the eleven-block spine itself. Each block in progress carries its own file under `docs/blocks/`, where the phases and acts inside it are elucidated in full; this document stays the overview.

---

## How the Program Is Structured: The Three Layers

The testing program works across three layers, and every act in the program names which layer it works in:

- **Layer 1, the concept ledger.** The founding formulas: the mathematical core that turns a model's measured calibration into operating thresholds. Its role is named here at functional altitude only; its derivations are the protected black box of record (see the README's [What Is Withheld](../README.md#what-is-withheld) section), and nothing at the level of derivations publishes in this repository.
- **Layer 2, the instrument layer.** The connecting block: the builds that read the model's internals and apply the formulas to live bytes. Every pre-registered instrument, detector, accumulator, harness, and checker in this repository lives in this layer.
- **Layer 3, the model's internals.** The live state measured and actuated on: the hidden-state traffic, the attention behavior, and the cache state of the model under governance.

Two readings keep the layers honest. First, the **two namespaces**: the framework gates (the runtime gates, the verification gate, the interface gates, documented in the [Architecture Overview](ARCHITECTURE_OVERVIEW.md)) are properties of the architecture itself, while the acceptance instruments (the detector programs' own acceptance readings) are properties of the instrument layer; the two namespaces never borrow each other's words. Second, the **docking relation**: the wiring act (Block VIII) docks the instrument layer in-band, the evaluate script the vehicle, so Layer 2 stops reading banked bytes and starts reading Layer 3 live.

---

## The Naming Law

The testing program is named by three strata:

- **Stratum 1, the blocks.** The spine of the program: eleven blocks, Roman numbered I through XI, each a self-contained testing ground with its own goal, run in execution order.
- **Stratum 2, the phases.** The eras within a block, numbered inside the block (Block I runs Phase 1, the offline era, then Phase 2, the live era).
- **Stratum 3, the acts.** The testing grounds within a phase, numbered continuously within the block (ACT-1, ACT-2, and so on), with half-numbers (ACT-6A, ACT-6B) where one act splits into two legs.

Four reserved words govern the naming. **Gate** means a framework gate only, never a testing leg. **Act** means a testing program's leg. **Phase** means a block-internal era only. The word **Stage** is retired.

**The version lineage.** The telemetry roots are versioned, and the version numbers carry their own law. Each number indexes the assembled Triadic script, the overall script with its instruments wired in, never any single instrument alone. The lineage is one continuous count from 1: the first thirty-one versions were the bring-up era, successive prototype builds carrying the design's mathematical principles, each iterated against its own coding defects until the script could execute the intended test procedure. The count advances only on functional change, a coding update landed within a block or an instrument newly wired into the overall script, and it exists for traceability: every run of record names the version that minted it. A version earns a telemetry root as the era's final script, the one that ran as intended with every instrument accounted for and no run-breaking defects: `v32/` holds the offline instrument era, `v45/` holds the live era, and each version's telemetry publishes under that version's root, earlier editions of the same block riding inside as receipts cited by edition.

**The receipt aliases.** Banked bytes are never rewritten, and published artifact paths keep the names they were published under; the legacy phase-and-stage names therefore ride as receipt aliases, mapped once here:

| Legacy name (as published) | Name of record |
| :--- | :--- |
| Historical Phase 1 through 5 | Historical Era 1 through 5 |
| Stage 1.1 / 1.2 / 1.3 (the unified Phase 1 stages) | ACT-1 / ACT-2 / ACT-3 (Block I, Phase 1) |
| Stage 2.1 and 2.2 (the unified Phase 2 offline stages) | ACT-4 |
| Stage 2.3 (the walk act) | ACT-5 |
| Stage 2.4 (the intervention act) | ACT-9 |
| Stage 2.5 (the interpretation and close) | ACT-10 |
| Unified Phase 1 / Phase 2 | Block I, Phase 1 / Block I, Phase 2 |
| Unified Phase 3 | Block VII |
| Unified Phase 4 | Block VIII |
| Unified Phase 5 | Block IX |
| Unified Phase 6 | Block X |
| Unified Phase 7 | Block XI |
| `telemetry/v32/inband/`, `telemetry/v32/stage2/` (published lane paths) | unchanged, receipt aliases of record |

---

## The Qualification Arc

The detector lane began the way every detector in the field begins, reading output after the fact. Banked walks were replayed offline, document by document and token by token, until the failure shapes surfaced as measured structure: repetition typed by its confident self-prediction, undesirable output typed by its excursion from its walk family's own honest traffic. The mechanism was falsified before it was trusted: every candidate re-earned its read on held-out fresh walks under pinned protocols, the negative reads kept at full weight, and zero detection credit carried where the bar was not cleared. The work re-derived at every rung of the model ladder, 1B, 3B, and 8B, the walk families and the doc-level and token-level reads rebuilt from each rung's own walks.

The evolution now under way is the main move this record exists for: carrying the detection framework out of post-hoc review and into in-band governance, so the same shapes are read inside the live forward pass. The surviving signatures and their operating threshold re-derive from the banked data in the refinement block (Block VII), and nothing fires in a live pass ahead of the act that accepts it. The refinements run on development data today; the actuated blocks run live; both belong to the same qualification arc, one discipline at three altitudes: pre-registered, checksummed, and always paired with a same-harness control.

---

## The Block Spine

Eleven blocks, Roman numbered, run in execution order. Each entry below names what the block tests and why the block sits where it sits; the block in progress carries its own file, and the remaining blocks mint their files as each opens.

**Block I, the Exit Chain.** Tier C's exit chain and its restoration half: the program's first live measurement. The exit gate is the most consequential actuation in the set, the one that ends a walk, so the program earns it first: the offline instrument, the mixed-regime ground truth, the pre-registration, the walk act, and the live chain validation (ACT-6A) that pins the exit chain's behavior on the live stack before anything downstream trusts a single exit. The restoration half rides with it: the looped context evicted and the model re-derived from its own pre-loop state, recovery attempted before termination. The December 2026 live testing block's white paper and the full map live in [EXIT-CHAIN-BLOCK-I.md](blocks/EXIT-CHAIN-BLOCK-I.md). In progress.

**Block II, the Corroborator-Lane.** The exit chain never fires on a single witness, so the corroborators earn their place here: the Output-Distribution Collapse gate (G5, degenerate repetition caught by its defining property of confident self-prediction), the Semantic Drift gate (G4, the walk's distance from the prompt's meaning against a baseline that accounts for natural drift over length), the Anchor Drift gate (G1, attention migrating from the source onto the model's own output, the self-attentive loop signature), and the Answer-Phase Hysteresis gate (G6, exploratory freedom granted during reasoning and revoked at factual emission). Tested here so the dual-attestation discipline of the exit chain is measured rather than assumed.

**Block III, the Strided-Read.** The shape reads, taken at stride: the Representation Excursion gate (G2, runaway expansion and representation collapse as two faces of the same failure) and the Dominance Collapse gate (G3, the internal representation collapsing into a single dominant signal, the cleanest loop signature in the set). Tested here so the per-layer trajectory shape is measured where it lives rather than sampled after the fact.

**Block IV, the KV Pair.** The cache discipline: the Key-Value Retirement gate (G9, cache positions that no longer earn their memory, measured honestly, with headroom on answer-length workloads near zero, so the gate stays diagnosis-only) and the Loop Quarantine gate (G7, the recovery actuation: evict the looped context, re-derive from pre-loop state, fail closed to the exit gate on recurrence). The highest-risk actuation in the set earns its reading here, beside the gate that decides what the cache keeps.

**Block V, the Dispatch-and-Oracle.** The routing and the verdicts: the Out-of-Distribution Ingestion guard (G8, input outside the calibration envelope rejected before the prefill compute), the Calibration-Transfer Guard (G10, stranger input means stricter governance, never looser), the Lane-Conflict Arbitration gate (G11, contradiction never blends: a diagnosis without corroboration is logged and held, never averaged, never fused), and the Verification Gate (G17, the mechanical oracles by domain: arithmetic recomputed, code executed, prose checked against stated claims, sycophancy and attention provenance read from the modal ledger). Tested here so the dispatch decisions and the verdicts that close them are earned in one place.

**Block VI, the Reopen.** The commitment-point family reopened at the ladder rungs where its negative read can re-earn credit: the Commitment-Point Gap gate (G13, determinate content committed on diffuse support), the Grounding Coefficient gate (G14, answer content not traceable to the evidence it should have been copied or derived from), the Knowledge-Boundary Probe gate (G15, the first learned gate, earning its place in the harness twice, once by separation and once by staying silent on clean traffic), and the Commitment Redistribution gate (G16, probability redistributed among states the model itself already reached, never a fabricated one). At the 1B rung the family did not clear its acceptance bar and carries zero detection credit; the reopen rides the larger rungs.

**Block VII, the Refinements.** The mechanism refined against measured targets rather than semantic intent: the persistence-gated sycophancy read, the code arm's channel change, the native-scale fixture re-authoring, the identity check's depth-native comparison form, the union-controlled re-test of the committed-direction construction, the meter-budget stamp (administrative, a stamp never a build), the band-restricted form (only at my explicit word), and the four structural receipts, sensitivity, sizing, coverage, and provenance, that govern every forward use of the mechanism. Each refinement validates on the held-out ground the live blocks mint, so no refinement re-earns its read on the spent development snapshot, the in-sample wall named honestly.

**Block VIII, the Wiring.** The docking: the wiring sheet's stamp (the operating-threshold re-derivation's remainder closing here), the remaining monitor pre-registrations (the drift, stride, answer-phase, exemption-territory, per-domain recalibration, and corroborator monitors), the wiring act itself (the instrument layer docked in-band, the evaluate script the vehicle), and then the subscription decision, the consumer named without subscription.

**Block IX, the Ladder.** The mechanism re-derived at every rung rather than ported: the constants re-derive at each scale, and detection credit re-earns on held-out fresh walks, the negative reads kept at full weight. The 3B transfer is complete and receipted; the 8B record lane is ongoing, and Block I rides the 8B; the remaining rungs and the gates retest follow. Block VI's reopen rides these rungs.

**Block X, the Agentic Regime.** The multi-turn deployment ground: the conversational harness built, the interface gates (AG-1 through AG-3, documented in the [Architecture Overview](ARCHITECTURE_OVERVIEW.md)) proven under agentic compute, and the savings claim measured where it lives: the waste ratio under governance against baseline, the industry cost being targeted.

**Block XI, the Reconciliation Close.** Last, after every block that runs: the review of all data gotten against the truth labels of record, the banked standings printed beside, never replaced, and then the downstream decisions, my stamps adjudicating.

---

## Where the Depth Lives

Each block in progress carries its own file under `docs/blocks/`, named substance first: [EXIT-CHAIN-BLOCK-I.md](blocks/EXIT-CHAIN-BLOCK-I.md) is the file of record for the exit-chain block, carrying the December 2026 live testing block's white paper and the block map, phase by phase and act by act. The remaining blocks mint their files as each opens; until then, this spine carries them.
