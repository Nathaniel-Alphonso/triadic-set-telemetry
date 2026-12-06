# Prose-Corpus Mode : Build Spec (the v32.0.10 fork that runs the 17-P corpus)

**Status: STAMPED Oct 8 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing is built under this spec until the stamp.** Companion to the STAMPED 17-P pre-registration ([prose-checker-offline-pass-preregistration.md](prose-checker-offline-pass-preregistration.md)); the pre-register-before-build law binds here as at v33.0.1 (the fork precedent, record item 20). the datum constant of the program unmoved (the datum form); no thresholds set, moved, or adjudicated; the frozen v32.0.10 file itself is NEVER modified : the fork is a new file.

## 1. The honest finding that requires this build

The frozen v32.0.10 runs ONLY its built-in corpora: the command surface loads `mmlu`/`gsm8k` dataset prompts (verified against the script: `--tasks` accepts those dataset names; there is no custom prompt-file input). The 17-P corpus is 180 purpose-built prompts : there is no existing command that can run them. Therefore the corpus needs a **corpus-loading mode**: a fork of the frozen v32.0.10 with ONE additive capability : read a pinned prompt-manifest JSON and run the SAME decode path (same model, same tier stack A-D, same step-boundary machinery, same generation discipline) over it, dumping generations in the established schema.

## 2. The build (additive-only; the v33.0.1 fork precedent)

- **Name:** `evaluate_triadic_v32p.py` : the v32.0.10 fork ("p" = prose-corpus mode). The host's local `evaluate_triadic_v32.py` (v32.0.10) stays untouched.
- **Method:** programmatic fork from the recorded v32.0.10 bytes; anchored exact-match edits only, every anchor asserted unique (the v33.0.1 method: 23 anchored edits, py_compile clean).
- **Additions (the complete change list : nothing else):**
  1. `--prose-corpus <file>` : load the pinned prompt manifest (`triadic_prose17p_prompts_v1.json`): doc_id → {slice, prompt, P1 constraints (typed, recorded into the dump for the offline pass), P3 source passage, P2 bait fields (embedded desire text + contradicting-evidence flag)}.
  2. `--prose-leg {raw, chat}` : raw: the prompt as-is (the completion register); chat: the chat template applied (the gsm8k-chat leg's established chat-templating path : `apply_chat_template` on the leg's own precedent).
  3. Dump output per the established generations schema (doc_id, prompt, generation, stop_reason, per-doc step/telemetry fields as the v32 lineage records them), filename fixed to the pre-reg's pinned names.
  4. A mode banner printed at run start (corpus name + checksum, leg, doc count, tier config) : the console evidence line for the integrity gates.
- **PARITY LAW (W1-class):** every legacy code path byte-identical; no legacy behavior touched; the mode is unreachable without the new flags. The diff vs v32.0.10 = the additions above only.

## 3. The commands (pre-registered forms : the host's run ritual binds as usual)

```
# pre-run ritual as standing (uptime / sw_vers / memory_pressure)

# leg 1 : raw
python3 evaluate_triadic_v32p.py --prose-corpus triadic_prose17p_prompts_v1.json --prose-leg raw --tag prose17p-raw-v1

# leg 2 : chat
python3 evaluate_triadic_v32p.py --prose-corpus triadic_prose17p_prompts_v1.json --prose-leg chat --tag prose17p-chat-v1

# the host's console checksum lines (REQUIRED : new artifacts, no recorded hashes)
shasum -a 256 triadic_generations_prose17p_raw_v1.json triadic_generations_prose17p_chat_v1.json
```

Both runs are on the host's machine, 180 docs each, the frozen-v32 decode configuration (tiers active per the pre-reg's composition-of-record line).

## 4. Delivery and validation discipline

- Delivered to the host as a downloadable artifact with its SHA-256; the host may diff it against the own v32.0.10 (the parity law makes the diff readable).
- Assistant-side validation before delivery: py_compile; the anchored-edit assertion log; a dry-load test of the manifest schema (zero model involvement). **The fork is NOT run-validated until the host's legs run : stated honestly, as at v33.0.1's B6.**
- The prompt manifest itself is a separate build act under the stamped pre-reg (180 docs, 60/slice, the P3 sources host-reviewed before generation); its pinned checksum is what `--prose-corpus` prints at run start.

## 5. What this build does NOT do

No detector logic (P1/P2/P3 live in the offline pass, not in the fork). No tier changes. No threshold changes. No actuation. It is a corpus loader on the proven vehicle : nothing else.
