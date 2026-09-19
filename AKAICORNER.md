# §AKAICORNER — the filter corner must clear the played fundamentals


**Status:** implemented and HARDWARE-VERIFIED 2026-09-05 across four keygroup
layouts. Not pushed; awaits a card rebuild as end-to-end confirmation.

**The fault.** `akai_velocity_filter` placed FILFRQ where the source sits at the
velocity PIVOT. The velocity sweep then swings BELOW that at low velocity, and
where it crosses the fundamental of the notes a keygroup plays, quiet notes are
filtered into near-silence and loud ones are not — a velocity response the
source does not have, different at every key.

**The rule.** The corner must clear the highest played fundamental across the
WHOLE sweep, not merely at the pivot:

    filfrq >= akai_filter_byte( f0(hi_key) * 2^(depth * 4.368 * 64.56 / 1200) )

**RAISE ONLY.** As a target rather than a floor it would have LOWERED two
programs that already convert well (99 -> 90 and 99 -> 68, scoring 0.830 and
0.940), trading a fixed fault for a new one.

**Verified on hardware by s3ked, RAM-only SysEx, four layouts:**

    program   kgs   change      result
    ch8        1    49 -> 99    |diff| 16.99 -> 0.31, key 84 +7.18 dB
    ch2        5    49 -> 99    confidence 0.000 -> 0.922
    ch7       11    65 -> 89    |diff|  2.57 -> 0.36, -2 dB level
    ch10      16    42 -> 86    |diff|  4.54 -> 1.19, key 84 +8.3 dB
    ch5        5    78 -> 99    |diff|  3.89 -> 0.45

**ch8 is the case that settles it**: one keygroup spanning 24-127 with
`K_FREQ` 0, so both keys read identical parameters and one absolute corner.
No layout, no per-keygroup difference and no key scaling is available as an
alternative explanation.

**The layout is the variable, not the depth or the content.** ch2's five
keygroups stretch one sample from 78 to 127 and need 99; ch10's sixteen narrow
ones need 86. That falls out of the formula with no special case — and it is
why an earlier check of the rule "failed": it passed `hi_key = 84` for every
program instead of each keygroup's own, producing a value (88) the writer never
generates.

**The boundary, in s3ked's words and recorded rather than filed away:** the rule
optimises across-key CONSISTENCY, not spectral FIDELITY, and on a program whose
filter is doing audible work those two come apart. ch7 is that program — its
source corner is ~977 Hz and the rule puts the AKAI at ~5 kHz, so the improved
across-key match is bought by making it brighter than the source. Its 2 dB cost
is a real resonance loss (source `Resonance` 0.51, the highest in the set), not
an artifact. **A converter needing spectral fidelity needs a different rule, not
a tuned constant in this one.**

**A near-miss worth keeping.** Four programs receive `FILQ 3` from an XPM whose
`<Resonance>` reads `0.000000`, which looks exactly like invented resonance. It
is not: the model's resonance is a measured PEAK HEIGHT rather than a dial
fraction, and is filter-type dependent — type 29 at resonance zero models
0.0843 where types 2/3/4 model 0.0059. Not recoverable from the XPM alone.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
