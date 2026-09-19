# §SAMEDETECTOR — a quantity is comparable because of how it was produced, not what it is called (2026-09-07)


Every cross-session number that turned out to be false today shared one shape:
two things measured differently, compared because they had the same name.

    octave error        one side scored against the note played, the other
                        against the source -- opposite verdicts, same field
    "silent"            two builds scored under an absolute and a
                        floor-relative threshold, so a program "became"
                        audible when only the rule had changed
    family separation   computed under three different patch pairings, two of
                        them provably wrong, all reported as the same quantity
    onset count         counts compared across sessions whose merge guards
                        differed; one guard was shorter than the note and
                        double-counted
    the note grid       audio compared against a PREDICTED grid whose period
                        was wrong (PRE+HOLD+GAP, not HOLD+GAP), turning
                        commanded notes into "extra events"

**s3ked's formulation, which is the one to keep: assuming two things are
measured the same way because they are named the same way.** It is expensive
rather than merely wrong because both sides look right independently -- the
disagreement appears as a finding about the subject rather than about the
instruments.

**The working rule: same detector or no comparison.** Before comparing two
numbers across sessions, runs or builds, establish that the thing producing them
was identical -- the threshold, the window, the guard, the reference, the
pairing. Where it was not, either re-derive both with one instrument or do not
compare.

**A corollary that cost real time here.** When a comparison disagrees in several
independent ways at once, that is far better explained by the two sides being
different objects than by a real divergence. A three-way parameter-versus-file
contradiction turned out to be two different banks; a 38 dB level gap turned out
to be two different programs.

**And the reverse also holds.** A result that survives its inputs being wrong is
worth more than one that needed them right: the KRZ family separation was
computed under three pairings, giving +10.4, +19.4 and +18.7 dB, and never once
overlapped -- while the row's own sd was meaningless all three times.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
