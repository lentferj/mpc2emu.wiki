# §K2PANWIRES — we write a PANNER and never spread its two wires, so it is silent (2026-09-06)


**ROOT-CAUSED AND HARDWARE-CONFIRMED. Writer fix applied.** Our first PANNER
emission produced a completely stationary image with every byte correct.

**K2000 Series Musician's Guide p284** (see [[reference-k2000-manual]]):

> By itself the PANNER doesn't change the pan position of the sound. It just
> defines what percentage of the currently selected layer's sound goes to each
> wire. ... So when you use the PANNER function, you'll also want to adjust the
> Pan parameters on the OUTPUT page, setting the upper wire's pan fully right,
> and the lower wire's pan fully left.

PANNER is **one wire in, two wires out** and positions nothing itself. Left at
the inherited centre the two wires **sum** and the panner is inaudible however
hard it is driven.

### The measurement ladder, program 263 (MX9MPC8's 2-pole bass source)

    Adjust +50%, wires centred          image moved  0.01 dB   <- even STATIC pan is inaudible
    Src1 = LFO1, Depth 52%, centred     balance sd  0.015 dB
    Src2 = RandV2, MaxDpt 100%, MW 127  balance sd  0.045 dB
    wires SPREAD (panel edit)           balance sd  4.462 dB at 8.97 Hz

8.70 Hz is LFO1's own rate, so the modulation was present throughout and never
reached the outputs. (That 4.462 dB figure came from a PANEL edit that spread the
wires correctly; the first WRITER attempt did not — see the correction below.) Factory program 246 (source bank, Src2 = GLFO2, DptCtl =
MWheel) moves as expected — sd 1.94 at MWheel 0, 6.49 at MWheel 127 — **and its
OUTPUT page has the wires at hard left and hard right.** That contrast is the
finding; the Src1-vs-Src2 route was never the variable.

### The fix

In `_patch_layer`'s `_want_pan` branch, reuse the stereo path's encoding —
KRZ_FORMAT records that *"stereo placement is just pan at the extremes"* and is
**not a separate routing mechanism**:

    seg(0x52)[14] = (old & 0x0F) | 0x70     # upper wire hard RIGHT  (+7)
    seg(0x53)[14] = (old & 0x0F) | 0x90     # lower wire hard LEFT   (-7)

**THE FIRST ATTEMPT AT THIS WAS WRONG AND SHIPPED TO A CARD.** It copied the
stereo path's literals verbatim — `0x52[14] = 0x90`, `0x53[14] = 0x94`, plus
`byte 2 = 0x70` on both. **`0x90` and `0x94` are BOTH pan -7.** That puts both
wires hard LEFT, which sums exactly as centre does, so the bank shipped with the
identical symptom it was meant to cure. Caught by loading `MX9MPC9` from the card
and reading the OUTPUT page, which showed `L*` on both rows:

    both wires left (as shipped)   L-R +63.66 dB, nothing at the LFO rate
    one wire panned right (panel)  L-R  +3.57 dB, sd 4.07 dB, peak 8.70 Hz

**Why the stereo path gets away with those literals:** it also writes `byte 2`,
which routes the *other* Soundfilehead. A mono panner layer has only one header,
so byte 2 has nothing to route and the spread must come from the pan nibbles
alone — which therefore have to carry OPPOSITE signs. The corrected writer does
not touch byte 2 at all for the panner case.

**The failure mode is worth naming:** both-left and both-centre are both "no
spread", so a half-right fix reproduces the original symptom exactly. A test
that only asks *"did the bytes change?"* passes; only *"do the two wires differ
in sign?"* catches it.

Verified in the emitted file (`walk_program`, not a byte scan):

    original  0x52[14]=0x00 pan  0    0x53[14]=0x04 pan  0    Src1=114 Depth=26
    v1 WRONG  0x52[14]=0x90 pan -7    0x53[14]=0x94 pan -7    (both left)
    v2 FIXED  0x52[14]=0x70 pan +7    0x53[14]=0x94 pan -7    (opposite)

**Pan MODE is deliberately not touched.** p64: Mode governs MIDI-pan and
key-tracked pan only, and *"if you're using the PANNER DSP function ... that
layer will respond to MIDI pan messages even if the Mode parameter is set to a
value of Fixed."* Measured: flipping Fixed → +MIDI moved the image 0.00 dB.

p284 independently confirms PANNER exists only in algorithms **2, 13, 24, 26**,
matching `_ALG_WITH_PANNER` in the KRZ parser, derived separately.

### Two method notes worth keeping

**The subject check that made the null interpretable.** Before believing it, I
verified edits were reaching the recorded program by pushing the panner's own
`Pad` 0 → 18 dB: level moved **-18.08 dB**. `Pad` is a PANNER field, so this
proved in one shot that the block was in the audio path AND that its gain stage
worked while its pan did nothing. **The first attempt pressed `Pad` DOWNWARD,
where the range floors at 0** — nothing moved, and an inconclusive result nearly
got read as a negative one. *A control that cannot move is not evidence that
nothing responds.*

**RTFM earlier.** p284 and p64 between them answer everything above, and were
read only after an hour of panel poking had already reached the same conclusion
empirically. Jan's standing note: read the manual first, and the RE experiments
that remain get more targeted.

### The fifth instance of one pattern

s3ked's observation, now with five members: `MODVPAN1` zero with the source
wired; `MODVFILT3` against `SUSTN2` zero; an envelope depth times zero sustain;
and now two output wires summing at centre. **Our writers carry sources and
primary depths across and leave secondary/destination fields at whatever the
target block happened to hold.** An audit of every writer for unset secondary
fields is indicated, rather than five separate patches.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
