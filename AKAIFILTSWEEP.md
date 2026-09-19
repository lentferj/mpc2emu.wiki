# §AKAIFILTSWEEP — the four AKAI zeros are NOT faithful (conclusion WITHDRAWN)

> **This finding was withdrawn.** It is kept for the trace of how it was reached and why it failed; do not build on it.


**Status:** resolved 2026-09-05 by SysEx intervention on hardware. **No writer
change indicated.** The score needs a flag, not a fix.

Four AKAI rows scored 0.000-0.215 on `vel_key_spread` — the velocity law
varying across the keyboard. They separate perfectly on one parameter:

    ch  conf    vel->filt depth   FILFRQ
     2  0.000         9             49
     3  0.215         9             49
     8  0.000         9             49
    10  0.000         8             42
     7  0.712         1             65
     5  0.852         9             78
     4  0.830        10             99
     9  0.923        21             99      <- LARGEST depth, best score
     6  0.940         0             99
    11  0.756         0             99

Every failure at FILFRQ <= 49, every pass >= 65 — and ch9 carries the deepest
velocity->filter in the set while scoring 0.923, so depth alone is harmless.

**Everything the writer emits is faithful to the source:**

* **Cutoff** — source 58 Hz -> FILFRQ 49; 2626 Hz -> 99; 1359 -> 99; 41 -> 42.
* **Key tracking** — we write `filter_keyfollow = 0` and the MPC source's own
  `filter_keytrack` is **0.0**. There is none to carry.
* **Routing** — `mod_source_filt1 = 5`, `mod_src_amp = 6` on all ten programs,
  clean rows included, so nothing discriminates at program level.
* **And the representation loss runs BACKWARDS for a bug.** The failing rows
  reproduce their requested sweep to within **1.7 % and 4.8 %**; the passing
  rows lose **49 % and 52 %** to saturation. The clean scores belong to
  programs whose velocity->filter we largely threw away because their corner
  was already wide open.

**Confirmed on hardware by a NEGATIVE CONTROL, not by ablation** (s3ked,
RAM-only SysEx, programs restored and read back). Statistic: RMS of
conversion-minus-source over v32..127, mean removed; spread = |k84 - k36|.

    ch2 baseline       spread 4.01
    B  ch2 FILFRQ->99  spread 0.36    predicted collapse   HELD
    ch9 baseline       spread 0.47
    C  ch9 FILFRQ->49  spread 9.47    predicted RISE       HELD

**C is the load-bearing result.** Closing a healthy row's corner — one byte in
RAM, depth untouched at 21, identical conversion output — drove it from 0.47 to
9.47 dB. Removing a fault proves little, since anything that quiets a signal
does that; **predicting a new failure in a healthy row is falsifiable and it
fired.**

**Mechanism.** At ~58 Hz with ~5081 cents, the corner sweeps 58 Hz to ~1100 Hz —
across the fundamentals of keys 36-84 (65-1046 Hz). Where it crosses each note
decides that note's level, so any difference between the MPC's filter and the
AKAI's lands differently at every key. At that corner **the sweep is the only
reason the upper keys sound at all**, which is why it carries the key
dependence.

**Ablation A (depth -> 0) looked like a partial failure and was not.** It
silenced key 84 outright — `peak@v127 -61.27`, margin 11.79, **0 of 9 cells
clearing the floor** — so its apparent 5.56 dB residual was noise-floor
arithmetic. A hypothesised second modulation path (`V_ENV2` via `MODVFILT3`)
was proposed to explain that residual and is **not needed**; there is no
residual. Check that an ablation left signal to measure before explaining what
survived it.

**Consequence for the matrix.** These four rows should carry a flag —
*faithful conversion of a design two filters cannot render identically* — not a
0.000 that reads as a converter defect. The score is measuring a real
divergence and attributing it to the wrong cause.

**Process note.** My "<1.5 dB" prediction for A and B was framed on a five-key
spread of conversion-minus-source and tested against a two-key span difference
on the conversion alone — different quantities, so the threshold was not fairly
testable as written. Recomputing from the peer's raw per-note peaks fixed it in
one pass, which is the argument for sending raw measurements rather than only
summary statistics.

### [§AKAIFILTSWEEP](AKAIFILTSWEEP) addendum — the calibration was measured and CONFIRMS the writer

**Status:** measured 2026-09-05 (s3ked sweep, FILFRQ 0..44, noise source).
**Negative result: no writer change indicated.**

The sweep was commissioned because `akai_filter_byte`'s measured curve covered
only FILFRQ 40..84 and every failing AKAI row sweeps below it. Two independent
analyses of the same 46 captures — s3ked's fit and ours, sharing no code:

    byte    ours      s3ked    pre-existing curve
     44   184.6 Hz   182 Hz          --
     40   136.2 Hz   135 Hz        138 Hz
     36    93.8 Hz   ~95 Hz           --

**Agreement to ~2 % at the join**, which is what the deliberate 40..44 overlap
was for.

**And the practical answer is that it changes nothing:**

    program     source Hz   byte TODAY   byte from the sweep   change
    ch2/3/8         58.4        28             28.8            +0.8
    ch10            41.0        23             24.1            +1.1
    ch7  (0.712)   703.0        62             61.8            -0.2

Under one byte everywhere. **The corner was never mis-mapped**, so the four
failing rows are not a calibration fault, and Test C's explanation stands: two
different filters render the same deep sweep differently.

**Reliable floor.** Ours is byte **32 (~81 Hz)**, one notch more conservative
than s3ked's 28. Below that the low-frequency plateau itself falls (+0.8 dB at
byte 40, -2.9 at 28, -12.7 at 20, -36.4 at 0), so once the corner descends past
the 45-75 Hz reference window a "-3 dB corner" has nothing to be relative to.
s3ked reached the same conclusion from the skirt slope degrading (-12.2 dB/oct
at byte 44 falling to -2.8 at byte 8) and refused bytes 0-7 outright on the
floor gate.

**Slope disagreement, resolved by a third source.** s3ked fitted 7.03
bytes/octave, we fitted 9.20 over bytes 32..44. The **pre-existing table** runs
138 Hz->40, 80->32, 58->28, 41->23, i.e. **~9.7 bytes/octave** — so the old
curve and the new captures agree and 7.03 is the outlier, most likely from
including the degraded low points in the fit.

**A stale docstring that was quoted as fact.** `akai_filter_byte` documents
"below 147 Hz -> 44, the measured floor". **The code does no such thing** — it
extrapolates smoothly to byte 13 at 20 Hz. That comment was cited as the reason
dark programs were being clamped, and the claim came from reading the comment
rather than running the function. Fix the docstring.

**s3ked's §17 is disproved and they are recording the disproof.** That note
held `FILFRQ` to have *no effect at all* — "ratio 1.00 over the whole range",
corner stable at 14.1 kHz across bytes 0..85 — against 182 Hz -> 52 Hz and
27.6 dB of level change measured here. The likely cause fits the week's
pattern: an unneutralised route holding the filter open, i.e. **a check that
ran cleanly and measured nothing.**

**Outstanding:** the curve is one key, one velocity, one source, FILQ 0. Not
urgent while it merely confirms the existing table, but it should be checked at
a second key before anyone leans on the low end.

### [§AKAIFILTSWEEP](AKAIFILTSWEEP) CONCLUSION WITHDRAWN — the filter ENVELOPE was dropped

**Status:** the writer bug is found and fixed 2026-09-05
(`_akai_env2_depth`). **Everything above concluding "faithful, not a writer
defect" is wrong**, and the reasoning failure is worth more than the retraction.

**Jan's question is what broke it: "our conversion is faithful, but creates a
non-sounding result from a sounding source?"** Those cannot both be true, and
the contradiction was in the evidence the whole time.

**The measurement that settles it.** MPC source, ch2 `the ch2 lead program`, key 84,
v127 — spectrum relative to its own peak:

    50-100 Hz   -94.8 dB      1-2 kHz    -69.3 dB
    100-200     -93.2         2-5 kHz      0.0     <- the peak is HERE
    200-500     -85.7         5-10 kHz   -30.8

**A 58 Hz lowpass cannot produce a spectrum peaking at 2-5 kHz.** The MPC is
not sitting at its resting corner, because the source carries
`filter_env_cents = 6418` — a filter envelope lifting the corner **5.35
octaves to about 2.4 kHz on every note-on**, decaying back to a sustain of 0.

**And we wrote that envelope's depth as ZERO.**

    ch   source filter_env_cents   AKAI env2_depth written
     2         6418                      0
     3         6418                      0
     5         6418                      0
     8         6418                      0
     4        11409                      0
     6        11409                      0

**The cause, one line in `_akai_env2_depth`:**

    if not cents or sustn2 <= 0:
        return 0

The same function's own comment records that dividing the depth by `SUSTN2`
was a bug, fixed on 2026-08-25 ([§AKAIENV2PEAK](AKAIENV2PEAK)), because "that double
application is what silenced the attack transient: on a percussive envelope
(SUSTN2 15) it made the written sweep fifteen times too small". **The division
was removed and the guard was left behind.** At SUSTN2 = 0 it does not make the
sweep fifteen times too small — it removes it. Depth is the sweep at FULL
envelope level, divided by `AKAI_ENV2_FULL_LEVEL`, so it must not depend on
sustain at all; the guard contradicted the design it was sitting in.

**Every plucky or percussive filter sound decays to zero sustain**, so every one
of them converted to the AKAI with no filter sweep. Six of nine programs here.
Where the resting corner is also dark (FILFRQ 49) the result is an instrument
that never opens: bright source, near-silent conversion at the top of the
keyboard.

**Fix:** guard on `cents` only. Depth becomes 19 for ch2/3/8, 7 for ch5, and
correctly stays 0 for ch4/ch6 whose corner is already wide open. 570 tests pass.
**Not hardware-confirmed yet.**

**How the wrong conclusion survived so long.** Every parameter we compared
matched — cutoff, key tracking, routing, velocity->filter depth, and the
FILFRQ calibration curve, which a dedicated hardware sweep confirmed to within
one byte. Five checks agreed, and the conclusion "faithful" followed from all
five. **The parameter we had dropped was not among the ones we were comparing**,
and no amount of agreement between the others could reveal it. A negative
control (Test C) reproduced the *symptom* by closing a healthy program's filter
and was read as confirming the mechanism — it confirmed that a dark corner
causes the symptom, which is true and was not the question.

**What would have caught it earlier: comparing the OUTPUT, not the parameters.**
One spectrum of the source, showing energy at 2-5 kHz where a 58 Hz corner
allows none, refutes "faithful" immediately and needed no hardware at all. It
was available from the first source capture, hours before the E4XT and K2000
columns were even built. Related: [§GATESUBJECT](GATESUBJECT), [§NOISEFLOOR](NOISEFLOOR), [§ANCHOR](ANCHOR).

### §AKAIENV2GATE — the env2 depth is multiplied by SUSTN2, and our fix was inert

**Status:** 2026-09-05. The one-line "fix" recorded above is **REVERTED**. The
underlying fault is real but larger, and the representational choice is open.

The fix — removing the `sustn2 <= 0` guard so a depth is written — **does
nothing on the machine.** s3ked measured it on ch2 before applying the patch to
the other rows:

    baseline                          k84 peak@v127  -41.03   3/9 cells clear
    MODVFILT3 -> 19                   k84 peak@v127  -40.99   3/9    +0.01 dB
    MODVFILT3 -> 19, SUSTN2 -> 50     k84 peak@v127  -22.17   5/9   +18.86 dB

**One hundredth of a decibel.** The third line is the positive control and is
the only reason the second means anything: it shows the route is live and
identifies what blocks it. A null without that control would have read as "the
envelope theory is wrong".

**Why: s3ked's §156 gives `octaves = 0.002612 * SUSTN2 * depth`.** At `SUSTN2`
0 the depth is multiplied by zero. **And the coefficient is already in our own
constants:**

    ours:  AKAI_ENV2_OCT_PER_UNIT = 0.002612    AKAI_ENV2_FULL_LEVEL = 99
    §156:  octaves = 0.002612 * SUSTN2 * depth

Same coefficient; we multiply by a constant 99 where the machine multiplies by
`SUSTN2`. **So our depth is too small by 99/SUSTN2 for every source whose
filter envelope does not sustain at full level** — not only the four at zero.

**The guard was not a fossil contradicting its function; it was the last piece
of the older model that still accounted for the hardware.** The note above
called it "a leftover contradicting the design it sits in". That is backwards:
the design changed on 2026-08-25 and the guard is what survived. Removing it
deleted the only remaining term that knew about `SUSTN2`.

**Open, and it decides the policy:** whether `SUSTN2` gates the whole envelope
or only where it settles. With `ATTAK2` 0 / `DECAY2` 57 / `SUSTN2` 0 the
envelope still rises and decays, so a depth scaling with the *instantaneous*
level would give a bright transient that a 0.9 s peak window could not miss.
None appeared. But that is one point in the parameter space, and it is exactly
where the two models differ most. **Test D**: `SUSTN2` 0, depth 19, `DECAY2` as
slow as it goes — a long decay makes any transient unmissable.

**If Test D is null the choice is forced**, because faithfulness to `SUSTN2` and
carrying the sweep become mutually exclusive. From §156 with depth clamped at
50, reaching the source's 5.35 octaves needs `SUSTN2 * depth = 2048`:

    SUSTN2 41, depth 50  -> 5.35 octaves SUSTAINED -- the filter never closes
    SUSTN2 25, depth 50  -> 3.26 octaves sustained
    SUSTN2 10, depth 50  -> 1.31 octaves sustained
    SUSTN2  1            -> needs depth 2048, far past the +/-50 clamp

A straight choice between a note that never opens and one that never closes.
**Test E** picks the point on that continuum by measurement rather than taste:
ch2 at `SUSTN2` 0/10/25/50 with depth 50, capturing the spectrum **over time**
and scoring which trajectory best tracks the MPC source, which sweeps bright at
onset and dark by ~0.66 s. Loudest is not the criterion.

**Note ch10 fails at 0.000 while already carrying `SUSTN2` 23 / depth 22**, so
it has a working sweep and a different fault. Two problems were stacked here.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
