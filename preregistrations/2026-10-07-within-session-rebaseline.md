# The Within-Session Re-Baseline Pre-Registration : the g3_doc Program's Session Basis

**Status: DRAFTED Oct 6 2026; STAMPED Oct 7 2026 (the in-chat stamp of record) : RUN-AUTHORIZED; RB-2 SHAPE PICKED BY the host (same session, in-chat: "lets do the full leg") = option (a) FULL LEG, the recorded t2-gsm-full shape, tag `t2-gsm-full-a1`. The document was drafted Oct 6 2026, the post-handoff session, immediately after the in-chat D3 at the re-baseline ruling; nothing ran before the stamp.** This document pre-registers the adjudication of the RE-BASELINE runs (runs RB-0 through RB-4 and the calibration read) and the session-integrity rules the sweeps adjudicate under. The g3_doc both-leg sweep itself (SWEEP-A/SWEEP-B) adjudicates per the g3-rework pre-registration's readings R-0-R-6, AS AMENDED by its stamped the re-baseline amendment block (comparison basis, baselines source, loop-reference source, calibration source, anchor property). **the datum constant of the program NEVER MOVES (the datum form). Stamps: the call of record only, on bankable numbers. The export contract §0 applies to every run's export : the export is the record of authority; consoles corroborate.** Machine protocol for every run: AC power, cool, idle, one run at a time.

## 0. What this is (the re-baseline ruling, recorded)

The drift adjudication closed D3 with the record's the re-baseline pick: the environment is STABLE-WITH-SHIFT (D2-b: deterministic, self-consistent, reproduces its own curve bit-identically across reboots), the cause of the shift remains UNNAMED (an unenumerated persistent variable; every named suspect excluded or verified : the honest terminal state, gating nothing under the re-baseline), so the program re-bases WITHIN-SESSION: both legs' baselines and both reference sweeps are regenerated in the same session as the g3_doc sweep, all comparisons within-session, every cross-session comparison demoted to color. The recorded maps stay recorded as distribution-level separation evidence. The anchor's "0 exits at the datum constant of the program" property is environment-relative (g3 pre-reg amendment (e)).

**The session basis, defined once:** the set of runs sharing one environment basis : matching environment lines (OS version, pinned package versions, the lm_eval commit) and unchanged install history, recorded by the RB-0 ritual before each run. The basis is the unit of comparability; W1 (amended) is the integrity check that adjudicates it at sweep time.

## 1. The run list (in order; nothing skips ahead; a guard failure VOIDS its run : fix and re-run, no reading fires)

- **RB-0 : the pre-run free-check ritual (STANDING LAW; before EVERY run below; seconds).** Boot age, memory/swap state, the environment line (macOS version, torch/transformers versions, the lm_eval git commit), and the recent install history, teed into the session checks file and the run's console record. **Expected: macOS 27.2 Build 26B5091g; torch 2.13.0; transformers 5.13.1; lm_eval git d6de81643928d653435c431bae19945d41d32520; no install newer than the recorded record (Command Line Tools, Oct 4).** ANY environment-line or install-history change vs the session's opening recorded line = A NEW RECORD LINE: stop; a fresh discriminator (frozen v32, the D2 shape, tag `a1-discriminator`) runs and is adjudicated before anything else records. A reboot mid-sequence: recorded (boot age changes); the sequence proceeds ONLY if the environment line and install history are unchanged : the W1 joins adjudicate whether the basis held.
- **RB-1 : leg-B (chat) baselines regeneration (~30 min).** The T2 telemetry instrument, the recorded chat-leg shape exactly: the 100 captured chat-regime prompt ids (`gsm-chat-cap100`), fresh tag `t2-gsm-chat100-a1` (fresh tag = fresh cache file : no cross-session cache reuse, the R-G3-0 convention). Deliverable: the session chat baselines export `triadic_t2_t2-gsm-chat100-a1.json` (the per-layer tables, the doc-level score distribution, per-doc rows).
- **RB-2 : leg-A (raw) baselines regeneration : SHAPE PICKED (host, Oct 7 2026): (a) FULL LEG, the recorded t2-gsm-full shape, tag `t2-gsm-full-a1`:**
  - **(a) FULL LEG (recommended): the recorded t2-gsm-full shape : the full raw-leg corpus (~1,319 docs), fresh decode, tag `t2-gsm-full-a1` (~4 h at the recorded ~10.3 s/doc).** Keeps the g3 pre-reg's leg-A basis UNCHANGED in shape (full-leg baselines, 100-doc sweep) : "everything else unchanged" read strictly. RECOMMENDED.
  - **(b) SESSION SLICE: a 100-doc raw-leg T2 run, tag `t2-gsm100-a1` (~20 min).** Honest costs: the baseline population changes (1,319 → 100 : noisier per-layer σs, a smaller doc-level table; recorded as a shape amendment); and a MANDATORY pre-check (code-level, before the run, free): the T2 `--limit 100` doc-selection convention must be verified to select the SAME 100 docs the sweep's `--sweep-limit 100` selects (lm-eval length-sorts requests; a mismatch makes the baselines a different population than the corpus). If the pre-check cannot verify the selection match, option (b) is OFF THE TABLE and (a) runs.
- **RB-3 : the session's leg-A frozen-v32 reference sweep (~1.6 h).** The FROZEN evaluate instrument (v32.0.10, the host-local file, SHA-256 recorded), legacy g3 knob only, the run-2/D2 shape exactly: 7 points (the hardcoded g3 grid + loop_reference_off), task gsm8k, limit 100, fewshot 5, greedy, **session raw baselines (the RB-2 export)**, tag `a1-ref-raw`. This run IS the amended W1 comparison basis for leg A, and it completes the v33 build's pending compute-side run-validation within the session.
- **RB-4 : the session's leg-B frozen-v32 reference sweep (~1.6 h).** The frozen v32 instrument, legacy g3 knob only, the S-3 shape exactly: task gsm8k, limit 100, fewshot 5, **session chat baselines (the RB-1 export), leg `gsm8k-chat`**, tag `a1-ref-chat`. This run IS the amended W1 comparison basis for leg B.
- **CAL-B : the leg-B pre-run grid calibration (free, zero compute, before SWEEP-B).** Read the SESSION chat map's doc-level score distribution from the RB-1 export (`triadic_t2_t2-gsm-chat100-a1.json`): if the crossing-relevant mass extends above 2.6, the leg-B g3_doc grid extends ONCE with at most two points : the observed distribution maximum, and the next 0.1 spacing above it : recorded in the run spec with the distribution summary attached (the clause unchanged; only the SOURCE is the session map). No grid change after the run begins.
- **SWEEP-A : the g3_doc leg-A sweep (the held program, unblocked).** The v33.0.1 instrument, knobs `g3,g3_doc` (the legacy co-knob REQUIRED), task gsm8k, limit 100, fewshot 5, **session raw baselines (RB-2)**, tag `a1-g3doc-raw`. Adjudication per R-0-R-6 as amended: W1 = the co-knob's per-point fields bit-identical vs RB-3's corresponding points (§4b parity field list).
- **SWEEP-B : the g3_doc leg-B sweep.** The v33.0.1 instrument, knobs `g3,g3_doc`, the S-3 shape, **session chat baselines (RB-1), leg `gsm8k-chat`**, the g3_doc grid per CAL-B, tag `a1-g3doc-chat`. W1 = the co-knob bit-identical vs RB-4. **A reading (R-1...R-4) fires only if BOTH legs produce their verdicts inside the session basis (RS-4).**

## 2. Guards (per run; before any number is read)

- **RG-0 ritual guards:** per RB-0 above. The first RB-0 output of the session is the session's OPENING RECORD LINE; every later RB-0 is compared against it.
- **RG-1 T2 guards (RB-1/RB-2):** banner prints instrument v32.1.9 + the capture-faithful/re-key lines (RB-1); 100/100 join (RB-1); fresh tag confirmed (fresh cache file name, no reuse); leg completes with no silent partial export (the 3-sigma fire-rate self-check : alarms are hard failures, never silent passes).
- **RG-2 sweep guards (RB-3/RB-4/SWEEPs):** correct shape/grid/knobs per the run list; baselines-loaded line names the SESSION baselines file; export carries the full §0 field set (verdict block, per-point table with wrongful/neutral/unknown splits, counters, timestamps, the datum-table, doc_table, loop_reference_record, g3_doc tables where applicable); deterministic center PASS. KNOWN COSMETICS, recorded so they are not misread: the frozen file's sweep-path banner prints "instrument v32.0.9" (field-level joins are the evidence, the W1 precedent); the benign `fatal: Not a valid object name HEAD` git lines appear per point. W0 on the v33 runs: banner prints v33.0.1 + the doc-level-read line, else STALE COPY : stop.

## 3. Pre-registered readings (binding once this document is stamped; written before any run exists)

- **RS-1 : session basis recorded (structure, not a pass/fail):** the regenerated baselines (RB-1/RB-2) and both reference sweeps (RB-3/RB-4) record as the SESSION's basis, environment-relative. The recorded maps and baselines stay recorded as distribution-level separation evidence. EVERY cross-session comparison : session baselines vs recorded baselines; a session reference curve vs the Oct 6 shifted curve or the recorded run-2 curve : is COLOR ONLY, recorded for the standing drift observation, never adjudicated, never a threshold or acceptance input.
- **RS-2 : W1 amended join (the decisive guard, executed offline at sweep adjudication):** SWEEP-A's legacy co-knob points bit-identical vs RB-3; SWEEP-B's vs RB-4 : every field of the §4b parity list, full float precision. PASS → the fork + co-presence + session integrity are verified in one join; proceed to R-0-R-6. MISMATCH → the leg VOIDS (W1); no g3_doc reading fires; adjudicate for cause per the F2/F3 standing order : within one session with matching environment lines this is NOT drift-class (near-tie census first, instrument suspicion last; F3 fires only on self-non-reproduction).
- **RS-3 : the anchor datum (color, never a verdict):** the datum constant of the program rides both grids as the recorded datum, UNMOVED. The session's actuation count at the datum (whether 0, 10, or any other number) is COLOR for the standing drift observation : the anchor's zero-exits property is environment-relative per the re-baseline amendment (e); R-6 is unconditional and non-adjudicable.
- **RS-4 : single-basis completion:** a g3_doc reading (R-1...R-4) fires only if BOTH legs' verdicts come from runs inside the session basis (matching environment lines and unchanged install history per the RB-0 record). A leg run outside the basis is color only, never a banking. If the basis breaks mid-sequence (an environment-line or install-history change fires the standing rule), the discriminator adjudicates first, and any runs already completed inside the old basis stay recorded as that basis's evidence : the sequence re-bases from the break point, not from zero.
- **RS-5 : no re-derivations:** every number consumed at adjudication comes from the uploaded exports (export-to-export joins, per the export contract). If a needed number is not in an uploaded artifact, NAME THE FILE and ask the host : never recompute.

## 4. Commands (paste-ready; STAMPED Oct 7 2026, RB-2 shape (a) full leg : the sequence runs in order, nothing skips ahead)

**RB-0 : run immediately before EACH run in the list** (the checks file accumulates the whole session in order):

```bash
{ echo "=== the re-baseline PRE-RUN FREE CHECK : $(date) ==="; uptime; sw_vers; sysctl vm.swapusage; memory_pressure; pip freeze | grep -i -E "^(torch|transformers)|lm.eval"; echo "--- recent install history ---"; softwareupdate --history | tail -5; } 2>&1 | tee -a pre_run_checks_a1.txt
```

**RB-1 : leg-B (chat) baselines** (~30 min):

```bash
python3 -u triadic_telemetry_t2.py --tasks gsm8k-chat --chat-prompts triadic_captured_prompts_gsm-chat-cap100.jsonl --fewshot 5 --dtype bf16 --max-new-tokens 512 --limit 100 --tag t2-gsm-chat100-a1 2>&1 | tee rb1_chat_baselines_console.log
```

**RB-2 : leg-A (raw) baselines : SHAPE (a) FULL LEG (the record's Oct 7 2026 pick, ~4 h):**
```bash
python3 -u triadic_telemetry_t2.py --tasks gsm8k --tag t2-gsm-full-a1 2>&1 | tee rb2_raw_baselines_console.log
```

(b) SESSION SLICE (~20 min; NOT PICKED : recorded for completeness; ONLY if the selection-match pre-check passes):
```bash
python3 -u triadic_telemetry_t2.py --tasks gsm8k --limit 100 --tag t2-gsm100-a1 2>&1 | tee rb2_raw_baselines_console.log
```

**RB-3 : the session's leg-A frozen-v32 reference sweep** (~1.6 h):

```bash
python3 -u evaluate_triadic_v32.py --threshold-sweep --sweep-knobs g3 --sweep-tasks gsm8k --sweep-limit 100 --fewshot 5 --loop-baselines triadic_t2_t2-gsm-full-a1.json --tag a1-ref-raw 2>&1 | tee rb3_ref_raw_console.log
```

(If RB-2 shape (b) was picked, the baselines file is `triadic_t2_t2-gsm100-a1.json` : the command is otherwise identical.)

**RB-4 : the session's leg-B frozen-v32 reference sweep** (~1.6 h):

```bash
python3 -u evaluate_triadic_v32.py --threshold-sweep --sweep-knobs g3 --sweep-tasks gsm8k --sweep-limit 100 --fewshot 5 --loop-baselines triadic_t2_t2-gsm-chat100-a1.json --loop-baselines-leg gsm8k-chat --tag a1-ref-chat 2>&1 | tee rb4_ref_chat_console.log
```

**CAL-B : the leg-B grid calibration (before SWEEP-B; zero compute; read the SESSION chat map):**

```bash
python3 - << 'EOF'
import json
m = json.load(open("triadic_t2_t2-gsm-chat100-a1.json"))
leg = m["legs"]["gsm8k-chat"] if "legs" in m and "gsm8k-chat" in m["legs"] else m
rows = leg.get("per_doc") or leg.get("docs") or []
vals = sorted(d.get("maxPRsig") or d.get("g3_doc_score") for d in rows if (d.get("maxPRsig") or d.get("g3_doc_score")) is not None)
print("n =", len(vals), "max =", vals[-1], "p95 =", vals[int(.95*len(vals))])
EOF
```

(Adjust the field name to the chat map's per-doc doc-level PR score key : the doc-level maxPRsig.) If max ≤ 2.6: no extension; SWEEP-B runs the default grid. If max > 2.6: SWEEP-B adds `--g3-doc-grid 1.6877,1.9,2.0,2.1,2.203,the datum entry of record,2.45,2.6,<observed max>,<max+0.1>` and the distribution summary goes in the record.

**SWEEP-A : the g3_doc leg-A sweep:**

```bash
python3 -u evaluate_triadic_v33.py --threshold-sweep --sweep-knobs g3,g3_doc --sweep-tasks gsm8k --sweep-limit 100 --fewshot 5 --loop-baselines triadic_t2_t2-gsm-full-a1.json --tag a1-g3doc-raw 2>&1 | tee a1_g3doc_raw_console.log
```

**SWEEP-B : the g3_doc leg-B sweep:**

```bash
python3 -u evaluate_triadic_v33.py --threshold-sweep --sweep-knobs g3,g3_doc --sweep-tasks gsm8k --sweep-limit 100 --fewshot 5 --loop-baselines triadic_t2_t2-gsm-chat100-a1.json --loop-baselines-leg gsm8k-chat --tag a1-g3doc-chat 2>&1 | tee a1_g3doc_chat_console.log
```

(Plus the CAL-B extension flag if it fired.)

## 5. Deliverables and time budget

Upload for offline adjudication: both baselines exports, both reference-sweep exports, both g3_doc sweep exports, the CAL-B output, and the tee'd consoles (corroboration). Honest time budget: RB-1 ~0.5 h + RB-2 (a) ~4 h or (b) ~0.3 h + RB-3 ~1.6 h + RB-4 ~1.6 h + SWEEP-A ~2-3 h + SWEEP-B ~2-3 h ≈ **8-11 h with the full-leg pick; ~5-7 h with the slice** (co-sweep pass mechanics carry honest uncertainty; the host may split the sequence across a day/overnight : the basis holds through reboots per RG-0, since the environment is stable-with-shift and the W1 joins adjudicate integrity).

## 6. Explicitly NOT in scope

No threshold moves of any kind (the datum constant of the program unmoved in every branch, the datum form/R-6). No loosening of any acceptance criterion (R-0-R-6 stand as written). No new actuator (one actuator under test : g3_doc; the legacy g3 knob is the untouched regression control). No wiring (an R-1 PASS requires its own the datum-validation pre-registration before anything wires). No drift-cause hunting (the cause is unnamed, recorded honestly, and gates nothing under the re-baseline; a future discriminating rung against what remains exists only if the cause question becomes load-bearing, and it must be pre-registered before it runs). No re-derivation of any number that exists in an uploaded artifact.
