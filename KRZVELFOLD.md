# §KRZVELFOLD — the KRZ writer destroys a K2000's own velocity cord, and it is what remains after §CUTOFFHZ (2026-08-25)


Moving cutoff to hertz took the KRZ corpus from 61.3% to 49.3%, not to ~2% like
the other two. The residual is not the cutoff scale.

`krz_writer._patch_layer` folds `max(0, velocity_to_filter)` into the static
cutoff and writes no velocity cord at all. On the corpus:

- `velocity_to_filter` changes on **46.7% of zones**, always to `0.0`;
- neutralising the fold (experiment only, reverted) drops `filter_cutoff` from
  **49.3% to 3.5%**.

So the fold is the whole residual. The typical case is small and systematic:
a source cord of `0.00555` becomes `0.00555 × 8.455 oct = 0.047 oct`, which
rounds the semitone byte up by exactly one — `493.88 Hz -> 523.25 Hz`.

**The fold is correct for the case it was written for.** The comment at the
site records it, and it is hardware-checked: on an MPC source a high
VelocityToFilter means the cutoff opens at playing velocity (Jan, on an MS-20 bass patch:
VelToFilter 127 → filter ~open), and rendering that as a K2000 VelTrk sweep
starting from the K2000's 16 Hz floor would **mute softly-played notes the MPC
keeps audible**. Baking it into a static cutoff is the right trade for a source
that cannot be expressed any other way.

It is wrong when the target can express what the source said. The K2000 can:
`krz_parser.py:871` and `:907` already decode the cord on the way in. A
K2000 program read and rewritten loses a parameter the format has a slot for.

**Deliberately not fixed in the CUTOFFHZ commit**, on the reasoning that the
two cases want opposite things, that the writer cannot tell them apart from
the model alone, and that the MPC path is the one with hardware behind it.
That reasoning was wrong in its second and third clauses, and the section
below says why -- it is kept here because the wrong version is the part worth
reading: it was a confident argument from one file about what another file
could not know, and the other file already said otherwise.

### FIXED, 2026-08-25 -- and my "what to do" above was wrong

I proposed a flag on `VoiceLayer` to tell "independent controls" sources
(K2000, E4B) from "summed" ones (MPC), defaulting to the fold. **No flag was
needed, because the two cases were never different.**

The premise behind the fold was wrong about the DESTINATION, not the source.
It avoided a VelTrk "sweep from the K2000's 16 Hz floor" -- but `hob_f1[4]` is
**unipolar from the resting corner**, and `krz_parser` has recorded exactly
that since 2026-08-17: *"It is UNIPOLAR from the cutoff, like MinDpt 0 /
MaxDpt N, so it goes in as (0, VelTrk)."* Soft notes sit at the voice's own
cutoff; hard notes at cutoff + depth. That IS the MPC semantics Jan checked on
hardware. Writing the cord serves the source the fold was invented for and
stops destroying a K2000's own.

So the reader had the fact the writer needed, in a comment, for eight days.
Same shape as SSCENTSDEPTHS, where `E4XT_FENV_BYTE_PER_UNIT`'s comment held
the answer to a question filed two days earlier: **the expensive gap is not
between us and the hardware, it is between two files in this repo.**

What changed:

- `hob_f1[4]` carries the depth through `krz_cents_to_depth_byte`, SIGNED --
  the fold's `max(0, ...)` dropped every darkening routing, and the K2000 has
  them (the reader observed -4600 ct).
- The cutoff is the source's cutoff, untouched by the velocity depth.
- A source with a nonzero velocity FLOOR still folds, anchored at the floor,
  because VelTrk has no floor byte -- and it prints when it does. **0 of 1383
  velocity routings in the 32-bank corpus take that branch.**
- The model's 20 kHz ceiling is gone from this writer: the K2000's byte
  reaches 25088 Hz, so `_cutoff_byte_hz` clamps to the K2000's own range.

**Measured on the 3186-zone corpus:**

| field | before | after |
|---|---|---|
| `velocity_to_filter_cents` | 46.7% | **0%** |
| `filter_cutoff` | 49.3% | **0%** (was 61.3% before CUTOFFHZ) |

Still worth confirming by ear on the device -- the arithmetic is right and the
routing is the machine's own, but nothing here has been heard yet.

### The smaller sibling in the same sweep -- also fixed

The 3.5% left after neutralising the fold was the model's **ceiling**: the
K2000's cutoff byte reaches 25088 Hz and this writer clamped to
`E4B_CUTOFF_MAX_HZ = 20000.0`, so `25087.7 -> 19912.1` on a K2000-to-K2000
trip. The same class of error as CUTOFFHZ one octave up -- a machine's real
range trimmed to another machine's scale. The clamp is removed;
`_cutoff_byte_hz` clamps to the K2000's own byte range, which is the only
ceiling that belongs in a K2000 writer. Nothing audible was affected either
way; it is the last 0% on that line.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
