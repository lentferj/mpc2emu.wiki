# §E4BSTEREO — E4B stereo samples: layout RE'd from the corpus, decode bug fixed, write side implemented (2026-07-29)


**Context:** Jan pushed back on a code comment claiming "E4B supports only
mono samples" — *"I can sample in stereo on the hardware"*. He was right;
the comment was wrong about the format and right only about mpc2emu.
Investigating it turned up a live decode bug, not merely a missing feature.

### The layout, read off real banks rather than guessed

Scanned every `E3S1` object in **473 local `.E4B` files (20,383 samples)**:

| `options & 0x0060` | meaning | count | share |
|---|---|---:|---:|
| `0x20` | LEFT only (mono) | 15,492 | 76.0% |
| `0x40` | RIGHT only | 88 | 0.4% |
| `0x60` | **BOTH — stereo in one object** | **4,803** | **23.6%** |

So a stereo sample is **one object with both channel bits set**, not two
linked L/R objects. The E3S1 struct is the Emulator III's and stores every
position twice — start/end/loop-start/loop-end at 22/30/38/46 (left) and
26/34/42/50 (right) — and the two channels sit in **sequential PCM blocks**,
not interleaved. From `a stereo slide sample`:

```
startL=92     endL=154458      startR=154460   endR=308826    pcm=308736
loopSL=104    loopEL=154448    loopSR=154472   loopER=308816
```

`startR == endL + 2`, the two blocks are equal (154,368 B each) and together
span exactly the PCM, and the loop offsets are identical *relative to each
channel's own base*. A position `p` addresses body offset `p + 2` (the
2-byte `sample_idx` sits in front of the 92-byte header) and `end` is
inclusive of its own frame.

### The bug this exposed

`e4b_parser` read that whole region as ONE mono block, so a stereo sample
imported at **double length and played left-then-right**. Roughly a quarter
of the corpus. Fixed by de-planarising to mpc2emu's interleaved internal
form with `channels = 2`.

The model needed no change: `resampler`, `start_trim`, `tail_trim`,
`auto_loop` and `loop_renderer` all already compute frames as
`len(data) // (2 * channels)`. **Only the parsers never set it** — the
plumbing was there the whole time, which is why this was much smaller than
the TODO estimated.

### Write side

`e4b_writer` now emits stereo: both channel bits, the L/R start/end and
loop pairs, `sample_data_offset_r`, and PCM de-interleaved to planar on the
way out. Written samples reproduce the corpus shape exactly (`startL=92`,
`startR = endL + 2`, equal blocks, equal per-channel loop offsets).

`krz_writer`/`eiii_writer` cannot emit stereo yet, so they now call
`ensure_mono` **explicitly** at entry and log it. This mattered: no writer
looked at `channels` at all, so once the parser produced stereo, interleaved
PCM would have been measured as mono and written at double length and wrong
pitch.

### Why `--stereo` is opt-in

Reading stereo correctly is a bug fix and always on. *Keeping* it is a flag,
because stereo doubles every sample against a 128 MB bank cap — silently
enabling it would change every existing conversion and could push libraries
that fit today over the limit.

### Verification

- Mono cannot regress: the mono decode paths (including the right-only
  special case) are untouched, and over 25 real banks **all 10 mono-only
  banks parse byte-identically** while exactly the 15 stereo-containing
  banks change. Mono writer output is byte-identical to `main`.
- Round-trip: a synthetic stereo sample with deliberately different L and R
  survives write→parse bit-exact, no channel swap, loop preserved.
- End-to-end: a stereo WAV (L 220 Hz / R 330 Hz) through
  `load_wav → E4B → parse` returns both channels bit-exact.

**Found while verifying — FIXED 2026-07-31.** E4B output was
**nondeterministic**: two runs of the *same* code over the same input differed
by millions of bytes because sample ordering varied, while the semantic
content was identical.

Root cause: `bank_splitter.split_into_banks` gathered each preset's samples by
iterating a **set** of sample names. Python randomises string hashing per
process, so the order differed between runs. `preset_needed_samples` in the
same file already had it right — build the name set, then iterate the sample
*list* and filter — and that pattern is now used in both places.

Verified by conversion, not by inspection: the same XPM converted twice
differed by 6.27 MB before and is byte-identical after, including across three
explicitly different `PYTHONHASHSEED` values, with the sample set and PCM
content unchanged. `tests/test_determinism.py` pins the property; reverting
the fix fails two of its three tests.

Why it was worth fixing rather than working around: byte-comparison is the
cheapest and strictest regression check available when touching a writer, and
this made it useless — which is precisely when you least want to be without
it.

**Audit of the other writers (same day): clean.** An AST pass over `writers/`,
`parsers/`, `processors/`, `models/` and `convert.py` found only **two**
set-iteration sites, and neither can affect output order — one is a boolean
`any()` inside a counter (`eiii_parser`), the other picks its result by
minimum recorded traversal position rather than by iteration order
(`xpm_parser._find_wav`, made that way deliberately; its comment says so).
Dict iteration elsewhere is insertion-ordered in Python 3.7+ and therefore
safe. The worker pools in `resampler`, `auto_loop` and `single_cycle` all use
`ProcessPoolExecutor.map`, which preserves input order.

Confirmed empirically rather than by reading: `--format e4b`, `krz`, `eiii`
and `talsmpl` all produce byte-identical output across different
`PYTHONHASHSEED` values, including `talsmpl`'s 21 exported WAVs.

*Method note, because it bit me:* comparing `find | xargs md5sum` output
between two runs reports a difference even when every file matches, since
`md5sum` prints the path and the two runs live in differently-named
directories. All four formats looked nondeterministic until the comparison
was done per file. `md5sum` on a directory also fails silently and compares
"equal", which turned an unchecked `samples/` directory into a false pass.

### Offline confirmation round (2026-07-29) — what raised confidence short of hardware

Asked how certain the stereo work is without a hardware re-check. Four
independent offline checks, in rough order of how much they moved the needle:

**1. Round-trip against E-mu's own bytes (strongest).** Parse a real stereo
sample, re-encode its header with `e4b_writer`, diff field by field against
the original. Over **509 real stereo samples**:

| field group | agreement |
|---|---|
| block layout (`start_l/r`, `end_l/r`) | **509/509 (100%)** |
| loop fields, **looped** samples | **180/180 (100%)** |
| loop fields, unlooped samples | 0/329 — leftover values EOS ignores with the loop bit clear |

This is close to a closed loop: the decode must be right for the encode to
regenerate E-mu's bytes. Four other fields differ (`pitch`, `options` bit
`0x08`, `dataOff_l/r`) — but they differ **identically for mono**, and mono
E4B output is hardware-confirmed, so EOS demonstrably tolerates them.
(`0x08` is set on 97.4% of mono and 97.9% of stereo samples; we have never
written it, mono included.)

**2. A false alarm worth recording.** A mono-vs-stereo differential over all
94 header bytes flagged bytes 73-93 (`parameters[6]`, documented `{0…0}`) as
varying in stereo but constant in mono — i.e. a field we might be failing to
write. It is **uninitialised buffer padding**: only 5.75% of stereo samples
have anything there, 100% of mono have zeros, the values decode as smooth
audio ramps, and 88 of them are literally byte-copies of the sample's own PCM
found elsewhere in the same sample. Writing zeros is correct. Recorded so the
next person does not re-investigate it.

**3. EOS 4.0 manual, p.93 "Combine L/R into Stereo".** Independently confirms
the corpus RE: left/right samples are *"combined into a **single stereo
sample**"* (one object, not two linked ones), *"Program parameters for the new
stereo sample are taken from the left sample. **The right side parameters are
ignored**"* (so mirroring the left loop points onto the right, as the writer
does, is safe), and *"when this function is disabled, each sample is placed in
a **separate voice**"* — implying a combined stereo sample occupies **one**
voice, so no change is needed to voice-count or preset-size accounting.

Also p.~10095: EOS's own Stereo→Mono *"sums both sides of the stereo sample,
then divides by two"* — exactly the `(l + r) >> 1` in `models.common.
stereo_to_mono`, now validated against the manufacturer's own definition.

**4. ConvertWithMoss cross-check — no corroboration available, because they
have the same bug.** `Emulator4Detector` hardcodes
`DefaultAudioMetadata(1, …)` and takes the whole PCM region as one mono block,
exactly as mpc2emu did. They handle the right-channel-only loop-field case
(their PR #242, which we adopted) but never noticed the both-channels case.
Their Creator downmixes on write (`isStereo ? mixToMono(wavData) : wavData`).
So this finding is novel and there is no second implementation to check
channel ORDER against.

### Residual risk, honestly

- **Channel order (L/R vs R/L) is the one thing offline work cannot settle.**
  It rests on two prior independent RE efforts naming the first block left:
  emu3bm's `struct emu3_sample` (`start_l` before `start_r`) and the EIII's
  `SAMPLE_START_LEFT = 0x14` before `_RIGHT = 0x18`. Low risk, and the failure
  mode is a mirrored image rather than corruption. Four real stereo samples
  are exported as stereo WAVs to `~/temp/stereo_audition/` so it can be
  settled by ear on a familiar library, no hardware needed.
- **The write side is not hardware-proven.** Every meaningful field matches
  E-mu across 509 samples, but this project's own history (the voice-count
  trailer, the silent-KRZ bug, the ISO `props[5]` marker) is a standing
  reminder that byte-correct files can still fail on the device.

### Hardware checklist — DONE 2026-07-31, except item 4

Confirmed on the E4XT with the combined open-HW-RE bank, measured rather than
judged by ear: notes driven over MIDI, audio captured from JACK, analysed per
channel (`tests/re_banks/hw_measure.py`).

1. **Loads.** ✅ No "Unknown file type" / IFF complaint.
2. **Plays in stereo.** ✅ The two sides carry different content.
3. **Channel order is correct.** ✅ Left is left. Measured per channel on the
   deliberately asymmetric material: a left-only key gives L 440 Hz / R silent
   (rms 0.092 vs 0.00006), the right-only key the exact mirror, and the
   split-pitch key gives **440 Hz left / 659 Hz right** — the low tone on the
   side its sample stores it. This is the item no offline work could settle;
   it rested on emu3bm and the EIII naming the first PCM block left, and that
   inference is now confirmed. Independently corroborated a second time
   through the pan path (below).
4. **A stereo sample costs TWO voices.** ✅ Measured 2026-07-31, third attempt.
   Level of a DETUNED stack (which sums incoherently, so level tracks √N)
   follows √N exactly up to **32** stacked mono voices and up to **16** stacked
   stereo voices — a clean 2:1.

   The first two attempts both failed to a level ceiling masquerading as a
   voice ceiling, and the second nearly produced a confident wrong answer:
   identical stacked voices sum COHERENTLY, so 128 sat 42 dB above one and
   saturated something long before the polyphony limit — and because a stereo
   voice starts 1.65× louder, it saturated at ~0.6 of the mono depth, which is
   very close to the 0.5 that the true answer produces.

   Detuning settles it two ways. A shared level ceiling would break stereo at
   32/5.6 ≈ 6 voices, not the observed 16; and more conclusively the two
   ladders plateau at **different levels** (mono ~250–300, stereo ~420–490),
   which no common level ceiling can produce. Feeds `--max-preset-size` and
   the voice-limit logic.

   *Incidental:* the ceiling is ~32 mono voices **on one note**, not the
   E4XT's 128-voice global polyphony — so it looks like a per-note layer
   limit. Separate question, not chased.
5. **Pan MONO-SUMS a stereo voice** onto the pan position — it does not
   balance, and it does not discard a channel. ✅ Measured: at hard left the
   LEFT output carries **both** source pitches (440 + 659) and the right is
   silent; hard right is the mirror; centre preserves the image (distinct
   pitches per side). The summed level is 0.131 ≈ 0.092·√2, exactly two
   channels folded into one.

   **Consequence for the writer:** a non-centre pan on a stereo voice costs
   the stereo image, not content. Keep stereo voices centred, or warn — the
   earlier guess that extreme pan *drops a side* was wrong, so suppressing pan
   to protect a channel would be solving the wrong problem.
6. **Looped stereo loops in sync.** ✅ Measured 2026-07-31 on a sample
   carrying 220 Hz left and 330 Hz right with a 4410-frame loop (an exact
   whole number of cycles on both sides, so any drift would beat). Held well
   past the loop point, each channel holds its own pitch exactly — L 220.0 Hz,
   R 330.0 Hz at both 0.5-1.5 s and 4.0-5.0 s — with level steady to within
   3%. Both blocks loop, and they stay in sync.

**All six stereo questions are now settled.** The write side is confirmed on
hardware end to end: loads, plays in stereo, correct channel order, pan
mono-sums, and loops hold sync. The only stereo work left is the KRZ path,
which is still mono in both directions (see TODO).

**Method note worth keeping.** The first pan reading was inferred from a
by-ear report of "different pitches on each side" and concluded *balance*.
That was wrong: the keys involved were transposed copies of one sample from a
single root, so the differing pitches were transposition, not channel
selection. Only a per-channel FFT settled it — and note that analysing a
mono-summed capture would have destroyed exactly the evidence needed. For any
stereo question, keep L and R separate all the way to the measurement.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
