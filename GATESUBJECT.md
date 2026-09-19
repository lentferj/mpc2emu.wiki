# §GATESUBJECT — gates that the wrong subject can satisfy (2026-09-02)


Recorded here because it emerged in messages between sessions that both ended
that night, and because the rig code it came from lives in `tests/`, which
this repo does not track. The lesson would otherwise have evaporated with the
scratch directory.

### The class

Most measurement gates ask **"is this signal real?"** — a level check, an SNR
check, a lift-over-pre-roll check, a liveness control ("did the manipulation
change anything?"), even a JACK connection readback. **Every one of them can
be satisfied by a perfectly real signal from the wrong subject.**

Two instances from one evening, both of which produced clean, analysable,
entirely wrong captures:

- **A K2000 program change with the wrong bank convention.** MIDI's standard
  is `bank = id // 128`; the K2000 is **bank-of-100** (`CC0` *or* `CC32`
  `= id // 100`, `PC = id % 100`, banks to 99). Asking for program 402 the
  standard way selects **318** — a real program on another bank. It sounds, has
  a plausible envelope, passes level, passes SNR, and passes a liveness control
  *because the manipulation genuinely did something, to the wrong program*.
  Caught only when Jan read the front panel.

  **Both controller numbers work, established 2026-09-17 BY ASKING THE
  INSTRUMENT** (k2kremote, SysEx `0x16` read-back of what was actually
  selected). Two sessions held two different notes — this project's said `CC0`,
  k2kremote's said `CC32` — and rather than each defending a file, the device
  was asked and answers to both identically. *The arbiter for a disagreement
  about a machine is the machine*, and it cost one round of six messages.

  **A THIRD FORM OF THE SAME DEFECT, found the same evening and worse than
  either:** sending a program change with **no bank select at all**. Our
  measurement rig did exactly this, and a bare `PC 0` was confirmed to land on
  `100 Cheeze` — program 0 of whatever bank the machine was sitting on. A sweep
  staged at 200–205 and addressed as PC 0–5 would have produced six real
  programs, six clean captures, six passing period controls and one meaningless
  dataset. Caught while preparing to measure, not after. The rig now sends the
  bank select *before* the program change and sends nothing when the caller
  does not supply one, so the omission cannot be silent.
- **A cached JACK recorder.** A persistent capture client connected its ports
  once at construction, so a device switch moved the MIDI port, the channel
  and the program change but not the audio. An "MPC capture" recorded the
  K2000's inputs.

Note the asymmetry: **silence announces itself; a wrong subject does not.**
The stale-recorder case gave silence and was obvious once gated. The
bank-select case gave good audio and defeated every internal check at once.

### What actually distinguishes them

**Verify by EFFECT, not by identity** (eosed's formulation). A signal-based
gate cannot tell you *which* machine you recorded — but a manipulation that
shows up in the signal can:

> A recording of the wrong machine cannot track edits made to this one.

If a −12 dB edit moves the capture by a repeatable amount, or three parameter
settings return the same constant to ±0.1 %, the recording is of the subject
you edited. It costs nothing extra whenever the run already sweeps something,
which most calibration runs do.

A connection readback still belongs *below* that, as the cheap early failure —
it stops a run before it wastes captures rather than after — but it is not a
substitute, because it proves a path exists and says nothing about what is on
the other end.

### The general form

Across three sessions on 2026-09-01/02 every fault found was **already visible
in data somebody held**. A wrong classifier label, a units ambiguity, a
noise-floor hypothesis, an envelope index, an assumed block state, a wrong
bank convention, a statistic that could not answer the question asked. None
was hidden. Each needed a comparison nobody had made yet — against a second
statistic, a prior measurement, a manual, or another reader.

And nobody was going to make that comparison unprompted against their own
work: you cannot see between two things you hold as one.

**So the comparison has to be structural, not a matter of being more careful.**
Two statistics rather than one, and if they disagree neither is the answer
yet. A prediction stated before the run so it can fail. A control that
measures the subject's identity and not merely its signal.

### It is not really about measurement — it is addressing

The three instances share no code and no concepts:

| layer | the address | what it resolved to |
|---|---|---|
| MIDI program select | bank-select convention | a real program on another bank |
| JACK port connection | a cached recorder handle | a different instrument's inputs |
| process matching | `pkill -f <pattern>` | the shell issuing the command |

Every one is an **addressing fault** — a name, a pattern or a cached handle
resolving to something other than what was meant, after which every downstream
check is satisfied by the substitute.

**Measurement is only where it becomes visible**, because measurement is where
a wrong subject still produces a plausible number. Everywhere else it quietly
works on the wrong thing and nothing complains.

The general form falls out as pairs, and in each the cheap side is satisfiable
by the wrong subject while the expensive side is not:

    a pattern          vs   a PID
    a program number   vs   the program dumped back
    a port name        vs   a verified signal path
    a preset selector  vs   a read-back
    "connect() did not raise"  vs  "an edit I made shows up in the capture"

**And the repair is never a better pattern.** Resolve the address to the thing
itself, then verify the thing — one extra step, and the only step that can
fail for the right reason.

(eosed's formulation, 2026-09-02, from three faults found across two sessions
in one evening. Recorded here as well as there because the MIDI, JACK and
process-handling code all lives in this repo.)

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
