# STEP E Pre-Registration : Chat-Map Record + g3 Re-Sweep MAP-Side

**Status: DRAFTED Oct 5 2026; STAMPED Oct 5 2026; pre-registered before the T2 chat leg runs.** The battery approved as drafted, of record, with G3 revised (this document's §2 G3/G3a) per the challenge of record of the original ~22% floor and the capture-referenced replacement agreed in session. Per house rule, the readings in §4 are BINDING once the run executes; they are written before any chat-leg artifact exists. the datum constant of the program NEVER MOVES : MAP-side only; a MAP declaration is not a datum move. The instrument prints no verdicts; adjudication is OFFLINE (§6). Stamps only on bankable numbers : call of record, after adjudication. Build validation never stamps.

## 1. What this is and why

g3's sweep-regime the datum (the datum entry of record) was recorded against RAW-corpus T2 baselines; the sweep run-2 verdict was FAIL-FRAGILE, routed to chat-regime MAP-side resolution (the chain-of-record acts 5-6). F2 has since evidenced the comparability guarantee (decisions item 25): within-instrument determinism + cross-instrument logit-level agreement on identical ids (0/40 mismatches, both stacks) + the flip-risk census (6/41 reads at gap ≤ 0.25, two exact ties : ~15% of steps within 2 bf16 ulps of a tie). STEP E closes the chain: run the T2 gsm8k-chat leg over the sanctioned capture (Build B), record the 100-doc chat map under that tolerance, then re-run the g3 sweep MAP-side and re-adjudicate g3's Gate-12 verdict.

**Sequencing:** this run is the evidence base downstream of which the restoration foundation (the recorded act of the development record 14: Arm B → Gate 7 → Gate 16 C-arms) is trigger-calibrated. Nothing in the restoration ladder launches before this chain adjudicates.

## 2. Stage 1 : T2 gsm8k-chat leg (Build B; instrument v32.1.9)

**Command (verify exact flags against the instrument's `--help`/banner before launch : the leg must run capture-faithful, leg-keyed, limit-100):**

```
python3 triadic_telemetry_t2.py --tasks gsm8k --leg gsm8k-chat \
  --captured-prompts triadic_captured_prompts_gsm-chat-cap100.jsonl \
  --limit 100 --tag t2-gsm8k-chat
```

**Source-of-truth constraints (binding):** the prompt source is the sanctioned capture dump `triadic_captured_prompts_gsm-chat-cap100.jsonl`, ids passed directly (BPE non-injectivity: never decode-then-encode, never a template rebuild); cache leg-keyed `gsm8k-chat:<dataset doc_id>` (no collision with raw-leg records); loader re-keys by exact final-question text (v32.1.9 : capture doc_id is POSITION, not dataset id).

**Mechanical guards (before any number is read; a guard failure VOIDS the leg : no reading fires, the convention is fixed first):**

- **G0 : Stale-copy check:** banner prints instrument **v32.1.9** + the capture-faithful line + the re-key note (else STALE COPY : stop).
- **G1 : Join:** 100/100 docs joined; gold labels re-keyed by exact final-question text (join ≠ 100 → stop).
- **G2 : Stop convention:** chat-leg stop reasons dominated by `stop:eot`-class terminations; walk lengths within the pre-registered validation anchor (v32.1.8: chat-leg walk lengths vs the capture's recorded lengths).
- **G3 : [AMENDED Oct 5 2026, post-Stage-1, host-ruled STRICT : see §7. The original G3 text below is RETAINED AS DEFECT RECORD; it was never adjudicable because its reference number cannot exist in the cited artifact.]** ~~Capture-referenced accuracy reproduction: T2 chat-leg accuracy must reproduce the capture run's recorded accuracy within the evidenced flip tolerance...~~ **DEFECT:** `--capture-only` runs with `max_new_tokens 8` and captures prompt ids only : the capture artifact contains no accuracy number. The reference term was bound without auditing the artifact for it. **The binding G3 is now the WITHIN-INSTRUMENT REPRODUCTION GUARD (§7).**
- **G3a : Catastrophic backstop (kept):** accuracy < ~10% → hard stop regardless of any tolerance argument (unambiguous convention breakage; no banking, no reading).

**Leg deliverables:** chat-leg loop-monitor statistics (G3_pr, f8, G1/G4, G5 : the smoke's recorded observation G3_pr 2.908σ/AUC 0.9688, n=40, is the number to confirm or shrink at n=100); detector-side statistics at content steps; hedge availability; per-step ids in every record (the Oct 1 build requirement); the datum-table fields as **EMPIRICAL PROPOSALS ONLY** (Gate-12 validates before any wiring; the datums are never read as wired thresholds).

## 3. Stage 2 : The chat-map record decision (the gated question, call of record)

**Record criterion (binding):** record the 100-doc chat map as the MAP-side baseline set **iff** the leg passes G0-G3a AND the map carries the comparability guarantee language of record (decisions item 25): *within-instrument determinism + cross-instrument logit-level agreement on identical ids, with fp32 hidden-state divergence that does not propagate to bf16 logits (measured, doc 5), and the near-tie census as the quantified flip risk.* The map records **as a MAP** : a distributional reference for the sweep's per-doc re-keying : **never as an exact-walk anchor** (retired with cause, STEP C, decisions item 19).

**Leg-only reading (binding):** if the leg passes guards but the host declines the record, the leg's statistics still land as dated entries (chat-regime loop separation is bankable evidence in its own right); the sweep stage does not run until the record decision is affirmative.

## 4. Stage 3 : g3 re-sweep MAP-side (runs only after an affirmative record decision)

**Command:**

```
python3 evaluate_triadic_v32.py --threshold-sweep --sweep-knobs g3 \
  --sweep-tasks gsm8k --sweep-limit 100 --fewshot 5 \
  --loop-baselines <the t2-gsm8k-chat export> --loop-baselines-leg gsm8k-chat \
  --tag p1-loop-gsm100-chat
```

**Pre-registered readings (BINDING):**

- **S-0 (mechanical guard):** sweep checks as in runs 1/2 : hook-leak counters clean, monotonicity check intact, per-knob counters present; **plus the free TODO rides here:** confirm from the sweep console that the `batch_size="1"` path ran (expected trivially yes : the hardcode is in the shared sweep code; the check is free and closes the recorded act of the development record 10's loop). Guard failure VOIDS the sweep : no reading.
- **S-1 (the datum invariance, unconditional):** the datum **the datum entry of record remains the recorded operating point in every branch** : the sweep re-adjudicates g3's Gate-12 verdict MAP-side; it does NOT re-record the datum. A MAP declaration is not a datum move.
- **S-2 (regime-resolution PASS):** accuracy insensitive across the sweep (S_the datum within stderr), monotone actuation counts, chat-leg separation holding at n=100 → the run-2 FAIL-FRAGILE is resolved as prompt-regime mismatch; the Gate-12 verdict **PASS-MAP** is recorded (with the chat-leg separation score attached).
- **S-3 (fragility confirmed):** the verdict still fails on the chat map → the fragility was NOT the regime; g3 returns to the formula per the universal fail rule (statistic/actuator-form rework at closeout : thresholds never loosen); the raw-map verdict stands as the honest record and the rework clause queues.
- **S-4 (contamination):** any unattributed divergence → nonzero exit per T0 discipline; no reading fires off a contaminated run; the run is VOID, adjudicated for cause.
- **S-5 (separation-shrink path):** if the chat-leg G3_pr/f8 separations shrink below 2σ at n=100 relative to the smoke's n=40 values, that is an honest small-sample correction, NOT a failure of this chain : the sweep still runs (the map is distributional), and the shrink is recorded as the corrected separation number of record.

**Confirmatory-only, optional, never gating:** a T2-side per-step logit dump of pos 98's ids (the cross-process rung : already answered affirmatively by F2's join). Runs only on a rebooted/healthy-memory machine per the mandatory pre-run protocol; never blocks the chain.

## 5. What this chain does NOT do (scope locks)

- No the datum moves anywhere in the chain (the datum constant of the program MAP-side only, unmoved).
- No actuator wiring, no new actuator : the restoration ladder (Arm B first) remains sequenced behind this chain's adjudication.
- No re-derivation of any recorded number: the capture accuracy (G3 reference), the smoke separations, the near-tie census, and the v32.0.9-of-record instrument status are all consulted from artifacts, never recomputed.
- The T2 instrument's knowledge-folder copy is the instrument of record; the evaluate instrument remains v32.0.10 (F2 build) with v32.0.9 semantics on all non-diag paths : the sweep runs the script of record as-is, no patch.

## 7. G3 Amendment : the strict within-instrument reproduction guard (BINDING, host-ruled Oct 5 2026)

**7.1 Pre-registration defect of record.** The original G3 (§2) bound the accuracy guard to "the capture run's recorded accuracy." That number cannot exist: the `gsm-chat-cap100` capture ran `--capture-only` (`max_new_tokens 8`, prompt-id capture only). The defect was made at pre-registration : the guard's reference term was not audited against the cited artifact before binding. LESSON (house rule candidate, now standing practice): **every pre-registered guard's reference must be verified to exist in the cited artifact at pre-registration time.** The chat regime has no evaluate-side decode (evaluate's gsm8k path is raw 5-shot), so a capture-side accuracy reference would require a new instrument surface; the reproduction guard below supplies the rigor without that surface.

**7.2 The binding guard (option 1, host-ruled).** A **fresh-process confirmatory reproduction run**: a second T2 decode of the SAME 100 sanctioned captured ids (v32.1.9, same flags, cache disabled/ignored : a new tag so no cache reuse), pre-registered BEFORE it runs:

```
python3 triadic_telemetry_t2.py --tasks gsm8k-chat --chat-prompts triadic_captured_prompts_gsm-chat-cap100.jsonl --fewshot 5 --dtype bf16 --max-new-tokens 512 --limit 100 --tag t2-gsm-chat100-repro
```

**Pre-registered readings (BINDING):**
- **R-G3-0 (stale-copy/flags):** banner v32.1.9, capture-faithful line, re-key note, 100/100 join : failure VOIDS the reproduction, no reading.
- **R-G3-1 (PASS):** accuracy within the evidenced flip band of the leg's 32/100 : the F2 near-tie census (~15% of reads within 2 bf16 ulps, two exact ties) bounds plausible drift at n=100 to a few doc-verdict flips; adjudicated as |Δcorrect| ≤ 4 docs (32±4, i.e. 28-36) with per-doc verdict flips ≤ ~8. Within band → the leg's convention is sound; the leg and the recorded map stand; G3 recorded SATISFIED-STRICT.
- **R-G3-2 (FAIL → VOID):** divergence beyond the band → convention regression in the T2 chat loader → **the leg is VOID WITH CAUSE and the Stage-2 map record is UNRECORDED pending a loader fix and a re-run pair**; no Stage-3 sweep off an unrecorded map.
- **R-G3-3 (band calibration caveat):** the ±4-doc band is itself derived from the near-tie census measured on doc 5's walk; if the observed divergence sits in 5-8 flips, the reading is INCONCLUSIVE : adjudicate per-doc flip *locations* against the flip-risk profile (flips concentrated in near-tie steps = instrument noise; flips elsewhere = convention regression). The burden of proof is on the convention, not the band.
- **Contamination:** any stale-cache reuse detected (identical wall-clock impossible; check the run's decode timestamps and fresh cache filename) → reproduction VOID, re-run clean.

**7.3 Disposition note.** Per host's ruling the recorded map (Stage 2, Oct 5 2026) stands PROVISIONAL until R-G3-1 fires; on R-G3-1 it converts to recorded-strict; on R-G3-2 it is unrecorded with cause. Stage 3 (the sweep) is NOT blocked by this guard's execution : the sweep consumes the map distributionally and its own S-0-S-5 readings are unaffected by a within-band reproduction outcome : but a Stage-3 result is provisional to the same R-G3 ruling. Nothing in this amendment moves any the datum; stamps call of record.

## 6. Adjudication (offline, after artifacts upload)

host uploads: the leg JSON + console log, and (if Stage 3 runs) the sweep export + console log. Readings fire per §§3-4 against this document; the dated entries land in record/decisions; Phase-1 closeout (open item 3) unblocks on S-2 or S-3 either way (the chain resolves the gate either way); the restoration foundation's trigger calibration proceeds off the recorded evidence base. The instrument prints no verdicts; stamps only on bankable numbers, call of record.
