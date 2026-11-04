# Probe flip facts: why the browser auto-align probe is non-deterministic on the same 4 Belcourt sheets

Read-only research. Repo: `/Users/markschwab/Documents/Pdf_editor`, branch `feat/site-sheet-phase0` @ `e26b486`.

Symptom: repeated browser runs of the "Add & auto-align" feasibility probe over the
same 4-sheet Belcourt set produce different verdicts (`offer 2 sheets` / `unavailable
168 ft` / `unavailable 59 ft`), while `npx vite-node scripts/stitch-eval.mjs` over the
same set is bit-identical run to run.

---

## 1. The 20s OCR job timeout, and how callers treat a timed-out band

**Where the timeout lives and fires**
- `src/features/stitch/autostitch/ocrService.ts:54` — `OCR_JOB_TIMEOUT_MS = 20_000`,
  the per-job budget measured from **dispatch** (not queueing).
- `src/features/stitch/autostitch/ocrPool.ts:198-215` (`dispatch`) — the `setTimeout`
  that fires `onTimeout?.()`, `settle(job, OCR_NO_RESULT)`, and **retires only the
  worker that hung** (`retire(worker)`), leaving siblings and the rest of the queue
  running. `ocrService.ts:95` logs `console.warn("[ocrService] recognize job timed
  out — retiring that worker")` on that path.
- `src/features/stitch/autostitch/ocrService.ts:178-236` (`recognize`) — when the pool
  answers `OCR_NO_RESULT` and the call was **not** an abort, it calls
  `opts?.onNoResult?.()` (`ocrService.ts:222`) and still returns `[]` — "the return
  type stays `OcrWord[]` … the hook exists because `autoStitch` needs to tell the two
  apart."
- `src/features/stitch/autostitch/stitchProbe.worker.ts:44-53` — a **second**,
  independent timeout on the worker→main-thread RPC itself: `OCR_TIMEOUT_MS = 25_000`
  (`stitchProbe.worker.ts:53`), started at **POST time**, not dispatch. The comment
  there is explicit that the two clocks are not synchronized ("a read queued behind
  two others can dispatch 5s or more after it was posted … so reaching the backstop
  means one of two things, a lost reply or a job whose budget expired while it
  waited, and it cannot tell them apart; both are reported as NON-ANSWERS").

**Retry-only sub-clip split (edge bands, via `readPageOcr`)**
- `src/features/stitch/autostitch/autoStitch.ts:383-386` — `BandRead.noResult[k]` is
  set per rotation when that read was a non-answer.
- `src/features/stitch/autostitch/autoStitch.ts:564-580` — "THE RETRY, and it is
  deliberately hard to earn." `const allLost = r.rots.every((_, k) => r.noResult[k])`
  (line 579); only when **every** rotation of a band was lost does
  `splitBand(r.band)` fire and `retryBandAsSubClips` re-read it as overlapping
  sub-clips (`autoStitch.ts:521-547`, `ocrBands.ts:88-145`). A band where even one
  rotation answered — including an empty `[]` answer — is **never** retried; that
  whole-raster read (even if wrong) is trusted over a cut one.
- `autoStitch.ts:601-621` — the rotation-vote tally (`rotMass`) that later locks
  `sideTextRot` only counts a band's score if `whole` is true: **not retried** ⇒ votes
  only if *neither* rotation was a non-answer (line 619); **retried** ⇒ votes only if
  every sub-clip of every rotation answered (line 617-618). A single timed-out
  rotation on one run — surviving on the next — silently removes that band's entire
  vote from the rotation lock.

**"RPC backstop = non-answer"**
- `stitchProbe.worker.ts:81-86` — `ocrViaMain`'s `finish([], true)` on backstop
  timeout is explicitly documented as reported as a non-answer either way (lost reply
  or expired budget), consistent with §1's `onNoResult` contract.

**`SIDE_ROT_LOCK_MARGIN` / `SIDE_ROT_LOCK_MIN_MASS` rotation lock**
- `autoStitch.ts:426-427` — `SIDE_ROT_LOCK_MIN_MASS = 60`, `SIDE_ROT_LOCK_MARGIN = 2`.
- `autoStitch.ts:430-436` (`lockSideTextRot`) — the winning rotation must have
  `hi >= 60` mass AND beat the loser by `>2x`, else the page locks to `undefined`
  ("both directions read: not a decision").
- This lock then **narrows** `searchReciprocal`'s vertical strip scan to one rotation
  instead of two (`autoStitch.ts:1157-1167`, comment: "the one narrowing in the scan
  that can change an ANSWER, and not only by missing a label"). Because the `rotMass`
  tally that decides the lock is itself sensitive to which bands got flagged
  non-answer this run (see previous bullet), **a timeout on one run but not another
  can flip `sideTextRot` from a real value to `undefined` or vice-versa**, which then
  changes which physical strip `searchReciprocal` matches — a different `dFt`/`along`
  anchor, not merely a missing one.

**The un-flagged gap — reciprocal strip scan and sheet-number band never route through `onNoResult`**
This is the part the code comments do not call out, and it is the most direct
mechanism from "one run times out, one doesn't" to "different verdict":
- `autoStitch.ts:1178-1179` and `autoStitch.ts:1208` (`searchReciprocal`'s
  `scanStrips` probes) call `ocr!(rotateRaw(image, rot))` / `ocr!(image)` with **no
  second argument at all** — no `onNoResult` callback is ever passed. A strip whose
  OCR job times out therefore returns the ordinary `[]` "no words here" with no
  distinguishing flag, and `scanStrips` (`autoStitch.ts:1104-1118`) simply moves on
  to the next strip in scan order. If that strip's real match times out on run A, the
  scan silently accepts a **different, later** strip's match (or none at all); on run
  B (no timeout) it correctly stops at the first one. This is exactly the
  "168 ft vs 59 ft" symptom shape — a different physical anchor picked between runs.
- `autoStitch.ts:504-506` — the title-block sheet-number read (`sheetNo`) is issued
  via `issue(renderBand(...).image)` with **no `onNoResult` mark either** — a timed-out
  sheet-number OCR silently becomes "no sheet number" (`parseSheetNumber` sees `[]`),
  which can misroute any `SEE SHEET n` reference resolved `byPrinted` on that page,
  again only on the run where the timeout happened to land.
- By contrast, `readPageOcr`'s edge-band pass (§1 above) is the *only* OCR path in
  `autoStitch.ts` that plumbs `onNoResult` through to the retry-as-sub-clips
  machinery. The reciprocal interior scan and the sheet-number cell — both of which
  feed directly into `seamRegister`, `alongAnchoredSeam`, and `worstAlongUncertaintyFt`
  — have no retry and no non-answer signal at all.

---

## 2. What `[probe]` prints today, and where per-band counters would go

- `src/features/stitch/useEarnedAutoAlign.ts:150-156`:
  ```
  console.info("[probe] %s: %d ms, %s OCR calls", settled, ms, ocrCalls == null ? "?" : String(ocrCalls));
  ```
  `settled` is one of `"offer"`, `"unavailable"`, `"aborted"`, `"error"` (call sites at
  `useEarnedAutoAlign.ts:183,193,206,319`); `ms` is wall-clock since the request was
  posted (`checkStartRef`, line 130/151); `ocrCalls` comes from `ProbeResult.ocrCalls`.
  **No per-band breakdown is printed** — no count of non-answers, retries, or which
  bands/pages hit the 20s wall.
- `ProbeResult` (`src/features/stitch/autostitch/stitchProbe.ts:30-53`) carries only
  `ocrCalls?: number` (line 52) — a single scalar counted in
  `stitchProbe.worker.ts:57,67` (`ocrCallCount`, incremented once per RPC in
  `ocrViaMain`). There is **no field** for `noResult` count, retry count, or timeout
  count anywhere in `ProbeResult`/`ProbeMessage`.
- The only place a `noResult`/timeout is observable today is a transient
  `console.warn` — `ocrService.ts:95` ("recognize job timed out — retiring that
  worker") or `stitchProbe.worker.ts`'s implicit backstop (no log at all on that
  path) — neither of which is aggregated or surfaced in the probe result the UI
  reasons about.
- To add real counters: thread a `{noResultCount, retriedBandCount, timedOutBandCount}`
  struct out of `readPageOcr` (`autoStitch.ts:466-630`, which already tracks
  `r.noResult[k]` per band/rotation and `allLost`/`subs.length>1` per retry) and out
  of `searchReciprocal`'s two `scanStrips` call sites (`autoStitch.ts:1170,1204`) —
  neither currently keeps any tally — up through `AutoStitchResult`
  (`autoStitch.ts:74-91`) into `toProbeResult` (`stitchProbe.ts:65-82`) and print it
  in the `[probe]` line.

---

## 3. OCR result caching between runs

- **Browser**: none. `ensurePool()` (`ocrService.ts:87-99`) memoizes only the live
  worker pool object, not results; every `recognize()` call always dispatches to
  tesseract. `useEarnedAutoAlign.ts` calls `shutdownOcr()` after every settle
  (`182, 223, 259, 331, 413`) — the pool itself is torn down and rebuilt from scratch
  on the next check, so nothing at all persists between two consecutive probe runs in
  the same browser session, let alone across page loads. Grepped the whole
  `src/features/stitch/` tree for `ocrCache`, `indexedDB`, `localStorage` — no hits.
- **Node harness**: `scripts/stitch-eval.mjs:74-152` — a persistent, content-addressed
  disk cache (`scratch-diag/ocr-cache.json`, keyed by `hashImage()` = sha1 of
  width+height+raw RGBA bytes, `mjs:90-95`). A second/third run of `stitch-eval.mjs`
  over the same PDF **skips tesseract entirely** for every previously-seen raster
  (`ocrHits++`, `mjs:137`) — that alone makes repeat harness runs bit-identical,
  independent of whether tesseract itself is deterministic. `STITCH_EVAL_NO_OCR_CACHE=1`
  (`mjs:84`) disables read+write for "a cold, cache-free timing run" but the comment at
  `mjs:141-145` states plainly: *"This machine has never actually produced [a
  timeout]: the harness's tesseract finishes a 7200 px band well inside the 20 s
  budget where the browser build does not, which is why the corpus cannot exercise
  the retry and must come out bit-identical."* So even cache-free, the harness is
  stable because its tesseract build/environment never blows the 20s budget — not
  because of any equivalence with the browser's runtime pressure.
- Net: the harness's stability comes from **two independent** guarantees the browser
  has neither of — a persistent hit-cache, and a runtime fast/isolated enough that the
  20s timeout is never observed to fire. The browser has no cache and (per Belcourt
  evidence, `ocrBands.ts:64-69`) does observe the timeout.

---

## 4. The verdict logic — `worstResid`, `offer` vs `unavailable`

- `worstResidFt` — the worst **cross-seam** residual, computed once per solve at
  `src/features/stitch/autostitch/stitchCore.ts:1788-1791`: for every placed pair
  with `weight>0` in the main connected component, `claim = perp && !token ?
  perpResid : full` (the axis-restricted residual from `residualAxis`), and
  `worst = max(claim)`. This is purely a function of the solved pair geometry — but
  the *pairs* and their weights are seeded by whatever labels OCR actually recovered
  this run (`readPageOcr`, `searchReciprocal`), so a different OCR outcome changes
  which pairs exist and what they claim, which changes `worst`.
- Per-seam classification (`verified` / `plausible` / `suspect`) —
  `stitchCore.ts:1815-2003`. Key gates: independent post-solve stroke coincidence
  check (`perpDeltaFt` vs `coincideTol`, lines 1836-1902), along-axis decisiveness
  (`alongDecisiveStrict`, lines 1915-1919, driven by `marginRatio` from OCR-derived
  vote counts), and the final `if/else` chain at `1962-1988` where **"suspect wins
  (conservative)"**.
- Overall `AlignmentVerdict` (`verified`/`partial`/`unverified`) —
  `stitchCore.ts:2007-2013`: `verified` iff every seam verified; `partial` iff
  `≥50%` verified **and zero suspect**; else `unverified`.
- Along-axis anchoring / `worstAlongUncertaintyFt` — `stitchCore.ts:2016-2093`. Seams
  that do **not** independently fix the along axis push an entry into `alongSpreads`
  (`1929-1943`); `worstAlongUncertaintyFt` is then the widest of the measured vote
  spread (`"vote"`/`"sweep"`) or, failing that, a geometric last-resort sheet-extent
  bound (`"bound"`, `2073-2083`) — this is almost certainly where "168 ft" / "59 ft"
  come from (two different un-anchored seams' bound/vote figures on two different
  runs, because a different set of seams ended up along-anchored each time).
- `offer` vs `unavailable` — `src/features/stitch/autostitch/feasibility.ts`:
  - `deriveFeasibility` (`feasibility.ts:81-144`) computes `geomFitOk`
    (`geomRatio >= 0.5 && worstResidFt <= 5`, line 99) and `alongOk`
    (`alongInSelection >= 2 && alongRatio >= 0.5`, line 109).
  - `autoAlignGate` (`feasibility.ts:183-210`) is the strict "the button's existence
    IS the claim" gate: offered **only if** method is `geometric`, `deriveFeasibility`
    doesn't say `unstitchable`, verdict is `verified` or `partial` (line 186),
    `alongAnchored` was reported at all, **zero** suspect seams (line 192), and
    `alignedInSelection >= 2`. `useEarnedAutoAlign.ts:197-206` calls this directly on
    every probe reply and sets `status` to `"offer"`/`"unavailable"` from its result.
  - `alongUncertainReason` (`feasibility.ts:24-35`) is the "sheets can be lined up …
    they may slide up to N ft" copy, driven by `worstAlongUncertaintyFt`/`Source`.
  - Net causal chain for the observed flapping: **different OCR labels this run ⇒
    different seam pairs/weights ⇒ different `worstResidFt`, different per-seam
    status (verified/suspect), different `alongAnchored` set and
    `worstAlongUncertaintyFt` ⇒ `autoAlignGate` flips between `{offered:true,
    sheets:2}` and `{offered:false, reason:"unverified", detail: "…may slide up to
    168/59 ft"}`.**

---

## 5. Tesseract worker settings

- **PSM**: identical in both environments — `PSM.SPARSE_TEXT`
  (`ocrService.ts:77`, `stitch-eval.mjs:123`). Not a divergence source.
- **Whitelist**: none set anywhere (`grep` for `tessedit_char`/`whitelist` across
  `src/features/stitch` and `stitch-eval.mjs` — no hits). Not a divergence source.
- **Image scale/DPI per band**: fixed constants, not runtime-dependent —
  `renderBand` default `dpi = 200` (`bandRender.ts:9-10`), used for edge bands and
  the sheet-number band; `searchReciprocal`'s interior strip scan explicitly passes
  `150` dpi (`autoStitch.ts:1174,1207`). Same in both harness and browser (both call
  the same `renderBand`). Not itself a source of run-to-run variance, though it *is*
  why a 36" side band is ~860×7200 px and blows the 20s budget in the browser at all
  (`ocrBands.ts:64-69`).
- **`hardwareConcurrency`-dependent POOL_SIZE**: `defaultOcrPoolSize()`
  (`ocrPool.ts:43-46`) = `clamp(navigator.hardwareConcurrency - 1, 2, 3)`. Used both
  by `ocrService.ts:90` (the real tesseract pool) and, independently, inside
  `autoStitch.ts:708` (`OCR_CHUNK = opts.ocrConcurrency ?? defaultOcrPoolSize()`) —
  the worker never passes `ocrConcurrency` (`stitchProbe.worker.ts:117-124`), so both
  numbers are derived separately but from the same `navigator.hardwareConcurrency`
  and should agree on one machine. The **Node harness pins `OCR_POOL_SIZE = 3`**
  (`stitch-eval.mjs:96`) and passes it explicitly as `ocrConcurrency`
  (`stitch-eval.mjs:264`), so harness chunking is always 3-wide regardless of the CI
  machine's core count — another way harness behavior is pinned while the browser's
  is whatever the user's machine reports.
- **Chunk ordering "first hit" logic**: `scanStrips` (`autoStitch.ts:1104-1118`)
  issues `OCR_CHUNK`-wide chunks via `Promise.allSettled`, but walks results **by
  index within the chunk**, and only issues the next chunk if none hit — the comment
  at `autoStitch.ts:1083-1088` argues this returns the same globally-lowest-index hit
  as the old serial loop regardless of chunk width, "it just overshoots by at most
  `OCR_CHUNK - 1` strips." That argument holds only if every strip in a chunk
  actually answers (hit or clean miss). It does **not** hold once a strip's OCR job
  times out (§1's un-flagged gap) — a timed-out low-index strip is indistinguishable
  from a clean miss, so the scan accepts whatever the next surviving hit is, and
  which strip times out is a function of real-time contention, not chunk width per
  se. Chunk width does change how many jobs are in flight together (browser: 2-3
  from `hardwareConcurrency`; harness: fixed 3), which changes queueing pressure and
  therefore which jobs are more likely to sit near the 20s dispatch-to-completion
  edge — but the width itself is stable across repeated runs in one browser session.

---

## 6. Browser memory pressure / dynamic downscaling in `bandRender.ts`

- `src/features/stitch/autostitch/bandRender.ts` (27 lines total) — `renderBand`
  takes a fixed `dpi = 200` default and does no runtime/memory-based scaling
  whatsoever: no read of available memory, no adaptive downsample, no
  `hardwareConcurrency`/heap check. Grepped `bandRender.ts`, `autoStitch.ts`, and
  `ocrBands.ts` for `downscale|downsample|memory|budget` (excluding the OCR-job-
  timeout "budget" language) — no hits beyond the pixel-count budget in
  `ocrBands.ts:61-90` (`SPLIT_MAX_PX`/`SPLIT_TARGET_PX`), which is a **fixed** pixel
  threshold, not a function of runtime memory state.
- The only memory-pressure-aware design in this area is `ocrPool.ts:24-46`'s
  **pool-size cap** (2-3 workers, ~80-120 MB each, capped so "a fourth pushed a
  10-sheet probe to roughly 1.0 GB") — that bounds concurrent tesseract memory, not
  per-band raster resolution, and it is derived once per session from
  `hardwareConcurrency`, not from live memory pressure. **Conclusion: no evidence
  that `bandRender.ts` downscales under a runtime-state-dependent budget.** The
  20s-timeout nondeterminism is not a resolution/memory story; it is a wall-clock
  contention story (browser main thread doing paint/layout/GC/React work
  concurrently with tesseract's wasm decode, vs. the harness's headless, single-
  purpose Node process).

---

## Recommended minimal fix

The root cause is **not** any single flaky constant — it's that a browser-only,
timing-dependent event (a 20s OCR job timeout that the harness structurally never
sees) is silently treated as "this crop has no text" in two of the three places OCR
feeds the solver (`searchReciprocal`'s strip scan and the sheet-number band), and even
where it *is* flagged (`readPageOcr`'s edge bands), a partial loss can still vote or
still contribute a whole-band-but-wrong-rotation read. The fix is to make "timed out"
propagate as a distinct **unknown** state everywhere OCR feeds a decision, and never
let a probe reach a verdict while any band that mattered to that verdict is unknown:

1. **Close the two un-flagged gaps.** Pass a real `onNoResult` mark into
   `searchReciprocal`'s two `ocr!(...)` calls (`autoStitch.ts:1179,1208`) and into the
   sheet-number read (`autoStitch.ts:506`), exactly as `readPageOcr`'s edge bands
   already do (`autoStitch.ts:492-499`). At minimum, a strip whose read timed out
   must not be silently treated as "no reciprocal label here" — either retry that one
   strip once (mirroring `retryBandAsSubClips`) before moving on, or record it and
   refuse to return a "no reciprocal found" **negative** result (fall through to
   `oneSidedAnchor` only) if any strip along the way was a non-answer rather than a
   clean miss.
2. **Never let a probe answer with a mix of known and unknown evidence.** Thread a
   `hadNonAnswer: boolean` (or a count) out of `readPageOcr` and `searchReciprocal`
   up through `AutoStitchResult` → `ProbeResult`. In `useEarnedAutoAlign.ts`'s worker
   reply handler (`useEarnedAutoAlign.ts:174-207`), if the probe reports any
   non-answer that could have changed the verdict, **automatically re-issue one
   retry check** (same budget as `recheck`) before showing `offer`/`unavailable` to
   the user, rather than surfacing whatever the first, possibly-timed-out pass
   produced. This turns "20s hiccup flips the verdict" into "20s hiccup costs one
   extra ~few-second pass," which is the behavior Mark's rule ("if the system says it
   can auto-align I want it to work") already demands for the deterministic case.
3. **Surface the counters** (§2) in `[probe]` so a repeat of this exact symptom is
   diagnosable from the console alone instead of requiring source reading: extend
   `ProbeResult` with `noResultBands`/`retriedBands`/`timedOutStrips` and print them
   in `useEarnedAutoAlign.ts:155`.
4. Do **not** try to "fix" this by changing PSM, whitelist, or DPI — none of those
   differ between the harness and the browser today (§5), and changing DPI down
   would only trade the timeout problem for the measured accuracy regression noted
   in `ocrBands.ts:29-35` (widening/shrinking bands has already cost real alignments
   on this exact corpus).
