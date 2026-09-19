# §CORPUSRT — round-tripping the corpus, and the eight defects it found in two hours (2026-08-24)


**`tests/` is gitignored, so the harnesses are not in the repository.** Their
design is here for the same reason the noise bank's is: the last thing that
existed only as a file was lost, and six sections depended on it.

### The backup images are a local index of what is ON the machines

Jan's, 2026-08-24, and it changes how a bench session gets planned: instead of
asking a session what is resident, read the machine's own disk here and pick.

- **E4XT** — `SYNTHS/E4XT/Backups/HD0.img`, 19 GB, **already uncompressed and
  plain FAT32**. `7z l` lists it; `7z x` extracts individual banks. 25 banks,
  335 MB of content, all on the machine's own SCSI disk (which survives a RAM
  erase). Parsing them locally gives exact parameter bytes for any voice
  *before* anyone loads anything.
- **K2000R** — `SYNTHS/K2000R/Backups/*.img.lzo`, ~1 GB each, four dates.
  Decompresses with `lzop -d` to ~2 GB. The volume is **FAT16 with a `KMSI`
  OEM id and a BPB declaring ZERO heads and sectors**, which is why both `7z`
  and `mtools` refuse it — mtools says "the devil is in the details: zero
  number of heads or sectors". **Parse the BPB by hand and it reads fine**:
  bytes-per-sector at 11, sectors-per-cluster at 13, reserved at 14, FAT count
  at 16, root entries at 17, FAT size at 22; root directory at
  `(reserved + nfats * fatsz) * bps`, data area right after it.

  25 root entries, almost all category directories -- `-PADS`, `-ORGANS`,
  `-EPIANOS`, `-SYNTHS`, `-BAESSE` and so on -- plus `MASTER01.KRZ` and
  `NULL.KRZ`.

**Delete the decompressed K2000 image when done.** It is 2 GB and this disk sits
at 98%.

### What they are

Three scripts — `roundtrip_corpus.py` (AKAI), `roundtrip_e4b_corpus.py`,
`roundtrip_krz_corpus.py` — sharing `roundtrip_lib.py`. Each parses real
material, writes it back out, parses it again, and compares **one record per
sounding zone**, field by field, over the whole corpus.

**Why per zone rather than per structure:** a keygroup or layer COUNT may
legitimately change — keygroups identical but for key coverage merge on the way
in and split on the way out. Flattening to what the machine renders makes the
comparison survive a deliberate restructuring, which is the only kind worth
having.

**Why the field lists are not lists:** they come from the objects' own
`vars()`. A field the model or parser gains is compared from that moment,
without anyone remembering to add it. **A field nobody lists is a field nobody
checks**, which is exactly how the AKAI's filter key-follow byte went unread.

**Corpora:** ~26 000 AKAI keygroups on library discs; **131 third-party E4B
banks from five commercial libraries** (28 242 zones); **201 third-party K2000
soundsets** (7 197 zones); **679 EIII banks** pulled out of eight EMU3 volumes
(20 315 zones).

**The EIII corpus did not exist until 2026-08-24 and had to be dug out of two
layers.** The banks live inside EMU3 filesystem images, and several of those
images were still inside `.7z` and `.rar` archives — so no third-party EIII
content had ever been round-tripped. Extracted with
`emu3_os_file_audit.Emu3Image`: file type 129 is a standard file, 128 is the
machine's own OS code and is skipped. The source ISOs are deleted after
extraction; the banks are a fifth of their size and the disk is at 98%.

**EIII is the cleanest path we have** — 41 fields preserved exactly, one at
14.6%.

**THE E4B HARNESS RAN ON THE WRONG CORPUS AT FIRST**, and the mistake is worth
keeping. Its glob included our own output directory, and since the list is
sorted and truncated it ran almost entirely on banks we had written -- which
can only show that our reader and writer agree with each other. It reported 886
zones and a fairly clean sweep. Pointed at the third-party banks it reported
**28 242 zones and two fields wrong on 95% and 99% of them.** A corpus of your
own output is a mirror; agreement with it is not evidence.

### What it found, in two hours

        AKAI  filter_q            44.8% -> 0.1%   resonance never written back
        E4B   filter_resonance    60.5% -> 31.6%  poles cancelled itself out
        E4B   filter_env attack   77.4% -> ~0%    rate 0 read as 31 ms
        E4B   lfo1_to_pitch        8.8% -> 0%     triangle phase never undone
        KRZ   filter_keytrack     19.2% -> 0%     read since August, never written

**Every one is a pair of laws that were never each other's inverse**, and not
one had a symptom anybody had reported. Two of them — the rate-zero floor and
the resonance poles argument — were already written down as known and left.

### A seventh, and the one that ate an evening: THE SUBJECT BEATS

**Confirmed on the K2000, 2026-08-24.** A slow release fitted at r² 0.93 and
0.85 where the same rig and subject gave 0.999 at a faster setting. Every model
proposed fitted *worse*: linear-in-dB, linear-in-amplitude, a restricted common
window. FFT of the fit residuals, 204 uniformly sampled points:

        2.94 Hz   magnitude 151.9    peak-to-mean over bins 1-5: 22.4x
        1.96 Hz             128.8    residual range -8.2 .. +3.1 dB, std 2.47
        3.92 Hz             114.6

**1.96 / 2.94 / 3.92 is 1x, 1.5x, 2x** — several detuned oscillators, each pair
beating at its own difference frequency. The program's name says *stack*.

**Why it only appears at slow settings:** a fast release crosses the fit window
before a beat cycle completes and looks like a clean line; a slow one rides
several. So the SAME subject produces a textbook fit and an unusable one
depending only on how fast the thing being measured moves.

**What it cost:** a monotone-thirds pattern read as curvature, a 36% window
disagreement read as level-dependence, an amplitude-linear hypothesis, and a
claim of mine that "an envelope generator cannot do that" which was simply
wrong. **All of it was a straight line chasing a 2 Hz wobble.**

**The general rule: when every model fits badly and the same subject fits
cleanly under other conditions, suspect the subject, not the model.** And the
test is cheap — residuals against time, FFT or just count sign changes.

### COUNT THE CYCLES. An FFT peak at one cycle is not a period.

**The acceptance criterion above was wrong as first written, and it produced a
false positive within hours.** A clean single-oscillator subject — built for
this, no filter stage, no cords, envelope mode verified — returned a peak at
2.22 Hz with peak-to-mean 19.65 and `+ − +` residual thirds: every marker the
confirmed beating had.

**Cycles inside the fit window settle it:**

        confirmed beating   1.020 s window   1.96 / 2.94 / 3.92 Hz  =  2, 3, 4 cycles
        false positive      0.450 s window          2.22 Hz         =  1.00 cycle

**One cycle is the lowest bin an FFT can resolve.** Every residual curve, bow
or trend lands there by construction. `+ − +` thirds are one arch, not a
repeating wave. **A component you cannot fit two cycles of is not a
component.**

**The criterion needs a floor of at least two cycles — better three — inside
the window before a peak counts.** Peak-to-mean measures shape: it says nothing
about magnitude, and nothing about periodicity either.

**What the false positive actually was: CURVATURE**, which needs a narrower
window rather than a different subject — a different response entirely from
contamination.

**And one detail withdrawn on the same reasoning.** The confirmed beating's
1.96 / 2.94 / 3.92 was read here as "1 : 1.5 : 2, several detuned oscillators".
Those are **adjacent bins 2, 3 and 4**, which is equally what one component
with spectral leakage looks like. The beating conclusion stands on magnitude
(22x peak-to-mean, 11 dB of residual) and on the E4XT's independent case with
its LFO-frequency control. **The "several oscillators" reading was over-read.**

**Two consequences beyond the measurement.** It is a second independent
argument for a stationary calibration subject: **noise has no beat frequency**,
detuned musical material always does. And it was a candidate for the E4XT's
unexplained keygroup — which it then closed.

### It closed the E4XT knee too, and the CONTROL is what made it a result

Run on all nine clean-load captures (eosed, 2026-08-25, 0.5-20 Hz, cubic
detrend, Hann):

        capture        peak/mean   top three (Hz / magnitude)
        v1_n26            3.6x     19.32/34.5  13.53/16.5   6.76/15.0
        v3_n66            5.1x      4.83/10.7   3.86/ 7.4   5.80/ 4.1
        v5_n84            5.6x      1.93/43.8   2.90/34.7   0.97/27.5   <--
        v5_n96            2.1x      3.86/ 6.4   2.90/ 6.4  13.53/ 4.6

**`v5_n84`, the capture with the knee, is the only one whose release is
dominated by a low series, at four times anything else in the table**, and
0.97 / 1.93 / 2.90 is **1 : 2 : 3**. The K2000's was 1 : 1.5 : 2. Different
program, different machine, same shape.

**The control is the stronger half.** Every clean keygroup carries **3.86 Hz**
against a file whose LFO1 is **3.78 Hz** — so the estimator is finding real
modulation at a frequency predictable from the file *before* anyone measured
it. That rules out "beating everywhere with one louder" **and validates the
instrument in the same table**. The noise bank, same analysis: peak-to-mean
2.1-2.5x and magnitudes 7-11, against 4.9-12.2x and up to 127 on musical
material.

**Three separate things had been blamed for the top keygroup and none was the
envelope**: key scaling (excluded), the filter ([§E4BFENVUNIT](E4BFENVUNIT)), and now the
source beating against itself inside the fits.

**Held open deliberately:** the both-subjects skeleton divergence at slow bytes
(6-7%) is NOT thereby explained. It grows toward the slow bytes, which fits a
filter release finishing early; beating has no reason to worsen with the rate
byte. **A new answer is not a spare answer for the next open question.**

### A sixth: a metric that confounds the two causes it was built to separate

**Time-to-floor cannot tell a rate from a duration.** Measured on the K2000
2026-08-24, one release setting, three sustain levels:

        sustain 100%   0.545 s to floor
        sustain  50%   0.385 s
        sustain  15%   0.200 s

A **rate** predicts 0.545 / 0.490 / 0.395 (distances of 60, 54 and 43.5 dB
above a -60 dB floor). A **duration** predicts roughly constant. The measured
values fall 2.7x across the range and match neither -- the shape is close to
`time ∝ level^0.5`, which nobody had proposed.

**The metric is the problem, not the machine.** A release starting at 15% is
already two thirds of the way to the floor before it moves, so it arrives
sooner *whether it is a rate or a duration*. The measurement conflates where
the fall starts with how fast it falls.

**What separates them is the SLOPE, measured well above the floor** — constant
across sustain levels means a rate, changing means a duration. That is what
settled the AKAI's filter release the same evening: distance x2.02 gave time
x1.93 with the rate flat to a few percent, where two arrival times would have
been consistent with several wrong laws.

Note the shape of the near-miss: choosing a completion instant over a t-10 dB
crossing was CORRECT, and solved a different problem. **A guard against one
known trap is not a guard against the family.**

### A disagreement about a number is not a disagreement about the thing

Both cross-project "disagreements" of 2026-08-25 dissolved into **scale
mismatches**, and neither was an error:

- **Cutoff.** We reported position 0.1446; the machine reported byte 0. Not a
  conflict — our position is a measured mapping through the E4XT's real cutoff
  curve, not `byte/255`. Four bytes checked, four exact matches: 0 -> 0.1446,
  18 -> 0.1727, 173 -> 0.5155, 255 -> 1.0000. The panel independently prints
  **20000 Hz at byte 255**, the nominal top, exactly where our scale puts 1.0.
- **Filter type.** We reported 3; the machine reported 1. Our value is the XPM
  canonical enum, the machine's is its own parameter id. The panel settles it:
  **`4 Pole Low-pass`** — the same filter under two numbering schemes, and no
  6 dB/octave error anywhere.

**Neither would have been found if either side had reconciled before
reporting.** Both were sent raw, as disagreements, and both turned out to be
the reporter's own scale.

**A third variant, 2026-08-25: a recorded number without its BASE.** A note
reading *"returned 58"* was read back as decimal and predicted 3000 cents; the
value was hex, `0x58` = 88, decoding to 6000. The tool was right, the device was
right, and the prediction was wrong because the record did not say what base it
was in.

**All three are one thing: a record that does not say enough about itself.**
Prose that does not identify its field, a number that does not state its scale,
a number that does not state its base. **Write the units in.**

**The rule: state both scales before calling it a disagreement.** And the
corollary, from the filter case — the answer was already in the other project's
own notes, recorded two days earlier, and went unconsulted. **Check your own
record before reporting a mismatch**, but report it either way rather than
resolving it silently.

### The family these all belong to

**An instrument producing a plausible number in a régime where it cannot
distinguish two causes.** Five instances in one week, and every one produced a
clean-looking result:

- a **fit window standing in the noise floor** — the floor flattens the bottom
  of a log-domain fall, so the fitted slope tilts and the slowest byte takes
  the most damage
- an **analysis window too coarse for the period** being looked for — a 5 ms
  window against a 3 ms loop returns a confident null
- a **passband reference below the corner** — once the corner drops under the
  normalisation band the 0 dB reference sits on the slope, and every setting
  reads the same -3 dB point, which looks exactly like a filter that floors
- a **key that is not an identity** — a hard-panned stereo pair, or a preset
  name a writer may legitimately rewrite
- and **clipping mistaken for saturation** (Jan, 2026-08-24): a wide-open
  filter passing a broadband source is the loudest thing a voice produces, so
  an output stage saturating makes the top four cutoff bytes look identical —
  which is precisely what the table under test predicts.

**The control is the same every time: change something the real effect does not
depend on and see whether the answer moves.** For clipping that is the source
level — if the saturation point moves with it, it is the output stage; if it
stays, it is the filter. For the noise floor it is the fit window's lower edge.
For the null it is the window length.

Four of the five were caught after producing a result. The clipping one was
caught before, by somebody asking what else could produce that shape.

### Four false results, all from the harness itself

**Every one had the same shape: an identifier that is not an identity, or an
instrument reporting where it could not see.** They are listed because the
harness's own error rate is part of what it is worth.

**Keying on the PRESET NAME.** The EIII writer rewrites a suffix in preset
names -- `kyb` and `K01` both come back as `L01` -- so every zone in a renamed
preset looked like a zone that had vanished: **12 848 phantom mismatches over
296 banks, against ZERO actual zone loss** when checked directly. Keyed on the
preset's index instead, the same run compares **20 315 zones** rather than
6 154: the false mismatches had been hiding two thirds of the corpus.

**Swallowing an exception in the extractor.** `Emu3Image.extents` returns a
`(ranges, size)` tuple and the first version unpacked it as a list, inside a
bare `except: continue`. It reported "0 non-OS files" on volumes holding 98 --
and 0 looks like a clean answer rather than a broken one, which is the same
failure as the harness that compared nothing.


**The AKAI harness reported "pan sign flips on 18.9% of zones".** It keyed
records on (key range, velocity, sample) and built a dict — but a hard-panned
stereo pair puts the SAME sample at the SAME range twice, differing only in
pan. The dict kept one, and the survivor's +25 was compared against the other's
-25. **Pan round-trips perfectly**, verified directly. Records are grouped now,
never mapped.

**And its first version compared nothing at all.** It passed a dict where a
callable was wanted, every program raised, and it printed a clean sweep. **A
harness that compares nothing looks exactly like a harness that passes**, so
the number of records compared now prints above the results and a run of zero
says so in words.

### Expected losses, so they are not read as defects

- **KRZ `velocity_to_filter` (53.9%) and part of `filter_cutoff` (66.9%)** —
  the writer deliberately folds the velocity term into the cutoff rather than
  writing a VelTrk sweep, documented at the point it happens.
- **KRZ ROM samples** — real soundsets reference built-in waveforms whose PCM
  is not in the file; those zones drop on both passes.
- **KRZ layer fitting** — the harness passes `faithful_layers=True` so it
  measures the conversion rather than the approximation the writer already
  announces.
- **E4B `filter_env` (99.5%) is mostly a DEFAULTING artifact.** The parser
  returns `Envelope()`'s own defaults when the primary zone table carries the
  template's filter-envelope section, so `decay` reads 0.3 where the file says
  nothing; writing that and reading it back gives 0.0, since a decay to a
  sustain of 1.0 has no distance to travel. Cosmetic -- both are inert -- but
  it swamps the percentage, and the real content underneath is 2% release
  quantisation. **Reporting a model default as if it were file content is
  worth fixing on its own terms**, and is not the same defect as losing data.
- **KRZ `amp_env` (50.1%) is QUANTISATION, checked rather than assumed.** Every
  difference inspected is `attack 0.0010 -> 0.0000` (below the format's time
  resolution) or `release 0.5000 -> 0.4947` (about 1%). A large percentage with
  a tiny magnitude is the signature of an encoding floor, and the only way to
  tell it from a defect is to look at the values rather than the count. The
  same caution applies to `filter_cutoff`'s 66.9% on the E4B side.

### The one number that is worth a percentage

`filter_env` went 55.8% -> 30.5% when the KRZ writer stopped gating the
envelope SHAPE on the envelope DEPTH. The E4B writer has written the shape
unconditionally since 2026-06-13, with its reasoning at the point it happens:
the depth is a separate routing, so an envelope at zero depth is inert rather
than absent, and the source curve is worth preserving for the machine's display
and for anyone who turns the depth up later.

**Our two writers disagreed for two months and the corpus is what noticed.**
Every example inspected had `filter_env_amount == 0` with a real shape behind
it — attacks of 4.76 s and 8.0 s discarded because the routing that would have
swept them was switched off. What remains at 30.5% is the encoding floor above.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
