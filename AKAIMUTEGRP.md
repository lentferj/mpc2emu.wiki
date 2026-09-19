# §AKAIMUTEGRP — the click is a mute group, and E4B cannot express it (2026-08-23)


The answer to five hours of chasing a filter. It was never a filter.

### What the click is

The AKAI program's two layers both sit in **keygroup mute group 0** — `KGMUTE`,
keygroup offset 160, where **255 means off** — and both span the same keys. One
note triggers both keygroups and the second **cuts** the first. At 10 ms
resolution:

    t=1.01   the mix tracks the UNISON layer
    t=1.02   the mix switches to the OCTAVE layer
    t=1.03+  the mix tracks the octave within 0.5 dB for three seconds

s3ked proved it on the S3000XL: KGMUTE 0 gives -30.6 dBFS, KGMUTE 255 gives
-11.5 dBFS. **+19.1 dB, both layers sounding.** Restored afterwards.

So the "metallic click" is a **10 ms burst of the unison layer, hard-cut**.

### It is the factory program's behaviour, not ours

Offset 160 reads 0 on the original CD-ROM as well, byte-identical to our copy,
on all six programs of that volume. Our extraction is faithful.

Probable cause, offered as a guess: these are S1000-era programs. The S1000
keygroup is 150 bytes and offset 160 does not exist in it, so converting up to
the S3000's 192-byte layout leaves zero fill in a field where 0 is an ACTIVE
group. If that is right, every S1000-derived program on those discs has it.

### E4B cannot reproduce it, and this is measured

eosed checked the format rather than inferring. The field exists —
`E4_VOICE_ASSIGN_GROUP`, SysEx id 66, range 0-23, already mapped to vpar[27] in
our own `docs/E4B_FORMAT.md` line 226 and called the choke group there, with
0-14 Poly variants and 15-23 Mono A..I. **But its semantics are note
allocation, not a sibling choke:**

  * Two voices in the same Mono group, under ONE note: **+0.13 dB** median
    change, no step anywhere in the 10 ms envelope. Both layers keep sounding.
  * **The control that makes that mean something** — the same group, two
    overlapping notes 600 ms apart on a noise preset:

        Poly All   note1 alone -46.2   both held -43.2   rise +2.99 dB
        Mono A     note1 alone -45.7   both held -46.4   rise -0.68 dB

    +3 dB is two incoherent sources summing. Mono A gives no rise: the second
    note steals the first. The group has full authority — **across notes.**

`E4_VOICE_SOLO` (id 65) was also checked and moved the single-note mix by
+0.23 dB; no positive control was run on it, so it is recorded as consistent
with its documented meaning rather than firmly established. A grep of the whole
parameter set for group/mute/solo/cut/choke/exclusive finds nothing else.

**So this sound is not expressible in E4B.** It is not a depth, a rate or a
ceiling we can approach — it is a different voice architecture. The conversion
log should say so.

### Closed properly after Jan pushed back with a forum post

He found advice saying "there are TWO settings you want to play with: Solo Mode
and Assign Group", asked whether we were barking up the wrong tree, and told me
to check the manual. Both were the right challenge: eosed had tested Assign
Group with a control and Solo Mode only in passing, with none.

**The manual, EOS 4.0 p338/p340, describes both mechanisms purely in terms of
NOTES.** Assign Group is output-CHANNEL allocation — "Voices will rotate within
their assigned bin of channels… Mono A-I: Nine monophonic channels" — and its
own worked example is the cross-note hi-hat. Solo mode "provides the playing
action of a monophonic instrument… preventing more than one NOTE from sounding
at once". The manual also describes two voices on one key as simply "layered",
with no choke anywhere. The 4.6 and 4.7 addenda add no such feature. EOS
"Group" 1-32 turns out to be an EDITING selector — "all voices with that group
number will be selected" — which is the id 227 eosed had already dismissed.

**And the combination is measured, each half with its own positive control:**

    single note 52, voices 0 and 1, median against the untouched baseline
      Multiple Trigger, assign as found     +0.50 dB
      Multiple Trigger + Mono A on both     +0.57 dB
      Synth (last)     + Mono A on both     +0.54 dB

    controls, noise preset, two overlapping notes 600 ms apart
      Solo Off          rise +3.07 dB    (two sources summing)
      Multiple Trigger  rise -0.52 dB    STEALS
      Synth (last)      rise +0.09 dB    STEALS

The ~+0.5 dB is common to cases sharing no setting, so it is capture-to-capture
variation. Both solo modes work exactly as documented — they stop a second NOTE
— and neither has any opinion about two voices allocated by one note-on. Nor
does Mono A, alone or on top of them.

**The forum advice is not wrong; it is about the other case.** Solo Mode plus
Assign Group is exactly right for a hi-hat, which is two different KEYS. One
note-on starting two voices creates no contention at either level, so neither
fires — which is why the advice reads as though it should apply.

So the conclusion now rests on three legs rather than one: assign group
measured with a control, both solo modes measured with controls alone and
combined, and the manual describing both purely in terms of notes. eosed's own
caveat is worth keeping: that is two fields tested and two manual sections
read, which is not the same as having exhausted the format.

### What this retires

Every filter parameter tried tonight measured correct and sounded insufficient
because we were modelling the wrong mechanism. No further filter work will
change it. In particular:

  * **The Q-ceiling explanation is withdrawn.** It rested on comparing the
    AKAI's isolated octave layer against our full mix — and that file contained
    one layer *because of this mute group*. eosed's ceiling measurement itself
    stands (17.84 dB at byte 112, flat to 127, both filter types); only my use
    of it was wrong.
  * The remaining "too much 2-6 kHz, too little 8-12 kHz" comparison was the
    same bad pairing and is withdrawn with it.

### Two defects this did surface, both real

**KGMUTE is never written** (`writers/akai_s3000_writer.py`, offset 160 left at
the buffer's zero fill). Zero is an active group, 255 is off. **Latent, with no
current victim:** our converter maps source layers onto velocity zones INSIDE
one keygroup rather than onto overlapping keygroups, and mute groups act only
between keygroups. Zone counts confirm the mapping is faithful — the KRZ source's
6 and 8 zone presets come out as 6 and 8. One byte to fix when the writer is
next touched.

**Our two zones per keygroup are byte-identical** — same sample, tune, velocity
span and loudness — and the KRZ source's two voices differ in nothing at voice
or zone level as our reader presents them. Either that preset really is a plain
doubling, or `parsers/krz_parser.py` collapses per-voice differences.

**CLOSED THE SAME NIGHT, NO DEFECT.** s3ked's point was that the discriminator
needs a source whose two voices are KNOWN to differ; the cheaper version is a
corpus, and it needs no hardware. Across **602 local KRZ files, 10545 presets**:

    presets with 2+ voices        2739
      voices 0 and 1 DIFFER       1632
      voices 0 and 1 IDENTICAL    1107

The reader reads per-voice differences perfectly well — the commonest fields
that differ are `filter_cutoff` (865), `lfo1_rate` (756), `filter_env` (585),
`amp_env` (555) and `filter_resonance` (342). So identical voices are a real
authoring idiom, present in 40% of multi-voice presets, and that particular
preset genuinely is a plain doubling. Our conversion of it is correct.

Worth keeping for the method: a suspected reader collapse is answerable from a
corpus in ninety seconds, and a hardware A/B was never needed. "Does this code
path ever produce a difference?" is a cheaper question than "is this specific
value right", and it rules out a whole class of defect at once.

### The warning, sized before designing it

Jan asked whether we should warn when a source carries this. Measured across
**9442 S3000 programs** on the local library discs before answering:

    programs with 2+ keygroups                    5964
    where a mute group would actually BITE         311   3.3% of all
                                                         5.2% of multi

    KGMUTE across all keygroups:  255 (off) 44634
                                    0        7185
                                   58, 1-4, 31, ...  a few dozen real groups

**Yes, warn.** 3.3% is the right rate for a warning to mean something — rare
enough not to become noise, common enough that 311 programs on these discs
alone are affected. And 255 being 86% of all keygroups confirms that "off" is
the normal authored value, which makes the 14% of zeros look even more like the
S1000 zero-fill inheritance.

The condition to test is not "KGMUTE is not 255" — that would fire on 14% of
everything and be ignored. It is **two keygroups sharing a non-255 group AND
overlapping in key and velocity**, which is when the cut is actually reachable.

### RE-MODELLING IT: the common case is emulable, and cheaply

Jan's better question. E4B has no choke, but it does not need one for this case.

**What the mute group does here is deterministic.** Both keygroups are triggered
by the SAME note-on, so the second cuts the first after a fixed voice-start
latency — s3ked measured about 10 ms. Nothing about it depends on what the
player does next.

**So the emulation is an envelope.** Give the layer that gets cut an amplitude
envelope of instant attack, ~10 ms decay, zero sustain, zero release. It sounds
for 10 ms and stops, which is what the cut produces, and because both layers
start together the TIMING IS IDENTICAL rather than approximate.

The only audible difference is the shape of the ending: a true cut is a
discontinuity, an envelope is a fast fade. Make the decay as fast as the E4B
envelope allows and the difference is a click's worth of high frequency — and
worth noting that a real cut's discontinuity is itself part of what makes this
program sound percussive.

**Which layer gets the envelope:** the one that loses. s3ked's 10 ms trace shows
the lower-numbered keygroup sounding first and the higher one taking over, so
within a mute group all but the last keygroup are cut. Worth one confirmation
on a three-layer program before relying on it.

**Where this does NOT work, and the warning must still fire:** the classic
cross-note use — a closed hi-hat keygroup cutting an open hi-hat keygroup on a
DIFFERENT key. There the cut time depends on when the second note arrives, which
is performance-dependent, and no envelope can express it. That case is
distinguishable in the file: same mute group, key ranges that do NOT overlap.
The 311 counted above are the overlapping kind, so the emulable case is the one
we measured; the cross-note case wants its own count.

So the design is three-way rather than binary:

  * same group, overlapping key+velocity  -> EMULATE with a fast decay envelope
  * same group, disjoint key ranges       -> WARN, not expressible
  * 255, or a group with one member       -> nothing to do

### The KGMUTE writer fix is READY AND NOT APPLIED, and the reason is a golden hash

Writing `k[160] = 255` in `writers/akai_s3000_writer._keygroup` is a one-line
change, it is correct, and it **breaks three byte-for-byte tests** —
`test_hd_image_matches_akaiutil_byte_for_byte` and its floppy and CD siblings.

Those tests passing today means **akaiutil writes 0 there too.** That is worth
sitting with rather than dismissing: a widely used independent implementation
makes the same choice. But [§AGREEMENT](AGREEMENT) already covers exactly this pairing —
"our writer byte-identical to akaiutil" rules out OUR ARITHMETIC and rules out
nothing about whether either implementation is right. And on the other side
there is a hardware measurement: 0 is an active group and costs 19.1 dB on two
overlapping keygroups, while 255 is off and is what 86% of factory keygroups
carry.

So the measurement wins on the merits. What stopped the change tonight is
process, not doubt: **updating a golden reference is not a thing to do
unsupervised at midnight on a defect with no current victim.** Our converter
emits layers as velocity zones inside one keygroup, never as overlapping
keygroups, so nothing we have shipped can have been bitten.

When it is applied, the golden tests need a decision rather than a re-hash:
either they assert byte-identity EXCEPT for fields where hardware contradicts
akaiutil — with each exception named and evidenced — or they stop claiming
byte-identity and claim something weaker and true. Silently re-hashing them
would throw away the only signal that currently notices we diverged.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
