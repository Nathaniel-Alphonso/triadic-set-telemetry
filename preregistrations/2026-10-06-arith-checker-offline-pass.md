# Arithmetic Checker Offline Pass : Pre-Registration

**Status: DRAFTED Oct 6 2026; STAMPED Oct 6 2026 (run-authorized per its terms; artifact manifest confirmed by the host: the chat capture, the raw-leg generations, and the rejudged label files : the label files and full raw-leg generations remain host-local and are requested by name in the upload inventory before execution).** Drafting is not running; the pass executes per this document only. Zero model involvement: reads recorded artifacts only (saved generations and rejudged labels), runs as offline text analysis; does not load the model, does not touch the compute environment, and does not interact with the held g3_doc program, the drift adjudication (D2/D3), or any instrument. Per the export-contract clause, the pass's own export JSON is its record of authority; adjudication is offline; the instrument prints no verdicts beyond its own measurements. Stamps: the call of record only.

## 1. Purpose

The first measurement rung of the content-channel line (the arithmetic checker plus the answer-provenance detector). It produces the numbers every downstream draft cites:

- the extractor's **precision bound** (what any future wiring must clear before it may fire),
- the corpus's **slip rates** (whether recorded walks exercise the failure class the ladder targets),
- the **answer-provenance violation rate** (the gap-bridge census), and
- the content channel's **retroactive separation join** against the rejudged known-wrong / known-correct labels.

No actuation exists in this pass. No wiring is authorized by it. All readings are descriptive.

## 2. Inputs (artifact manifest, confirmed by the host at stamp)

Recorded local artifacts only : never re-derive a number that exists in a dumped artifact:

- the 100-doc chat capture generations and gold labels (`gsm-chat-cap100` line),
- the raw-leg corpus generations from the recorded full-leg exports/caches (`t2-gsm-full` line),
- the rejudged label files (per-document known-wrong / known-correct / lost),
- the exact file list appended to this manifest at stamp time : if any input cannot be satisfied from recorded files, the pass VOIDS; nothing is re-run to fill a gap.

**Exact file list (appended Oct 6 2026, the post-handoff session : closing the stamp-time gap; amended the same session by host-supplied correction):**

- `triadic_captured_prompts_gsm-chat-cap100.jsonl` : **RE-UPLOADED AND CENSUS-VERIFIED, AND THE MANIFEST EXPECTATION IS CORRECTED (Oct 7 2026; the recorded act of the development records 52-53): the capture carries PROMPTS ONLY (no generation text, no gold labels) : this line's stamp-time wording ("the chat capture generations + gold labels") was a defect of record, corrected by the file's own structure. The capture is the chat leg's prompt record; it is NOT the checker pass's chat-leg input.**
- `t2chat_gsm-chat100-a1_thin.jsonl` : **THE CHAT-LEG INPUT (stamped of record by execution, Oct 7 2026): the thin extraction from the RB-1 session cache `triadic_t2_cache_t2-gsm-chat100-a1_bfloat16_bos.jsonl` (same protocol as the raw leg; per record: key, leg, doc_id, stop_reason, n_gen_steps, n_content_steps, walk_ids verbatim, gen_text = the tokenizer's mechanical decode; tokenizer-only, zero model, zero GPU; the host ran the supplied paste-ready script himself and uploaded the output with its console). RECEIVED AND INTEGRITY-GATES ADJUDICATED PASS (Oct 7 2026): (i) SHA-256 `415e23ada0462caedfd2a492a815807a570ce6c7ec3dc5bfe5daf172e12c578b` : computed on the received file, EXACT-MATCH to the record's console line (host-side and upload-side checksums agree; RECORDED); (ii) record census: 110 = 100 gsm8k-chat + 10 loop-leg records, stop census 103 eos (100 chat + `loop-seeded-code-line` + the inert pair `loop-seeded-affirm`@11 / `loop-seeded-chant`@1, exactly the recorded convention) + 7 cap (the live loop fixtures) : reconciles with the RB-1 export's own census (item 50b); (iii) doc_id join to the RB-1 export `triadic_t2_t2-gsm-chat100-a1.json` per_doc (leg gsm8k-chat): zero mismatches on `stop_reason`/`n_gen_steps` over all 100 rows; bonus check: `walk_ids` length = `n_gen_steps` in all 110 records. Chat-leg labels: the RB-1 export's per_doc `label_correct` (100 docs: 32 correct / 68 incorrect), keyed by the cache's own dataset doc_id (the re-key convention of the RB-1 console; capture-position ids are NOT the join key). CHAT LEG EXECUTED ON THIS INPUT (Oct 7 2026; the recorded act of the development record 54).**
- `triadic_t2_t2-gsm-full.json` : **RECEIVED** (uploaded Oct 6 2026, post-handoff session; the original v32.1.6 full raw-leg export: baselines/separation/the datum tables + 1,319 per-doc rows with exact-match labels and doc scores). NOTE: carries labels and scores, NOT generation text : the raw-leg text rides the cache (next entry).
- `triadic_t2_cache_t2-gsm-full_bfloat16_bos.jsonl` : **AMENDED INPUT (host report, Oct 6 2026 post-handoff session): the cache is ~375 MB (a 600 KB-boundary split yields 625 parts) and its bulk : per-step monitor reads, commitment rows, base64 hidden states, per the instrument's own cache-write code : is NOT consumed by this pass. The raw-leg input is instead the THIN-EXTRACTED generations file `t2_gsm_full_generations_thin.jsonl`** (per record: key, leg, doc_id, stop_reason, n_gen_steps, n_content_steps, walk_ids verbatim, gen_text = the tokenizer's mechanical decode of the walk ids; tokenizer-only, zero model, zero GPU), **uploaded as split parts `t2gen_partaa.jsonl` ... `t2gen_partaj.jsonl` (received Oct 6-7 2026; the ten parts rejoin to 1,042,706 bytes). Integrity gates ALL ADJICATED PASS (Oct 7 2026): (i) rejoin SHA-256 `7d8fbb1d8406866ca2c84e1b30f446a58408791cb28201a81549466512e5dc4c` : host-CONFIRMED in-chat (matches the local `shasum -a 256 t2_gsm_full_generations_thin.jsonl`), the checksum is RECORDED; (ii) record count reconciles: 1,319 gsm8k rows (stop-reason census 1,246 fewshot-boundary / 59 eos / 14 cap : exactly the export's gsm8k rows) + 10 loop-leg records (8 live + 2 inert, the export's own `loop_population` block documents all 10: `loop-seeded-affirm` and `loop-seeded-chant` inert) = 1,329; (iii) doc_id join: zero mismatches on `stop_reason`/`n_gen_steps` over all 1,327 export rows; the only thin-side extras are the 2 documented inert fixtures; bonus check: `walk_ids` length = `n_gen_steps` in all 1,329 records.**
- ~~The gsm8k rejudged label file(s)~~ : **RETIRED BY host CORRECTION (in-chat, Oct 6 2026 post-handoff session): no gsm8k rejudged label files exist : rejudged labels are a HumanEval-only artifact class.** The gsm-side per-doc ground truth for M2/M3 joins and the M4 separation join is the exact-match `label_correct` labels: raw leg, inside the received export above; chat leg, inside the chat capture and the recorded chat map. (M2/M3/M4 readings consume these labels exactly as written : only the input's NAME is corrected, no measurement, threshold, or reading changes.)

The VOID rule stands as written: if any input above cannot be satisfied from recorded files, the pass VOIDS; nothing is re-run to fill a gap.

## 3. Measurements (pre-registered)

- **M1 : extraction precision.** Over all extracted candidate arithmetic statements: the fraction that parse to a well-formed (operands, operator, stated result) statement; false-parse census with worked examples. This number is the extractor's precision bound : at run time a false parse is a false fire, and false fires are accounted damage.
- **M2 : slip rate.** The fraction of well-formed statements whose stated result fails recomputation: per-document and corpus-level; slip-position distribution (early / late in the chain); joined with the rejudged labels (do documents containing slips finish wrong more often?).
- **M3 : answer-provenance violation rate.** The fraction of final answers that do not trace to any verified chain value (the gap-bridge census); joined with the rejudged labels (provenance-violating answers: wrong vs correct).
- **M4 : retroactive separation (the content channel's separation evidence).** Using the rejudged labels as ground truth, how well the checker's verdicts separate the known-wrong from the known-correct population on the recorded corpus : reported as a measurement against the 2σ separation standard. Context only: the checker's authority on its class is oracle-based and does not depend on this number; M4 describes corpus difficulty and coverage.

## 4. Guards and discipline

- Read-only on inputs; single export JSON output (the record of authority); console tee'd.
- No thresholds are set, moved, or adjudicated by this pass; the datum constant of the program and every recorded number remain untouched : this pass creates new numbers, it never adjudicates old ones.
- Pure text analysis; no model, no GPU, no environment dependence; no interaction with any held or in-flight program.

## 5. Pre-registered readings (descriptive; no governance consequence)

- **R-P1** : high extraction precision + measurable slip rate: the content line proceeds to fixture design; where the corpus is thin, slip fixtures are engineered.
- **R-P2** : high extraction precision + effectively zero slips on this corpus: the corpus alone cannot exercise the ladder; engineered slip fixtures become MANDATORY for the checker's rung. No conclusion about checker utility is drawn from a corpus that never slips.
- **R-P3** : low extraction precision: the extractor reworks before anything else; no wiring discussion proceeds on a parser that cannot read the corpus faithfully.
- **R-P4** : M4 separation below the standard: recorded as coverage context only; the checker's oracle authority on its class is unchanged (a recomputed slip verdict cannot be wrong by construction; the number describes the corpus, not the checker).

## 6. What this pass does NOT do

No actuation. No wiring. No trigger decisions. No g3_doc interaction. No environment involvement. No re-derivations. Nothing in this document sequences the restoration ladder; it feeds the drafts that do.
