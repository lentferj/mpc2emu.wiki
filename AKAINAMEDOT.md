# §AKAINAMEDOT — the AKAI program name was run through a filename helper and lost its tail (2026-09-01)


**Jan's observation, and the right instinct:** the AKAI original is `the reference preset.P`, the E4B and KRZ conversions say `the reference preset`, and both target name fields hold 16 characters — so a 9-character name has no business being truncated. It was not a capacity limit. It was a bug.

**Cause.** `parsers/akai_s3000_parser.build_preset_from_program` built the preset as `Preset(name=_safe_name(prog['name'] or fallback_name))`. `_safe_name` is an **XPM filename helper**: it calls `os.path.splitext` and maps every non-alphanumeric character to `_`. Both behaviours are correct for a file on disk and wrong for a sampler-side name field. `.P` is read as an extension and stripped.

**`.P` is name content, not an extension.** The AKAI's own charset is `0123456789 A-Z#+-.` — the dot is a legal character in it, and library programs conventionally end in `.P`. The parser reads the field correctly (`akai_to_str(raw[0x03:0x0f])` → `'the reference preset.P'`); the name was intact right up to the line that sanitised it. Note the second, quieter half: even without `splitext`, the `isalnum()` filter would have turned the dot into `_`, giving `<name>_P`. Two independent filename behaviours, both firing on something that is not a filename.

**This reader was the only one doing it.** Every other parser passes the preset name through with at most a length cap (`krz_parser` `name[:MAX_NAME]`, `mpc60_parser` `name[:16]`, `e4b_parser`/`eiii_parser`/`exs24_parser`/`gig_parser` unmodified). And the codebase already carried the warning: `models.common.safe_filename`'s own docstring opens **"NOT FOR SAMPLER-SIDE NAME FIELDS — host filesystems only"**, written after a related incident where filename sanitising an AKAI directory entry turned `#` into `_`, which is absent from the AKAI charset, so the encoder wrote a space and fifteen samples failed to load. The rule existed; this call site predated or ignored it.

**Fix.** The program's own name passes through with a 16-character cap (matching the E4B and KRZ fields, both above the AKAI's own 12, so nothing real is truncated). The **fallback** genuinely is a filename — `the reference preset.P.P3` — so it keeps `_safe_name` and its extension strip. The two cases were being handled by one call precisely because the distinction had not been noticed.

**Effect, measured against the disc:** `the reference preset.P`, `preset 3.P`, `preset 5.P`, `preset 1.P`, `preset 6.P`, `preset 4.P` — all six restored, on every AKAI-sourced conversion, not just this bank. Full suite green with no other movement, golden AKAI image hashes included.

**Not changed, deliberately:** `build_map.py`'s correspondence key normalises names to alphanumerics anyway (`re.sub(r'[^a-z0-9]', '', ...)`) and its `pname()` comment already documented that "the AKAI keeps a '.P' inside its 12-char name, the E4B/KRZ side drops it" — an accurate description of the *symptom*, recorded as if it were a property of the formats rather than a defect in our reader. The matching still works either way; the comment is now wrong and is corrected there.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
