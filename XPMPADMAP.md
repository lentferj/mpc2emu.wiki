# §XPMPADMAP — the pad→note map is authoritative (ANSWERED on hardware 2026-09-14)


**Found by VinSamLib 2026-09-14**, hitting our own warning on a file that plainly
contains the map it says the format does not have.

### ANSWERED: the map is authoritative

Jan played the converted bank on the E4XT and reported, before seeing any
prediction:

> *note 36 is off, pitch too low, note 37, too, note 39 plays on the emu,
> doesn't play on the source, note 40 seems to be right, same as note 38*

**Nineteen notes carry sound on one side or the other. Exactly one agrees — note
40 — and 40 is the single note where the two layouts coincide** (`map[5] = 40`,
and ours is `36 + 4 = 40`). One agreement out of nineteen, at precisely the
coincidence, is not something a listener manufactures.

**Note 39 sounds on our E4B and is silent on the MPC.** 39 is not among the
map's values; our consecutive 36..51 covers it. That is a spurious key, and it is
the cleanest single symptom.

### The direction question dissolves for playback

"Pad N sounds at note `map[N]`" and "incoming note `map[N]` fires pad N" make the
**identical prediction for every MIDI-driven test**, and both are satisfied. The
zone is `key = root = map[N]` for sample N — no inversion anywhere. The worry was
about applying it backwards, building sample `map[N]` at key N, and nothing here
invites that.

### And the instrument-order objection dissolves too

Kick → 37 is not GM **because this map is not describing sounds at all.** It is
the MPC factory default, stamped on every program regardless of content — which
is why it sits on `FX-Atmostpheres` and on a piano-chord bank alike. **It is
furniture, not a statement.** Holding that objection was right and its resolution
is that the premise behind it was wrong.

### The corpus numbers, split by `<Program type>` — and why two counts disagreed

VinSamLib could not reproduce the 8.3% and said consecutive-from-36 appears on no
Drum program at all. **Both counts are right about different populations.**
Jan's full backup, 6082 XPMs:

| type | programs | populated map | dominant |
|---|---|---|---|
| Drum | 757 | 757 | 692 factory, **63 consecutive-from-36**, 2 other |
| Keygroup | 4754 | 3390 | **3370 placeholder `[0,1,2,…,15]`**, 20 consecutive |
| MIDI / Plugin / CV / Clip | 484 | 484 | all placeholder |

The 63 are real Drum programs — but **all of them are from `Projects/`,
`MPC Bible`, and `Templates/`, i.e. Jan's own sessions and tutorial files. Not
one commercial expansion program carries it.** A corpus of expansions alone sees
zero, exactly as VinSamLib reports.

### The gating requirement, which their warning makes concrete

**`<Program type>` must gate the map.** 3,370 Keygroup programs carry the
placeholder `[0,1,2,…,15]`, and reading it would write zones at notes 0–15 —
catastrophic, and it would *look* like a populated map to any check that only
asks whether the field is present. **"Populated" and "meaningful" are different
questions**, and the placeholder is the case that separates them.

### The false claim, and how it got there

`parsers/xpm_parser._pad_note_map` said:

> **MPC 2.x XML does not store this.** All 11 520 `<PadNote>` elements across the
> 90 drum programs in the MPC One corpus carry a `number` attribute and an empty
> body.

The body **is** empty. The value is in a nested child:

```xml
<PadNote number="1">
  <Note>37</Note>
</PadNote>
```

`el.text` is the whitespace between the two tags. **A scan that looked at the
element body returned a clean zero, and the zero became a documented property of
the format** — which is precisely what stopped anyone looking, for as long as the
sentence stood.

### What is actually there

Measured across Jan's MPC One corpus, 6082 XPMs:

| | |
|---|---|
| drum programs | 757 |
| carrying a populated `<PadNote><Note>` map | **757 (100%)** |
| pads 1–12 == 36..47, i.e. what we assume | 63 (8.3%) |
| pads 1–12 something else | **694 (91.7%)** |

So the fallback the docstring described as "right for 24 programs, wrong for 31"
is right for 63 of 757.

### Why the behaviour was NOT changed

**The map's direction is not established.** `<PadNoteMap>` may be an OUTPUT map
(which note this pad sounds at) or an INPUT map (which incoming note fires this
pad). The two invert, and under the second reading our consecutive-from-36
layout is **already correct for playback**. Reading the child and using it blind
is a coin flip on 91.7% of drum programs.

### Evidence for the INPUT reading — suggestive, not measured

There are only **three** distinct pads-1..16 maps across all 757 programs (five
distinct full 128-pad maps):

```
  692 programs   [37, 36, 42, 82, 40, 38, 46, 44, 48, 47, 45, 43, 49, 55, 51, 53]
   63 programs   [36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51]
    2 programs   [35, 40, 44, 49, 36, 38, 42, 46, 39, 41, 43, 88, 45, 47, 48, 50]
```

The dominant map appears on drum kits **and** on `FX-Atmostpheres`, `FX-Bleeps
and Drones` and `FX-Melodic Chords and Hits` alike. **A map identical across kits
and FX banks is not describing the sounds.** Its pads 13–16 are 49/55/51/53 —
GM crash / splash / ride / ride-bell.

**Against a naive reading either way:** VinSamLib reports instruments in order
1=Kick, 2=Rim, 3=Snare, so if pad N holds instrument N the map sends Kick to 37
and Snare to 42, which is not GM; inverted, note 36 fires the Rim, which is not
GM either. **So the instrument-order assumption may be the wrong part**, and
neither direction should be adopted from the numbers alone.

### The test, which costs one note

Jan has an E4XT and an ISO carrying a converted kit. **Play C1.** If the KICK
speaks, the current layout is right and the map is an input remap. If the RIM
speaks, it is not.

VinSamLib's notes carry "2.x consecutive-from-36" as one of three drum-mapping
claims **no note has ever confirmed on hardware**. This settles that one.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
