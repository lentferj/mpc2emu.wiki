# §XPMXFADE — HW-2 answered: the MPC does not apply the loop crossfade (2026-08-04, measured)


**Result: our implementation was falsified, and the crossfade is no longer
baked in.** This is the negative result HW-2 existed to get, and it arrived
before the branch was merged.

### What was measured

`CAT10-Auto sampled.Keygroup.xpm` carries `SliceLoopCrossFadeLength = 128` on
seven samples. Its `-060 C1` sample was played on the MPC at **key 60, root
60** — native rate, no transposition, so a sample-accurate comparison is
possible — held for 12 s across several loop cycles and recorded through the
bench rig.

Three candidate renderings of the loop were built from the source WAV,
resampled to the 48 kHz capture rate and aligned by cross-correlation:

| candidate | residual RMS in the seam window |
|-----------|--------------------------------|
| **raw — no crossfade at all** | **0.02421** |
| symmetric about the loop point | 0.02812 |
| ours (blend ending at `loop_end`) | 0.03052 |

The two blended candidates differ from raw by RMS **0.269** in that window and
the measurement residual is **0.1×** that, so the test resolves the question
with an order of magnitude to spare. Decisively, the residual against raw
*inside* the seam (0.02421) equals the residual everywhere else (0.02394) —
the seam is not special. **The MPC produces no blend there.**

### Why: the crossfade was applied ONCE ALREADY, when the sample was made

*Revised 2026-08-04 after Jan found the control.* The **Auto Sampler** has its
own looping settings: `Loop Start (ms)`, `Loop End (ms)`, **`X-Fade (# of
samples)`** and **`X-Fade-Type (EqPower / Linear)`**.

That matches `SliceLoopCrossFadeLength` exactly — same units (*samples*, not
ms), and `EqPower` is the same blend shape this project implemented. So the
field is a **record of what the Auto Sampler already did to the WAV when it
created it**, not an instruction to do it at load time. The audio on disk is
*already* crossfaded; applying it again double-crossfades, which is precisely
what the measurement caught.

Supporting evidence: the loop wrap in that WAV is continuous — the step from
`loop_end` back to `loop_start` is only **1.63×** a normal sample-to-sample
step — i.e. a seam that has already been dealt with.

*(An earlier revision of this section blamed the `Tail Length` control below
for gating the crossfade. That was a guess made before the Auto Sampler
setting was known. Tail Length is a real and separate feature; it is not what
`SliceLoopCrossFadeLength` records. A correlation probe looking for a blend
signature in the WAV was inconclusive and is not counted as evidence — the
conclusion rests on the playback measurement and the Auto Sampler control.)*

### The four related fields

The layer carries four, and the UI explains them:

| field | value here | UI |
|-------|-----------|-----|
| `SliceTailLength` | `0.0` | **"Tail Length: Off"** |
| `SliceTailPosition` | `0.5` | "tail start 253 ms" |
| `SliceLoopCrossFadeLength` | `128` | *(what we read)* |
| `LoopCrossfadeLength` | `0` | layer-level twin |

**Tail Length** is a separate playback feature offering `Off, 100, 200, …
5000 ms`, and it is Off here. `SliceLoopCrossFadeLength` is in *samples*
(128 = 2.9 ms) and cannot be that control — the corpus values (4, 7, 8, 9, 14,
65, 69, 70, 74, 77, 128) do not sit on a 100 ms grid, but they do look exactly
like Auto Sampler X-Fade lengths.

### What changed

`_apply_loop_crossfade` is **no longer called**. A layer with a non-zero length
logs an `[INFO]` saying it was not applied and why. The renderer and its tests
are kept: the DSP is correct, and it is what will be needed once a
tail-enabled measurement says how the feature should actually sound.

### Two side results from the same take

- **The MPC plays at correct pitch.** The loop period measured 2.000 s against
  a metadata period of 1.9996 s — within ~7 cents. An earlier reading of
  "47930 Hz, 8.8% sharp" was an artefact of an autocorrelation window centred
  on the wrong expected value, which could not have found the right answer.
  Search wide before believing a period.
- **The audible loop seam in that program is the source material, not us.** It
  is an auto-sampled note looping from ~2.0 s back to ~0.5 s while still
  decaying, so there is a level step at every wrap. A 2.9 ms crossfade could
  not hide it even switched on.

### Still open

**Tail Length**, which is a genuinely separate feature and still unmapped. One
export with it set non-zero identifies the field that carries it, and a
recording says how to render it.

**`128` looks like the Auto Sampler's default.** Of the positive values in the
`Projects` subtree, **7 of 9 are 128** (78%), with a single `100` and a single
`123` beside them — a power of two that dominates, with occasional
user-dialled values. That is what a default looks like, and it further
supports the field being a record of what the sampler did rather than an
instruction to the loader.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
