# §AKAICAPTUREGAP — the capture that started it does not match the file, and that is unresolved (2026-08-23)


Kept separate from [§AKAITUNEREAD](AKAITUNEREAD) deliberately, because the reader bug is proven
without it and this is not proven at all.

**What the file says the program should do.** Six zones, three key ranges by
two layers. Both layers LOVEL 0 / HIVEL 127, so no velocity switch. CP 0
everywhere, so no constant-pitch zone. SPITCH 48 / 60 / 72 matching the key
ranges exactly, no root-note error. SSRATE 44100 uniform across all sixteen
samples, STUNO 0 throughout. Both layers' samples present, neither dangling.
s3ked decoded all of that through their own parameter table, independently of
our parser, and the two agree. **The unison layer should sound, at the written
pitch, at full level, on every note and every velocity.**

**What the capture shows.** Measuring the fundamental and its first three
harmonics directly in the source capture, relative to the strongest of them:

    note 36   f0 -65.4 dB    2f  0.0    3f -69.8    4f  -4.6
    note 43   f0 -57.2 dB    2f  0.0    3f -70.5    4f  -6.8
    note 48   f0 -70.6 dB    2f  0.0    3f -77.3    4f  -7.3
    note 55   f0 -72.4 dB    2f  0.0    3f -81.3    4f  -8.6

Against the same measurement on the E4B conversion:

    note 36   f0  -5.8 dB    2f  0.0    3f  -8.3    4f -18.6
    note 43   f0  -0.6 dB    2f  0.0    3f  -7.6    4f -16.9

**s3ked's explanation (a) does not survive this, and it was the right thing to
propose.** They suggested the octave layer reinforces every even harmonic, so a
weak-fundamental electric piano would look like a clean series on 2f while f is
present and sounding. But that mechanism cannot suppress the **odd** harmonics,
and 3f is 70 to 81 dB down alongside a 2f and 4f that are strong. A spectrum
with even harmonics only is a spectrum whose true fundamental is 2f. The
conversion, by contrast, has 3f within 8 dB — both layers audible, exactly as
the file predicts for the original.

So the source capture really does contain only the octave layer, at 60-70 dB of
separation. That is not a weak fundamental; it is an absent one.

**What is NOT established:** why. Three live candidates, none favoured:

  1. **The card's MX3 is not this file.** Everything above was read from
     `MXS3.hda` and `HD-MATRIX-AKAI.hda`, staging images. s3ked flagged that
     the second is pre-rename and identified the volumes **by content**, not by
     name — solid inference, not a byte copy of what the sampler loaded. A
     fresh card image settles it and nobody has touched the card.
  2. **Something silenced the unison layer at play time** — polyphony, voice
     stealing, or a keygroup interaction the header does not show.
  3. **The capture is mislabelled** and this is a different program.

Ruling out (1) is cheap and comes first; it needs a card read, not a listen.
Until then this is an open thread with a measurement attached, and it must not
be cited as evidence for anything else.

**UPDATE, same evening: candidate (1) is largely retired and the paradox is
sharper.** Jan played the volume live and heard the source an octave above its
conversion — the same relationship the capture shows. So the card and the
staging image agree on the audible outcome and we were not reading the wrong
bytes.

That makes the arithmetic harder to explain, not easier. The octave layer is
the one the file **attenuates by 20 dB** (`VLOUD1 -20`), and the unison layer
sits at 0. A layer 20 dB down should not dominate a layer at full level, let
alone bury it by 60-70 dB. The six zones are six separate keygroups with
overlapping key ranges rather than velocity zones within one keygroup, so
normal AKAI behaviour is for all of them to sound together.

**ANSWERED, and the answer is that the CAPTURE is wrong, not the machine.**
Jan played it: *"you can clearly hear two different sounds one octave apart."*
Both layers sound. The machine is doing what the file says.

So the 57-72 dB figures are a property of the recording, not of the sound, and
the odd/even argument that refuted s3ked's explanation (a) reached a false
conclusion from sound reasoning — reinforcement genuinely cannot suppress 3f by
70 dB, and 3f genuinely is 70 dB down in that file, and the layer is
nonetheless audible in the room.

The control makes it worse rather than better. Another program in the same
volume is the octave-stack's unison layer alone, on the same samples, captured
in the same pass:

    unison-only program   note 36   f0  -6.6 dB   2f 0.0   3f  -8.1
    the octave stack      note 36   f0 -65.4 dB   2f 0.0   3f -69.8

Same rig, same session, same samples, and a 59 dB difference in the
fundamental. So it is not a high-pass in the chain, not the sample, and not the
analysis window — all three would have hit the unison-only program too.

Checked and excluded: individual-output routing (all six programs carry the
same `p[0x16] = 0x08`), and keygroup byte 0x2a, which turned out to be an index
rather than a routing field (a seven-keygroup program in the same volume runs
0..6 across its keygroups).

**This is now a harness defect, not a converter one, and it is downgraded
accordingly.** Nothing about the conversion findings rests on it. What it does
mean is that these captures cannot be trusted for level or spectrum on a
multi-layer program until it is understood — which is the fifth measurement
fault this bench has produced in two days, and the second where a clean
measurement supported a false conclusion.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
