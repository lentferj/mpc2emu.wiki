# §AKAIATTACK — the attack we throw away, and the first law anyone has offered for it


`akai_env_bytes()` computes decay, sustain and release from the source and then
returns `_AK_FIXED_ATTACK = 0` for the attack. Deliberate: s3ked's varying-span
test found the attack stage fits neither a rate nor a duration, and inventing a
law is how the AKAI tuning field went 100x out.

**What was never measured is what the default costs.** On Jan's own E4B
material: 39 voices, every one with an attack over 10 ms, five over half a
second, the longest **6.554 s**. All 39 are written instant. The largest hole in
our AKAI output is a parameter we decided not to guess at, which is the right
decision producing a bad outcome — the fix is to measure, not to relax the rule.

### The candidate law

ConvertWithMoss derived one accumulator model from S1000 firmware v4.40 for all
three stages of both envelopes:

    time = ENVELOPE_FULL_SWING / (ENVELOPE_RATE[99 - setting] * 44100)
    ENVELOPE_FULL_SWING = 32767 * 128        # their emulator's accumulator width
    ENVELOPE_RATE spans 16384 .. 1 over the 100 settings

They flag the accumulator width as the one part the OS does not state, taken
from an emulation — so the RATIOS between settings are firmer than the absolute
times. Our own measurements already agree with the shared table on the other
five stages to within 1.2% (DECAY1 0.09776, RELSE1 0.09683, ATTAK2 0.09703,
DECAY2 0.09844, RELSE2 0.09692 against a predicted 0.09802), which is what makes
the model worth testing on attack. **ATTAK1 is the one stage that disagrees:
s3ked fit 0.10844, +10.6% off.**

### The test, which needs no disc

Set ATTAK1 over SysEx on a resident sample and measure time to peak:

    ATTAK1     predicted
        40       0.146 s
        60       1.045 s
        80       7.316 s
        90      19.021 s
        99      47.553 s

Over two decades between 40 and 90, so order of magnitude is enough; precision
is not needed to kill a wrong law.

**Run ATTAK1 99 first.** It is the cheapest falsification available: if a held
note reaches full level in much under 47 seconds, the linear-accumulator model
does not describe the attack stage and the +10.6% anomaly is explained.

**Two traps, both from s3ked's own record.** Gate on absolute level before
believing any time-to-peak — a note that never rises yields a confident number
from noise, and at ATTAK1 90 you wait 19 seconds to discover it. And do not fit
the exponent globally: an ill-conditioned fit landing near 0.098 would
"confirm" the shared table and close the question the wrong way, which is
exactly how their pole count came back as N = 3.12.

### If it holds

Replace `_AK_FIXED_ATTACK` with the same `_rate_law_value()` inversion the other
stages use. Note the attack travels from silence to peak, so its span is fixed
rather than sustain-dependent — simpler than decay and release, not harder.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
