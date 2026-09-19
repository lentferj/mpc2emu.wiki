# §AKAITUNEREAD — the AKAI reader still divides zone tune by 16; the writer was fixed on 2026-08-11 and the reader was not (2026-08-23)


Found from the audio, during the listening audit, which is what the audit was
for. The matrix flagged one octave disagreement in 56 conversions; it survived
an independent spectral check; tracing it to the file settled it in four steps
and it is not a one-patch problem.

### What was measured

**The proof is the file and the source line. The capture was only the way in,
and it is decoupled here on s3ked's advice, which was right** — the reader bug
stands on its own and attaching it to a capture the file does not predict gives
a reviewer a loose thread to pull. What the capture did was point at a program
worth reading. See [§AKAICAPTUREGAP](AKAICAPTUREGAP) for the part of it that is still unexplained.

That program is a two-layer octave stack — three zones at
unison, three at `VTUNO = 3072`. AKAI keygroup and zone tune are **1/256
semitone**, so 3072 is exactly +12 semitones.

Tracing 3072 through our own code, on the real files:

    AKAI zone VTUNO                 3072   = +1200 cents
    model after parse_akai_image    fine_tune = 192, coarse_tune = 0
    E4B we wrote                    fine_tune =  98, coarse_tune = 0

An octave arrives as a semitone. Not a detune — a different chord.

### The defect, and it is two defects on one line

`parsers/akai_s3000_parser.py:626`

    fine_tune=(kg['tune'] + z['tune']) // 16,

1. **Wrong factor.** Cents are `units * 100 / 256`, i.e. `/ 2.56`. Dividing by
   16 yields **0.16x the true value** — every AKAI-sourced detune is written at
   16% of what the source asked for.
2. **No coarse/fine split.** `ZoneMapping.fine_tune` is documented "Cents,
   -100..+100" and `coarse_tune` holds semitones. The reader never populates
   `coarse_tune`, so anything at or beyond a semitone cannot be represented and
   saturates downstream regardless of the factor.

### The part that makes this worth reading twice

**The writer already knows.** `writers/akai_s3000_writer._akai_tune_units`
opens with:

    The factor is 2.56, NOT 256 and NOT 16. Both of those were in this file
    until 2026-08-11: the sample path multiplied by 256 (treating cents as
    semitones, 100x out) and the zone path by 16 (6.25x out).

The write half was corrected twelve days ago and the read half was not. So the
two are **not inverses**, and the one test shape that would have caught it —
an AKAI -> AKAI round trip — does not exist. Every other AKAI test compares us
against ourselves on the write side only.

That is the [§KRZENVDEPTH2](KRZENVDEPTH2) lesson with the sign flipped. There, reader and
writer shared an error and were exact inverses, so 433 tests saw nothing:
self-consistency is not correctness. Here they *disagree* and still nothing saw
it, because no test puts them back to back. Both failures are invisible to a
suite that never closes the loop.

The same comment also names the precedent: VinSamLib's 16x tuning error came
from labelling keygroup tune as 1/16 semitone "by inheriting a neighbour's
unit". The wrong unit was documented, in this repository, as someone else's
mistake, on the line that fixes the writer — while the reader went on making it.

### How much material this reaches

Every AKAI zone with a tune value, scanned with our own reader across the
local ISO library:

    programs scanned          22343
      with any zone tuning     9423   42.2%
    zones scanned            258992
      with nonzero tuning     85528   33.0%
      at or beyond 1 semitone 29514   11.4% of all zones
      exactly 12 semitones    14124

**14124 zones are exact octave layers** — the largest non-zero bucket by a
factor of four, because octave stacking is a standard AKAI patch idiom. Every
one of them currently converts to about one semitone. The remaining 56014
sub-semitone zones convert at 16% of their intended detune, which is inaudible
per zone and is why this survived: the common case degrades quietly and only
the octave layers change the music.

### THE FIX VALIDATED ON HARDWARE BEFORE ANY CODE CHANGED (2026-08-23)

Jan's call: compute the correct values and set them live over SysEx rather than
rebuild. eosed set six voices on the converted preset, RAM only, and read every
one back off the device rather than reporting what it sent.

    voice  layer   before                    after
      0    unison  ctune  +0 ftune  +0 vol +1   ctune  +0 ftune +0 vol   0
      1    octave  ctune  +0 ftune +63 vol +1   ctune +12 ftune +0 vol -16
      2    unison  ctune  +0 ftune  +0 vol +1   ctune  +0 ftune +0 vol   0
      3    octave  ctune  +0 ftune +63 vol +1   ctune +12 ftune +0 vol  -6
      4    unison  ctune  +0 ftune  +0 vol +1   ctune  +0 ftune +0 vol   0
      5    octave  ctune  +0 ftune +63 vol +1   ctune +12 ftune +0 vol -16

**The before-state matched the diagnosis exactly**, which is independent
confirmation that the fault is where the source line says it is.

**The tune fix is measured, not assumed.** At note 65 the beat partner sat at
369.7 Hz, **+98.4 cents** — 63/64 of a semitone, the field ceiling, arriving
exactly as predicted. After the edit that partial fell from -11.3 dB under the
fundamental to **-47.3 dB**: a 37 dB collapse. The beat source is gone.

**The volume numbers are panel bytes and the distinction mattered.** The
source's -20/-8/-20 units are -12.12/-4.85/-12.12 dB, but the E4XT volume byte
is not linear in dB, so the panel values are **-16 and -6**. Setting the naive
-12 and -5 would have delivered -9.17 and -3.83 — about 3 dB hot, and
inconclusive in the direction that reads as success.

Isolated-layer measurement, by muting one voice at a time to -96: the octave
layer sits **-5.84 dB** under the unison at note 65 against the law's predicted
-4.60, the ~1.2 dB remainder being the two samples' own level difference rather
than a panel-value error. eosed explicitly declined to read that ratio from the
mixed capture, because at note 65 the octave layer lands on 698.5 Hz, which is
also the unison layer's second harmonic — a bin dominated by the wrong voice
would have given a confounded number that reads as success.

**Correction to §34 that came out of it:** that section concluded a layered
voice "cannot be muted from here to isolate another one". That was inferred
from a PRESET-volume write, which never reaches the audio. **VOICE volume does**
— the mutes above are the proof — so remote layer soloing works. Also, the
Voices page updates its LCD live from editor-protocol writes, contrary to the
spec's claim that the panel does not reflect a remote edit until the preset is
touched.

### The fix, not applied yet and deliberately

    cents = round((kg['tune'] + z['tune']) * 100 / 256)
    coarse, fine = divmod(cents + 6000, 100)      # or the model's own splitter
    coarse_tune = coarse - 60
    fine_tune = fine

**Not applied during the listening audit.** Jan is working through material
built with the current reader; changing it mid-session would invalidate what he
is comparing and cost the session. It is also not a blind edit — it moves the
pitch of 42% of AKAI-sourced programs, so it wants a regression test that fails
with `// 16` restored, and the E4B/KRZ writers should be checked for their own
clamps once values beyond +/-100 cents actually reach them.

Worth doing at the same time: an **AKAI -> AKAI round-trip test**. It is the
shape of test that would have caught this on the day the writer was fixed, and
it costs nothing to keep.

### HARDWARE-CONFIRMED BY EAR, 2026-08-23

Jan played the AKAI original against its E4B conversion on the bench, one
program change apart, and reported both predicted symptoms without being told
what to listen for:

  * **"EMU is significantly lower"** — the source sounds an octave above the
    conversion, which is what the capture measured.
  * **"sounds very detuned in itself"** — the conversion beats against itself.
    That is the 16% scaling heard directly: 3072 units should be +1200 cents
    and reaches the E4B as +98, so the two layers sit about a semitone apart
    instead of an octave.

So the defect is no longer only proven from the file — it is audible on
hardware, which is this project's standard for "tested". It also retires the
strongest form of [§AKAICAPTUREGAP](AKAICAPTUREGAP)'s first candidate: the live machine behaves
as the capture did, so we were not analysing the wrong bytes.

### Confirmed from both panels, and Jan named the fix

On the AKAI: **every second keygroup displays `sem.cnt +12`** — the machine's
own reading of the 3072, in semitones, exactly as the arithmetic says.

On the E4XT: every second voice displays `ftune +63`.

Jan's conclusion from those two screens was "you probably need to use ctune on
EMU, not ftune", and that is right. It is the half of this defect that is not
about the scale factor at all: **+12 semitones cannot be expressed in a
fine-tune field**, whatever factor feeds it, because that field stops one cent
short of a semitone. The reader has to split into `coarse_tune` and
`fine_tune`, and today it never touches `coarse_tune`.

### The last link, read off the E4XT panel by Jan

He looked at the converted voices on the machine: **every second voice shows
`ftune +63`.** That closes the chain end to end, and it says the value
SATURATED rather than merely arriving small:

    AKAI VTUNO                              3072   = +12 semitones
    reader, `// 16`                          192   ("cents")
    e4b_writer:752, cents -> 1/64 semitone   123   = round(192 * 64/100)
    same line, clamped to max(-64, min(63))   63   <- the field ceiling
    E4XT panel                              +63
    our own e4b_parser reads it back          98   cents = 63 * 100/64

So the octave does not arrive as a proportional fraction of itself. It arrives
as **the largest detune the E4B fine-tune field can express**, which is one
cent short of a semitone. Any AKAI zone tune above about 6.25 semitones lands
on exactly the same +63 after the `// 16`, so a +12 layer and a +7 layer would
convert identically. That is worth knowing for the fix: it is not enough to
correct the factor, because 1200 cents still cannot fit in a +/-100 cent field.
`coarse_tune` has to be populated too, which the reader never does.

### What the bug SOUNDS like, which is not what I first said

s3ked's correction, and it matters for anyone listening for it: this does not
drop the octave. It scales it to 16%, so the converted layer lands about
**three quarters of a semitone** above an untuned layer at the same level.
That is not a missing octave — it is a sour beating unison. Listening for an
absent octave will miss it; listening for a detuned double cannot.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
