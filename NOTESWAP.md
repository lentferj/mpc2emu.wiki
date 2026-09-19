# §NOTESWAP — a capture reproducing another program’s audio, proven by correlation (2026-09-07)


Re-running one route hours later to obtain a run-to-run variance figure exposed
a defect that variance cannot explain. Across 10 programs:

    note 36   mean |d| 0.050 dB    note 48   mean |d| 0.027 dB
    note 43   mean |d| 0.023 dB    note 55   mean |d| 2.959 dB   max 6.314

**The last note's features do not wander, they SWAP BETWEEN PROGRAMS.** An
identical `attack 262.1 ms` — to the tenth of a millisecond — appeared in two
different programs in two different runs.

**THE FIRST CORRELATION FIGURE WAS RETRACTED. Read why before trusting any
correlation on this bench.** The original evidence was a zero-lag correlation of
0.9982 between time-domain windows reconstructed from nominal timing. On
periodic material a few milliseconds of drift flips the sign entirely: the same
measure applied to a note whose peaks reproduce to **0.03 dB** gave run-to-run
correlations of **-0.19, -0.66, +0.58, +0.96** across four programs. It could not
distinguish "different sound" from "same sound, window moved 8 ms", so it was
evidence of nothing.

**Redone lag-tolerantly (best correlation over ±200 ms), the rig is
deterministic and the anomaly is real:**

    control note, same program, run1 vs run2:   0.995  0.994  0.999  1.000
    affected note, same program, run1 vs run2:  0.673  0.666  0.304  0.498

**And on a spectral measure the swap is exact.** Cosine of magnitude spectra:

    prog N   run1  vs  prog N-1  run2     1.000
    prog N+1 run1  vs  prog N    run2     1.000
    prog N+1 run1  vs  prog N+1  run2     0.358

**Run 1's program N is spectrally identical to run 2's program N-1** — 1.000 to
three decimals, across different files — while notes elsewhere in those same
files reproduce at 0.994-1.000 for their own program. A consistent **one-program
offset on the affected note only**. Which run carries the correct sound is not
determined; only that they differ by exactly one program slot.

**The methodological point outlives the defect: zero-lag correlation is not a
similarity measure on periodic audio.** Establish it on a control that is known
to reproduce before using it as evidence — here that control was available in
the same files and would have exposed the measure immediately.

**Ruled out, each with evidence:** run-to-run noise (0.033 dB over 30 pairs on
the same rig); key range (panel reads `Layer:1/1`, `LoKey A 0`, `HiKey G 5`, and
the note sits inside); contamination (zero flagged notes, pre-rolls at the
floor); the sidecar's analysis windows (the swapped values are the harness's own
`attack_ms` and `centroid`). **And a program-change race:** `record_program`
sends the PC **0.45 s before the FIRST note**, and the last note is followed by
GAP + 0.5 s + the file write before the next PC. The affected note is the
furthest point in a capture from any program change in either direction.

### 2026-09-07: the overrun mechanism was WRONG. Withdrawn, with the record.

**This section briefly asserted that the affected recordings spanned two program
cycles. The file lengths refute it**, and a peer caught it by measuring what had
been reasoned about:

    affected file    43.75 s
    predicted, ONE 4-note cycle at GAP=8:
        0.95 + 4*2.6 + 4*8.0 + 0.5  =  43.85 s

**One cycle, to 0.1 s.** The clean files are 23.75 s against a predicted 23.85.
No recording overruns anything, and the gap override reached BOTH the note
timing and the recording length. The wrong conclusion came from anchoring on an
observed ~5 s event spacing and never checking the duration against the
harness's own constants -- a one-line refutation that was never run.

**A counting caveat that applies to the original numbers.** Merging onsets with
a guard SHORTER than the note length lets one note register twice. The guard
used was 1.5 s against a 2.0 s note; a clean file still returned 4, so the count
was not pure artefact, but the margin was luck. At a 2.6 s guard the counts are:

    E4  -> KRZ, gap 8    8 events    real onsets + one extra after each
    E4  -> KRZ, gap 3    4 events
    MPC -> KRZ, gap 8    4 events
    S3  -> KRZ, gap 8    4 events

**So it is route-specific, not gap-specific** -- same override, same code path,
same duration, and two of three routes are clean.

### The candidate that fits, stated as a candidate

    E4  -> KRZ  (8 events)   Att+Dec+Rel = 0.12 s on EVERY preset
    MPC -> KRZ  (4 events)   median 1.74 s, max 11.35
    S3  -> KRZ  (4 events)   median 7.92 s
                             HOLD = 2.0 s

**The only route with extra events is the only one whose envelopes are ~16x
shorter than the hold.** That is the shape of the already-confirmed K2000
envelope re-cycle behaviour: *held past its own Att+Dec+Rel total, a KRZ
envelope re-triggers instead of holding silent.* If so this is the instrument
doing a documented thing under a probe long enough to trigger it -- **not a
capture defect at all**, which is where two wrong mechanisms in a row had put it.

**Recorded as UNEXPLAINED:** each real note is followed by one extra event at
**+3.12 s** for the first two notes and **+5.08 s** for the last two, identical
to two decimals across programs, and note-off is at +2.0 s. Neither the interval
nor its change halfway through the capture is accounted for.

### What the extra event actually is, and a structural discriminator

Rendered as 50 ms RMS bins, the extra event is **a complete re-articulation** --
same attack, same ~2.1 s duration, same decay -- beginning about **1.15 s after
note-off**. Not a fast train, which is what a re-cycle on a 0.12 s envelope
total should look like. So the re-cycle candidate survives but its timing does
not fit.

**A structural difference the audio cannot see.** The written ENV (0x21) segment,
as (rate, level) pairs:

    E4  (re-articulates)   [0,100, 3,100, 3,100, 3,100, 3,33, 12,0, 5,0, 3]
    MPC (clean)            [0,100, 3,100, 3,100, 3,  0, 74, 0, 3,0, 3,0, 3]
    S3  (clean)            [0,100, 3,100, 3,100, 3,  0,205, 0,17, 0,6, 0, 3]

**The affected route holds 100 through a fourth segment and lands on a NON-ZERO
level of 33; both clean routes reach 0.** All ten affected programs are
identical; the clean routes carry nine and six distinct shapes. An amp envelope
that never reaches zero leaves the voice alive after note-off, which is at least
the same territory as the documented re-cycle behaviour.

**Testable in one SysEx edit:** set that late level to 0 on a resident program
and re-capture. Disappears -> the non-terminating envelope is the gate. Persists
-> the envelope is not it.

**THE CANDIDATE IS INCOMPLETE EVEN IF THAT TEST PASSES**, and this is recorded
before the test rather than after: the same programs held for the same 2.0 s do
NOT re-articulate in the 3 s run, and a non-terminating envelope should misbehave
in both. **Whatever gates it is downstream of the hold length**, which is
identical across the two runs.

**A CONFOUND OF MY OWN, recorded because it nearly produced a false finding.**
The two builds compared here were scored with DIFFERENT silence rules -- the
earlier with the absolute -60 dBFS cut, the later with the floor-relative one --
so a program flipping silent -> not-silent between them is **the flag changing,
not the level**. Those runs are comparable on `silent_abs` only. Changing a
scoring rule between two builds meant to isolate one variable is exactly what
this file records refusing to do earlier the same day, for exactly this reason.

### RESOLVED IN LOCATION: the extra events are not the instrument

Comparing the two runs of the SAME program bin by bin settles where this lives:

        t      gap3     gap8
     1.50    -32.9    -32.9      identical
     3.50    -39.7    -38.2      identical
     3.75    -77.2    -77.1      identical  (note has died)
     4.25    -92.6    -92.0      identical  (silence)
     4.50    -78.5    -34.3      <- 44 dB APART
     5.00    -92.6    -36.6      one run continues a full note-shaped event

**The two captures agree to within 0.1 dB for four and a quarter seconds and
then diverge completely.** Both carry a tiny -78 dB blip at 4.50; only one
carries a **full-level, full-shape, ~2 s event** there, at the same level as the
commanded note.

**That is the signature of a note-on, not of material.** No envelope behaviour --
re-cycle, non-terminating release, re-articulation -- produces a fresh event at
the original note's level out of measured silence, and none explains the
identical bank at the identical hold producing only a blip in the run beside it.
**The material is demonstrably doing the same thing in both runs up to the
moment of divergence**, so the difference is upstream of the instrument.

**THE ENVELOPE CANDIDATE IS RETIRED ON THIS EVIDENCE.** The structural
difference it rested on is real -- the affected route does write a non-zero late
level where the clean routes write 0 -- but it cannot explain a full-level event
present in one run and absent in another on the same file. **A difference that
is real is not thereby the cause**, which is [§KRZFAMILYTRIM](KRZFAMILYTRIM)'s lesson arriving a
second time in one day: there, six INFO lines matched the affected family 6/6
and were still not the cause.

**FOUR MECHANISMS PROPOSED, FOUR REFUTED. What survives is a CONDITION.**

    recording overran into the next program
        refuted: files are exactly one cycle, to 0.1 s
    a gap-override reached one thing and not another
        refuted: two other routes are clean through the identical code path
    a non-terminating amplitude envelope
        refuted twice: the bin comparison above, and a panel read showing the
        envelope DOES reach zero (Rel1 33% -> Rel2 0%). The premise was wrong.
    the driving script sent extra note-ons
        refuted: the SAME script at the SAME gap on a DIFFERENT bank is clean

**The condition, stated without a mechanism:** the phenomenon needs the OLD
BANK **and** the LONG GAP. Neither alone produces it. Rebuilding the same route
at the corrected level and wire values makes it disappear entirely -- three
independent clean captures now, including one through the suspect script at the
suspect gap.

**And the gap is part of the condition, not merely what reveals it.** At the
short gap the +3.15 s event would fall 2.45 s BEFORE the next commanded note --
inside the capture, in silence, and detectable. It is not there; only a -78 dB
blip is. So "the long gap merely exposes an event that always happens" is also
refuted.

**Two observations that pull in opposite directions and both need explaining.**
The extra event's offset is repeatable to two decimals across DIFFERENT programs
in one run, which is what a timing constant looks like and not what material
does. But it CHANGES halfway through the capture, from +3.12 s to +5.08 s, and a
timing constant that changes mid-capture is not much of a constant. Only one of
those halves fits any sender-side explanation.

**Left open deliberately -- but the scope claim below was too strong and is
corrected.** It was filed as "a property of a superseded build". That was
inferred from it not reproducing on the rebuilt bank, which is true and is NOT
the same claim. **The honest version: the K2000 instance did not reproduce on
the rebuilt bank; the phenomenon is not thereby confined to it.**

**A structurally similar event has since appeared on a DIFFERENT MACHINE** --
an AKAI target, material from the same source family, a full re-articulation
**0.95 s after note-off** (against the K2000's 1.15 s), rising 9 dB from the
floor after decaying 9 dB BELOW the detector's re-arm point. A release grazing a
threshold cannot do that: the sound goes away and comes back.

**And it is a KEYGROUP-level property, located.** Two probe notes re-articulate
and two do not, and the split is exactly a keygroup boundary in the written
program:

    kg0  keys 24-43     MIDI 36 and 43 -- both silent after note-off
    kg1  keys 44-51     MIDI 48        -- re-articulates
    kg2  keys 52-59     MIDI 55        -- re-articulates

The two unaffected notes are the only two probe notes sharing a keygroup. **The
two delays agree to 0.02 s across notes an octave apart** -- clocked, not
incidental.

So the next person starts with a program, a PRGNUM, a boundary, two affected
notes and two controls inside one capture, rather than with four refuted
mechanisms. Investigating it needs
one bank rebuilt at the old level with the old wire values -- which would also
separate level from wires in a single load, if anyone wants it later.

**THE CHECK ADDED TO CATCH IT HAD THE BUG IT WAS DESIGNED TO DETECT.** Its merge
guard was 1.5 s against a 2.0 s hold, so ONE note could register twice and the
check reported 5 onsets for 4 notes on a capture a longer guard counts as clean
-- crying wolf on exactly the captures it exists to protect. The same artefact
had been pointed out in a manual count hours earlier: **the lesson was taken and
then not applied to the code it was about.** The guard is now derived from HOLD.

### It is NOT confined to one instrument, and two checks are not one check

The onset check fired on a **second machine and a different target format**
within an hour of being added: two programs of an AKAI-target route carried 5
and 6 onsets for 4 notes. So this is not a K2000 phenomenon.

**A WARNING THAT ASSERTED A REFUTED MECHANISM.** The check's message told the
operator the recording had "overrun its program" -- a mechanism withdrawn two
hours earlier. The note was corrected and the CODE WAS NOT, so the check fired
on another session's run and handed them a story known to be false. **A
diagnostic is a claim like any other, and retracting it in prose while leaving
it in the tool retracts nothing.** It now reports only what is observed:
something sounded that was not commanded, cause not established, with both
refuted mechanisms named in the docstring so nobody re-derives them.

**PRE-ROLL CLEANLINESS IS NOT CAPTURE CLEANLINESS** (s3ked's distinction, and
the more useful half of that exchange):

    floor-relative pre-roll   is the PREVIOUS note still sounding at the
                              START of this window?
    onset count               did anything extra sound ANYWHERE in the capture?

**A run can pass the first and fail the second, and one did** -- the programs
that tripped the onset check had pre-rolls sitting on the floor. Neither check
substitutes for the other, and the pre-roll result had been treated as a general
cleanliness signal by both of us.

**One structural fact narrows it without needing a capture.** After the last
note the loop sleeps GAP then 0.5 s, then writes; the next program's notes only
begin after the next `arm()`, which follows the write. **So a file cannot
contain the next program's notes** -- whatever sounds is that program's own
material. This is checkable on files already on disk: if every extra onset falls
inside the program's own timespan it is the material re-articulating; if any
falls beyond it, the structural argument is wrong and the harness needs a real
look.

**What holds regardless:** eight events in a four-note capture makes that file
unusable for anything per-note, and `measure.py` now counts onsets after each
capture and warns on a mismatch. **Pair it with a duration check against the
predicted cycle length** -- that check alone would have refuted the wrong
mechanism immediately, and it costs one line.

**THE TWO HYPOTHESES WERE PERFECTLY CONFOUNDED IN ALL EXISTING DATA.** The
affected note is both the HIGHEST note and the LAST note in every capture this
campaign has taken. No amount of additional routes separates them. One run with
`--notes` reordered does:

    anomaly follows the NOTE  -> pitch / keygroup / sample-boundary effect
    anomaly follows the SLOT  -> positional, something about a capture's end

**Direction is the other free constraint:** the bad audio matched the PREVIOUS
program, not the next. Whether that holds across instances is a much stronger
clue than how many programs are affected.

**Impact on scoring: none, and this was measured rather than assumed.** Re-scoring
every route with the affected note excluded moved the published sds by at most
0.41 dB and by **0.00** on the route where the defect was found — the scorer
takes a max of peaks and that note is rarely the max. **This is specific to a
max-of-peaks metric.** Any per-note measure — attack, centroid, octave error —
would be corrupted outright.

**Why this matters beyond the defect.** It is the failure that an earlier scare
this same day was mistaken for, arriving for real on a different rig, and the
only reason it is visible is that a second sample of the same material was
taken. The re-run was requested on a justification that had to be withdrawn an
hour later; it found something real regardless. **A repeat measurement is worth
taking even when the stated reason for it turns out to be wrong.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
