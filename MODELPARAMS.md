# §MODELPARAMS — carry choke group / one-shot / key-track / round-robin (design)


Add to `models/common.py`:
- `ZoneMapping.exclusive_group: int = 0` (0 = none) — **choke/mute group**. Parse:
  MPC (`<MuteGroup>` / choke), SFZ (`group=`/`off_by=`), SF2 (exclusiveClass). Write:
  E4B/K2000 group field IF the hardware supports it — RE needed (E4XT "Group" and
  K2000 keymap have a mute-group concept; confirm the byte before wiring the writer).
- `SampleData.one_shot: bool = False` (first-class; today only `pgm_parser` infers it
  as a full-length release). Maps to E4B/KRZ "play to end / ignore note-off" where
  expressible.
- `VoiceLayer.amp_keytrack: float = 0.0` (mirror the existing `filter_keytrack`).
- Round-robin / random: a per-group play-logic enum; low priority (E4XT has no direct
  round-robin, would need a mod-cord/random-source hack).
Start with **exclusive_group** (drum kits benefit most). Cross-ref ConvertWithMoss
`6fcc346` (#212) for the source-side mappings per format.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
