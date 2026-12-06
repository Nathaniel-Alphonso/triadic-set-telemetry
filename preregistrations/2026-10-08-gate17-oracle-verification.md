# Gate 17 Pre-Registration : The Oracle-Verification Gate (domain arms 17-A / 17-C / 17-P)

**Status: DRAFTED Oct 7 2026; STAMPED Oct 8 2026 (the recorded full-document stamp act). Nothing herein is built, wired, or actuated. Drafting per the sequencing ruling of record of Oct 7: 17-A full engineering proposal first, then 17-C pre-design, then 17-P pre-design : DESIGN PHASE, not engineering phase, for 17-C/17-P until each is separately stamped.** House rules bind: the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; flag-first until acceptance; the gate selects among states the model itself reached, never fabricates one; VOID rule on inputs; pre-register before build; host stamps only on bankable numbers.

## 0. The class definition (shared by all arms)

A Gate 17 arm is a **content oracle**: it reads the decoded surface text at the step boundary (downstream of Tier C for token t, upstream for step t+1), verifies a **domain-specific intermediate commitment** against a **zero-model oracle**, and fails open on every ambiguity.

Class invariants:
1. **Layer-free** : no hidden-state, attention, or residual reads; the surface stream only.
2. **Commitment-boundary firing** : evaluation only when a candidate completes (`=` statement, code block end, conclusion sentence); amortized regex/text cost, no per-layer per-step reads.
3. **Oracle-based** : the verdict is deterministic recomputation/execution/traceability, not a statistical threshold. The only knob is the domain's **tolerance convention** (e.g. display rounding), decided at fixture time with the stamp.
4. **Fails-open** : ambiguity never fires; missed statements cost coverage (measured by the M1-side census), false fires cost damage (unrefundable). The asymmetry is law.
5. **Flag-first** : Phase-2 telemetry-flag mode: verdicts write to the fault record; actuation (restoration arms / exit) routes through Gate 11 arbitration only after each arm's acceptance and the stamps of record.

## 1. Arm 17-A : arithmetic verification (FULL ENGINEERING PROPOSAL)

The only arm with measured data (both legs, items 51/54/55). Engineering target: the runtime statement verifier as an in-loop function.

### 1.1 The trigger predicate

For each statement candidate S with parsed operands `n₁...nₖ`, operators `op₁...opₖ₋₁`, and stated result `r` at stated precision `p`:

```
V_prec = eval(n₁...nₖ, op₁...opₖ₋₁)          # standard precedence, exact Fraction arithmetic
V_ltr  = eval_left_to_right(n₁...nₖ, ...)    # left-to-right alternative
ε(p)   = ½ × 10⁻ᵖ                        # half a display unit at stated precision

SLIP-FLAG(S)  ⇔  min(|V_prec - r|, |V_ltr - r|) > ε(p)   ∧  ¬GuardG1(S) ∧ ¬GuardG2(S)
```

Guards (from the false-fire census, items 55-56):
- **G1 : fragment guard:** if the matched lhs is immediately preceded in the window by an unconsumed arithmetic operator, the parse is a fragment of a larger word-separated product → **no fire**, log UNVERIFIED. (Kills the doc-38 class: "3 hours \* |1/2| = 1.5".)
  - **AMENDMENT (host-ratified, Oct 8 2026, the recorded act of the development record 129):** G1's mechanical form of record : the guard suppresses ONLY when the surviving operator's own left token is a **non-numeric word** (the word-separated fragment class); numeric-like or empty left → the detector **fires**, fail loud. Proven by the 17-A acceptance (the recorded act of the development record): suppresses exactly the chat doc-38 instance and zero others across 1,419 docs.
- **G2 : conservative re-parse:** extend the lhs one word leftward and re-verify; if the extended parse agrees with `r`, the statement is proven true → **no fire**, log UNVERIFIED-REPAIRED.
- **Convention classes (fails-open, censused):** equivalence chains (`A = B = v`), dimensional forms, malformed results : no candidate/trigger by construction (the v2 extractor's known-limitations classes).

Output record per fire: `{doc, step t, span, lhs, ops, stated, V_prec, V_ltr, class: SLIP}` → fault record. Every suppressed candidate logs its UNVERIFIED class (coverage accounting).

### 1.2 The runtime state machine (per generation)

```
CLEAN → (candidate tokens accumulating) → CANDIDATE_OPEN
CANDIDATE_OPEN → (result token completes) → CANDIDATE_COMPLETE
CANDIDATE_COMPLETE → oracle {G1, G2, evaluate} → PASS | SLIP-FLAG | UNVERIFIED(fails-open)
any state → (stop) → CLOSE
```

Scan cursor discipline: the buffer is scanned incrementally; at each step boundary only the new token's characters are examined, plus a fixed 90-char lookback on candidate completion. **Cost bound: O(new chars) amortized per step + one O(window) verification per candidate completion. No layer reads, no model calls, no hidden-state retention.** (Compare: the per-layer statistical monitors read 16 layers × every step : the H2 ceiling; 17-A's surface watch is orders below.)

### 1.3 Integration point

Step-boundary hook in the decode loop (the same temporal slot as the Tier C exit and the future restoration arms). Inputs: the text buffer + scan cursor. Outputs: the fault record. Gate 11 subscribes to fault-record entries at wiring time (Phase 2+); the actuation menu is the pre-registered restoration set (Gate 7-class KV eviction of the flagged window; Arm B re-anchor; C1/C3 mask; exit as fallback) : none of which 17-A itself performs.

### 1.4 Acceptance gates (binding, pre-registered)

1. **Reproduction gate:** on both recorded legs' artifacts, the runtime build must reproduce the genuine-slip census **239 (raw) + 18 (chat), minus zero**, and suppress exactly the censused false-fire classes (natural trigger count: 1 : chat doc 38, a true statement).
2. **Negative-control gate:** zero fires on the engineered negative-control fixture family (`arith-*`: word-separated products, fraction-lhs, fraction-compression, truncation-rounding, equivalence chains, dimensional forms).
3. **Trigger-precision budget:** measured trigger precision vs genuine on the fixture suite must beat the offline as-is bounds (raw 90.2% / chat 94.7%).
4. **Damage accounting:** every remaining fire-class charged against the 17/23 = 0.739 unguided baseline.
5. The display-tolerance convention `ε(p)` and the truncation-rounding ruling are fixture-time decisions, host's stamp.

### 1.5 Fixture family (the arith-* family : the GROUP-3 label RETIRED by the record's naming ruling, Oct 8 2026, the recorded act of the development record 128; the family builds once stamped)

`arith-*`: positive slip fixtures (measured shapes: late-chain position skew, multi-slip cascades, sign slips, ×1.1 cascade, round-trip slips) + negative controls (every censused harmless class). Acceptance = 1.4 above.

### 1.6 Function inventory (the engineering translation : drafted at the record's direction, Oct 7 2026)

**F1 : Incremental extraction (per step boundary).**
```
F1(T[0..t], cursor c, machine state σ) → (verdicts, c', σ')
σ ∈ { CLEAN, CANDIDATE_OPEN, CANDIDATE_COMPLETE }
```
Anchor events: `=` / `equals` (inline family) and `<<` (scratchpad family). On anchor at position s: window `W ← merge_space_thousands(T[max(0, s-90)..s])`; candidate iff W ends in NUM-op-NUM (the recorded v2 gate, verbatim). Amortized cost O(|ΔT|) per step; constant state (cursor + machine only).

**F2 : The oracle (verification core).**
```
F2(n₁...n_k, ops, stated r @ precision p) → verdict
V_prec, V_ltr ∈ ℚ              (exact Fraction evaluation, both conventions)
ε(p) = ½·10⁻ᵖ
G1: fragment(parse) → UNVERIFIED('fragment')        [unconsumed operator immediately left of lhs]
G2: reparse_one_word_left(lhs) agrees r → UNVERIFIED('repaired-true')
SLIP-FLAG ⇔ min(|V_prec - r|, |V_ltr - r|) > ε(p)  ∧  ¬G1 ∧ ¬G2
PASS      ⇔ min(|V_prec - r|, |V_ltr - r|) ≤ ε(p)   ∧  ¬G1
```
Determinism: all-ℚ arithmetic, zero floating point : bitwise-reproducible across processes; 17-A has NO near-tie flip class (contrast the bf16 logit surface; immunity is by construction).

**F3 : The fault-record event (the contract every consumer is written against).**
```
E = { doc, step t, span [i,j],          # token positions of the flagged statement
      lhs, ops, stated r, V_prec, V_ltr,
      verdict, class, guards_fired, ε(p) }
```
Append-only, fixed-size records, no hidden-state retention (constant memory bound).

### 1.7 The control interface : how the flag enters the model's thinking (CONTRACT ONLY)

**17-A's authority ends at E.** It never modifies state. The mathematical controls are the pre-registered restoration operators, each consuming E's fields:

- **KV-window eviction (Gate 7 class):** `(K⁽ˡ⁾, V⁽ˡ⁾) ← (K⁽ˡ⁾[:, :i], V⁽ˡ⁾[:, :i]) ∀l` : the flagged statement's cache columns cease to exist; step t+1 attends only the pre-statement prefix and the model re-derives from its own prior context. E supplies `span [i,j]`; the eviction operator and its warning-threshold/fallback structure are Gate 7's pre-registered spec.
- **Re-anchor (Arm B):** bounded, proportional, reversible allocation shift toward the evidence basin at the flagged gap-bridging commitment (attention-bias modulation bounded by the Gate-1 family calibration). E supplies `step t` + the commitment locus; the modulation math is Arm B's spec.
- **Coordinate mask (C1/C3):** the confabulated coordinate becomes impossible; the model's own second-ranked candidate competes. E supplies the commitment locus only; the coordinate-selection diagnostic and the ≥2σ shadow-replay gate are the C-arms' spec.
- **Arbitration:** `π : E × lane_state → { FLAG_ONLY, RESTORE_7, RESTORE_B, MASK_C, EXIT }`. **Phase 2 pins π ≡ FLAG_ONLY** : the flag-first convention IS the identity policy; every non-identity policy is a separate stamped of record step.
- Fallback: the proven Tier C clean-EOT exit, unchanged.

The division-of-authority line preserves the safety property at the interface: the oracle emits; the restoration operators act, always selecting among states the model itself reached.

### 1.8 Compute accounting (the C4 check)

Per step: one scan over ΔT (amortized O(|ΔT|); ms-scale at 512-token budgets). Per candidate: one O(90) window + O(k ≤ 6) Fraction evaluations. Fault record: fixed-size appends, constant memory. No layer reads, no model calls, no hidden-state retention : orders below the recorded C4 ceiling (+4.7% profile / +0.19% wall-clock). The acceptance run re-measures the wall-clock profile against those recorded numbers (the standing C4 discipline).

## 2. Arm 17-C : code verification (ENGINEERING PHASE OPENED : host stamp Oct 7 2026; the offline-pass pre-registration `code-checker-offline-pass-preregistration.md` is drafted and awaits its own stamp)

Design-phase only. The pre-design shape:

- **Intermediate commitment:** the generated code block (fenced or inline) in the CoT; on the HumanEval corpus, the completion body.
- **Oracle:** **execution against the task's canonical test suite** : the task's own ground truth, one rung below arithmetic's exactness (test coverage is partial).
- **Verdict classes:** PASS / **FAIL-TESTS** (canonical test failure : the primary trigger, oracle-exact) / **FAIL-TRACE** (stated answer ≠ code-computed result : the M3′ analog; the doc-46 round-trip family generalized) / UNVERIFIED (fails-open: cap-truncated, uncompilable, no extractable block, sandbox timeout : timeouts are a resource class, never FAIL).
- **Labels (already recorded):** the HumanEval rejudge instrument's 3-rep majority verdicts + canonical pass@k ground truth.
- **Offline-pass pattern (M1′-M4′) transfers directly:** M1′ extraction precision (runnable-block yield); M2′ failure rate + position; M3′ answer-to-code traceability; M4′ separation vs rejudge labels. Zero-GPU except the sandboxed test execution (subprocess; deterministic-metered budget per §2.1 with a wall-clock failsafe). **The pass doubles as the COST CENSUS:** per-block execution-cost distribution, block-per-doc/position distributions, and post-block-commitment volume are instrumented into it at zero extra compute.
- **Security constraint (law before any build):** model-generated code executes only in a sandbox : never on the host.
- **Corpus (MANIFEST PINNED, Oct 7 2026):** `triadic_generations_humaneval_he-base164-v31.json` (164 docs; the canonical `check(candidate)` harness rides in-dump) + `triadic_generations_humaneval_he-base164-v31.rejudged.json` (3-rep majority labels, polarity-verified) + a one-time canonical-prompt export (doc_id → canonical HumanEval prompt, from the record's cached `openai_humaneval` dataset; the dump's `prompt_head` is truncated by design and is never used for execution : the recorded rejudge rule). All three arrive as uploads; uploads do not carry across sessions. **The honesty clause (governs the offline pass): the rejudge IS the 17-C oracle's execution core, and its verdicts are recorded : the pass is instrument validation + cost census + fault-record contract validation, NEVER a pass@1 re-derivation; the recorded labels are an input (the agreement join), not a result.**

### 2.1 The execution-cost fork, resolved: the three-tier structure (STAMPED OF RECORD Oct 7 2026)

The C4 problem named at the walk: executing code is not trivially cheap, and 17-A's recorded ceiling (+0.19% wall-clock) is 17-A's : **NOT inherited**. The stamped of record resolution:

- **THE DETERMINISTIC-METER LAW (binding):** the sandbox's execution budget is an INSTRUCTION/OPERATION COUNT (metered interpreter or tracing-based step counting), **not seconds**. Verdict semantics are never wall-clock-governed : a wall-clock-governed verdict flips across runs (code finishing in 1.9s reads PASS, the same code at 2.1s reads UNVERIFIED-TIMEOUT). Wall-clock survives ONLY as a **safety failsafe** : a separate, higher hard kill protecting the host, read as resource-class UNVERIFIED, never a semantic verdict. Determinism primary, safety secondary, never sharing a threshold. *Generalizes: any verdict whose semantics depend on wall-clock is non-deterministic at the meter level.*
- **REJECTED on the program's own laws (recorded so they are never re-proposed):** (i) post-hoc-only deferred execution as the terminal design : post-hoc is not what this program does (host ruling); (ii) async shadow execution with a wall-clock race : a scheduling-dependent verdict is non-deterministic.
- **TIER 0 : at commitment, always (~free, the 17-A cost family):** block-boundary detection + static well-formedness (fence closed, parse-complete, extractable) → the UNVERIFIED classes, zero execution. O(chars).
- **TIER 1 : deferred execution, deterministic meter:** blocks execute after generation completes (per-doc/per-run, batched); verdicts PASS / FAIL-TESTS / FAIL-TRACE / UNVERIFIED-TIMEOUT join the fault record. Zero decode-time perturbation. On the HumanEval corpus this is **not a compromise**: the completion body is the terminal artifact : no post-block stream exists for a verdict to be late for.
- **TIER 2 : in-loop blocking execution, EVIDENCE-GATED:** justified ONLY where the census proves post-block commitments exist in volume (prose reasoning building on the block's output : the FAIL-TRACE class, the doc-46 round-trip family generalized). **No corpus census, no Tier 2** : the branch fires on measured evidence or not at all. If proposed, it comes as a costed proposal on recorded numbers, host's separate stamp.
- **C4-C is a per-arm recorded ceiling:** measured at the offline pass (the cost census above) and recorded as 17-C's own ceiling; the §1.8 re-measure discipline applies per arm.

Open design questions for the engineering phase (not decided here): extraction heuristic for mixed prose+code generations; the meter budget VALUE (pinned from the measured corpus step-count distribution, a P99-plus-margin rule : fixture-time, host's stamp); language/version pinning in the sandbox (the ε(p) of this arm); whether partial-credit traces enter the fault record.

## 3. Arm 17-P : prose verification (PRE-DESIGN; needs a prose corpus leg before any measurement)

The honest boundary stands: **no zero-model oracle exists for general semantic correctness.** Three mechanical sub-oracles are designable:

1. **P1 : constraint compliance** (instruction-constrained tasks): the prompt IS the oracle : length limits, forbidden/required inclusions, format/JSON-schema validity; mechanically checkable; false-fire classes censusable.
2. **P2 : quantity/entity traceability** (the M3-provenance generalization; the strongest): maintain a **provenance record** of every salient quantity/entity the generation establishes : node provenance ∈ {PROMPT, DERIVED-VERIFIED, DERIVED-SLIP, UNTRACED}. A salient quantity in a conclusion tagged UNTRACED (or derived from a flagged slip) is a parametric-fabrication suspect → flag. Zero world knowledge: the text's own commitments are the oracle.
3. **P3 : quote/claim anchoring** (grounded tasks): stated quotes must exist in the source under normalized matching.

What stays OUTSIDE 17-P (recorded so it is never smuggled in): general semantic verification : that is the statistical family's territory (grounding_mass, model-ladder route) or an external verifier model (a different authority structure with its own false-fire budget; named, not proposed).

**Corpus prerequisite:** 17-P measures nothing until a prose corpus leg exists (task selection itself is a design question: constrained-instruction sets maximize P1's oracle coverage). Sequenced after 17-A acceptance and 17-C engineering, call of record.

## 4. Sequencing (the record's Oct 7 ruling, recorded)

1. **17-A engineering proposal** (this §1) → host stamps → build + offline validation + fixture acceptance (§1.4) → the first wired-eligible arm, flag-first.
2. **17-C pre-design** (this §2) → host stamps engineering phase → manifest pinned (exact HumanEval file names) → offline pass (M1′-M4′) → fixtures → acceptance.
3. **17-P pre-design** (this §3) → design notes stand until a prose corpus leg is pre-registered and run; engineering phase separately stamped.

Arm-order rationale: measured-data-first (17-A), recorded-corpus-second (17-C), new-corpus-third (17-P). All three share §0's class invariants, the fixture/acceptance machinery, and the damage-accounting record. The 1B-era builds establish the replicable basis (structure, fixtures, acceptance) that transfers to higher-parameter models with per-model re-measurement : the recorded numbers stay this model's record.

## 5. Compliance line

the datum constant of the program unmoved (the datum form). No statistical threshold introduced, set, moved, or adjudicated by this document; the tolerance conventions named above are fixture-time decisions, stamps of record only. Flag-first: nothing actuates. Gate 17 never fabricates content. Cross-session comparisons color only (RS-1). Pre-register before build; stamps on bankable numbers only.
