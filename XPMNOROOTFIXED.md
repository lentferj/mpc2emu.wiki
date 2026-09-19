# §XPMNOROOTFIXED — "no root + full range" is not the same as "fixed pitch"


**Status: real, found by file diff 2026-09-06, fix NOT applied.**

    non_transpose = ignore_base or (raw_root == 0 and full_range)   # xpm_parser:1921
    if non_transpose and not ignore_base:                           # :2040
        if sample_wav_root.get(cache_key) is not None:
            non_transpose = False                                   # the rescue

The rescue fires only when the WAV declares a `smpl` unity note. A pitched
sample whose XPM `RootNote` is 0 and whose WAV has no `smpl` chunk keeps the
flag and is written `vpar[38] = 1` — pitch fixed across the whole keyboard.

**How it surfaced.** eosed measured one MPC program moving between two build
generations in four cells, up to +6.04 dB in the attack window, and asked for
the file side. The preset chunk differs by exactly ONE byte: `vpar[38]` 0 -> 1.
They then confirmed it on the audio — the v7 build plays **262.6 Hz at every
key** across four octaves, where the older build tracks to within 0.5%.

**THE TRIGGER IS A SOURCE SWITCH, AND IT IS NOW ESTABLISHED RATHER THAN
INFERRED.** The same sample exists twice in the backup, and the two builds used
different copies:

    EXPANSIONS/...  chunks fmt+data only, no smpl   sha1 ab32a34659
    ProjectData/... chunks fmt,atem,smpl,meta,data  smpl unity = 60
    MX5 build's sample  -> matches ProjectData   (rescue fires, flag clears)
    v7  build's sample  -> matches EXPANSIONS    (rescue cannot fire, flag set)

READY.md records the deliberate step: v7's sources were re-copied from the
expansion packs because the v5 working copy had lost its samples. **The MPC's
own project export carries `smpl`; the expansion pack ships without it.** So the
regression was introduced by changing which copy of the audio was used, not by a
code change — the XPM is byte-identical between generations.

This also explains a second observation of eosed's: every sample in the row
differs by a small number of bytes at identical length and unchanged RMS. Those
are two copies of the same audio, not a processing change.

**An earlier prevalence figure from this session was wrong and is withdrawn.** A
sample of 400 library XPMs reported "0 of 168 at-risk programs have WAVs without
`smpl`". That scan required ALL of the first four WAVs in a directory to lack
the chunk, so a directory mixing both kinds counted as safe — and the expansion
pack that actually triggers this is exactly such a directory. The real exposure
is per-sample, not per-directory, and has not been measured.

**Why it is a bug and not merely different input.** The heuristic reads "no root
specified + full range" as "fixed-pitch one-shot". It can equally mean "a pitched
sample whose root was not recorded", which is what a lead sound is. The `else`
branch immediately below already encodes the right answer — WAV unity note, else
the keygroup low note — but it is unreachable once the flag is set.

**Suggested fix, not applied.** Require positive evidence for fixed pitch rather
than treating it as the default for a missing root: keep `ignore_base` (an
explicit user setting) as sufficient, and drop `raw_root == 0 and full_range`
to a signal that must be corroborated — a one-shot-length sample, or a drum
keygroup — otherwise fall through to the existing root fallback. **Measure
before applying:** this flips pitch behaviour for a whole program, and the
programs it would change are exactly the ones nobody noticed were wrong.

**Prevalence, 11-program matrix set:** 7 XPMs have `RootNote` 0 throughout with
`IgnoreBaseNote` False; 7 of 152 WAVs lack a `smpl` chunk; 1 program lands in
the intersection. Any MPC library exported without `smpl` chunks is exposed.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
