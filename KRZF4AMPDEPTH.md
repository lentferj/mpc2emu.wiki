# §KRZF4AMPDEPTH — the K2000 tremolo law, and the constant that must be split before it is used (2026-09-01)


**What landed.** k2kremote measured `F4 AMP`'s modulation section on the
K2000: `Src1` at byte offset **262** (OFF = 0, LFO1 = 114), `Depth` at
**263**, signed i8, **1.0 dB per unit**, panel rails **±96**. Recorded in
`models/common.py` as `KRZ_F4_AMP_*`. This is the first hardware anchor
anywhere on this project for LFO→amplitude: `lfo1_to_volume` is set only by
`sfz_parser` and `sf2_parser` and written by no writer at all, so tremolo has
never reached a piece of hardware from here.

**Two things about the measurement worth keeping.**

The adjacency of `Src1`/`Depth` was guessed correctly in advance; the absolute
offsets and the scale were not. That half-right guess is the dangerous shape —
0.02 dB/unit two pages over on `F2 RES KeyTrk` versus 1.0 dB/unit here, same
panel, same edit buffer, 50× apart. Extrapolating would have produced tremolos
too shallow to hear, which reads as a broken feature rather than a wrong
constant and would have been correspondingly slow to diagnose.

±96 is the third measured rail this week narrower than the byte holding it
(keymap `VolumeAdjust` ±63.5, `F2 RES KeyTrk` ±100, this one ±96). Clamp to
the measured rail, never to the container.

### Do this first, before writing any tremolo

**1. Split `LFO_VOLUME_FULL_DB`. DONE 2026-09-01** — now
`LFO_VOLUME_MODEL_FULL_DB` (the model's fixed unit) and
`E4B_LFO_VOLUME_FULL_DB` (the unmeasured EOS fact). It was documented as
an EOS-specific number —
the dB swing of an E4B mod cord at amount 100 % — but `lfo_volume_depth_to_amount`
uses it as the model's *universal* dB↔amount convention. So it is simultaneously
(a) a fact about EOS hardware, currently a plausible guess, and (b) the meaning
of every `lfo1_to_volume` value in the model, arriving from SFZ and SF2. The
day someone measures the real EOS full scale and edits this one line, every
SFZ and SF2 tremolo silently changes depth on every target, including targets
with no EOS involvement.

```python
# models/common.py
LFO_VOLUME_MODEL_FULL_DB = 24.0   # the model's dB <-> 0..1 convention; arbitrary
                                  # but fixed. Changing it re-scales every
                                  # existing lfo1_to_volume value. Don't.
E4B_LFO_VOLUME_FULL_DB = 24.0     # EOS mod-cord amount 100% -> dB. UNMEASURED;
                                  # this is the constant to edit when it is.
```

`lfo_volume_depth_to_amount` takes `LFO_VOLUME_MODEL_FULL_DB`; only the E4B
writer takes the other. Cheap now, invisible-and-expensive later.

**2. Settle the swing direction. ANSWERED 2026-09-01 (k2kremote), and the
answer is the expensive one.** The swing is **bipolar about the un-modulated
level**, and `Depth` is the **one-sided amplitude in dB**: at Depth 12 the peak
read +12.08 dB and the trough −11.51; at Depth 24, +23.85 and −22.52.
Peak-to-peak is 2×Depth. **Writing depth D costs the full D dB of headroom
above nominal** — not D/2, and not zero — so a zone within D dB of full scale
clips on every tremolo peak. The write side must budget for this; that is why
the writer half of this note is still not implemented.

The old question, for the record, was: With `Depth` non-zero, does the modulated **peak**
sit above the un-modulated level, at it, or below it? Symmetric costs
`depth/2` of headroom and can clip a zone already near full scale; downward-only
costs none. `lfo_volume_depth_to_amount`'s docstring asserted downward-only from
2026-07-28 until 2026-09-01 on no evidence at all — retracted in the source, and
a good example of the [§KRZENVLOOP](KRZENVLOOP) failure mode (a confident note nobody had
checked, believed for months because it was written in the same voice as the
measured ones).

Do not assume the two machines agree. They already disagree about velocity
pivots — the AKAI's `V_LOUD` rotates about velocity 64, the K2000's amp VelTrk
about 127 — so a shared answer here is a finding, not a default.

### Then the writer

Once direction is known, in `krz_writer._patch_layer`, alongside the other
measured-constant writes:

```python
amt = abs(getattr(voice, 'lfo1_to_volume', 0.0) or 0.0)
if amt > 0.0:
    db = amt * LFO_VOLUME_MODEL_FULL_DB
    d = max(-KRZ_F4_AMP_DEPTH_CLAMP,
            min(KRZ_F4_AMP_DEPTH_CLAMP,
                int(round(db / KRZ_F4_AMP_DEPTH_DB_PER_UNIT))))
    b[KRZ_F4_AMP_SRC1_OFFSET] = KRZ_F4_AMP_SRC_LFO1
    b[KRZ_F4_AMP_DEPTH_OFFSET] = d & 0xFF
```

Guarded, because LFO1 is a shared resource: `krz_writer` already routes LFO1 to
pitch for vibrato, and the same oscillator cannot carry two independent depths.
`sfz_parser` handles exactly this conflict on its own side (`test_lfo_volume.py`
asserts `lfo1_to_volume` is left at 0.0 when LFO1 is claimed by pitch) — mirror
that precedence here rather than inventing a second one, and if both are wanted
the second must go to LFO2.

**The read side is DONE (2026-09-01)** — the half Jan asked for. `krz_parser`
recovers `lfo1_to_volume` / `lfo2_to_volume` from the `HOB_F4_TAG` branch as
`|depth| * KRZ_F4_AMP_DEPTH_DB_PER_UNIT / LFO_VOLUME_MODEL_FULL_DB`. Safe ahead
of the direction question — reading a byte the machine already wrote cannot
clip anything. The write is what waits.

**LFO2 was wired as well as LFO1, and that is not symmetry for its own sake.**
Of the 36 layers carrying LFO→amplitude across the local corpus, **24 route
LFO2 and only 12 route LFO1**. LFO1 is the one that got measured, so wiring
only the measured source would have dropped two thirds of the real cases — a
reminder that "what was measured" and "what is common" are different questions
and the corpus answers the second one for free.

The sign is dropped deliberately: inverting an LFO shifts its phase, so the
model's 0..1 depth is a magnitude by definition. That is *not* a general
licence — the filter-envelope read in the same file had `abs()` applied to it
wrongly, where the sign meant a corner sweeping down rather than up, which is a
different patch.

Tested by `test_lfo_to_amplitude_is_read_back_from_the_f4_segment`, which
patches the bytes into a written file rather than round-tripping (the writer
does not emit the field, so a round-trip would pass for the wrong reason today
and silently become a real test later). Confirmed to fail with the read
reverted; carries its own no-tremolo control so it cannot pass on a default
that happens to match.

Caveat on scope: `Src2`, `DptCtl`, `MinDpt` and `MaxDpt` offsets remain
**inferred from adjacency, not measured** — the same inference that was
half-right about `Src1`/`Depth`. Read and write `Src1`/`Depth` only.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
