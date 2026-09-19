# §MPC3XPM — MPC 3.x `.xpm` is gzip+JSON, not XML (found 2026-07-30)


**Context:** routine check of ConvertWithMoss for MPC work in the last three
months. Two relevant landings: `58933a2c` (2026-05-18) added JSON `.xpm`
reading and merged their two MPC detectors into "Akai MPC Modern"; `bfbc82c4`
and `30177c27` (both 2026-07-30) added MPC 3 `.xty` track-file *writing* and
fixed its filter scaling.

### The container

An MPC 3.x `.xpm` is **gzip-compressed**. Decompressed, it starts with five
plain-text lines and then a JSON document:

| line | value (observed) | meaning |
|---|---|---|
| 0 | `ACVS` | magic; CWM rejects anything else |
| 1 | `3.9.0.31` | MPC firmware/app version |
| 2 | `SerialisableProgramData` | payload kind — also `SerialisableTrackData`, `SerialisableProjectData` |
| 3 | `json` | encoding; CWM rejects anything else |
| 4 | `Linux` | host OS |

Payload shape (from `K2-01.xpm`): `data.version = 6`, `data.name`,
`data.type`, `data.programPads.pads` (128 entries), plus `customQLinks`,
`transpose`, `midiKillGroup`, `chainID` and ~40 more keys.

### Detection

CWM sniffs the first five bytes for `<?xml` and falls through to the JSON
reader otherwise. mpc2emu should do the same, but the cheaper and more
robust test is the **gzip magic** `1f 8b`, since a classic XPM is plain text
and an MPC3 one is always compressed.

Worth adding at the same time: 101 files in Jan's tree ending `.xpm` are **X11
pixmaps** (`/* XPM */`), an unrelated image format sharing the extension. They
currently reach the XML parser and fail with a confusing error;
`collect_input_files()` globs `*.xpm` so a user pointing mpc2emu at the wrong
folder hits this. A magic-byte check should skip them with a clear message.

### Why this matters now

Three MPC 3.9 files already sit in `~/temp/SamplerExports/`, exported from
Jan's own MPC, and they are **completely unreadable** — `parse_xpm()` raises
`ParseError` at line 1 column 0 rather than degrading. Any MPC running 3.x
firmware produces these, so the classic XML path is on its way to being the
legacy case.

### Not applicable: their cutoff fix

`30177c27` also states *"Cutoff 24000ct is Max… resulting values were too
high. Also fixed in XPM reading/writing"*. That is their **writer's**
normalized↔cents conversion (`MathUtils.normalizeCutoff`). mpc2emu reads the
XPM `Cutoff` element as an already-normalized `0.0–1.0` float straight into
`VoiceLayer.filter_cutoff` (its own 0–1 domain) and never converts through
cents, so there is no equivalent scaling bug to inherit. Recorded so it is not
re-checked.

### Implementation (2026-07-30)

Rather than write a second mapping, `parse_xpm()` detects the gzip magic and
runs `_mpc3_to_xml()`, which builds the **MPC 2.x element tree** from the JSON
and hands it to the existing parser. Everything downstream — the
hardware-measured envelope curve, the filter-type table, the LFO sync
divisions, and the lane allocation that splits overlapping layers into
parallel voices — is reused unchanged. One mapping to maintain, and MPC 3
files cannot drift away from MPC 2 behaviour.

Field mapping (JSON → the XML tag the parser reads):

| JSON | XML tag |
|---|---|
| `drum.instruments[i].lowNote` / `.highNote` | `LowNote` / `HighNote` |
| `.coarseTune` / `.fineTune` / `.ignoreBaseNote` | `TuneCoarse` / `TuneFine` / `IgnoreBaseNote` |
| `.synthSection.filterData.value0.*` | `FilterType`, `Cutoff`, `Resonance`, `FilterEnvAmt`, `FilterKeytrack`, `VelocityToFilter` |
| `.synthSection.ampEnvelope.{Attack,Decay,Sustain,Release}.value0` | `Volume*` |
| `.synthSection.filterEnvelope.*` | `Filter{Attack,Decay,Sustain,Release}` |
| `.synthSection.lfoData.value0.*` | `LfoPitch`, `LfoCutoff`, `LFO/{Rate,Type,Sync,Reset}` |
| `.layersv[j].sampleName` / `rootNote` / `velocityStart` / `velocityEnd` | `SampleName` / `RootNote` / `VelStart` / `VelEnd` |
| `.layersv[j].volume.gainCoefficient` / `pan` | `Volume` / `Pan` |
| `.layersv[j].loop` / `loopStart` / `sampleStart` / `sampleEnd` | `Loop` / `SliceLoopStart` / `SliceStart` / `SliceEnd` |
| `transpose` + `keygroup.transpose` | folded into the instrument's `TuneCoarse`/`TuneFine` *(added 2026-07-31)* |
| `samples[].metadata.rootNote` / `.tune` | `RootNote` fallback (+1) / added to `TuneFine` as cents *(added 2026-07-31)* |

Three things worth knowing for the next person:

- **The keygroup list lives under `drum`, not `keygroup`**, even for a keygroup
  program (`type = 1`). `data.keygroup` holds only program-global settings
  (`numKeygroups`, pitch-bend range, mod links). Looking under `keygroup` for
  the instruments finds nothing.
- **Many scalars are wrapped per-articulation** as `{"value0": x}` — envelope
  stages, filter blocks, LFO blocks, `lfoFilterCutOff`. `_v0()` takes the
  first; multi-articulation programs would need more.
- **`rootNote` is 1-based**, exactly as in MPC 2.x XML, so the existing
  `raw_root - 1` conversion applies unchanged. Confirmed independently: all 71
  roots across the three test files match the note number in each sample's own
  filename after the -1.

**Not yet handled:** `SerialisableTrackData` / `SerialisableProjectData`
payloads (rejected with a clear message — they are tracks/projects, not
programs), multi-articulation programs beyond `value0`, and MPC 3's `.xty`
track files, which are a separate format ConvertWithMoss only recently began
writing.

### Validation scope — narrow, and worth stating plainly

The three local 3.9.0.31 files are **hardware-created by the MPC Auto Sampler**
(Jan, 2026-07-30), which produces a deliberately minimal program: *"just
samples, keyzones and amp env, no filter or anything."* Measured across all
71 keygroups in them:

| exercised | not exercised |
|---|---|
| key ranges, root notes (1-based), velocity ranges | velocity-split layers (all 71 are `0-127`) |
| one layer per keygroup | multi-layer keygroups, layer crossfade |
| amp envelope | filter envelope, LFO routing (all at defaults) |
| sample name → file resolution | loops (`loop: false` throughout) |
| `type = 1` keygroup programs | drum programs, `SerialisableTrackData`/`ProjectData` |
| | per-layer tune / volume / pan (all at defaults) |

So the container handling, the keygroup/layer walk and the tag mapping are
well covered, but **the parameter-heavy paths are only covered structurally**:
the values were all defaults, so a wrong scale factor on, say, the filter
envelope would not have shown up. Anything beyond auto-sampler output should
be re-checked against a real file before being trusted.

**The two filter slots, concretely.** Every keygroup carries
`filterData.value0` AND `value1`, and in all 71 they DIFFER
(`value0.filterType = 2`, `value1.filterType = 0`). These are **Filter 1 and
Filter 2** (see the manual correction above), and `_v0()` takes Filter 1.
Harmless in these files — cutoff is at maximum with zero resonance and zero
envelope amount, so both map to an audibly wide-open filter
(`_XPM_FILTER_TYPE` sends type 2 to a 2-pole LP, and type 0 is itself
documented as "4PLP wide open (bypass-like)") — but a program that actually
uses Filter 2, or blends the pair, converts with only the first.

### Is MPC 3 a new container, or a new model? Both, partly.

Asked directly, and worth answering with the schemas rather than an impression.
Comparing a classic XML `.xpm` against a 3.9.0.31 JSON one:

|  | XML (MPC 2.x) | JSON (MPC 3.x) |
|---|---|---|
| instrument-level fields | 66 **flat** tags | 39 keys, synth params **nested** in `synthSection` |
| layer-level fields | 28 | 42 |

17 layer concepts appear in **both** schemas: `sampleName`, `rootNote`, `pan`,
`volume`, `loopStart`, `loopEnd`, `sampleStart`, `sampleEnd`, `direction`,
`offset`, `mute`, `active`, `pitch`, `sliceIndex`, `sampleFile`, `loop`,
`loopCrossfadeLength`.

**Core model preserved.** Program → keygroups (`lowNote`/`highNote`) → layers
(sample, root, velocity, tune, pan, volume) is unchanged, and `rootNote` is
1-based in *both*. That is why translating the JSON into the XML element tree
works and is not a hack.

**Renames only:** `TuneCoarse`→`coarseTune`, `VelStart`→`velocityStart`,
`LoopTune`→`loopFineTune`.

**Genuinely restructured:**
- Synth parameters moved from 66 flat instrument tags into nested
  `synthSection` (`filterData` / `ampEnvelope` / `filterEnvelope` / `lfoData`).
- **`{value0, value1}` wrappers are SLOTS, not articulations** — corrected
  2026-07-30 against the official *MPC Standalone OS User Guide v3.9*, which
  is unambiguous (p. ~8838): *"The Filters tab features **two filters** which
  can be run in either parallel or series configuration, with a **blend**
  control"*, plus `Filter 1/2 Type` fields, a `Blend` knob and a
  `Parallel/Serial` toggle — exactly the JSON's `filterData.value0/value1`,
  `filterBlend` and `filterSerialRouting`. Likewise `lfoData.value0/value1`
  are **LFO 1 and LFO 2** (the manual's "Tap LFO to cycle between the LFO 1
  and LFO 2 controls"), and a layer's `lfoFilterCutOff: {value0, value1}` is
  that LFO's depth *into each of the two filters* ("To Filter 1/2").
  Envelope stages carry only `value0`, consistent with there being one amp
  and one filter envelope. So MPC 3 gained a **dual filter and a second
  LFO**, which is a real model change — but nothing to do with articulations.
  (Articulations do exist in MPC 3, as drum rudiments/flams with up to four
  per pad selected by pad quadrant, which is what `quadrantEnabled` relates
  to — a separate feature.)
- Slice parameters went flat → nested `sliceInfo`, with
  `layerLoopModeOverridesSliceLoopMode` arbitrating between the layer's loop
  and the slice's.

**Genuinely extended** — no XML ancestor:
- **`oscillatorType` / `Mode` / `Params` / `SubTypeName` / `StartPhase` /
  `Decay`**: an MPC 3 layer can be a *synth oscillator* rather than a sample.
  Dormant in the local files (all 568 layer slots are `oscillatorType = 0`,
  sample mode) but structurally new.
- Per-layer randomisation (`offsetRandom`, `panRandom`, `pitchRandom`,
  `volumeRandom`), `keyTrackEnable`, `quadrantEnabled`, `playbackOffset`,
  slice increment/cycle/seed.

**Consequence for this implementation.** Translating to the XML tree is sound
for the *sample-playback subset*, which is all mpc2emu converts. Its ceiling is
now known rather than assumed. `_v0()` taking `value0` means we take **Filter 1
and LFO 1** — a defensible choice, since mpc2emu models one filter, rather than
the arbitrary pick it looked like before this correction. What is dropped:

- **Filter 2**, and with it `filterBlend` and `filterSerialRouting`. A program
  using both filters converts with only the first.
- **LFO 2** — and this one is cheap to fix, because `VoiceLayer` already has
  `lfo2_rate` / `lfo2_shape` / `lfo2_to_pitch` fields that the XML path fills
  from a second LFO block. Mapping `lfoData.value1` onto them is a small,
  well-founded improvement.
- **Oscillator layers** (they arrive as a layer with no sample) and the
  extended per-layer fields listed above.

Two more facts from the manual worth recording: a keygroup holds **up to eight
samples** (p. ~1915) — matching the 8 layer slots measured per keygroup, of
which the auto-sampler fills one — and a keygroup track holds **up to 128
keygroups**.

### Loops (implemented 2026-07-30, following ConvertWithMoss)

MPC 3 carries **two** loop descriptions plus a flag choosing between them,
where MPC 2.x had one implicit loop running to the Pad End:

- `layerLoopModeOverridesSliceLoopMode` true → the layer's `loopMode`,
  `loopStart`, `loopEnd`, `loopCrossfadeLength`
- otherwise → `sliceInfo`'s `LoopMode`, `LoopStart`, `End`,
  `LoopCrossfadeLength`
- a loop counts only when `mode > 0` **and** its end `> 0`
- `offset` shifts the play start on top of `sampleStart`

Taken from `MPCModernDetector.readJsonSampleZone()` and **assumed correct** —
none of the local files exercise it (all auto-sampler output, `loop: false`
throughout), so this is adopted on ConvertWithMoss's authority rather than
verified against hardware output.

MPC 2.x has no explicit loop END, so `_apply_slice` always looped to the slice
end. It now takes an optional `slice_loop_end` (0 = old behaviour, so the XML
path is untouched) fed by a new `SliceLoopEnd` tag that only the JSON converter
emits.

Verified on synthesised programs covering both tiers: layer-tier forward
(1000-6000), slice-tier forward (2000-5000), alternating (500-7000), no loop,
and the discriminating case — override flag OFF while layer loop data IS set,
where the slice tier must win and correctly yields no loop. The three real
files are byte-identical before and after the change; their 6/13/13 looped
samples come from the WAVs' own `smpl` chunks, which the auto-sampler writes
and the existing MPC rule already honoured.

**Still not implemented** (CWM does these): `direction` → reversed playback,
`SerialisableTrackData` / `SerialisableProjectData` payloads (they extract
`data.program` and `data.tracks[].program` filtered to `type == 1`; we reject
both), `samples[].metadata.tune`, and pitch-bend range.

### Full sweep of the official MPC v3.9 User Guide (2026-07-30)

Read the whole *MPC Standalone OS User Guide v3.9* (37 MB PDF → 21,651 lines
of `pdftotext -layout`) looking for anything implementable. It is the same
class of authority for MPC work that the EOS manual is for E4XT work, and it
corrected one thing I had already documented wrongly (see the `{value0,
value1}` = filter/LFO **slots** correction above).

**Confirmed structural facts** (previously inferred):

- A keygroup holds **up to eight samples** — matching the 8 layer slots
  measured per keygroup, of which the auto-sampler fills exactly one.
- A keygroup track holds **up to 128 keygroups**.
- **Oscillators are a per-layer Sample/OSC switch**: *"Drum and Keygroup
  tracks can now use oscillators as a sound generator per layer instead of
  samples"* — confirming the `oscillatorType` reading exactly.

**Envelopes are DAHDSR, not ADSR.** The controls are *Delay, Attack, Hold,
Decay, Sustain, Release*, and the JSON carries all of them plus `AttackCurve`,
`DecayCurve`, `ReleaseCurve`, `TimeScaling`, `tempoSync`, `Looped`, `OneShot`,
`VelocityToAttack`, `DecayStart` and a `Type`. There are also **four**
envelopes per keygroup — `ampEnvelope`, `filterEnvelope`, `pitchEnvelope`,
`auxEnvelope` — where mpc2emu models two.

*Implemented from this:* **AD-mode envelopes now import with sustain 0.** The
manual is explicit that in AD mode the level *"will gradually drop to zero"*
with no sustain segment, so reading `Sustain` regardless would import an AD
envelope as a full-level hold — the opposite of what it does. `AD` is a
per-envelope flag, so amp and filter are handled independently.

*Implemented from this:* **LFO 2 is mapped.** The manual confirms two LFOs
(*"Tap LFO to cycle between the LFO 1 and LFO 2 controls"*), and `VoiceLayer`
already had `lfo2_*` fields the XML path never filled. `lfoData.value1` now
becomes an `<LFO2>` block (routed to pitch, which is what `lfo2_*` models).
XML programs never contain one, so their behaviour is untouched.

**Worth implementing next, in rough value order:**

1. **Envelope Hold and Delay.** E4B envelopes are 6-stage, so the target can
   represent more than our 4-stage `Envelope` dataclass carries. Needs a model
   change, which is why it is not done here — but it is a real fidelity gain
   for any program that uses them, and the data is already parsed.
2. **Filter 2**, with `filterBlend` and `filterSerialRouting`. A program using
   both filters currently converts with only Filter 1.
3. **`pitchEnvelope`** — EOS has a routable aux envelope, so there is a
   plausible target.
4. **`direction`** → reversed playback (ConvertWithMoss does this).
5. **Track/Project payloads** — CWM extracts `data.program` and
   `data.tracks[].program` filtered to `type == 1`; we reject both, so a
   keygroup program living inside an MPC 3 track or project file is
   unreachable.
6. Envelope **curves** (`AttackCurve`/`DecayCurve`/`ReleaseCurve`, default
   0.375) and `tempoSync`/`TimeScaling`, which would change the seconds
   conversion when not `None`/0.5.

**Deliberately not pursued:** the filter-type enumeration. The manual defers
to *Appendix > Glossary > Filter*, whose layout does not extract cleanly from
the PDF, so whether MPC 3's `filterType` integers still match MPC 2's ordering
(which `_XPM_FILTER_TYPE` encodes) is **unverified**. It did not matter for
the local files — every filter is at maximum cutoff with zero resonance, i.e.
audibly bypassed either way — but it is the obvious thing to check before
trusting a converted program that actually uses a filter.
*(Substantially resolved the next day — see the crosscheck below.)*

The extracted text is kept out of the repo (it is a 37 MB copyrighted manual);
re-derive with `pdftotext -layout` from the vendor PDF if needed again.

### ConvertWithMoss crosscheck (2026-07-31) — RE checklist item E1

Read CWM `e8027b9d`'s `MPCModernDetector` / `MPCEnvelopesAndFilter` /
`MPCFilter` against `_mpc3_to_xml()` field by field, then tested every
divergence against the three real 3.9.0.31 files. Both sides read the same
JSON, so a divergence is a bug in one of them — the lever that worked on the
KRZ reader ([§KRZ](KRZ)-CWM). Full detail in
`docs/re_procedures/mpc3_xpm_params.md`.

**Agreements** (these stop being single-source assumptions): the filter
enumeration for 1–18 and 29; `{value0, value1}` as filter/LFO **slots**;
AD mode ⇒ sustain 0; and the two-tier loop scheme including the
`mode > 0 && end > 0` guard.

**The filter-enumeration question above is largely answered.** CWM applies
*one* table to MPC 2.x XML, MPC 3 JSON **and** its XPM writer, and it matches
`_XPM_FILTER_TYPE` on every index it defines. The glossary — unreadable as a
table, but readable as prose — lists the families in exactly that order
(low-pass, high-pass, band-pass, band-stop, band-boost, Model, Vocal, MPC3000
LPF) and confirms 1/2/6/8-pole variants exist, which is what puts the indices
where they are. Not a hardware sweep, but no longer a leap of faith.

**Two real losses on our side, both fixed here:**

1. **`transpose` was dropped.** Program-level `transpose` and
   `keygroup.transpose` are semitone offsets applying on top of every
   instrument's own tuning; we read neither, so a transposed program converted
   at concert pitch. Now folded into the instrument's `TuneCoarse`, with any
   fraction pushed into `TuneFine` as cents — the same place the XML path
   already sums instrument + layer tuning, and the same composition CWM uses.
2. **`samples[].metadata` was unread.** It carries the sample's recorded
   `rootNote` and a `tune` offset. The root is now the fallback when a layer's
   `rootNote` is the 0 "unset" sentinel (preferred over the WAV `smpl` unity
   note, since it is what the MPC itself displays), and `tune` is added to
   `TuneFine` as cents.

   **Mind the bases.** `samples[].metadata.rootNote` is **0-based** MIDI;
   `layersv[].rootNote` is **1-based**. Verified on 71/71 layers across all
   three files: the metadata root equals the note number in the sample's own
   filename, the layer root equals that number **+ 1**. `_mpc3_to_xml()`
   normalises everything to the 1-based `<RootNote>` convention, so the
   metadata fallback is written **+1**. This also settles checklist item A2
   without hardware — the file states the same fact twice, in two encodings.

Both are 0/default in every local file, so they are read-side only until a
non-default program turns up. Tested by mutating a real file: `transpose` +7 /
−5 / net +2 / +2.5 (fractional → 2 semitones + 50 cents), `rootNote` forced to
0 (falls back to the identical root), and `tune` 0.5 (→ +50 cents). Output on
the three unmodified files is **byte-identical** to before, the classic XML
path is unchanged across 60 real XML `.xpm` files, all 51 tests pass, and
`K2-01.xpm` still converts to the same 7.06 MB / 21-zone E4B.

**Three bugs found in CWM's MPC 3 JSON reader** while doing this crosscheck,
all in `format/akai/mpc/` at CWM `e8027b9d`. Kept here as format knowledge —
each one is a statement about the *format*, which is why it is worth having
even though passing them upstream is not a tracked action:

- **`layersv[].rootNote` is 1-based and CWM reads it raw.**
  `MPCModernDetector.readJsonSampleZone()` calls `setKeyRoot(rootNote)` with no
  adjustment, so every MPC 3 keygroup import lands **one semitone sharp**. The
  proof is inside the same method: `samples[].metadata.rootNote`, its fallback
  when `rootNote == 0`, is 0-based — so the two branches use two different
  bases. This is the same 71/71 evidence recorded above.
- **The global-envelope branch is dead code.**
  `MPCEnvelopesAndFilter(node, isGlobal=true)` looks for `ampEnvelopeGlobal` /
  `filterEnvelopeGlobal` / `pitchEnvelopeGlobal` **inside `synthSection`**, but
  in real files those flags are siblings of `synthSection` on the `keygroup`
  node. They therefore always read false, `globalEnvelopesAndFilter` is always
  empty, and a program using global envelopes silently imports the
  per-keygroup ones. No user-visible difference *today*, because that fallback
  happens to be the right answer while the flags are off — which is exactly
  what makes it worth writing down.
- **`MPCFilter` drops filter types 19–28.** `FILTER_TYPES` is populated for
  1–18 and 29 only, so Band-Boost (19–22), Model1–3 (23–25) and Vocal1–3
  (26–28) yield `type == null` and the filter is discarded outright. mpc2emu
  maps all of them (`_XPM_FILTER_TYPE`, `writers/e4b_writer.py`), including the
  hardware-RE'd band-boost = band-stop-with-inverted-gain result ([§BB](BB)).

The crosscheck also **agreed** on the substantive things, which is the more
important outcome: identical filter enumeration 1–18/29, identical
`{value0,value1}` slot reading, identical AD-mode ⇒ sustain-0 handling, and
the same two-tier loop scheme.

**Also fixed:** the `filter_type` comment in `models/common.py` described a
9-value enum (`0=off, 1=LP12, 2=LP24, 3=LP48, 4=HP12…`) that **nothing in the
codebase uses** — the operative table is the full MPC 0–29 enum in
`_XPM_FILTER_TYPE`. Behaviour was always correct; the docstring on the
canonical field that six parsers write into was not, and it briefly sent this
crosscheck down a false trail.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
