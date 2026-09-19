# §MEASCONCURRENT — two captures on one rig produce a file that passes every check (2026-09-07)


Two measurement runs launched against the same rig share one MIDI port and one
capture pair, so the second run's notes play into the first run's audio. This
happened during the re-measurement campaign and the resulting file was
**indistinguishable from a good one**: 12 programs, 48 note records, zero
silent notes, plausible peaks, plausible spread.

Re-running the route cleanly and diffing quantified it. Five of twelve programs
were wrong — not the three the overlap arithmetic predicted — and two rows had
stopped describing their own program altogether:

    prog    contaminated    clean     error
      10        -21.5      -35.9     +14.4     (-21.5 is prog 3's peak)
      11        -23.1      -42.0     +18.9     (-23.1 is prog 4's peak)

The intruding run's notes were louder than the resident run's quiet tail, so
they **won the peak outright**. The corruption therefore biases toward *healthy*
readings, not toward obviously broken ones: those two rows would have entered
the confidence table as good mid-level patches.

**No downstream check can detect this.** Floor occupancy, silent-note counts,
per-channel peaks, `channel_pass.py`, contamination flags — every one of them
is satisfied by a capture containing the wrong program played correctly. The
only place it is catchable is before the first note.

**Fix (in place).** `measure.py` refuses to start when another `measure.py` is
already driving the same rig, reading `/proc/<pid>/cmdline` and matching argv
elements. `--force` exists for a run confirmed dead. Two details make the
implementation non-obvious:

- **A pid captured at launch is not a handle on the run.** `setsid nohup python
  ...` returns a *wrapper* that exits within seconds while the real interpreter
  continues, usually reparented to init. Waiting on the wrapper and seeing it
  vanish looks exactly like a failed run — that is how the duplicate got
  launched. The interpreter's own cmdline is the only reliable identity.
- **`setsid` does not always create a session leader.** One launch produced
  `pid == sid` and survived; a textually similar one produced `pid != sid` and
  died with its shell partway through. Verify `sid == pid`, do not trust the
  flag.

Matching argv *elements* rather than substring-searching the command line is
required: a `bash -c '... measure.py e4xt ...'` wrapper carries the script name
inside a single argv element, and a `ps | grep` implementation false-positives
on every one of them.

Same family as [§READNEVERFAILS](READNEVERFAILS): the broken path produced a well-formed answer.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
