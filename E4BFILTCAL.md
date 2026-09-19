# §E4BFILTCAL — Cutoff, resonance and zone-gain measured on the E4XT (2026-07-31)


Measured with the second open-HW-RE bank, driven and captured by
`tests/re_banks/hw_measure.py`.

**Where the tap is, and why it matters.** Recording is from the JACK
*hardware capture* ports (`system:capture_15/16`), which is the E4XT's feed
into the interface. On this rig those same ports also feed an EQ whose output
goes through Sonarworks room correction to the monitors — so the recorder and
the monitoring chain are parallel taps on one source, and the measurement sits
upstream of both. Recording the EQ's or Sonarworks' *output* instead would
convolve every reading with a room-correction curve: spectra would tilt, every
−3 dB corner would move, resonance peaks would change height, and a
verification pass would reproduce the same error and read as a confirmation.
Verified before trusting any of the numbers below. The material is **white noise**, chosen after
the first attempt used a 110 Hz harmonic saw that ran out of content at
2.6 kHz and left most of the cutoff range unmeasurable.

### Cutoff position → Hz: our model is wrong above about 0.3

The −3 dB corner, read off the noise spectrum in 1/6-octave bands:

| position | measured | `hz_to_e4b_cutoff` model | measured / model |
|---------:|---------:|-------------------------:|-----------------:|
| 0.0 | 133 Hz | 57 Hz | 2.34× |
| 0.1 | 168 Hz | 102 Hz | 1.64× |
| 0.2 | 238 Hz | 184 Hz | 1.29× |
| 0.3 | 378 Hz | 331 Hz | 1.14× |
| 0.4 | 534 Hz | 594 Hz | 0.90× |
| 0.5 | 755 Hz | 1068 Hz | 0.71× |
| 0.6 | 1068 Hz | 1919 Hz | 0.56× |
| 0.7 | 1199 Hz | 3447 Hz | 0.35× |
| 0.8 | 1903 Hz | 6194 Hz | 0.31× |
| 0.9 | 3390 Hz | 11130 Hz | 0.30× |
| 1.0 | >20 kHz | 20000 Hz | — |

Log-linear fit over 0.0–0.9: **`Hz = 125.9 · e^(3.494 · position)`**, r = 0.9958.
That implies ~126 Hz at position 0 and only ~4.1 kHz at position 1, against the
57 Hz / 20 kHz the current constants assume.

**Position 1.0 is a bypass, not the top of the curve.** It measures wide open
(>20 kHz), which is nowhere near the fitted trend's 4.1 kHz — so the control
is an exponential sweep up to roughly 4 kHz with a fully-open endpoint, not a
single exponential to 20 kHz.

**Consequence.** Parsers that specify a cutoff in Hz (SF2, EXS24, GIG, SFZ)
run it through `hz_to_e4b_cutoff` to get a position. Because the real curve is
much shallower, a request for 3.4 kHz picks position 0.70 and the hardware
delivers **1.2 kHz** — roughly an octave and a half too dark. The error is
small below ~400 Hz and grows to 3× by the top of the sweep.

*Caveats:* one filter type (4-pole lowpass), and the −3 dB corner is our
definition, which need not match E-mu's design frequency. Neither explains a
3× divergence.

### Resonance: clean and monotonic

Peak boost over the passband, at cutoff position 0.4:

| resonance | peak boost | peak at |
|----------:|-----------:|--------:|
| 0.00 | +2.2 dB | 305 Hz |
| 0.20 | +7.7 dB | 604 Hz |
| 0.40 | +15.9 dB | 639 Hz |
| 0.60 | +23.3 dB | 668 Hz |
| 0.80 | +30.1 dB | 721 Hz |
| 0.95 | +37.1 dB | 750 Hz |

Monotonic, roughly 39 dB per unit, and the peak converges on the corner as Q
rises. Nothing self-oscillates at 0.95 — broadband level actually falls
slightly as resonance concentrates energy. No change needed.

### Per-zone gain: the label is dB, the behaviour is not

13 points, identical source, filter open, only `ZoneMapping.volume` varying:

| requested | measured | error | measured/requested |
|----------:|---------:|------:|-------------------:|
| −2 dB | −0.91 | +1.09 | 0.46 |
| −6 dB | −2.97 | +3.03 | 0.50 |
| −12 dB | −7.28 | +4.72 | 0.61 |
| −18 dB | −11.54 | +6.46 | 0.64 |
| −24 dB | −18.05 | +5.95 | 0.75 |

The delivered fraction climbs from 0.46 to 0.75, so this is a curve, not an
offset — a 3-point correction could not have captured it, which is why the
ladder was rebuilt with 13.

**Why this slipped through.** `vpar[54]` is documented as "signed byte, dB;
0 = unity — hardware-confirmed 2026-07-26", and `_zone_entry` writes the dB
value straight in. That confirmation established that the **front panel
displays** the value we write; it never established that the **audio** matches
it. This is the same trap as [§E4BLEVEL](E4BLEVEL), where the amp-envelope sustain byte
read 50% on the panel and measured −46 dB. Two independent parameters have now
shown the same pattern, so *"the panel agrees"* should not be recorded as
hardware confirmation of a level law again — only a measurement counts.

### Both corrections are now HARDWARE-VERIFIED (2026-07-31)

Fixed in `writers/e4b_writer.py`, inverted in `parsers/e4b_parser.py` so the
two stay exact inverses, and replayed on the E4XT through a bank built the way
a real conversion builds one — so a pass means *measured == requested*, with
no correction arithmetic at analysis time.

| ladder | result |
|--------|--------|
| **Cutoff**, 12 points 150 Hz–18 kHz | **12/12 pass** — including the four above 2920 Hz that the earlier fitted exponential would have clamped |
| **Gain**, 7 points 0 to −18 dB | **7/7 pass**, max error **0.34 dB** (was 6.5 dB uncorrected) |
| **Pan**, 7 points −1.0 to +1.0 | **monotonic across the whole range**, symmetric; −0.6 and −1.0 now 34.3 dB apart where they were previously identical |

All three re-verified 2026-07-31 after the cutoff law was replaced by the
measured table and pan was corrected from ×64 to ×32.

**Two false starts on the way, both worth remembering.**

*The correction was applied twice.* `convert.py` re-parses an E4B to build an
ISO, and the parser still read `vpar[60]/255` as a nominal position after the
writer began emitting a corrected byte. That broke the writer/parser inverse
property for every E4B→E4B conversion, not just the test bank — and it only
surfaced because the verification bank checked the *output*, independently of
the arithmetic that produced it.

*The first gain fit was contaminated.* It measured a strongly curved law; the
truth is almost exactly linear (~0.767 dB per byte unit, residual 0.33 dB).
Two candidate confounds were then measured directly and **both came back
flat** — output level does not depend on key (±0.00 dB across C1–C6 with a
non-transposing voice) and does not depend on velocity (+0.00 dB from 5 to
125). **So the reason the two datasets disagree by ~2 dB in the middle, while
agreeing at both endpoints, is still unexplained.** The linear law is the one
that verifies on hardware, so it is the one in the code; that is a stronger
claim than understanding the discrepancy, and the discrepancy stays open.

*How to actually close it (2026-08-11).* The honest description of that 2 dB
is **two numbers, each measured exactly once, differing by an amount neither
one carried an error bar for** — which was true of every hardware measurement
this project had taken until today. It is not noise — but see the correction below on
*how far* from noise.

*Correction, 2026-08-11, measured not assumed.* This note first said 2 dB is
**59×** the floor, from the 0.39 % instrument repeatability (0.034 dB). Wrong
denominator: that figure is the recording chain alone, and the quantity that
matters is how much the whole measurement — capture, segmentation, plateau
estimation — moves between takes. Two takes of the same sweep are in the
archive (`level_cal_take2/3.wav`), and running one analysis over both gives a
per-note difference of **0.30 dB mean, 0.39 dB max**, nine notes. That is **9×
larger** than the instrument figure, so the honest comparison is

    2 dB / 0.30 dB ≈ **6.7×** take-to-take scatter, not 59×.

*And 6.7× is still not the right comparison — a third denominator, 2026-08-12.*
s3ked, measuring `FILQ`: **"the null pass's 0.016 dB measured whether one path
repeats, not whether two paths agree — the real rms is 0.274 dB, 17× that."**

That is the exact shape of the 0.30 dB above. It was take2 against take3 through
**one** analysis, so it measures whether a single path repeats. The 2 dB gap is
between two *datasets* that may have been reduced by two different analyses —
and the denominator for that comparison is the **between-path** scatter on the
same data, which nobody has ever measured here. Their two paths differed by 17×
their within-path figure.

So the honest statement of the open item is now: 2 dB against a within-path
scatter of 0.30 dB, with the between-path scatter **unmeasured and plausibly
several times larger**. 6.7× is an upper bound on how anomalous the gap is, not
an estimate of it. That is the third denominator this note has used, and each
correction has moved the same direction — toward the gap being less remarkable
than it first looked.

It also cannot be computed from the archive, for the reason recorded below:
which analysis produced each dataset is written down nowhere.

Still comfortably real, and still with a cause. But 59× was a claim about a
quantity that was never the right comparison, and it would have made the gap
look far more anomalous than the evidence supports. **This is the project's
first error bar on a level measurement** — it was recoverable from the archive
because these two takes are of the same conditions.

Two things fell out of the same pass, both worth keeping:

* **The self-normalisation is sound.** `analyze_envelope_recording.py --mode
  level` divides each note's plateau by *that note's own attack peak*, valid
  only if the peak is constant across the sweep. Measured: constant to
  **0.01 dB** across all nine notes in both takes. A ratio pinned to its own
  peak would have produced errors that vanish at the endpoints and concentrate
  in the middle — exactly this discrepancy's signature — so this was a strong
  candidate, and it is now excluded.
* **The analyser silently drops notes.** Two of nine came back
  `(plateau too short)` in one take and were simply absent from the output. A
  sweep that quietly measures 7 of 9 points still prints a clean-looking
  table. The procedure, from s3ked's V_LOUD re-measurement of 2026-08-11 (cited by date and subject, not by hash — they rebase, and every hash this file cited on 2026-08-12 was orphaned within a day), where a 17 dB version of this
turned out to be a fault in the model rather than in the data:

1. Re-measure **both** configurations back to back in one session, with every
   parameter write read back to confirm it took.
2. `replicate(measure, n=3)` on each condition
   (`tests/re_banks/hw_measure.py`) so the comparison has a within-condition
   scatter to be judged against, then `separable()` rather than eyeballing the
   gap. Note its verdict is an effect size, not a significance test — see its
   docstring before reading 'undecidable' as 'no difference'.
3. Do not reach first for the ceiling explanation. A ceiling compresses the TOP
   of a curve; ours agrees at both endpoints and diverges in the middle, which
   is the wrong shape. A bad fit is consistent with many faults, so looking for
   support rather than refutation will find some.

Velocity and key are already excluded as confounds by direct measurement
(above) — worth keeping, because s3ked's fault was pinning a variable at its
extreme *without* that check.

*A diagnosis added and then withdrawn the same evening, 2026-08-11 — kept
because the withdrawal is the useful part.*

For about half an hour this note said the 2 dB was most likely an
**underdetermined quantity**, on the strength of s3ked hitting the same
signature on `ATTAK1` (two fits, each at r² 0.99991, disagreeing 13–20 %) and
on their 33 % disagreement between two implementations of "10–90 % rise"
inside one project, which had been attributed to unwritten choices about
baseline, truncation and peak estimation.

**Both legs were withdrawn by s3ked within the hour.** The 33 % was a plain
selection bug — one implementation took the last sample inside the 10–90 band
rather than the last of the first contiguous run, which reads long, as
predicted. `ATTAK1` and `ATTAK2` were both re-measured after the fix and
settled; two definitions sharing no arithmetic now agree to 0.19 % on the
exponent. Their published coefficients had never been more than 1.3 % wrong.
What had been wrong was the *confidence interval*, built by comparing two
implementations one of which was broken.

The line that survives, and it is the one to apply here:

> **A disagreement between two of your own tools bounds their difference, not
> the measurement's uncertainty.**

That is sharper than what it replaced, and it points the other way. Our two
gain datasets disagreeing by 2 dB is, first and most cheaply, evidence that
**one of our two analyses has a bug** — not evidence about the E4XT. s3ked
found the same selection fault three times in three hand-rolled selections,
each an aggregate taken over a whole record when the region of interest was a
small and varying fraction of it. Our two runs are exactly that shape.

So the revised order at the bench:

1. **Instrument before theorising.** s3ked burned two hardware runs on two
   plausible hypotheses about a NaN before a diagnostic that simply printed
   every intermediate answered it immediately. Print the intermediates of both
   analyses on the *same* capture first — that costs no bench time at all and
   would settle a tool-difference without the machine.

   **Attempted 2026-08-11, and it is blocked — for an avoidable reason.** The
   July captures survive (`~/temp/amp_level_cal/*.wav`) but **their schedules
   do not**: `play_sequence` returned the note on/off times and never wrote
   them anywhere. Segmenting an archived capture without its schedule is
   guesswork, and it does not degrade gently — two segmentations written half
   an hour apart read the *same* file as −55.1/−43.1/−30.1/−19.0 dB and as
   −24.8/−24.4/−24.6/−24.2/−19.2 dB. Both looked reasonable in isolation.

   One other thing the archive shows, and it is a candidate the ceiling and
   underdetermined-quantity hypotheses both missed: `models/common.py:434`
   records the sweep as *narrowband-analysed against the test tone's own
   frequency to reject recording noise floor*, while a broadband RMS of the
   same capture is a different measurement entirely — they diverge wherever
   the noise floor is a meaningful fraction of the signal. Whether the two
   datasets used the same one is **not written down anywhere**, which is
   precisely the gap. Do not treat this as the answer; treat it as the first
   thing to check, because it is checkable from the archive.

   `play_sequence` now writes a `.sched.json` sidecar beside every capture
   (note times, program, velocity, controls, device, capture ports, UTC
   timestamp), so this specific dead end cannot recur. It does not recover the
   July sessions.
2. Only if both tools agree on one capture does the disagreement become a
   fact about the sampler worth spending a session on.
3. Then the operational-definition question, and `replicate(n=3)`.

Note that r² cannot see any of this: both runs fit beautifully, and so did
both of s3ked's while one was broken. Goodness of fit measures agreement with
a model, never agreement with reality.

**Blocked on:** bench time only.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
