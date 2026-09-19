# §ATKPATH — two capture paths disagree by 28% on identical bytes


**Opened 2026-09-14 when s3ked §237 withdrew §236.** This sits under every
attack number this project holds, so read it before quoting one.

### What happened

§236 reported the same `ATTAK1` byte giving a 33% different attack, of a
different shape, on a second program of the same machine, with nine variables
eliminated by measurement. It was withdrawn hours later. **It never compared two
programs.** It compared 2026-09-13's `measure.py` capture path against
2026-09-14's jcap/rtmidi path, with the program riding along, because the same
program had never been measured twice.

The repeatability number that closed it had never been taken in three months of
attack work: **±5%**, eight takes of one program, sd 0.0031 s on a mean of
0.1895. With it, the three captures taken *today* agree to 2.5% and the odd one
out is yesterday's capture of the same program, 28% low against itself.

**The transferable rule is s3ked's: eliminating nine variables is not evidence
that the tenth exists.** The length of the elimination list is what stopped
either of us asking for a second take of the same program — four minutes of
bench time that would have closed it before any of the nine were measured.

### Why it matters

`_AK_ATTAK1_TIME` rests entirely on the older path. §235's firmware-table
comparison rests on that law. If the newer path is right, both move by 28%.

### The discriminating capture — RUN, and neither model was right

| rung | older path | additive predicted | multiplicative predicted | **measured** |
|---|---|---|---|---|
| 90 | 3.552 | 3.601 | 4.774 | **3.878** |
| 99 | 9.629 | 9.678 | 12.941 | **10.509** |

Both miss, in opposite directions, at both rungs (s3ked §238, predictions filed
in the probe before the capture).

**The residue is cleaner than either model.** Fitting `today = a·yesterday + b`
on the two slow rungs gives **a = 1.0912, b = +2.2 ms** — a pure factor with no
offset, and the two rungs agree with each other to 0.1%. That model predicts
0.1560 at `ATTAK1` 60 against 0.1895 measured, an excess of **+33.5 ms**.

**So there are two faults in the newer path, not one:** a clean multiplicative
scale across the usable range, and a separate fast-end term of a few tens of ms
— the same order as that path's unexplained **51.5 ms floor** at `ATTAK1` 0.

### A candidate for the scale that costs no bench time

**48000 / 44100 = 1.0884.** A capture assuming one sample rate while the stream
runs at the other scales every time multiplicatively with no offset, which is
exactly the shape measured.

| rung | predicted by 48/44.1 | measured | miss |
|---|---|---|---|
| 90 | 3.866 | 3.878 | +0.31% |
| 99 | 10.481 | 10.509 | +0.27% |

Same direction at both rungs. That is nine times *today's* take-to-take scatter,
but today's scatter is the wrong yardstick: **yesterday's rungs are single takes
whose spread nobody measured.** It is a one-line check in the sender's rate
handling.

**`12/11 = 1.0909` fits to 0.02% and is named here only to be dismissed.** There
is no mechanism behind it. Two other resemblances in this same regime already
dissolved today — 1/24 s against a 27 ms quantiser boundary, and a 0.19 Hz gap
that was an FFT bin. **A better-fitting ratio with no mechanism loses to a
worse-fitting one with a plausible one.**

### What to run next

Four captures, not one — a single rung cannot separate a path difference from a
rung-dependence:

| | `measure.py` | jcap sender |
|---|---|---|
| `ATTAK1` 90 | ✓ | ✓ | → isolates the 9.1% scale |
| `ATTAK1` 60 | ✓ | ✓ | → isolates the fast-end term |

Same session, minutes apart, nothing written, no reload. **If rung 60 agrees
between the two paths within one session, the 34% was between-session and not
the sender at all** — worth knowing before a line is changed.

### RESOLVED, same day (s3ked §239)

**JACK runs at 48000 and the newer analysis scripts had `SR = 44100` hardcoded.**
Every absolute time through that path read **8.8% long**. `measure.py` writes
WAVs and takes the rate from the file, which is why the older path — the one the
law rests on — could not make the mistake.

| rung | older path | newer, as read | newer, corrected | vs older |
|---|---|---|---|---|
| 90 | 3.5520 | 3.8780 | 3.5629 | +0.31% |
| 99 | 9.6290 | 10.5090 | 9.6551 | +0.27% |
| 60 | 0.1410 | 0.1895 | 0.1741 | **+23.5%** |

**The 9.1% is gone and the ladder is confirmed to 0.3% at the slow rungs by an
independent path in a different session.** §141 and §234 stand. The revert was
right on the merits and not merely irreversible.

**Confirmed against a value known a priori, not against another capture.** The
probe carrier was reported as 961 Hz on MIDI note 84. Note 84 is C6 = 1046.50 Hz
from the note number alone:

    961 x 48000/44100 = 1045.99 Hz      miss against C6: -0.049%

Every other check that day was one measurement against another, where being
wrong twice reads as agreement. **A measurement whose true value is known in
advance is worth more than any number of self-consistent captures — and this one
was sitting in the same capture as the numbers it would have checked, labelled
as something else.**

**Root cause, which matters more than the constant.** Captures were saved as
`.npz` arrays carrying no sample rate, and the rate was then supplied from memory
by a separate script. **The data and the fact needed to interpret it were
separated, and the fact was then wrong.** That is exactly what
`docs/calibration.json` exists to prevent one level up — a number in the code and
its convention in a comment — so it is two instances of one fault, in two
projects, found independently on the same day.

**Unaffected:** everything reported as a ratio. Repeatability, note-independence,
plateau flatness, the velocity result, §236's eliminations. The scale cancels.

**Still open, and smaller:** the fast-end term, +23.5% at `ATTAK1` 60 after the
scale, and that path's floor at `ATTAK1` 0 corrected to 47.3 ms. The
four-capture design above is still the right test and now has only that one term
to explain.

### Repeatability is rung-dependent by a factor of a hundred

| rung | takes | spread |
|---|---|---|
| 60 | 8 | **±5%** (sd 0.0031 s) |
| 90 | 4 | 0.03% |
| 99 | 4 | 0.04% |

Short attacks contain few envelope steps, so a fixed jitter is a larger share of
them. **"±5% repeatability" quoted flat — which `docs/calibration.json` carried
for 20 minutes — makes the law look untrustworthy exactly where it is most
solid.** The figure had travelled without its condition, which is the fault that
file exists to catch, committed by the file itself on its first day.

### A third reading already favours the older path

**§141 (2026-08-20)** — a different session, a different method (time to 90% of
the plateau, a threshold on a resident sine) and a different rig — converted to
the knee convention by the linear-ramp factor:

| `ATTAK1` | §141 t90 → knee | §234 knee | ratio |
|---|---|---|---|
| 70 | 0.356 | 0.418 | 1.176 |
| 80 | 1.178 | 1.192 | 1.012 |
| 90 | 3.489 | 3.552 | 1.018 |
| 99 | 9.556 | 9.629 | 1.008 |

Three of four inside 2%. **But this does not rule the newer path out**, because
the disagreement is at `ATTAK1` 60, below §141's lowest rung. What it rules out
is a *shape*: a fixed +48.5 ms offset is 34% at 60 and 0.5% at 99, which is
consistent with §141 agreeing at the slow rungs, whereas a multiplicative 1.344
would require §141 to have measured **11.6 s** at 99 where it measured 8.6.

### If it is additive, it reaches past the ladder

The unexplained **51.5 ms floor at `ATTAK1` 0** was measured through the newer
path, and 48.5 and 51.5 agree inside the run-to-run spread. One fixed offset in
that path would explain the floor, the withdrawn 33% "program-dependence" and
the 28% ladder gap **together** — three findings, one cause, and the cause in
the instrument rather than the machine.

**Against it:** the floor's shape. Sound crosses eight times the noise floor at
0.3 ms, which a plain delay would push out. So if the offset is additive it is
not simple latency, and that wants explaining rather than assuming.

### Small things that settled cleanly on the way

- `HOLD` moves the knee by **0.3%** across 2 / 6 / 12 s.
- The harness's assumed `T_ON` anchor is out by **8.5 ms**.
- A take with **no settle between captures** read 11% high, with line-fit
  residuals of 55–66% against 2.3–4.6% for settled takes — contaminated by the
  previous note's tail. It would have entered the record as a third value.

Both of the first two are far too small to matter here, and neither had been
measured before.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
