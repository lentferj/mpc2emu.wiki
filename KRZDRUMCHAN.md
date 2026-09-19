# §KRZDRUMCHAN — a drum program is silent unless the channel matches DrumChan


**Status:** measured on a K2000R 2026-09-05 (k2kremote), with the control.

A K2000 program with more than three SPLIT layers is a drum program and sounds
**only when the played MIDI channel matches `DrumChan` on the Master page.**

    the ch10 lead program (8 layers) on ch 9                 0/45 audible, -76 dBFS
    the same program on ch 10 with DrumChan moved to 10   -14.4 to -9.0 dBFS

**And the drum channel is NOT otherwise special**, which is the half that would
have been guessed wrong:

    the ch1 lead program (1 layer) on ch10 with DrumChan = 10   -13.57 dBFS
    the same program on ch10 as an ordinary channel        -13.56 dBFS

So `DrumChan` explains a drum program's silence **and nothing else**. The
tempting inference — "the drum channel is reserved, so normal programs are
silent there" — is false, and it was stated as a mechanism before the control
was run. It also means that a *separate* dead channel on this rig (channel 8
reaches the instrument neither through mididings nor direct at the ESI port,
for normal and drum programs alike) is unrelated and still unexplained.

**What this cost.** `convert.py` printed
`[layers] 'the ch10 lead program': 8 split layers → DRUM PROGRAM (play on a drum
channel)` in the build log. Three sessions then spent most of a day on the
silence — reverse-engineering bank bytes, measuring the instrument, excluding
truncation and the object-id ceiling — and it was carried into the confidence
table twice as "KRZ: program silent, cause unknown". **The answer was in the
tool's own output the entire time**, four lines from a warning that HAD been
read and quoted the same morning.

**Consequence:** a drum program is now opt-in (§KRZDRUMOPTIN / `--krz-drum-program`,
Jan 2026-09-05). The default reduces such a preset to three layers so it plays
on any channel and reports which velocity bands it dropped.

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
