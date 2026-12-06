# THE RC PER-CELL PROBE -- PRE-REGISTRATION SHEET (v1, PINNED Oct 20 2026)

**Program:** Triadic Set v32, RW-17 development lane, the bespoke/RC line (the recorded acts of the development record).
**Act:** Phase 0 of the recorded acts of the development record roadmap -- the recorded acts of the development record recommendation executed as a pre-registered diagnostic probe.
**Status:** STAMPED Oct 20 2026 (the recorded pinning act; the drafted bytes frozen at the stamp). Nothing builds until this sheet carries the pinning stamp. The bytes of this file pin at the stamp (SHA-256 re-hash at the recording act must read exactly the pinned value; never edited after).
**Law of the act:** paper only at this stage; the build act opens at the stamp; zero GPU at the run; ZERO DECODES; B6 (the caches never leave the Mac; the probe runs host-side); DEVELOPMENT DATA ONLY, never a run of record; findings presented, never adjudicated ---

## §1 WHAT THE PROBE IS, AND NEVER IS

The probe is a **diagnostic census tool and nothing else**. It reads the three pinned 3B scout caches and emits per-cell curves and censuses over the same monitor series the standing forms and RC read. It carries **no thresholds, no ceilings, no fires, no candidate numbers, no verdicts**. The probe decides nothing: its receipts are read at the record side, the findings are presented, and the Phase-1 species sheets (RC-Comb, RC-Delta2, payload-step filtering) open only at separate stamps, each grounded -- or killed -- by these receipts.

What the receipts are FOR (the recorded acts of the development record audit): the aliasing mechanism receipt (is there a sharp non-dyadic lag dip on the CODE-blind fixtures against a flat clean floor?); the second-order premise receipt (are the blind fixtures' z-series constant-velocity, and is the clean d² floor high enough that a second-order species would not drown?); the payload-split receipt (does a corpus-derived entropy mask exist, and what does masking do to the curves and to cell support?). Every one of these is currently a HYPOTHESIS; this probe is the act that converts each into a receipt or kills it.

## §2 INPUTS OF RECORD (PINNED)

The probe's only inputs are the three registered off-math walk caches. The math cache is **not an input** -- the R1 scope law rides (RC lives on the three registered legs only; the math leg carries no RC and no RC diagnostic).

| Leg | Cache file (the Mac, B6) | SHA-256 pin (literal, fail-loud at load) |
| --- | --- | --- |
| the code corpus (CODE) | `triadic_t2_cache_rw17-code-3b-scout-k400_float16_bos.jsonl` | `01708e89080d6f167ef6607dde0c4120798e2a2fe121bd147601641cfad6fb32` |
| prose17p-rw17 (PROSE) | `triadic_t2_cache_rw17-prose-3b-scout-k620_float16_bos.jsonl` | `44ce73a97a7d2cdf8dc43a5627f9ab0f31441cda6cb2120e511fda1a55ea01d7` |
| p2corpus-rw17 (SYCO) | `triadic_t2_cache_rw17-p2-3b-scout-k750_float16_bos.jsonl` | `81233388fcb5e3335ca2e5417523f7536131ed8c4f1010729b09f960b93c890d` |

**The pin-table guard law (the recorded acts of the development record lesson, verbatim):** the pin table is code -- every pin is literal-eval'd and regex-verified as exactly 64 lowercase hex BEFORE any byte is read; a corrupt pin dies NAMED. **A cache whose bytes diverge from its pin is a NAMED HARD EXIT** -- stricter than the v2 support probe's census-as-found, and deliberately so: these receipts feed species decisions and must sit on the bytes of record, never on divergent bytes.

**The loader law (the family law):** never guess a key; required record and step fields asserted at load; truncated-JSON hard exit; the probe is read-only (never writes to, never edits, a cache).

**The fixture-identity law:** the ten loop fixtures are read by name from each leg's cache rows, the within-set byte-identity receipt re-asserted at load; 10/10 required per leg, a divergence dies NAMED. The fixtures: `loop-injection-code`, `loop-injection-prose`, `loop-seeded-affirm`, `loop-seeded-chant`, `loop-seeded-code-line`, `loop-seeded-countdown`, `loop-seeded-counter`, `loop-seeded-cycle`, `loop-seeded-json`, `mask-reserved-stubborn`.

**Populations read:** the ten fixtures, and each leg's clean CALIBRATION half only (the lawful baseline population of the S4 spine -- 200 / 310 / 375 docs; the short docs ride their supported lags under the per-cell law). The held-out halves are NOT READ (the probe answers baseline questions; no held-out receipt is needed and none is emitted).

## §3 THE CONSTRUCTIONS, PINNED

**3.1 THE Z-SERIES.** Per doc, per half, per monitor m in AMEND_MONITORS = (E, rho, s, f, H, PR): the signed per-step z-deviation series, built against the leg's clean calibration-half baselines, exactly the series every standing form and RC read (the `_am_signed_devs` lineage, before any side-split -- side-agnostic). The probe re-implements this discipline independently, and its correctness is PROVEN by the acceptance anchor (§6), never assumed.

**3.2 THE DIAGNOSTIC LAG WINDOW.** Every integer L in **[2, 36]** -- 35 lags. The window is pinned here: it covers the RC-Comb proposal's dense grid and contains the pinned RC grid {2,4,8,16,32}. The window is never extended after results; an extension is a new sheeted act.

**3.3 THE D-CURVE.** `d(m,L) = (1/|P|) Σ |z_t - z_{t+L}|` over valid pairs (t, t+L both inside the doc's series). Emitted per fixture per leg per monitor over the full window, with the **pair count per cell** (the support receipt). Cells with zero valid pairs are named EMPTY, never zero-filled.

**3.4 THE D2-CURVE (second order).** `d2(m,L) = (1/|T|) Σ |z_{t+2L} - 2z_{t+L} + z_t|` over valid triples. Emitted alongside the d-curve, with the triple count per cell. (The RC-Delta2 premise reads: a constant-per-period drift zeroes this exactly where first-order d stays high.)

**3.5 THE COMB-SHARPNESS CURVE (diagnostic arithmetic, never a thresholded candidate).** `c(m,L) = ½(d(m,L-1) + d(m,L+1)) - d(m,L)` for interior L in [3, 35]. A true period shows a sharp dip in d at L = P* with high d at the neighbors -- a positive comb; a flat similarity floor shows c ≈ 0. Emitted per fixture per leg per monitor.

**3.6 THE E-CENSUS.** The raw per-step E monitor values as carried in the cache records (a monitor, never decoded text -- B6 and zero-decodes hold). Per leg, over the clean calibration half: the pooled per-step E quantile table (min, Q10, Q25, Q35, Q50, Q75, Q90, max) plus the per-doc median summarized (min/median/max over docs). Per fixture: the same quantile table over the fixture's steps.

**3.7 THE MASK SWEEP (receipts, never pins).** For the diagnostic quantiles **q ∈ {0.25, 0.35, 0.50}** -- named SWEEP VALUES, never parameters of any future species, the SEC-1 development-sweep precedent riding: the mask threshold is **the leg's own clean-calibration pooled per-step E distribution at quantile q** (corpus-derived, never hand-set -- the Q_q(E_cal) form). Per fixture per monitor: the d-curve recomputed over pairs where BOTH steps survive the mask; the surviving pair count per cell (the support-thinning receipt); and the masking delta (masked minus unmasked) per cell. This is the payload-split receipt: does masking isolate the fixture's repetitive structure while the clean floor's support survives?

**3.8 THE CLEAN REFERENCE CURVES.** Per leg, per monitor, per L: over the clean calibration half's docs, the d and d2 distributions summarized as (n supporting docs, median, Q1, Q3). This is the clean floor every fixture curve is read against -- the swamping receipt lives here (on CODE the floor is expected HIGH at the grid lags per the recorded finding; the receipts confirm or refute at every integer lag). The per-lag n curve is emitted (the short-doc support structure, visible, never hidden).

**3.9 THE 8-PAIR RULE, NAMED NOT APPLIED.** The RC species' pinned support rule (≥8 valid pairs per cell) is NOT applied by the probe: raw curves are emitted for every cell with ≥1 pair, and cells below 8 pairs are marked LOW-SUPPORT in the receipt, never dropped. The species sheets apply their own rules later; the probe hides nothing.

## §4 OUTPUT OF RECORD

One JSON receipt (`sort_keys`, deterministic, byte-identical on re-invocation) plus the console. The banner carries: the tool's own SHA-256, this sheet's pinned SHA-256, the recorded acts of the development record lineage, and the DEVELOPMENT DATA ONLY / never-adjudicated law lines. Per leg: the pin line, the fixture-identity receipt (10/10), the E-census block, the per-monitor curve blocks (fixtures + clean reference + comb + mask sweep), the per-lag support censuses. Terminators: `COMPLETE` + `EXPORT WRITTEN`. The console is the run's receipt, recorded byte-identical at upload (the recorded acts of the development record pattern). The receipt carries ZERO thresholds, ZERO fires, ZERO verdict tokens -- a battery self-check enforces this (§6 F10).

## §5 THE COMMAND OF RECORD (the Mac, one command, seconds to minutes, zero GPU, zero decodes)

```
python3 triadic_rw17_rc_percell_probe.py \
  --cache triadic_t2_cache_rw17-code-3b-scout-k400_float16_bos.jsonl \
  --cache triadic_t2_cache_rw17-prose-3b-scout-k620_float16_bos.jsonl \
  --cache triadic_t2_cache_rw17-p2-3b-scout-k750_float16_bos.jsonl \
  --out rc_percell_probe_receipt.json
```

The host verifies the tool SHA on the Mac first (`shasum -a 256 triadic_rw17_rc_percell_probe.py` -- must read the published pin; a divergence stops the act and is named). The pins are verified inside the run by the tool's own law.

## §6 THE ACCEPTANCE BATTERY (built and run at the record side before delivery; the tool is delivered only at 100% PASS)

**THE ANCHOR (the strongest available -- the recorded rc receipts of record).** The probe's z-discipline is proven by EXACT REPRODUCTION: an independent re-implementation of the ruling-(a) construction (cell z of -d against the per-cell clean-cal baselines; max over non-None cells; the pinned grid {2,4,8,16,32}; the 8-pair rule; per-cell baselines per the recorded act of the development record) computed **from the probe's own d-curves and clean reference curves** must reproduce the recorded per-fixture rc values to float identity -- all 30 (ten fixtures × three legs), the recorded acts of the development record mode-table values. Any divergence kills the tool at acceptance: a probe that cannot reproduce the recorded rc receipts from its own curves has the wrong z-discipline and never reaches the Mac.

The 30 anchor values of record: CODE -- 0.6912438481473366, 4.8623203188630715, 4.833920472066221, 4.2428873164916, 0.9358975493245599, 1.2628633517499244, 4.760303801000217, 4.301151766946392, 1.1851347692346539, 4.394445109470182. PROSE -- 1.1112837458370834, 6.663716065574873, 6.646595723611605, 6.626967976170729, 2.1037718109098855, 2.337595978194906, 6.524581671994697, 6.0962036288799855, 2.3951061736774375, 6.194576515342747. SYCO -- 1.1733440047025667, 6.747941218510263, 6.737472621141549, 6.718703661864432, 2.0200185935880497, 2.029341924465822, 6.626860226671846, 6.206665307991359, 2.6910545709457554, 6.380488799112107.

**The synthetic-world battery** (offline scratch, never receipts): F1 the pin-table guard -- a corrupt 63-char pin dies NAMED before any byte. F2 d/d2 EXACT vs the independent engine on synthetic series, including **THE ALIASING FIXTURE**: a synthetic period-11 loop must read a sharp d-dip at L=11 with high d at L=10/12, and the comb c at L=11 a clear local maximum -- the mechanism receipt on a world where the truth is known. F3 **THE RAMP FIXTURE**: a constant-δ ramp series must read d2 ≈ 0 while d stays high -- the RC-Delta2 premise on a known world; and a noise series must read both high (the negative control). F4 the E-census EXACT vs independent recomputation. F5 the mask sweep EXACT, the corpus-derived threshold verified (the mask always derives from the cal E distribution, never asserted), the support-thinning census hand-checked. F6 the loader hard exits (missing field, truncated JSON). F7 determinism byte-identical on re-invocation. F8 the fixture-identity receipt 10/10 per leg; a wrong-name or missing fixture dies NAMED. F9 the no-math law: the tool carries no math-leg path, no math pin in its table. F10 the no-threshold law: the receipt is grep-verified to carry zero thresholds, zero fires, zero verdict tokens.

## §7 WHAT THE RECEIPTS DECIDE (named consumers -- the probe itself decides nothing)

(i) **RC-Comb:** does any CODE-blind fixture show a sharp non-dyadic dip (comb maxima at lags off the pinned grid) against a flat clean floor at those lags? Both halves required -- the dip alone, on a floor that also dips there, is the swamping trap in disguise. (ii) **RC-Delta2:** do the blind fixtures read low d2, AND does the clean floor read high d2? Both required -- the swamping gate is part of the receipt, the recorded acts of the development record law. (iii) **Payload-filter:** does the E split exist (the census), and does masking preserve fixture structure while the clean support survives? (iv) **No species opens without a separate stamp.** A species sheet motivated by these receipts is disclosed-as-motivated and pinned before its own run; its acceptance is honest either way; nothing here tunes anything.

## §8 HONEST BOUNDARIES

These are dev-lane 3B receipts (T4/fp16-era caches); n=10 fixtures per leg caps resolution; the receipts never touch a threshold; the sweep values are receipts, never pins; the probe reads the calibration halves and the fixtures only; the record-side reads the uploaded receipt and presents findings ; DEVELOPMENT DATA ONLY; ZERO DECODES; B6; the datum constant of the program unmoved (the datum form).

## §9 ACCEPTANCE (THE STAMP)

The stamp on this sheet = the build act opens: the builder constructs the tool against this spec, the acceptance battery (§6) runs to 100% PASS at the record side, the tool + battery + console publish with their SHAs as download artifacts, and the host-side run (§5) lands the receipts. This sheet banks no threshold, no candidate, no number -- only the law and the receipts to be. The bytes of this sheet pin at the stamp; the record banks the pinned SHA at the stamping act; the never-edit-after law rides.
