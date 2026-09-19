# §KRZPANNIBBLE — every KRZ zone read hard LEFT; it was a panner wire, not a pan


**Status: RESOLVED AND FIXED 2026-09-06. Cause identified from the K2000's own
panel plus the manual; fix is an algorithm gate. Rebuild of the KRZ-sourced rows
still pending.**

**THE ANSWER WAS NEITHER HYPOTHESIS THIS SECTION FIRST OFFERED.** It is not a
two's-complement/offset-binary question at all. The K2000 manual, Ch.14 "DSP
Functions — Pitch / Amplitude / Panner" (p.14-31/32):

> "The PANNER function is available only in algorithms 2, 13, 24, and 26, and
> always appears in the block before the final AMP function."

> "When you select one of these double-output algorithms, the OUTPUT page for
> the layer changes to enable you to make pan settings for each wire
> independently."

**A panner layer runs on two wires and has TWO pans, one per wire.** Byte 14's
high nibble carries one of them. The affected bank has its upper wire hard LEFT
and its lower wire hard RIGHT, so reading one returned −1.0 while the instrument
imaged near centre. The layer's actual position is the panner's `Adjust`, which
blends the wires — 0% splits evenly.

**Confirmed three ways, independently:** k2kremote read `F3 POS (PANNER)` off the
panel for six programs (Adjust 0, 0, +7, +7, −11, −32 % — near centre and
VARIED, which one uniform byte value cannot encode); the manual names the four
algorithms; and a trace of the parse shows `alg=2` on all 22 layers of that bank,
matching the panel's "Algorithm 2: PITCH 2POLE LOWPASS PANNER AMP". Jan verified
the algorithm list against the PDF.

**The fix is a GATE, not a removal.** In any algorithm without a panner there is
one wire and one pan, and the old decode was right there — so algorithms 2, 13,
24 and 26 read as centre and everything else is unchanged. `_ALG_WITH_PANNER` in
`krz_parser`. Effect on the affected bank: 58 zones × −1.0 → 58 × 0.0. The KRZ
round-trip pan test still passes, because our writer does not emit panner
algorithms.

**WHAT THE PANNER ACTUALLY IS: a DYNAMIC panner** (Jan, 2026-09-06). The manual
is explicit — "By itself the PANNER doesn't change the pan position of the
sound. It just defines what percentage of the currently selected layer's sound
goes to each wire" — and its page carries `Adjust`, `KeyTrk` (±16%/key),
`VelTrk` (±200%), `Src1`/`Depth` and `Src2` with `MinDpt`/`MaxDpt`. Two wires
panned hard left and hard right, with a modulated balance between them, IS the
K2000's auto-pan mechanism. k2kremote read exactly that off the panel: two of
the six programs run `Src2 = LFO2`, `MinDpt 4%`, `MaxDpt 56%` on the mod wheel.

**So the two hard-panned OUTPUT rows are the mechanism, not a setting**, and
reading either one as "the pan" is a category error rather than an off-by-N.

**This changes what the conversion loses, and it is not pan position.** For a
panner layer the correct STATIC image is the `Adjust` balance — centre at 0%,
which is what this fix now writes. What is lost is the MOVEMENT: key-tracked
panning, velocity-panned position, and LFO auto-pan under a controller. **None of
our targets is given any of it**, and no amount of getting `Adjust` right would
recover it — it is a modulation route, not a value.

Filed as a distinct fidelity gap rather than as an error in this fix: a program
that sweeps across the stereo field converts to one that sits still in the
middle. Reporting it wants a diagnostic carrying `content_lost`, in the same
class as SS_AKAIENV2SUSTAIN's unrepresentable envelope.

**Residual on the static position:** exact at `Adjust` 0%, and the measured
spread across six programs is 0 to −32%, so a layer with a large static offset
is placed centre when it should sit off-centre. Locating `Adjust` in the file
would fix that half — filed, not guessed.

**A CORRECTION TO THIS SECTION'S OWN FIRST VERSION.** It said the old comment
"named the right exception and the wrong trigger" — that the stereo reading was
simply mistaken. **That was wrong: there are TWO independent triggers and the
stereo one is real.** Jan asked whether the keymap has a Stereo On/Off setting.
It does, and the manual (Ch.6, "The Program Editor — Pages") says there are
**four** OUTPUT page configurations, gated on two conditions:

    stereo keymap   double-output alg   Pan parameters on OUTPUT
        no                no             ONE   <- the nibble IS the pan
        no               yes             two (upper/lower wire)
       yes                no             two (Pan1 / Pan2, one per keymap)
       yes               yes             four

So the nibble is the FIRST of however many pans the layer has. The old comment
described the stereo row; the algorithm row is the one that was missing.

**And the stereo case was already handled, at a different level** — the zone
build carries `pan=(0.0 if sd.channels >= 2 else layer.pan)`, testing the
sample's own channel count. A keymap can only be Stereo:On with a stereo sample,
so the two coincide. That guard is why the stereo trigger never showed up as a
defect and why its absence here looked like the comment being wrong.

**Residual, stated rather than guessed:** across 25 local banks, nine layers on
NON-panner algorithms (1 and 16) with mono samples still read pan −1.00, while
other layers on the same algorithms read varied values (+0.43, −0.57, +0.29).
Those may be genuine hard pans or a third case not yet identified. **No third
gate has been added on suspicion** — that is exactly how the first two versions
of this section went wrong.

---

**How it was found, kept because the failure mode is general.**

**How it surfaced.** Jan said his AD converter was lighting only the left
channel. Two sessions told him the rig was fine — eosed from a correlation test,
me from the same test twenty minutes later. **Both of us compared the two
channels without first checking that both carried signal**, and correlation
against a dead channel is near zero, which we read as "decorrelated stereo,
therefore the path is healthy". It is the same precondition failure as scoring
SNR peak-against-RMS. He was right, twice, and it took a third look at levels:

    krE4 / krE4_pre2   L -22 dBFS (peak 10560)   R -84 dBFS (peak 16)   DEAD
    s3E4_post          L -26 dBFS (peak 21343)   R -26 dBFS (peak 22395) live

**The chain, which is real regardless of which encoding is correct:**

    MXKR.KRZ source          all 58 zones parse as pan -1.0
      -> KR-E4 zone pan      -32 on all 58   (e4xt_byte_to_pan(-32) = -1.000)
      -> KR-AK zone pan      -50 on all 58   (zone offset 18)
         S3-E4 / S1-E4 / E4-AK   0 -- centred

So the KRZ→E4B bank plays to one output. eosed's live/dead timeline localises it
to that bank and not the interface: R alive at 13:13, dead at 13:57, alive at
14:35 and 17:41, dead at 18:01 — the two dead sets are the two KR-E4 runs.

**THE UNDECIDED PART.** The field is byte 14's high nibble of the F4/AMP HOB
segment. `MXKR` carries `0x94` — nibble 9 — on all 22 layers:

    our reading   two's complement, 0 = centre, -7..+7
                  nibble 9 -> step -7 -> pan -1.0   HARD LEFT
    alternative   offset binary, 8 = centre, 0..15
                  nibble 9 -> one step right of centre   NEARLY CENTRED

**Files cannot separate them.** A bank with varied pans shows high nibbles
0,1,2,6,7,9,10,13,14,15 — a spread under either reading. And **our reader and
writer share the convention** (`krz_writer` puts the same signed step into the
same nibble), so they round-trip perfectly whether it is right or wrong. That
circularity is why this survived a 40-bank sweep that reported 68% of layers
carrying non-zero pan: every one of those numbers is equally consistent with
both encodings.

**Do not "fix" this before the hardware reading.** If the bank really is
hard-panned, changing the decode breaks every correct conversion to repair one
that was already right. The test is the K2000's own PAN display for a layer of
`MXKRSRC` — now on the card — or a per-channel capture of it. Centre or +1 means
offset binary and **our decode is wrong by 8 steps on every KRZ bank ever read**,
which is far larger than this bank.

**CONFIRMED ON HARDWARE 2026-09-06 20:34 (s3ked, per-channel).** The file-side
prediction — 58 of 58 zones written hard left — measured on the machine:

    PRG      L dB      R dB      L-R      mean-of-pair vs louder
      0    -28.70    -70.57    +41.87        -6.00 dB
      3    -10.93    -59.23    +48.30        -6.02
      5    -12.68    -67.84    +55.16        -6.01
      8    -16.95    -66.05    +49.10        -6.02
     11    -43.19    -71.40    +28.20        -5.86
     32    -72.49    -72.46     -0.03        -1.00   <- CLR leftover, CENTRED

**All twelve KRZ-sourced programs sit between +28 and +55 dB of L−R imbalance,
and the non-KRZ leftover in the same load is centred to 0.03 dB.** That leftover
is the control: it rules out the rig and puts the panning in the material, which
is what the zone scan said.

**The averaging error is a clean constant, −5.86 to −6.02 dB**, spread 0.16 dB
across twelve programs. So:

- **Within-row differences are untouched** — slopes, group differences and every
  A/B/A subtract the constant away. The 17.29 dB key slope, the 22.45 dB group
  difference and the two-byte diagnostic all stand.
- **Cross-row absolutes were wrong by 6.0 dB.** The previously reported
  "E4-AK −16.16 against KR-AK −24.34 at k36" is now measured rather than
  suspected: **6.0 of that 8.2 dB gap was the averaging, and the real gap is
  about 2.2 dB.**

The row can now be quoted with a per-program correction applied, which is
preferable to re-measuring given the constant is uniform to 0.16 dB and the
per-program figures exist.

**Consequences already established, whichever way it goes.** eosed's analysis
averages the channel pair, so the KR row reads low: exactly −6.021 dB where R is
silent, but **NOT a constant** where R is a noise floor — at v127 it is 6.006 dB
(sd 0.035), at v1 it ranges 0.78 to 6.02, and a flat correction would err by more
than 0.2 dB on 170 of 540 cells. Re-derive from L rather than adding a constant.
**Every velocity swing quoted for this row is a lower bound**, not a measurement:
the corded presets' v1 cells sit at 0.8–4.9 dB SNR either way.

**[§KR2E4LEVEL](KR2E4LEVEL) should not be treated as a level law until this is settled.** Six
of its ~20 dB is the channel averaging, and the rest sits on top of a bank whose
every zone is panned to one side. Fix the pan, rebuild, re-capture, then look at
the residual.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
