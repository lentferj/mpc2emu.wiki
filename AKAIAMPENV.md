# §AKAIAMPENV — the AKAI reader drops the amplitude envelope too, and that explains everything left over (2026-08-23)


Third defect on the same function, found by Jan's ears after the first two were
fixed live. He reported the corrected preset as "a lot better, but a lot of the
metallic klick sound is missing", "sounds like an envelope with too much attack"
and "still one octave low overall". All three are this.

### The defect

`parsers/akai_s3000_parser.build_preset_from_program` sets `filter_cutoff` and
`filter_env` on each `VoiceLayer` and **never assigns `amp_env` at all**. The
keygroup's `amp_attack`, `amp_decay`, `amp_sustain` and `amp_release` are parsed
into the dict (line 506) and never read again, so every AKAI-sourced voice keeps
`VoiceLayer()`'s default envelope.

Visible immediately in the output: the source's six keygroups carry **two
distinct envelopes**, and our E4B gives all six voices the same one.

    AKAI source        atk  dec  sus  rel
      unison kg 0/2/4    5   85    6   45
      octave kg 1/3/5   40   85   50   75

    E4B we wrote (all six voices identical)
      attack 0.0310 s   decay 4.8595 s   sustain 0.821   release 0.2820 s

Inverting our own calibrated writer laws, what those bytes actually mean:

      unison   attack 0.0003 s   sustain ~0     -- an instant percussive click
      octave   attack 0.0154 s   release 1.15 s -- the sustaining body

### CORRECTED: the attack is not the fault. Jan was right and I was wrong.

I first wrote that the unison layer's 0.3 ms attack became 31 ms. Jan pushed
back — "the on-LCD numbers don't really support that, all pretty short" — and
he was correct.

`env_seconds_to_rate` clamps every attack at or below 31 ms to **rate 0**, and
rate 0 is instant. So our E4B asks for an instant attack, which is what the
source wants. The 31 ms figure was **my own parser's readback**, not the file:
`env_rate_to_seconds(0)` returns 0.0310 s because the fit is evaluated at rate
0, one step below the range it was measured over (the calibration starts at
rate 8), and the constant's own comment says **"rate 0 = instant"** while the
formula it sits above returns 31 ms. I read a tool's output as a fact about the
file. Sixth instrument error on this bench in two days, and the first that was
my own tool misreporting my own data.

eosed confirmed it from the device: attack rate byte **0** on all six voices.

### What the fault actually is: the envelope never decays

eosed read all six voices over SysEx. The amplitude envelope is **byte-identical
across all six** — the source says voices 0 and 1 must differ and they do not
differ from each other or from anybody. And the shape is the point:

    VENV  SEG0 0/100   SEG1 0/100   SEG2 87/96   SEG3 0/96   SEG4 38/0

Amplitude sustain reads **96%** on the machine. The one slow stage, SEG2 at rate
byte 87, travels from level 100 to level 96 — **four percentage points** — so
the longest stage in the envelope is also inaudible. The voice jumps to full,
sits at 96% until note-off, and releases.

That is an organ envelope. The AKAI unison layer is the opposite: sustain byte
**6 of 99**, a percussive decay to nothing. **That** is the missing metallic
click — not a softened attack but a click that never stops, and it is also why
the perceived pitch drops an octave, because a layer that should be a transient
instead sustains and carries the note.

(The 96% against the 0.821 our file carries is not a third discrepancy: the
amp-envelope level byte is dB-compensated per [§E4BLEVEL](E4BLEVEL), ~1 dB per point below
100%, so an amplitude fraction of 0.82 is about -1.7 dB and lands near 96% on
the display. Reader and machine agree.)

### Narrower than "envelopes are dropped": ENV1 only

eosed's read settles the scope, and it matches the source line exactly. The
FILTER envelope **does** carry through — FENV sustain reads 15 on the unison
voices and 40 on the octave voices, from the source's own ENV2. It is
specifically **ENV1 -> amplitude** that is lost, because
`build_preset_from_program` assigns `filter_env` and never `amp_env`.

**"Still one octave low overall" is the interesting one, and it is not a pitch
error at all.** The source's unison layer decays to nothing (sustain byte 6 of
99) while the octave layer sustains. So on the AKAI the note's *body* is the
octave layer and the unison layer is only its attack transient — the ear takes
its pitch from what sustains. We give both layers a sustain of 0.821, so on the
E4XT the unison layer sustains too, and after the level fix it is also the
louder of the two. The perceived pitch therefore sits an octave below the
AKAI's while every stored pitch value is correct.

### This resolves [§AKAICAPTUREGAP](AKAICAPTUREGAP)

That section recorded an unexplained 57-72 dB absence of the fundamental in the
source capture, against a file that said both layers sound. The mechanism is
here: the analysis window sits **mid-note**, by which time the unison layer has
decayed to ~0 and only the octave layer is still sounding. The measurement was
correct and the inference from it was wrong — "absent from this window" was read
as "absent".

The unison-only control that seemed to rule this out does not, on a closer look
at what was being compared. Those figures are ratios **within each file**, not
absolute levels. The unison-only program has no sustaining second layer, so its decayed
unison is still the loudest thing in its own window and its f0/2f ratio is
normal. In the octave stack the sustaining octave layer dominates the same window and
pushes the ratio 59 dB the other way. Both readings are right; only the
comparison between them was invalid.

### Three defects, one function, one pattern

| field | writer fixed | reader |
|---|---|---|
| zone tune | 2026-08-11 | `// 16`, no coarse split ([§AKAITUNEREAD](AKAITUNEREAD)) |
| zone loudness | 2026-08-17 | `volume=1.0`, source ignored ([§AKAIZONELOUD](AKAIZONELOUD)) |
| amp envelope | 2026-08-11 | never assigned at all |

Every one is a field whose **writer** was calibrated and wired while the reader
was left as it was. The rule [§AKAIZONELOUD](AKAIZONELOUD) proposed after two instances now has
three: **correcting a writer's law includes the reader for that field.** An
AKAI -> AKAI round-trip test would have caught all three, and is now asked for
by three findings rather than one.

### Set live and confirmed, 2026-08-23 — and one measurement correctly refused

eosed set the recalculated VENV on all six voices (unison `98/42`, octave
`87/68`, releases `0/0` and `62/0`) with FENV, ctune, ftune and volume verified
unchanged per voice. The flat-topped box is gone and the note decays instead of
holding at 96% until release.

**The test was also meant to discriminate the ~1.9x disagreement between our two
envelope-time laws, and eosed refused to let it.** They measured the decay
directly rather than asking whether it "sounds twice as long", found it a clean
straight line in dB (residual under 1 dB over a 36 dB fall, so level really is
linear in dB), and then found the slope depends on which key is played:

    note 50 (voices 0/1)  -5.47 dB/s   settles 8.30 s
    note 65 (voices 2/3)  -5.80 dB/s   settles 6.15 s
    note 76 (voices 4/5)  -7.16 dB/s   settles 5.10 s

All three unison voices carry the same rate byte 98, and a rate law cannot give
three answers for one byte. At least three things are in that number and none
can be separated tonight: **the samples decay by themselves** (this is an
electric piano, so what was measured is the envelope multiplied by the source's
own decay), **possible key-scaling of envelope rates on the E4XT** — untested,
and something the converter would need to know — and the octave voice still
contributing at 12 dB down.

So the tidy conclusion "§43 wins over 9.30 s" was available and was correctly
withdrawn. §43 earned its clean law by measuring a noise source with no decay of
its own on a purpose-built disc; there is no shortcut to that through a sampled
piano. The dedicated session stands.

**A useful thing falls out of it anyway:** because the old envelope was a flat
box, every earlier capture of this preset was showing the *sample's* natural
decay and nothing else. That is why the broken conversion still sounded like an
electric piano.

### Fix

Build an `Envelope` from the keygroup bytes by inverting `akai_env_bytes`, and
assign it to `voice.amp_env`. The inverse of the attack law is closed-form
(`t = a * exp(b * ATTAK1)`); decay and release are rate laws whose seconds
depend on the sustain distance, so they invert against the same
`_AK_SUSTAIN_DB_PER_UNIT` span the writer uses. Sustain inverts through
`akai_sustain_byte`.

Not applied mid-audit, same as the other two. All three want one commit, one
regression test each, and the round-trip test.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
