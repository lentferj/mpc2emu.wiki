# §XPMLFONEST — two XPM layouts, and we only read one of them


**Status: FIXED 2026-09-06. Found while adding the pan read, and it was costing
more than pan.**

`_get_text` uses `elem.find(tag)`, which searches **direct children only**. The
XPM LFO depth fields sit in one of two places depending on the file:

    flat    <Instrument> ... <LfoPitch>0.0787</LfoPitch> ... </Instrument>
    nested  <Instrument> <LFO> <Rate/> <Sync/> <Reset/>
                              <LfoPitch>0.0157</LfoPitch>
                              <LfoPan>0.3701</LfoPan> </LFO> </Instrument>

**Both carry `<Application>MPC-V</Application>`**, so the application tag does not
distinguish them and neither does anything else we were checking.

**Every program using the nested layout silently lost `LfoPitch`, `LfoCutoff`,
`LfoVolume` and `LfoPan`** — and because `lfo_active` gates on those depths, it
lost the LFO's rate, shape, sync and reset with them. A patch with vibrato
converted as a patch with none, with no warning.

**The fix is a fallback, not a change of source.** Instrument level is read
first exactly as before; the `<LFO>` block is consulted only when the
instrument-level tag is absent or empty. So nothing that parsed correctly before
parses differently, which is what makes it safe to apply without a corpus sweep.

**Verified on one file of each layout:**

    Target (nested)     lfo1_to_pan 0.3701  vel_to_pan 0.0551  lfo1_to_pitch 0.0157  rate 11.5015 Hz
    P008 (flat layout)  lfo1_to_pan 0.5276  vel_to_pan 0.0     lfo1_to_pitch 0.0787  rate  8.7288 Hz

**The rate is an independent check on the whole path:** 11.5015 Hz from the file
is what the MPC's own GUI displays for that program (11.51), and what the audio
measures (11.46 by balance oscillation in 10 ms frames). Three routes, one
number.

**IT IS A FORMAT VERSION BOUNDARY, NOT A QUIRK** (Jan's hypothesis, confirmed
2026-09-06). The layout is predicted perfectly by the MPC application version:

    Application_Version   layout    files
      1.8 .. 2.9           flat      335    no exceptions
      2.10, 2.12         nested       46    no exceptions

The split is exactly at **2.10**, which follows 2.9 in MPC's numbering. `2.10`
files also carry `<ProgramPads-v2.10>` where earlier ones carry `<ProgramPads>`,
so the version is visible in two independent places. **`File_Version` does NOT
distinguish them** — it is 2.1 for everything from 2.2 upward — and neither does
`<Application>`, which is `MPC-V` throughout.

**The `LfoNum="0"` attribute is the point.** Indexing an LFO is what you do when
a second one becomes possible. Every 2.10 file in this corpus carries only
`LfoNum="0"`, so nothing here uses a second LFO — **but the parser takes
`instrument.find('LFO')`, which is the FIRST block, and would silently ignore a
second if one appeared.** Recorded as a forward-looking gap rather than a present
defect.

**2.10 ALSO ADDS 29 FIELDS WE DO NOT READ.** Comparing the tag sets of 40
programs of each version:

    a whole PITCH ENVELOPE   PitchADEnvelope, PitchAttack/Decay/Hold/Sustain/
                             Release, PitchEnvAmount, and their curves
    ENVELOPE CURVES          Volume{Attack,Decay,Release}Curve,
                             Filter{Attack,Decay,Release}Curve
    PER-PARAMETER RANDOM     Pitch/Volume/Pan/Cutoff/Resonance/Attack/Decay/
                             Offset Random, plus RandomizationScale
    also                     TriggerMode, SliceTailLength, SliceTailPosition

None of it is read today. A 2.10 program with a pitch envelope or a randomised
pan converts as one with neither.

**AND TWO TAGS DISAPPEAR IN 2.10: `Loop` and `OneShot`.** `xpm_parser.py:1985`
reads `_get_text(layer, 'Loop', 'True')` — **defaulting to True when the tag is
absent** — so every 2.10 layer is treated as looped whatever it is, and
`TriggerMode` looks like its replacement. **Flagged, not traced:** the loop
points may still come from the WAV's own `smpl` chunk, so the audible impact is
unknown and no claim is made here beyond the default being wrong for this format.

**One tag in that comparison was a false result and is worth naming.** `<LFO>`
appeared as "present only in ≤2.9" because the scan matched `<(\w+)>` and 2.10
writes `<LFO LfoNum="0">`. That is the SAME regex limitation that made the first
prevalence count come out as 0%. Twice in one investigation, from a pattern that
cannot see an attribute.

**Prevalence: 12.3%, about one MPC program in eight.** Over 500 randomly
sampled library XPMs, 478 carry `LfoPitch`: **419 flat, 59 nested**. So the
nested layout is a minority but not a curiosity, and every one of those 59 lost
its entire LFO section.

**The first prevalence number I computed was 0%, and it was wrong.** The detector
searched for a literal `<LFO>` open tag; the real markup is `<LFO LfoNum="0">`,
so it matched nothing and reported the layout did not exist. **It was caught by
self-checking the detector against a file already known to be nested** before
trusting its corpus number — the same discipline that has been the difference
between a finding and a confident error repeatedly this week. A detector that
cannot find the one case you already have is not measuring prevalence.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
