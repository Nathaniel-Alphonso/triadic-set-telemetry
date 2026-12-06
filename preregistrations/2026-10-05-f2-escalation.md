# F2 Pre-Registration : STEP F In-Instrument Escalation (v32.0.10 diag logit dump)

**Status: DRAFTED Oct 5 2026; STAMPED Oct 5 2026; pre-registered before build.** Approved of record Option A (F2, in-instrument escalation) after the config exoneration (decisions item 22; the chain-of-record act 8). Per house rule, the readings in §5 are BINDING once the run executes: they were written before any F2 dump exists. The instrument prints NO verdicts; adjudication is OFFLINE (§6). Stamps only on bankable numbers : the call of record, after adjudication.

## 1. What this is and why

The STEP D prime suspect (HFLM batched generate_until) is exonerated by configuration: the evaluate instrument hardcodes `batch_size="1"` at all three `simple_evaluate` call sites : no batched decode ever ran evaluate-side. The remaining un-probed evaluate-side decoder is the diag harness's own `diag_walk` loop (forward signature identical to T2's `telemetry_decode`; the divergence lives in the process environment / wrapper stack or deeper).

F2 walks the flip doc's captured ids **with `diag_walk` itself, inside the evaluate instrument's own process and stack**, exporting per-step top-2 logits in the probe v1 PATH-T schema, and joins them **offline** against the probe v1 dump's `path_t_run1` rows (in hand locally). Doc 5 = capture position 98, 749 ids; flip site = step-8 emission (row t=7), near-tie {2539, 400}, gap 0.25 (2 bf16 ulps); PATH-T reproduced the smoke's doc-5 walk exactly, so PATH-T is the reference chain (probe ≡ T2 ≡ model.generate) and the evaluate diag environment is the historical odd one out.

## 2. Scope guarantees (binding)

- **READ-ONLY.** `theta=inf` arming in the armed phase (the g3 hook records, never exits). The g3 knob is untouched; no sweep/capture/trace code path is modified.
- **No thetas touched.** the datum constant of the program stays unmoved in every branch, as always.
- **Unarmed paths bit-identical.** `diag_walk` gains an opt-in parameter (default off); all existing callers unchanged. Sweep, capture-only, and trace modes are not modified.
- **The prompt source is the sanctioned capture dump** (`triadic_captured_prompts_gsm-chat-cap100.jsonl`), ids passed directly (BPE non-injectivity: never decode-then-encode, never a template rebuild).
- **No verdicts from the instrument.** The mode dumps and exits; readings are adjudicated offline against this document.
- **Build validation never stamps.**

## 3. The patch (v32.0.9 → v32.0.10) : exact changes

**(a) Changelog header** : after item 10 (the v32.0.9 block), add:

```
#  11. v32.0.10 DIAG LOGIT DUMP (--logit-dump; runs and exits). The
#      F2 in-instrument escalation of the STEP F re-route (batch
#      shape exonerated by config). A READ-ONLY per-step top-2 logit
#      dump in the diag mode's walker: the captured ids walked by
#      diag_walk ITSELF in BOTH stacks (stock: no governor; armed:
#      theta=inf, records never exits), exporting PATH-T-schema rows
#      (argmax/logit1/id2/logit2/gap; t=0 = prefill last-token; a
#      stop-token read is recorded as a row but NOT walked -- the
#      probe v1 convention; fp32-cast reads of the SAME forwards)
#      plus walk ids and stamps. Adjudication is OFFLINE against the
#      probe dump's path_t_run1 rows (triadic_f2_join.py; readings
#      pre-registered in f2-preregistration.md). No verdicts printed;
#      no thetas touched; unarmed paths bit-identical.
```

**(b) Helper** (place just above `def diag_walk`):

```python
def _top2_row(lg, t):
    """v32.0.10 F2 dump: one PATH-T-schema top-2 row off a fp32-cast
    read of the SAME forward's logits (the probe v1
    rows_from_logits convention; bitwise-comparable Python floats).
    Read-only."""
    v, i = torch.topk(lg, 2)
    l0, l1 = float(v[0]), float(v[1])
    return {"t": t, "argmax": int(i[0]), "logit1": l0,
            "id2": int(i[1]), "logit2": l1, "gap": l0 - l1}
```

**(c) `diag_walk`** : signature becomes
`def diag_walk(mdl, tok, prompt, stop_ids, max_steps, prompt_ids=None, capture_logits=False):`

Append to the docstring: `v32.0.10: capture_logits=True additionally records PATH-T-schema top-2 rows (lrows; t=0 = the prefill last-token read; t=s = the read that emits token s+1; a stop-token read is recorded as a row but NOT walked, the probe convention). Default False: all existing callers bit-identical.`

Body (the only two touch points, mirroring the probe's row alignment exactly):

```python
    with torch.no_grad():
        out = mdl(input_ids=prompt_t, use_cache=True, output_hidden_states=True)
        prefill_pr = [layer_pr(out.hidden_states, l) for l in range(n_layers)]
        lrows = []
        if capture_logits:
            lrows.append(_top2_row(out.logits[0, -1].float(), 0))
        walk_ids, rows = [], []
        for _t in range(max_steps):
            emitted = int(out.logits[0, -1].argmax())
            if emitted in stop_ids:
                break
            walk_ids.append(emitted)
            tok_t = torch.tensor([[emitted]], dtype=torch.long,
                                 device=mdl.device)
            out = mdl(input_ids=tok_t, past_key_values=out.past_key_values,
                      use_cache=True, output_hidden_states=True)
            rows.append((len(walk_ids),
                         [layer_pr(out.hidden_states, l)
                          for l in range(n_layers)]))
            if capture_logits:
                lrows.append(_top2_row(out.logits[0, -1].float(),
                                       len(walk_ids)))
    return {"prompt_len": len(prompt_ids), "walk_ids": walk_ids,
            "prefill_pr": prefill_pr, "rows": rows,
            "lrows": lrows if capture_logits else None}
```

**(d) The mode function** (place after `run_capture_only`):

```python
def run_diag_logit_dump(lm_obj, tok, args, eos_id, governor):
    """v32.0.10: the F2 in-instrument escalation (READ-ONLY; runs and
    exits). Loads the SANCTIONED captured prompts, selects
    --logit-dump-docs capture positions, and walks each with
    diag_walk ITSELF (capture_logits=True) in BOTH stacks: STOCK (no
    governor injected) then ARMED (theta=inf: records, never exits;
    actuation counters exported as the contamination guard). Exports
    one JSON per phase with PATH-T-schema top-2 rows, bitwise-
    comparable offline against the probe v1 dump's path_t_run1.rows
    (triadic_f2_join.py). NO verdicts printed: adjudication is
    pre-registered (f2-preregistration.md) and OFFLINE. No thetas
    touched; no sweep/capture/trace path modified."""
    src = args.captured_prompts
    if not src:
        print("  --captured-prompts (the sanctioned capture dump) is")
        print("  REQUIRED with --logit-dump; exiting 2 (guard).")
        raise SystemExit(2)
    if not args.loop_baselines:
        print("  --loop-baselines is REQUIRED (the ARMED phase hook")
        print("  scores against the PR baselines even at theta=inf);")
        print("  the same export the diag runs used. Exiting 2 (guard).")
        raise SystemExit(2)
    bl_leg = (args.loop_baselines_leg or args.sweep_tasks.strip()).strip()
    pr_baselines = load_loop_pr_baselines(args.loop_baselines, bl_leg)
    if pr_baselines is None:
        print("  could not load PR baselines; exiting 2 (guard).")
        raise SystemExit(2)
    docs_by_pos = {}
    try:
        with open(src, "r") as f:
            for line in f:
                line = line.strip()
                if not line:
                    continue
                r = json.loads(line)
                docs_by_pos[int(r["doc_id"])] = r
    except Exception as e:
        print(f"  could not read captured prompts {src}: {e};")
        print("  exiting 2 (guard).")
        raise SystemExit(2)
    try:
        positions = [int(p) for p in
                     str(args.logit_dump_docs).split(",") if p.strip()]
    except ValueError:
        positions = []
    if not positions:
        print("  --logit-dump-docs must be a comma list of capture")
        print("  positions; exiting 2 (guard).")
        raise SystemExit(2)
    tag = args.tag or "f2"
    stop_ids = {int(eos_id), 128001, 128008}
    print(f"\n=== DIAG LOGIT DUMP (instrument v32.0.10) "
          f"(source={src}, docs={args.logit_dump_docs}, "
          f"steps={args.diag_steps}) ===")
    print("  READ-ONLY: theta=inf arming (armed phase); the g3 hook")
    print("  RECORDS, never exits. Adjudication is OFFLINE and")
    print("  pre-registered (f2-preregistration.md).")

    def phase(label, inject):
        counters = None
        if inject:
            governor.loop_pr_baselines = pr_baselines
            governor.loop_g3_theta = float("inf")   # records, never exits
            governor.loop_diag = True
            inject_triadic_governor(lm_obj, governor,
                                    tiers=("a", "b", "c", "d"))
        print(f"\n  {label} phase: walking {len(positions)} captured "
              f"doc(s), --diag-steps={args.diag_steps}")
        out_docs = []
        for pos in positions:
            d = docs_by_pos.get(pos)
            if d is None:
                print(f"  capture position {pos} not in the dump; skipped")
                continue
            w = diag_walk(lm_obj.model, tok, d["prompt_text"], stop_ids,
                          args.diag_steps, prompt_ids=d["prompt_ids"],
                          capture_logits=True)
            r7 = next((r for r in w["lrows"] if r["t"] == 7), None)
            line8 = (f" step-8 site (t=7): argmax={r7['argmax']} "
                     f"top2={{{r7['argmax']}, {r7['id2']}}} "
                     f"gap={r7['gap']!r}" if r7 else " step-8 site: n/a")
            print(f"  [{label}] pos {pos}: prompt_len={w['prompt_len']} "
                  f"walk_tokens={len(w['walk_ids'])} "
                  f"rows={len(w['lrows'])}{line8}")
            out_docs.append({"doc_id": pos,
                             "prompt_len": w["prompt_len"],
                             "walk_ids": w["walk_ids"],
                             "rows": w["lrows"]})
        if inject:
            counters = {
                "tier_a_clamp_steps": governor.tier_a_clamp_steps,
                "tier_a_fault_steps": governor.tier_a_fault_steps,
                "tier_d_severity_steps_sum": sum(
                    governor.tier_d_severity_steps),
                "tier_b_active_steps": governor.tier_b_active_steps,
                "exits": len(governor.exit_telemetry),
            }
            print(f"  [{label}] actuation counters: {counters}")
        path = f"triadic_diag_logitdump_{tag}_{label.lower()}.json"
        with open(path, "w") as f:
            json.dump({"instrument": "v32.0.10",
                       "mode": "diag-logit-dump", "phase": label.lower(),
                       "source": src, "positions": positions,
                       "diag_steps": args.diag_steps,
                       "theta_arming": "inf (records, never exits)",
                       "dtype": "bf16 model, fp32-cast top-2 reads",
                       "task": args.sweep_tasks.strip(),
                       "actuation_counters": counters,
                       "docs": out_docs}, f, indent=1)
        print(f"  Exported: {path}")

    phase("STOCK", inject=False)
    phase("ARMED", inject=True)
    print("=" * 78)
```

**(e) Dispatch** (after the capture-only block, before the loop-diagnostic block):

```python
    # v32.0.10: diag logit dump (F2 escalation; READ-ONLY; runs and exits).
    if args.logit_dump:
        run_diag_logit_dump(lm_obj, tok, args, eos_id, governor)
        raise SystemExit(0)
```

**(f) argparse additions** (next to the v32.0.9 args):

```python
    ap.add_argument("--logit-dump", action="store_true",
                    help="v32.0.10: F2 escalation -- read-only per-step "
                         "top-2 logit dump of captured docs walked by "
                         "diag_walk itself (stock + armed theta=inf); "
                         "runs and exits")
    ap.add_argument("--logit-dump-docs", default="98",
                    help="capture positions to walk (comma list; default "
                         "98 = doc 5, the 749-id flip doc)")
    ap.add_argument("--captured-prompts", default=None,
                    help="the sanctioned capture dump (e.g. "
                         "triadic_captured_prompts_gsm-chat-cap100.jsonl)")
```

## 4. Run protocol

Take the diag6 command line, keep every model/env flag identical, and swap the diag flags for the dump flags:

```
python3 -u evaluate_triadic_v32.py --logit-dump \
  --captured-prompts triadic_captured_prompts_gsm-chat-cap100.jsonl \
  --logit-dump-docs 98 --diag-steps 40 \
  --loop-baselines <the same T2 export the diag runs used> \
  [--loop-baselines-leg <leg, as in diag6>] \
  <the same model/env flags as diag6> \
  2>&1 | tee f2_logitdump_console.log
```

- `--diag-steps 40` matches the probe pair stage's 40-row bound; the step-8 site (t=7) is well inside range.
- Memory: single 749-id doc : ~2.5 GB model + ~0.26 GB eager prefill transient ≈ **~3 GB peak**. Standard pre-run check (Memory Pressure graph + Swap used, not the per-process list) before launch; no leaked-worker risk from this instrument (checking for stale probe/loky workers first is harmless: `pkill -9 -f triadic_logit_probe; pkill -9 -f loky` as separate commands, then verify free RAM).
- Deliverables back: **both** dump JSONs (`..._stock.json`, `..._armed.json`) + the tee'd console log.

## 5. Pre-registered readings (binding, decided before build)

Join target: probe v1 dump `path_t_run1` (`rows` + `emitted`), doc 5 / capture pos 98. All comparisons bitwise on Python floats (bf16-exact; both sides use the fp32-cast top-2 read). Row convention identical on both sides: row `t` = the read that emits token `t+1`; `t=0` = prefill last-token.

- **R0 : join-invalid guard (no reading fires):** the diag dump's `prompt_len` ≠ 749, the capture position is not the flip doc, or the probe dump lacks `path_t_run1` rows → the join is **VOID**; re-key and re-run. No adjudication from a bad join.
- **R1 : ALL-ROWS MATCH (stock and armed):** every row t (0..N) bitwise-equal to PATH-T (argmax, id2, logit1, logit2) and `walk_ids` identical. **Reading: the divergence surface is CROSS-PROCESS STATE.** The evaluate environment as loaded today (both stacks) reproduces the reference chain exactly on identical ids : the historical 3/8 diag-walk divergences were a property of process/session state (or historical instrument versions), not of the wrapper code. Next rung: the cross-process ladder (the T2 instrument would need the same read-only dump for the same ids; spec on request). The chat-map banking tolerance re-adjudicates with this fact in hand.
- **R2 : VALUE-LEVEL MISMATCH, WALK INTACT:** `walk_ids` identical to PATH-T at every step, but some logit1/logit2/id2 differ. **Reading: logit-level divergence INSIDE the evaluate environment → surface = wrapper stack.** The bisect splits pre-declared on the phase pattern: (a) stock matches PATH-T, armed mismatches → **governor hooks** are the surface; (b) stock and armed mismatch identically → **the eager-registry wrapper** (present in all loads of this instrument) → wrapper-off rung (one dump run with the eager registration disabled; spec on request).
- **R3 : WALK-LEVEL DIVERGENCE:** the argmax chain diverges from PATH-T at some step (`walk_ids` differ). **Reading: hard divergence inside the evaluate environment → surface = wrapper stack, direct walk evidence.** Record: first divergence step, both rows at that step (top-2 + gap), and the near-tie check against the smoke step-8 site ({2539, 400}, gap 0.25) : whether the divergence sits on a measured near-tie or on a confident argmax (a confident-argmax flip would be a stronger wrapper-stack datum than any near-tie flip).
- **Step-8 site check (rides every reading):** row t=7 of each phase is printed live by the instrument; the join records it against PATH-T's t=7 in every verdict.
- **Contamination guard (armed phase):** if the armed dump's `actuation_counters` are nonzero, the armed rows are **VOID as evidence** (the stack ACTED on the walk : direct evidence, the diag-era precedent); R1-R3 adjudicate on the **stock** dump, and the contamination is recorded as its own finding. the datum=inf arming is expected to keep them zero; nonzero would itself be new evidence about the armed stack under diag conditions.

F1 remains mooted (no reading can fire: batch shape is dead by config). F3 (nondeterminism) remains the contingency branch: if a re-run of the same dump on the same machine does not reproduce its own rows bitwise, F3 fires and the adjudication re-opens.

## 6. Offline join : `triadic_f2_join.py` (in this folder, verbatim)

Pure stdlib, no torch, no model: reads the probe dump + one or both diag dumps, compares pairwise, prints the R0-R3 verdict with first-mismatch detail and the step-8 site, exit code 0 (adjudication recorded, not pass/fail). It is NOT an instrument and carries no version stamp.

## 7. Disposition routing

- **R1** → cross-process rung (T2-side dump spec next); chat-map tolerance re-adjudicated with the match fact in evidence; STEP E (100-doc chat leg, record chat MAP, g3 re-sweep MAP-side, the datum unmoved) proceeds only after that re-adjudication.
- **R2/R3** → bisect rung, split per §5 (hooks vs eager-registry wrapper; wrapper-off dump run on request); STEP E stays gated until the surface is named or bounded.
- **R0 / contamination-void** → fix the join input or adjudicate on stock; no partial readings.
- Stamps: only bankable numbers, call of record, after adjudication. This pre-registration itself never stamps.
