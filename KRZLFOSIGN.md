# §KRZLFOSIGN — a negative `LfoPitch` is discarded on the KRZ path (2026-09-06)


**Companion to `TODO.md` "KRZ writer drops a negative `LfoPitch`".** Found by
code inspection, not measured.

### The line

`writers/krz_writer.py:2222`:

    if getattr(voice, 'lfo1_to_pitch', 0.0) > 0.0:
        cal[21] = _K2_CS_LFO1
        cal[22] = _lfo_pitch_depth_byte(voice.lfo1_to_pitch)

`> 0.0`, so a negative depth writes no source and no depth — silence rather than
an inverted phase.

### The fix

Test `!= 0.0` and let the sign through. `_lfo_pitch_depth_byte`
(`krz_writer.py:1673`) already produces a signed byte, and
`krz_cents_to_lfo_pitch_byte` handles the sign, so the change is the comparison
alone. Its two neighbours in the same function were given exactly this treatment
on 2026-08-25 — the filter-envelope depth (`:2212`) and the velocity→filter
depth (`:2143-2148`) — and this one was missed.

### Confirmed on a round trip (our own code, not the machine)

2026-09-06, one voice, everything else held constant:
`lfo1_to_pitch = +0.30` reads back as `0.314`; `lfo1_to_pitch = −0.30` reads
back as **`0.0`**. The vibrato is not inverted, it is absent.

### What to check before it ships

Cheap on paper, but it changes emitted bytes on any source with an inverted
vibrato, so it belongs in the next K2000R bench pass rather than going out on
inspection. The audible check is a one-cycle pitch trace: after the fix a
negative depth must produce vibrato **in antiphase** to the same magnitude
positive, not merely vibrato.

**A negative result is informative here.** If the K2000 turns out to reject or
fold a negative control-source depth, the correct fix is `abs()` plus a recorded
note that the machine cannot express the phase — not the sign passthrough. Do
not assume the sign is expressible because the byte is signed.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
