# §KRZUPPITCH — the up-pitch ceiling is an octave higher than we clamp to


**Hardware-confirmed 2026-09-05 by `k2kremote` via SysEx, RAM only, restored.**

`_compute_max_pitch()` (`writers/krz_writer.py:221`) clamps a zone at

    maxPitch = 100*root + 1200*log2(48000 / sample_rate)

For the measured zone (root 71, stored 24000 Hz) that is **+12 semitones**, and
the writer ended the layer at key 83. Raising the layer `HiKey` to 127 on the
instrument and sweeping the result:

    key  +st  lowest partial     key  +st  lowest partial
     83   12     492.2            90   19     369.1 (=738.2/2)
     84   13     521.5            91   20     389.6
     85   14     550.8            92   21     413.1
     86   15     585.9            93   22     436.5
     87   16     621.1            94   23     928.7
     88   17     659.2            95   24     984.4
     89   18     697.3            96   25     984.4   <-- capped

**A clean semitone ladder from +12 to +24, then it stops.** Key 96 returns
key 95's partials exactly. **So the hardware ceiling is +24, not +12: we
discard twelve semitones of usable range and leave keys 84-95 silent for no
reason.**

### The inconsistency this exposes in our own file

`_compute_base_pitch()` twenty lines below already uses **96000**, while
`_compute_max_pitch()` uses **48000**. For the measured sample +24 semitones is
a playback rate of 96 kHz and +25 is 101.7 kHz, so the hardware limit is an
absolute playback-rate ceiling near 96 kHz — i.e. the 96000 constant, matching
`_compute_base_pitch`.

### Why the corpus said 48000, and why that is not a contradiction

The comment cites real soundsets: sr=30k → +814, sr=15k → +2014, both of which
fit the 48000 form and not the 96000 one. Those are the values authors **stored
in the maxPitch field**, which correspond to a 48 kHz playback rate. **The
stored field is an authoring/fidelity convention; the machine plays an octave
past it.** Both observations are correct and they are about different things.

### FIXED 2026-09-05 — the ceiling is 96 kHz, confirmed on two samples

`k2kremote` measured a second sample in the same bank, **and then corrected an
off-by-one in their own first reading of it.** The corrected data is clean and
was re-derived here from periods read out of the file rather than taken on
trust:

    smp 321  root 71  23999.808 Hz   +24 plays (95 999.2 Hz)   +25 caps (101 707.6 Hz)
    smp 320  root 66  42762.455 Hz   +14 plays (95 998.5 Hz)   +15 caps (101 706.8 Hz)

**Both last-playing rates are ~95 999 Hz; both first-capped rates are
~101 707 Hz.** The ceiling therefore lies strictly inside
**(95 999, 101 707) Hz**. 96000 is in that interval; 48000 is nowhere near it.

**PINNED 2026-09-05 — the ceiling is measured, not bracketed: 96 044 Hz,
0.8 cents from 96 000.** See "the third sample" below; the earlier
"confirmed, not pinned" caveat is withdrawn.

**WHY two samples could not narrow it, which is not obvious and is the reason
a third would help.** The two rates are 23999.808 and 42762.455 Hz — a ratio of
**9.98 semitones**. They sit on the *same semitone grid*, so their transposition
ladders land in the same places and bracket the ceiling identically. The
agreement between them was real but carried **no positional information**; that
is why four measured points yield a one-semitone bracket rather than four
constraints. `k2kremote`'s point, 2026-09-05.

**Narrowing needs a rate that is NOT a semitone multiple of 24 kHz**, because
an off-grid rate lands inside the interval for exactly one transposition. Every
stored rate in the measured bank, checked here:

    23999.808   14 smp   -0.0001 st from 24k    on-grid
    32035.880    7 smp   +4.9999 st             on-grid
    35959.581   16 smp   +7.0001 st             on-grid
    38096.689   90 smp   +7.9996 st             on-grid
    42762.455    9 smp   +9.9997 st             on-grid
    44099.488   16 smp  +10.5327 st             OFF-GRID

**Five of six are on-grid to within 0.0004 of a semitone.** Only the 44.1 kHz
group can move the answer:

    +13 ->  93 444 Hz  below the interval   plays under both hypotheses
    +14 ->  99 000 Hz  INSIDE               the discriminator
    +15 -> 104 887 Hz  above                caps under both hypotheses

**Result: +14 CAPS.** 99 000 Hz does not play, so the ceiling is below it and
96000 stands.

### The third sample did better than answer the question

Above the limit every key plays at the **same frozen rate**, so the plateau's
pitch *is* the ceiling — the capped notes measure it directly instead of
bracketing it. Using sample 220 (`Syn4`, root 51, pitched):

    key  +st     f0 Hz   note
     63   12    368.51
     64   13    196.32   last playing, commanded 93 443.6 Hz
     65   14    201.87   CAPPED, already on the plateau
     66   15    201.50
     ...        plateau 201.78 +- 0.37 Hz through key 72

Key 64 plays a known 93 443.6 Hz and the plateau sits **+0.475 semitones**
above it:

    ceiling = 93 443.6 x 2^(0.475/12) = 96 044 Hz     (plateau mean)
            = 93 443.6 x 2^(0.483/12) = 96 085 Hz     (key 65 alone)

**0.8 cents from 96 000, or +0.05 %.** All six observations across three
samples fit it.

### Caveats on that number, from the session that measured it

1. **The f0 estimator jumps harmonic rank across the sweep** — apparent steps
   of +4.00, −1.95 and −10.90 semitones appear between rows that are one
   semitone apart. The requested control (clean steps at +11/+12/+13) only
   partly passed. **The boundary rows are still trustworthy** because key 64,
   key 65 and the whole plateau sit in the same rank (196-202 Hz), so the
   *ratio* between them is sound whatever the rank is, and the plateau is flat
   to 6.3 cents over seven keys. **Do not read the low rows as pitch.**
2. **The first attempt clipped at 0.00 dBFS on every note.** This program has
   almost no velocity response, so a lower velocity does not help; it was
   attenuated with CC7=40 and restored afterwards. The clipped run put the
   boundary in the same place, but **a clipped capture is exactly the input
   that makes a harmonic estimator confident and wrong.**
3. The 96 044 figure rests on key 64 and the plateau being the same harmonic
   rank. Their proximity supports that; nothing else does.

**Use a PITCHED sample for this.** Twelve of the sixteen at that rate are a
drum kit; a kick or a snare has no partial ladder, and the method reads
lowest partials. Ids 216/217/219/220 (roots 47-51) are pitched. Note also that
the test then sits at keys 60-66, well below the key-78-and-up region where the
partial picker was validated — verify the picker gives clean semitone steps
there before trusting the boundary.

### The fix: one function became two

The 48000 was not simply wrong — it was **the right constant for the wrong
job**. `_compute_max_pitch()` had two callers doing different things:

    line 340   the STORED maxPitch field    -> keep 48000 (authoring convention,
                                               matches every real soundset)
    lines 574, 2288  how far a zone may extend -> now _compute_playback_ceiling(),
                                               96000 (the machine's real limit)

**The stored field does not gate playback** — a sample whose maxPitch says
key 83 tracks cleanly to key 95 once the layer's `HiKey` allows it. That is why
both the corpus evidence and the hardware evidence are correct and why this
survived so long.

### What it is worth, measured over the local corpus

69 banks, 2160 zones:

                             OLD (48000)      NEW (96000)
    zones entirely lost       78  (3.6%)       0  (0.0%)
    zones clipped at top     899 (41.6%)     380 (17.6%)

**78 zones that were dropped entirely now place, and 519 more stop being
clipped.** A dropped zone is not silence — the hole-filling extends a neighbour
over those keys, so they sounded the WRONG sample.

### The 48000 was in THREE places, and the other two cost audio quality

Splitting `_compute_max_pitch()` fixed the writer's zone clamp. It did **not**
fix the two other copies of the same constant, found 2026-09-05 while rebuilding
the matrix from scratch:

    convert.py:1223      "headroom-aware downsample" for KRZ output
    processors/resampler.py:688   the message it prints

`convert.py` downsamples a sample whose zones ask it to play higher than its
rate allows. Computed against 48000, a 44.1 kHz sample appears to have only
**+1.46 st** of headroom; against the measured 96000 it has **+13.5 st**. So the
default KRZ path was **downsampling samples that already tracked perfectly
well** — 45 of 152 in one matrix build, to 42763 Hz and 24000 Hz.

**This is why the hardware-measured samples had those rates at all.** The
23999.808 Hz and 42762.455 Hz samples used to pin the ceiling were 44.1 kHz in
the source; *we* downsampled them, to buy headroom the machine never needed.

All three now use one exported constant, `KRZ_PLAYBACK_CEILING_HZ` in
`writers/krz_writer.py`. **A measured constant that lives in more than one file
is a constant that will be fixed in one of them.**

### The failure mode, for whoever measures this next

**Above the ceiling a note does not go silent. It plays at full level, cleanly,
at a frozen wrong pitch** — seventeen consecutive keys of it in the sweep. Any
peak or RMS check calls every one of them a success; **only the partials show
it.** The cap was originally reported a semitone low precisely because the last
tracking key's partials happen to equal the frozen value, and the column was
read rather than the ratios computed.

**Also withdrawn:** an earlier draft of this section reported that the two
samples disagreed by a semitone and hypothesised a 12-semitone keymap-entry /
played-key frame offset. **That analysis was built on the uncorrected number and
is void** — there is no discrepancy, no frame offset involved, and nothing left
over. (The entry-offset-by-12 convention is real and is documented in
`_build_keymap_entries`; it simply had nothing to do with this.)

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
