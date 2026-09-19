# §ATTACKTRUNCATION — a patch whose attack outlasts the probe is scored on its ramp (2026-09-07)


The matrix harness holds every probe note for **HOLD = 2.0 s** and analyses the
note plus 0.4 s. A patch whose amplitude attack is longer than that is released
before the envelope has climbed, so the peak-finder reports whatever level the
ramp had reached — **not the patch's level**.

One preset in the re-measurement hit this:

    harness                HOLD = 2.0 s
    the affected preset    env_attack = 5.46 s   <- released at 36% of its attack
    every other preset     env_attack = 0.00 s

It measured **-61 dB against peers at about -33**, reproducibly (-61.0 and -61.3
on two runs), and it is the loudest-third material in the bank at source (+3.2 dB
above the bank median in the built bank, +4.6 dB in the original WAVs).

**CORRECTED THE SAME DAY, ONCE A SOURCE COLUMN EXISTED. The conversion is NOT
faithful, and this note originally said it was.** The reasoning was: the source
XPM asks for a long attack, we wrote a long attack, the probe is shorter than
the sound, nothing is broken. Every step was checkable except the first — and
the first was an inference from a parameter, not a measurement of the source.

When the source instrument was finally captured, it sounded well inside the
probe, and so did two of the three conversions:

    MPC SOURCE          attack ~1.0-1.8 s   peaks -35..-39 dB   SOUNDS
    K2000 conversion    attack ~0.8-2.1 s   peaks -51..-55 dB   SOUNDS
    AKAI  conversion    attack ~0.8-1.7 s   peaks -43..-51 dB   SOUNDS
    E4B   conversion         --             peaks -61..-68 dB   SILENT x4

**The written E4B carries `env_attack = 5.458 s` against a source that reaches
level in about 1.5 s.**

**FIRST LOCALISATION WAS WRONG, corrected an hour later.** It read: "the XPM
parser is shared, so a read-side error would appear in all three conversions;
it appears in one, therefore the E4B writer is the defect." The premise held and
the conclusion did not. The model carries **5.5826 s** straight out of the XPM
parser, and all three writers receive it — the E4B writer encodes it faithfully
(the E4XT's peak arrives near 6 s, exactly as written). **The other two writers
under-encode**, so their errors cancel the law's and they land near the truth by
accident. Only the faithful path exposes the fault.

**The defect is the attack law itself.** `VolumeAttack 0.906250` maps to 5.58 s
under the 2.x constants this file selects, or 11.4 s under 3.x. The instrument
reaches level in ~1.5 s. **[§MPCENV](MPCENV)'s curve was fitted from DECAY values read off
the firmware's display, and confirmed acoustically on a decay; the note records
attack as "read at 32 clicks" — one knob position, from the display.** The
attack segment has never been measured as audio, and this is the first point on
it.

**Settled on hardware the same day, and the direction REVERSED.** Rather than
guess a scale factor from one point -- which would have been the velocity-pivot
error ([§KRZFAMILYTRIM](KRZFAMILYTRIM)) committed knowingly -- `gen_xpm_envelope_test.py` gained
`XPM_VOL_ATTACK.xpm`: nine keygroups sweeping `VolumeAttack` 0..1, sustain full
and release short so only the rise is audible. Captured at a **35 s hold** and
measured from audio:

    value   measured 10-90%   /0.704 = full   3.x law    err
    0.625        0.448             0.636        0.629    +1.2%
    0.750        1.598             2.270        2.279    -0.4%
    0.875        5.797             8.234        8.262    -0.3%
    1.000       21.017            29.854       29.947    -0.3%

**measured/law = 0.704, sd 0.005 across four decades** -- a constant ratio, i.e.
the law gives the full rise and 10-90% is a fixed fraction of it. **The 3.x law
is correct, and this is the first ACOUSTIC confirmation of its ATTACK segment.**

**THE PREMISE OF THIS NOTE WAS WRONG.** It said the instrument "reaches level in
about 1.5 s". That number came from a source capture taken at the **2.0 s hold**
-- truncated by the very effect this note describes, applied to the source
instead of the conversion. The real rise at that value is ~8 s (10-90%). So the
E4B attack was **too SHORT, not too long**, and the earlier entry claiming a
3.5x inflation had the sign backwards.

**The defect is the law SELECTION, and it is fixed.** `is_mpc3_xpm()` picks the
curve by container format -- gzip+JSON means 3.x, XML means 2.x. But the timing
belongs to the **firmware that plays the file**: 3.x firmware loads XML programs
and times them with its own curve. The program that exposed this is XML,
declares `Application_Version 2.8.0.39`, and is played on 3.9.1.2. The
calibration sweep proves it independently -- our generator writes XML, and it
followed the 3.x law exactly. Selection now follows `MPC_ENV_FIRMWARE`
(default 3); a file destined for a genuine 2.x machine sets it to 2. Regression
test fails with the default reverted.

**What the whole sequence cost, and what would have prevented it:** a
display-derived law, never checked against audio on the segment that mattered,
plus a probe shorter than the thing being probed -- on BOTH sides of the
comparison. Every number involved was well-formed at every step.

The measurement mechanism in this note is still exactly right — a patch whose
attack outlasts the probe is scored on its ramp, and the hold-8 s control proves
it. What was wrong was the *cause*: not a faithful long attack meeting a short
probe, but an attack we lengthened by a factor of three.

**The general lesson is sharper than the specific bug.** A conversion was
declared faithful by comparing our output against our own reading of the source
file. Both sides of that comparison came from the same parser, so it could not
fail — the same shape as [§READNEVERFAILS](READNEVERFAILS), reached through a parameter rather
than an interface. **"Faithful" is a claim about the instrument, and only a
capture of the instrument can support it.** Three sessions accepted this for an
afternoon because the story explained every observation available at the time.

**Why it resisted diagnosis for most of a day.** It presents as a level fault, so
everyone looked for an attenuator: trim, cord, envelope sustain, sample gain.
There is no attenuator. It also reads quiet on **every** target, which looks like
a shared upstream cause and is instead every writer faithfully carrying the same
long attack into the same too-short probe. And it is perfectly reproducible, so
the usual tell of a measurement artefact — instability — is absent.

**CONFIRMED ON HARDWARE with a control, 2026-09-07.** Same program, same note,
two holds — and a second program with a 0.000 s attack as the control:

    prog   attack   hold 2.0 s   hold 8.0 s   change
      0    5.458 s    -60.85       -37.47     +23.4 dB
      3    0.000 s    -35.50       -35.44      +0.06 dB   <- CONTROL

The control is what makes it conclusive rather than suggestive: a longer window
does not inflate the peak, so the swing is specific to the long-attack program.
The measured ramp climbs -79 / -64 / -53 / -42 dB at 1 / 2 / 4 / 6 s and then
falls, i.e. an attack completing near the file's 5.458 s followed by decay. The
2.0 s hold catches it **22 dB below its own peak**.

**Not fully explained: the 8 s reading lands ~2 dB below its control** (-37.47
against -35.44). The ramp samples show the true peak before 6 s, so the peak is
probably landing between samples and the window already catching decay — but
that is a hypothesis. The mechanism accounts for **~23 of 25 dB**; the residual
is unestablished and should not be written up as closed.

**Scanned the whole campaign: 1 preset out of 37, across 6 banks.** The
distribution has no boundary cases to argue about — one preset at 273% of the
hold, and every other preset at **exactly 0.000 s**. Nothing sits near 1.5 s. So
no other row is affected, and since attack comes from the source model, the same
scan covers what the other targets inherit.

The check has to be run per campaign, not once, and the threshold must be well
below HOLD — a patch does not need to exceed the hold to be measured mid-ramp:

    for every voice:  env_attack > HOLD/2  ->  suspect
                      env_attack > HOLD    ->  the row is a ramp reading

**Rule.** Before explaining a quiet outlier with a parameter, check that the
patch had time to sound. A level measurement is only a level measurement if the
note reached its level. Sits beside [§BALANCEUNDEF](BALANCEUNDEF): both are cases where the
number is well-formed, stable and meaningless because the measurement's
precondition was not met.

**The reproducibility figure is what made this arguable.** Two runs of one route
45 minutes apart gave 44 cells, mean -0.002 dB, sd **0.010 dB**, max |diff|
0.05 dB. At hundredths of a dB, a reproducible -61 cannot be a flaky capture, so
it had to be a real property of the setup. Without that figure the same
observation is equally consistent with a bad capture, and most of a day was lost
to exactly that ambiguity.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
