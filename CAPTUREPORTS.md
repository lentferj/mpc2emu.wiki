# §CAPTUREPORTS — proving an instrument is silent, rather than assuming a port (2026-08-22, MEASURED)


**Status:** the scanner exists and is proven; the K2000's own fault is still open.

The rig model in `tests/re_banks/hw_measure.py` names a capture pair per device.
Each pairing was established once, by hand, and nothing re-checks it. The K2000
is not in that table at all — the three entries are MPC One 5/6, S3000XL 13/14,
E4XT 15/16 — so when k2kremote recorded the K2000 as pure silence at
`system:capture_17/18`, the pairing itself was a guess with nothing behind it.

`tests/re_banks/scan_capture_ports.py` settles that class of question without
anyone in the room. It registers one JACK client, connects to **every** system
capture port at once, and reports peak and RMS per port over a window. Play the
device during the window: the pair that lights up is the device's pair. If no
pair lights up, the fault is upstream of the interface and no amount of
port-hunting will reach it.

**The K2000 measurement.** Across a 15 s note run (program 200, note 69,
retriggered every 1.5 s), every one of 20 ports sat within ~1 dB of its own
no-signal baseline, drifting in both directions — noise, not signal.

**The positive control, which is the part that matters.** A negative result
from a scanner never once seen to produce a positive is worth very little: a
deaf scanner and a silent instrument are indistinguishable. s3ked played the
S3000XL for 90 s (they chose 90 s over 15 s deliberately, so a missed sync
could not masquerade as a dark scanner):

    capture_13    -19.6 dBFS peak    idle -70.9
    capture_14    -19.4 dBFS peak    idle -71.6

51 dB of lift, within 0.5 dB of the level s3ked predicted from their own end
*before* seeing ours. Two independent measurements agreeing that closely is the
evidence; either alone is not.

One further reading fell out of the control. `capture_17/18` read **-87.8 dBFS
during the K2000's own note run** and **-79.7 dBFS during the AKAI burst** — it
picks up 8 dB of bleed from an instrument on a different pair. An input that
hears another box's crosstalk but not its own source is not miswired. The K2000
is making no sound.

**Leads still open, both upstream of the audio path:**

1. **MIDI channel.** s3ked's S3000XL stopped answering on channel 1 partway
   through 2026-08-21 — channel 1 worked at 17:07, when the §146 filter sweep
   ran twelve measured corners on it, and did not at 23:11, costing thirty
   captures that came back as noise floor. What changed between is not
   established.

   State this narrowly, and s3ked's §147 is the authority: **this is not "the
   S3000XL ignores channel 1".** That would be a larger claim than the evidence
   carries and would be wrong at the next boot. The durable finding is that
   **`PMCHAN` is a value in a header, and reading it does not establish which
   channel the device is currently listening on.** They agreed for weeks and
   then did not.

   SysEx is channel-independent — it carries its own device id — so
   k2kremote's SysEx-confirmed preset selection proves the cable and the id and
   proves *nothing* about the channel its note-ons go out on. From outside,
   that gap looks exactly like a healthy MIDI link, which is why nobody looks
   there.

   **The check: play a note and confirm sound, rather than reading `PMCHAN` and
   believing it.** If nothing sounds, sweep all sixteen channels before
   suspecting the audio path at all. Sixteen notes is cheaper than one wrong
   conclusion about routing, and it separates "not listening where I am
   sending" from every other cause of silence in a single pass.
2. **Output routing.** K2000 program 200 reads `Pair: A(FX)` on both layers —
   through the effects bus, not a dry main pair. Same shape as the trap s3ked
   recorded for the S3000XL: a program on an individual output measures as
   silence on the mains, with the panel showing nothing wrong.

**Both leads came back clean (k2kremote, 2026-08-22).** The channel is right:
`MIDI Mode:Multi`, and the `CHANLS` page shows channel 9's slot device-confirmed
as `Enable:On  Program:200  Volume:127  OutPair:Prog`. (Worth knowing for next
time: the `Channel:9` in ProgramMode's header is the **TRANSMIT** channel, not
the receive one — and in Multi mode `RECV BasicChannel` is not what governs
local play either.) The routing is right too: switching a layer from `A(FX)` to
`B(DRY)`, each step confirmed by a fresh device read, gave -88.0/-88.3 dBFS —
the noise floor, identical to `A(FX)`. Restored to `A(FX)` and confirmed; the
bank never reached persistence.

### What 17/18 actually is (2026-08-22, MEASURED — this is the answer)

The Scarlett exposes its own capture routing matrix, so the pairing question is
readable rather than guessable. `amixer -c USB sget "PCM nn"`:

    capture_5/6    <- Analogue 5 / 6
    capture_9/10   <- Off
    capture_13/14  <- ADAT 1 / 2      S3000XL
    capture_15/16  <- ADAT 3 / 4      E4XT
    capture_17/18  <- ADAT 5 / 6      the K2000's supposed pair
    capture_19/20  <- ADAT 7 / 8

`Clock Source: ADAT`, `Sync Status: Locked` — the ADAT expander is connected,
locked and converting. Two independent checks say the matrix read is right:
capture_9..12 route from `Off` and read exactly **-240.0 dBFS** (true digital
zero), which is precisely the anomaly noticed before the matrix was read; and
the 8 dB of AKAI bleed on 17/18 is ADAT 1/2 crosstalking into ADAT 5/6 inside
the *same expander's analog front end*, which is where analog crosstalk can
happen and ADAT itself cannot.

**So the fault is now located to a specific pair of physical jacks.** The three
instruments are not on the Scarlett's own analogue inputs at all — they arrive
over ADAT from an expander, and the K2000 is expected on that expander's
**inputs 5 and 6**. The expander is alive and converting on those channels; the
K2000's audio is not reaching them. That is a cable, a jack, or the expander's
input gain for those two channels — Jan's hands, and nothing further is
readable from software.

### RESOLVED (2026-08-22): an external FX unit in the path, powered off

Jan found it. An outboard effects unit sits **in series in the K2000's physical
audio path**, and it was switched off — so nothing left the K2000 for the
expander to convert.

Note where that sits relative to the sentence above: the localisation was right
(no signal arriving at expander inputs 5/6), the enumerated causes were not.
"Cable, jack, or input gain" was offered as if it were exhaustive, and the
actual cause was a fourth thing none of us had modelled — an *active device* in
series that a purely passive picture of the signal path has no slot for. The
right habit is to ask what is **in** the path, not only what carries it.

It also explains the one thing that was mildly odd about the `A(FX)` →
`B(DRY)` test. A unit in series on the main output blocks everything leaving the
instrument regardless of which internal bus the program selects — which is
exactly why both routings measured identically at the noise floor. Neither
hypothesis was faulty reasoning; the fault was one level further downstream than
either could reach, and no amount of SysEx could have found it.

**What the night's work was still worth**, since none of the leads was the
cause: the port scan is now a cheap standing first move for this rig, the
routing matrix is documented, and separating the K2000's TRANSMIT channel from
RECV `BasicChannel` from the Multi-mode `CHANLS` slot is knowledge that will
outlive this fault.

### Procedural note, recorded by k2kremote

Never leave an edit session open across script boundaries. Their first OUTPUT
read closed the connection without pressing Exit, leaving the device in the edit
buffer; a later script's `select_program()` digit-presses then landed *inside*
that stale editor and were taken as direct numeric entry into the Pair field.
The tell was a spurious `D(DRY)` that should not have existed, caught only
because ground truth was re-established before the reading was trusted.

**Two reusable rules, and the second was free.**

*Prove the measuring path can hear something before concluding anything about
the device.* A control costs one message to a session whose instrument already
works, and without it a negative result is indistinguishable from a broken
measurement.

*When you cannot make an instrument sound, look at what its input hears from
other instruments.* s3ked's point, from the crosstalk reading above: an input
carrying 8 dB of another box's bleed is demonstrably connected, powered and
converting, so its silence on its own source cannot be a dead input. **A truly
dead input hears nothing from anything.** That rules out the whole "the port is
broken" class using somebody else's signal, with no second run and no
coordination — a control nobody had to design.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
