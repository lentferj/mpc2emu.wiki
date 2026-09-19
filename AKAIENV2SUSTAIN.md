# §AKAIENV2SUSTAIN — a filter envelope with sustain 0 is written as no envelope


**Status: NOT A BUG IN THE WRITER. The fix was applied and REVERTED the same
hour — measured inert. The underlying fidelity loss is real and is a
LIMITATION, not a patch.**

**THE MACHINE GATES THE SAME WAY THE WRITER DID, and its gate is the one that
matters.** §156 gives the shift as `octaves = 0.002612 * SUSTN2 * depth` — a
PRODUCT — so a zero sustain yields zero sweep at any depth. §177, written the
day before: *"SUSTN2 0 mutes its filter route entirely."* Both were already in
this file when the gate was removed.

Measured by s3ked, writing the exact byte the fix wrote, to the exact value, on
the exact programs it targeted, with byte-identical restores:

    PRG 0   k36->k72   A -22.87   B -22.90   A2 -22.91
    PRG 9   k36->k72   A -13.65   B -13.73   A2 -13.59

0.03 and 0.08 dB on a rig that reproduces to 0.02. **Writing a depth where the
sustain is 0 changes bytes and no sound.** Every program the change targeted has
SUSTN2 = 0 — that is the same condition that selected them.

**This is a RECURRENCE.** s3ked stopped an identical patch two days ago, having
measured it inert at +0.01 dB then. It came back and reached a shipped build
this time, because the reasoning was rebuilt from scratch instead of the notes
being read.

**What is actually lost, and it is real.** A K2000 program with a 10800-cent
filter envelope, sustain 0 and a 9-35 second decay cannot be represented on an
S3000XL: the machine's ENV2 filter route does not exist at sustain 0. That is a
fidelity LIMITATION and wants a DIAGNOSTIC — `content_lost=True` — rather than a
byte. The two-byte alternative (depth 33 **and** SUSTN2 60, which puts the
sustained corner at 812.9 Hz and is what the organs already ship) changes the
envelope's SHAPE, not just its depth, so it is a fidelity DECISION to be taken
deliberately, not a bug fix to apply.

**A SEPARATE, OPPOSITE BUG THIS EXPOSED — the reader over-reads.**
`parsers/akai_s3000_parser.py::_env2_amount` computes with
`_lvl = AKAI_ENV2_FULL_LEVEL` and gates only on `if not depth`, ignoring
`sustn2` entirely. So an AKAI source carrying a depth with SUSTN2 0 is read back
as a large filter envelope that the machine mutes. The writer/reader asymmetry
noted below is real, but it should be resolved on the READER side by honouring
the machine's own gate — not, as was done here, by removing the writer's.

---

**Superseded status line, kept because it was acted on:** "FIX APPLIED, NOT
HARDWARE-CONFIRMED. The A/B/A below tested a DIFFERENT BYTE.

**THE CONFIRMATION WAS RETRACTED WITHIN THE HOUR (s3ked, 2026-09-06).** The
A/B/A wrote **`MODVFILT1`, keygroup offset 151** — a velocity→filter modulation
slot. This fix writes **`AKAI_ENV2_DEPTH_OFFSET` = 153, `MODVFILT3`**, which
`models/common.py` documents as "Envelope2 -> Filter Frequency depth" and which
§177 states in as many words. Read off the machine on the pre-fix volume:

    PRG  FILFRQ   MODVFILT1(151)  MODVFILT2(152)  MODVFILT3(153)
      0    15     [0,0,0,0]       [0,0,0,0]       [0,0,0,0]     string
      3    14     [0,0,0]         [0,0,0]         [33,33,33]    organ
      9    15     [0,0,0]         [0,0,0]         [0,0,0]       string

So the measurement is real and is **not** about this path: it shows that *some*
filter-modulation slot at amount 33 flattens the key response. The organs were
never the "empirical answer key for depth 33" in the way this section claimed —
they carry 33 in slot 153 while arm B wrote 33 into slot 151, which are
different configurations, so the agreement was not the correspondence presented.

**What this costs each claim below:** the A/B/A numbers stand as measurements of
slot 151; the "80% of the bimodality" result is internally consistent because
both arms were slot-151 edits, but it is about slot 151; and **"the shipped fix
emits the measured byte" is false — it emits the right byte for the wrong
measurement.** A re-run on `MODVFILT3` is in progress and will be recorded as a
new result rather than a correction, since both are real measurements of
different things.

**The fix still stands on its static grounds**, which are unchanged: the source
carries a 10800-cent envelope over a closed corner and we wrote depth 0, and
removing the gate restores the writer/reader inverse (the reader's
`_env2_amount` converts the peak corner using `AKAI_ENV2_FULL_LEVEL`, not
`SUSTN2`, and gates only on `if not depth`). Those are arguments, not
measurements.

---

**The A/B/A as measured — slot 151, NOT this fix's byte:** PRG 0, the 4-keygroup
string, near native pitch across the grid — one byte changed in RAM, restored
and re-measured:

    keys            36      48      60      72      78      84      90
    A  (DEPTH 0)  -18.21  -27.29  -34.74  -40.96  -46.65  -55.65  -59.62
    B  (DEPTH 33)  -8.04   -7.86  -10.03  -10.85  -11.20  -12.18  -13.77
    A2 (restored) -18.20  -27.36  -34.71  -41.14  -46.67  -55.63  -59.15

    k36->k72:  A -22.75   B -2.81       A2 reproduces A to 0.19 dB
    at k90  :  45.85 dB between the two arms
    restore byte-identical across all 192 bytes of every keygroup

Predicted here beforehand: the k36→k72 slope should collapse from ~18.9 toward
the organs' 1.37, with the shape going flat. It went to −2.81 and the program is
nearly flat across four and a half octaves. **Every geometric confound raised
against the cross-program statistics appears identically in both arms and
cancels** — same program, samples, keygroups and stretch.

**So this is not a marginal loss.** On this program the `sustn2 <= 0` return is
the difference between the sound and near-silence at the top of its range.

**SECOND A/B/A, PRG 9, the 3-keygroup string with the awkward geometry** — the
one whose k36-k72 all sit inside a single stretched keygroup:

    A  (DEPTH 0)  -30.87 -40.29 -43.18 -44.53 -47.55 -51.82 -56.77   k36->k72 -13.66
    B  (DEPTH 33)  -6.51  -6.14  -7.17  -7.56  -7.30  -7.32  -7.96   k36->k72  -1.05
    A2 (restored) -30.88 -40.35 -43.11 -44.58 -47.58 -51.85 -56.47   k36->k72 -13.70

A2 reproduces A to 0.02 dB on both programs; both restores byte-identical.

**THIS SETTLES THE BIMODALITY, WHICH THIS SECTION TWICE SAID IT COULD NOT.**

    k36->k84 slope       PRG 0 (4-kg)  PRG 9 (3-kg)  difference
      DEPTH 0, shipped      -37.45        -20.95       16.50 dB
      DEPTH 33, one byte     -4.15         -0.81        3.34 dB
                                        removed:      13.16 dB  (80%)

Geometry, stretch, sample layout and root spacing are identical between A and B
by construction, so they cannot account for something a filter byte removes.
**80% of the cross-group difference was the depth path.** The residual 3.34 dB
is the right order for the layout difference. The caution recorded above — that
no magnitude should be quoted from the group statistics — was correct as a
statement about what THAT data could support, and is now superseded by a
measurement that does not depend on it.

With depth restored, PRG 0 spans 5.91 dB and PRG 9 **1.82 dB** across four and a
half octaves. A program that ships falling 20.95 dB across its range plays
essentially level with one byte changed.

**THE SHIPPED FIX EMITS THE MEASURED BYTE.** Verified after applying it: the
KRZ->AKAI build now writes DEPTH 33 on exactly the 52 keygroups that previously
got 0, which is the value arm B was measured at. The code change reproduces the
tested configuration rather than approximating it.

**What is still NOT established.** Two programs, one per sub-group, so "80%" is
a two-point estimate. And DEPTH 33 is the value the organs already carried,
chosen as an empirical proxy — the fix restores the signal, but whether it
restores the CORRECT AMOUNT is a separate question, and the 7858 Hz ceiling
still binds below the source's 10800 cents.

---

**Original finding, recorded before the confirmation:**

`akai_filter_env_depth` (`writers/akai_s3000_writer.py`) opens with

    if not cents or sustn2 <= 0:
        return 0

and the comment above the ENV2 block justifies it: *"an envelope with zero depth
is inaudible, and writing one anyway would replace a fixed default with a fixed
default that merely looks converted."* That reasoning is right about **depth**
and wrong about **sustain**. A filter envelope whose sustain is 0 is not
inaudible; it is percussive. Its whole contribution is the attack and the decay,
and the sustain level says only where it ends up.

Measured on the KRZ matrix source, all twelve programs carry
`filter_env_cents = 10800` (nine octaves) over a resting corner of 20.67 or
23.20 Hz — `filter_type` 2, a 2-pole lowpass, so that corner really is closed
and the entire sound is the envelope. Six of the twelve have sustain 0.00 with a
decay of **9.4, 22 and 35 seconds**. On a K2000 the corner is open for the whole
audible life of those notes. We write ENV2 DEPTH 0 and the corner sits at 23.2 Hz
throughout: 52 of 97 keygroups get DEPTH 0, the other 45 get DEPTH 33.

**The fix is to gate on the envelope's reach, not on its sustain level** — an
envelope with a non-zero `cents` and a non-instantaneous decay is audible
whatever its sustain. Something like `if not cents or (sustn2 <= 0 and decay
<= 0): return 0`, so the genuinely inaudible case (no depth, or an envelope that
collapses instantly) still degrades to the fixed defaults.

**PASS-1 EVIDENCE, CORRELATIONAL, NOT ISOLATED (s3ked, 2026-09-06).** Two
predictions from this hypothesis were tested against captures already on disk
and both held. Programs were split by each one's own velocity ramp — a
data-derived discriminator that needs no slot map, after eosed found the MPC
row's asserted order scrambled — and the split reproduced the family split
exactly, two clusters with no overlap (ramp 2.81–2.85 for the six at corner 14,
26.27–27.43 for the six at corner 15).

    prediction 1  strings slope steeper than organs
                  organs  -6.07 dB   strings -28.52 dB   difference 22.45

    prediction 2  the organs' slope concentrated at the top of the range
                            k36     k48     k60     k72     k84   k36->k72  k72->k84
                  organs -20.17  -20.41  -20.54  -21.54  -26.24    -1.37    -4.70
                  strings-28.50  -38.89  -44.14  -47.39  -57.02   -18.89    -9.63

The second was read here as the load-bearing one and that reading does not
hold. **The organ step at k72→k84 falls INSIDE a single keygroup** — the organs'
middle keygroup spans 67-91 with root 72, so k72 and k84 are the same sample
stretched +12. An octave of sample stretch explains the step as well as a corner
crossing does, and this grid cannot separate them. Two things were wrong here in
sequence: first "exactly where 1046 Hz crosses the 756 Hz corner", which a
five-point octave grid cannot place at all; then the fallback that it at least
BRACKETS a corner crossing, which assumes the step is a filter effect. **It is
one of two candidates, not evidence for either.** The strings slope from the
bottom — the shape a corner
below every fundamental produces. "Strings are darker than organs" does not
predict a flat-then-drop knee at k72→k84.

**NO TARGET-SIDE MAGNITUDE SHOULD BE QUOTED FROM THIS.** Three successive
figures were derived here and each was withdrawn: ~21 dB, then ~19 dB against a
corrected 3.5 dB bound, then 22.24 dB against eosed's re-corrected 0.21 dB. All
of them rest on comparing one group's slope with another's, and the keygroup
geometry says that comparison is not like-for-like — the 4-keygroup strings are
measured across three sample changes at near-native pitch, the 3-keygroup
strings through four octaves of stretch inside ONE keygroup, and the organs
across a boundary at k72. **Three groups, three different mixes of filter
response and sample stretch.** The residual may be real; it is not a number this
data can produce. Also note eosed's own contribution to it was retracted
separately as an anchor artefact.

**THE STRING GROUP IS TWO POPULATIONS AND THE CAUSE IS NOT KNOWN.**
s3ked found their string slopes bimodal by 15 dB (-36.77/-36.38/-35.28 against
-21.12/-21.10/-20.44) on exactly the 4-keygroup / 3-keygroup division, which the
depth path cannot explain since depth is uniformly 0 across all six.

**The mapping is settled from the source.** Keygroup counts and ranges come
straight from the zone structure, so the sub-groups are identified:

    preset  2, 9, 10   4 keygroups   12-56  57-69  70-79  80-127   roots 50/62/74/86
    preset  3, 11, 12  3 keygroups   12-79  80-91  92-127          roots 60/60/60
    organs (6)         3 keygroups   12-66  67-91  92-108          roots 48/72(/60/84)

**A RETRACTED CLAIM, RECORDED BECAUSE IT WAS ACTED ON.** This section first said
presets 3, 11 and 12 were one sample stretched across the keyboard. They are
not — they carry THREE distinct samples each; all twelve programs are
multisampled. The error was reading a shared `root_key` of 60 across their zones
as a shared SAMPLE, without checking the sample names, which are different. The
correct statement is narrower: across the MEASURED GRID, presets 3, 11 and 12
play keys 36/48/60/72 from a single keygroup (12-79, shifts -24/-12/0/+12) while
2, 9 and 10 change keygroup at every grid step and stay within 2 semitones of
native.

**The directional argument built on it is refuted.** Extra stretch predicts the
3-keygroup group slopes MORE; it slopes 15 dB LESS. No mechanism is offered here
in its place. Two spectral arguments from layout have now been wrong in this
investigation (this one and the 12 dB/octave prediction), and the common factor
is inferring where energy sits from the zone map instead of measuring it.

**A measurement artefact worth carrying forward.** For presets 3, 11 and 12 the
k72->k84 step crosses a keygroup boundary at key 80 and changes sample, while
keys 36-72 are all within one keygroup. For 2, 9 and 10 every grid step crosses
a boundary. So k72->k84 is not comparable between the sub-groups the way the
other steps are, and that is in the material -- no writer fix moves it.


**Still not isolation.** DEPTH remains collinear with family in every one of
these numbers, and this is pass 1, single capture. The A/B/A byte change is what
separates a writer effect from a material one; it now has a shape target rather
than a hunch — writing DEPTH 33 to a string keygroup should collapse its k36→k72
slope from 18.89 dB toward the organs' 1.37 and move it to the flat-then-drop
shape. The organs serve as an empirical answer key because at note-on both
envelopes are at full level and the peak corners nearly coincide (7772 vs 7858
Hz); the proxy degrades later in the window as the organ settles at 756 Hz and
the depth-33 string heads back to 22.6.

**LIFTING THE GATE IS NOT BY ITSELF THE FIX.** Added 2026-09-06. The AKAI
scales the ENV2 corner by the envelope's LEVEL — `akai_env2_target_hz(base,
sustn2, depth)` — so with SUSTN2 0 a written depth changes nothing about where
the note settles:

    string/pad, as written              peak    22.6 Hz   sustain   22.6 Hz
    string/pad + DEPTH 33 only          peak  7858.0 Hz   sustain   22.6 Hz
    string/pad + DEPTH 33 + SUSTN2 60   peak  7858.0 Hz   sustain  812.9 Hz
    organ, as written (FILFRQ 14)       peak  7772.3 Hz   sustain  756.1 Hz

Lifting the `sustn2 <= 0` return therefore buys a bright transient that closes
again, while the K2000 holds its corner open for the 9.4–35 second decay. A real
fix needs the depth AND a DEC2 long enough to carry it. We already write DEC2 80
on these keygroups, about 6.4 s for 60 dB on `_AK_DECAY1_RATE`, and that law
tops out near 40 s at DEC2 99 — so the 35-second program sits at the edge of
what the machine can express even with the gate lifted. **`_AK_DECAY1_RATE` was
measured on the AMPLITUDE envelope; that ENV2 shares it is an assumption, not a
measurement, and the fix should not be designed on it without a check.**

Consequence for the isolating experiment: a sustained-RMS window cannot see this
at all, since the sustained corner is identical with and without the depth. The
delta lives in the attack and decay, which is also where the K2000's own filter
decay lives.

**THE SUSTAIN SPLIT IS FULLY CONFOUNDED — it cannot confirm this.** Added
2026-09-06 after checking the twelve programs: the six with filter-env sustain 0
are *exactly* the six string/pad programs, and the six with sustain 0.61 are
*exactly* the six organs. The split by DEPTH is the same split as by instrument
family, sample set, and resting corner (23.2 vs 20.7 Hz). It can FALSIFY — if
the DEPTH-0 six come back no darker, the depth path is not doing much — but it
cannot support the hypothesis, because "darker" is equally explained by them
being different instruments. **The isolating test is to write a non-zero depth
to one DEPTH-0 program in RAM and re-measure the same program**: same material,
one byte different. Target DEPTH 33, the value the organs already get, which
moves the corner from 22.6 Hz to 7858 Hz at the peak (the ceiling binds before
the source's 10800 cents do).

**No predicted magnitude is offered here, on purpose.** A first attempt modelled
each note as a sine at its fundamental against a fixed 22.6 Hz 2-pole corner and
produced 12 dB per octave of key — 48 dB across k36→k84, against the 17.29 dB
actually measured. Three times too steep. These are broadband multisamples and
their RMS through a fixed lowpass does not fall at the filter's slope, so the
arithmetic does not transfer. Take the sign and the same-program pairing from
the experiment and let it set the size.

**Do not apply this without a measurement.** It changes half the keygroups on
every KRZ- and SFZ-sourced conversion, in the loud direction, and the AKAI's
own ENV2 decay law is what decides whether a 35-second K2000 decay is even
representable. The check that separates it from [§AKAIFLOORSPAN](AKAIFLOORSPAN) below needs no
new hardware pass: if KR→AK darkness splits cleanly between the six sustain-0
programs and the six sustain-0.61 ones, this is the mechanism.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
