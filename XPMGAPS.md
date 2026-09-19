# §XPMGAPS — three MPC layer fields we drop and ConvertWithMoss reads (**1 and 2 IMPLEMENTED 2026-08-03**, branch `cwm_ketchup`)


Found by comparing our MPC support against `MPCModernDetector` after the
project-as-bank work ([§MPC3BANK](MPC3BANK)). None of the three blocks a conversion; each
silently loses fidelity. Listed most audible first.

> **Status after implementation:**
> 1. **`direction` — DONE.** Baked into the PCM, byte-exact against a reversed
>    real 330 612-frame sample and mirror-exact in the audio domain.
> 2. **Loop crossfade — DONE**, with the caveat below that the MPC's own frame
>    alignment is unverified. `loopFineTune` is *not* implemented: it warns.
> 3. **`ZonePlay` — warns, deliberately not reproduced.** But the claim below
>    that "EOS has no round-robin" was **half wrong** — see the correction in
>    section 3.
>
> **What is still assumption rather than measurement**, and the plan to settle
> it, is written up as **HW-1 … HW-5** in
> `docs/re_procedures/mpc3_xpm_params.md` ("Hardware confirmation plan").
> Byte-exactness proves we do what we *intended*; it does not prove the
> intention matches the MPC. HW-1 (is `direction` whole-region reversal, and
> does the amp envelope stay on the forward time axis?) is the one that
> actually matters — the other four are cheap or dormant.

### 1. `direction` — reverse playback (checklist C7)

**What:** the layer field `direction` (`0` = forward). [§MPC3XPM](MPC3XPM) already records
it in the slice-field table; nothing reads it. A reversed layer converts as
forward, which is not a subtle loss.

**Fix:** neither E4B nor KRZ has a per-zone reverse-playback flag, so the
conversion has to **reverse the PCM itself** at load time — the same shape as
the existing ping-pong handling, which bakes the reversed interior into the
sample rather than relying on a target-format flag (see the ping-pong note
earlier in this file). Reverse the frames after slicing and before looping, and
mirror the loop points about the new length: a loop `[a, b]` in a sample of
`n` frames becomes `[n-1-b, n-1-a]`.

**Watch for:** `SliceLoop = 2` (Reverse) and `3` (Alternating) are a *separate*
mechanism from `direction` and are still only inferred from the manual, never
seen in data ([§MPC3XPM](MPC3XPM)). Do not conflate them — a reversed *sample* and a
reverse *loop mode* are different things, and implementing one as the other
would be worse than dropping both.

**Implemented 2026-08-03** as `_apply_reverse()`, applied after slicing so the
reversal covers exactly the region the MPC would have played, with loop points
mirrored about the new length. Frames are reversed, not bytes — reversing bytes
would swap a stereo sample's channels and flip each sample's bytes into noise.

**Verified eight ways:**

1. Byte-exact unit tests: mono order, stereo channel pairing, loop mirroring
   `(2,5) → (4,7)`, and double-reverse identity on random stereo PCM.
2. **Byte-exact end to end on a real file** — a real 2.x keygroup program with
   `Direction` flipped on, giving a 330 612-frame stereo sample identical to
   its source read backwards.
3. **Byte-exact through the full `convert.py` → E4B → re-parse round trip**, so
   the writer preserves it too.
4. **Audio domain:** the RMS envelope mirrors to within 0.0000% of peak.
5. **Negative control:** the same sample's forward and reversed envelopes
   differ by 77% of peak, so the mirror test is meaningful rather than a
   symmetric-sample artefact.
6. **MPC 3 JSON path** separately: byte-exact reversal and correct loop
   mirroring from a synthesized `.xpm` (the real-file test above is the 2.x XML
   path, and the two reach `_apply_reverse` by different routes).
7. **Cache separation:** one program using the same WAV forward on one key and
   reversed on another yields two distinct samples, the second the reverse of
   the first — reverse and crossfade both bake into the PCM, so the cache key
   had to include them or the two would collide. Also confirmed deterministic
   across runs.
8. **KRZ path:** byte-exactness is impossible there because that path resamples
   (44.1 kHz → 24 kHz), so it was checked in the audio domain instead — the
   envelope mirrors to 0.008% of peak with 78% asymmetry.

**Composition with the crossfade** is also checked: crossfade-then-reverse
equals reverse-of-crossfaded, the loop mirrors, and the blended frames land at
the mirrored boundary (frames 31–35 become 4–8), i.e. still at the loop seam.

**Performance:** the obvious implementation — joining frames one at a time —
costs ~750 ms on a 5 MB stereo sample, long enough to notice on a bank full of
reversed layers. Reversing per channel with strided `array` slices instead
brings that to ~57 ms (13×; 52× for mono), with byte-exactness re-verified on
the real file afterwards.

**Corpus note:** `Direction = 1` occurs in 32 files, but *only in Drum and Clip
programs* — which are skipped by design. No keygroup program in the corpus uses
it, which is why test 2 above had to flip the flag on a real file rather than
find one.

### 2. Loop crossfade and `loopFineTune` (checklist B5)

**What:** `loopCrossfadeLength` (layer) and `SliceLoopCrossFadeLength`
(`sliceInfo`, `-1` = none), plus `loopFineTune`. All unread. A crossfaded MPC
loop converts as a hard splice and can click at the seam.

**Fix:** we already own a crossfade implementation — `--auto-loop` renders
seamless loops with a crossfade — so this is wiring an incoming length into
that machinery rather than writing new DSP. The MPC value is in **frames**;
CWM instead stores a *fraction of the loop length*, so do not copy their
number without converting.

**Open question:** whether the MPC crossfades symmetrically about the loop
point or backwards from it. That changes which frames get mixed, and it is
measurable on the bench rig now — a loop with a long crossfade, recorded and
compared against both renderings.

**Implemented 2026-08-03**, using the equal-power blend `processors/auto_loop.py`
already uses: the `xf` frames ending at `loop_end` are morphed into the `xf`
frames ending just before `loop_start`, so the wrap is continuous. Length is
clamped to the pre-roll and to a third of the loop. Verified byte-exact against
a hand-computed blend, with the region outside the blend proven untouched.

**CORRECTION 2026-08-04: it does run on real data.** This paragraph used to say
the opposite — that all 69 808 corpus layers carry `0` or `-1`, so the code
could never fire. That count was **MPC 3 JSON only**. MPC 2.x XML carries
`SliceLoopCrossFadeLength` as well, and across the MPC One backup **1 375
layers hold a positive value** (4, 7, 8, 9, 14, 65, 69, 70, 74, 77, 128 …); two
files in `Projects` bake a crossfade into 14 samples today.

So the frame alignment is not a dormant guess — it alters real conversions.
That promotes **HW-2** from "low priority, nothing affected either way" to the
live question on this branch, and real test material already exists rather than
needing to be built (`CAT10-Auto sampled.Keygroup.xpm`, crossfade 128).

`loopFineTune` is a separate matter and the `0`-everywhere claim still holds for
it: it is **not** implemented, it warns, because there is nothing to calibrate a
guess against.

### 3. `ZonePlay` / play logic

**What:** the per-instrument zone-selection mode — round-robin, random,
velocity-based. CWM maps it onto its `PlayLogic`. We ignore it, so a
round-robin keygroup collapses to one fixed choice and loses its variation.

**Values:** `0` = cycle (round-robin), `1` = velocity (the normal case),
`2` = random. Corpus distribution across MPC 2.x XML: 61 823 × `1`, 271 × `2`,
145 × `0` — so non-default zone play is rare but real, and it does occur in
keygroup programs (`Inst-Bass-F9 *.xpm` among others).

**CORRECTION (2026-08-03): "EOS has no round-robin" was half wrong.** The EOS
4.0 manual, *Realtime Window Controls* p. 320, documents **Crossfade Random**
as a modulation source *"specifically designed"* for when *"you may want to
randomly switch between several voices"*, and — unlike the other random sources
— it *"generates one random number for all voices that are assigned to the same
key"*. That is exactly `ZonePlay = 2`.

So the two modes are not alike:

| mode | EOS equivalent |
|------|----------------|
| `2` random | **yes** — Crossfade Random + realtime crossfade windows |
| `0` cycle | **no** — Crossfade Random is random, not sequential, and nothing in EOS advances through zones in order |

**Implemented:** a warning per mode per bank, naming which of the two it is and
whether EOS could express it. Nothing is silently lost, and the message points
at the right next step instead of implying the feature is impossible.

**Still to do (TODO.md):** mapping `ZonePlay = 2` onto Crossfade Random. That
is writer-side work — realtime crossfade windows plus a cord per voice — and
doing it unverified would risk changing what a preset does, so it wants a
hardware audition rather than a guess.

### Where we are ahead, for balance

Not everything went their way in that comparison: CWM cannot convert MPC **2.x
XML projects** at all (their `getProgramElement()` rejects any root that is not
`MPCVObject`, and a 2.x `.xpj` is a `<Project>`), their XML sample lookup is a
single `sampleName + ".WAV"` candidate with no subdirectory search or
case-insensitive fallback, they drop filter types 19–28 which we map, and their
cutoff and envelope curves are unmeasured — [§MPCCUTOFF](MPCCUTOFF) refuted theirs by 2–6×.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
