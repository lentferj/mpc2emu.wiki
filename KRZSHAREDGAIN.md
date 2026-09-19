# §KRZSHAREDGAIN — per-zone gain is averaged across presets into one per-sample byte (2026-09-01)


**Found while checking whether [§AKAILAYERGAP](AKAILAYERGAP)'s layer fusion loses the AKAI's per-keygroup level offset. It does not — this does.**

The K2000's `Soundfilehead.volumeAdjust` is **per sample**. Our `ZoneMapping.volume` is **per zone**. `write_krz` bridges the two by taking the **mean of every zone referencing a sample, across the whole bank rather than within a preset**. Its own comment justifies that as lossy-but-rare on the grounds that the common MPC case is one zone to one sample.

**That premise does not hold for AKAI banks.** Presets there routinely share samples at different levels, and on this disc it is not the rare case but the normal one. Measured on the reference preset, whose samples are also used by preset 5 and preset 4:

| sample | source asks | written | error |
|---|---|---|---|
| `sample A` | −12.115 dB | −6.461 dB | **+5.65 dB too loud** |
| `sample B` | −4.846 dB | −0.969 dB | **+3.88 dB too loud** |
| `sample C` | −12.115 dB | −4.038 dB | **+8.08 dB too loud** |

All three sit on **L2, the layer that survives the choke** — most of what a listener actually hears.

**The error has a direction, which makes it worse than noise.** Averaging a quiet zone with louder uses of the same sample always pulls it *up*, never down. So the intended balance between the reference preset's two layers is compressed and its deliberately-quiet layer comes out systematically too prominent — a patch-level change in character, not a per-sample inaccuracy.

**Layer fusion is explicitly not the cause**, and this was checked rather than assumed: `volume` is deliberately absent from `_VOICE_FIT_FIELDS`, so `_fuse_voices` concatenates zones rather than averaging them and every zone carries its own source value intact right up to this aggregation. The loss happens at the very last step.

**THE EXACT FIX EXISTS AND IS DOCUMENTED IN OUR OWN FORMAT NOTES — the writer simply never emits it.** k2kremote found it on the panel first (`EditKeyMap` on keymap 707 shows three key ranges matching the three fused zones exactly — 24-59 / 60-71 / 72-127 — each with its own sample **and its own `VolumeAdjust`, all three sitting at 0.0 dB**), and the manual describes it in terms that are a verbatim statement of this bug: *"adjust the volume of the notes in the current key range... so each key range plays at the same volume even if the samples were recorded at different volumes."*

`docs/KRZ_FORMAT.md` §3.2 already documents the keymap `method` word as a bitfield where each bit adds one per-entry field: `0x10` tuning i16, `0x08` tuning i8, **`0x04` volumeAdjust i8**, `0x02` sampleID i16, `0x01` subSample u8, with `entrySize` the sum of the selected widths. We write **`0x13`** (5 bytes). Adding per-entry volume is **`0x17`**, entry size **6**, the volume byte between the i16 tuning and the i16 sampleID. **And `krz_parser._decode_table` already decodes the full bitfield including `0x04`** — so this has always been a write-side-only gap. The doc says so in as many words: *"mpc2emu always writes 0x13; it does not read/write i8-tuning, per-entry-volume, or compacted keymaps."* The capability was known, written down, and unused.

**Why the keymap is the right home and the per-layer AMP `Adjust` is not.** `Adjust` carries one value for a whole layer, so it would relocate the averaging rather than remove it. The keymap's `VolumeAdjust` is per key range — a one-to-one structural match to the model's per-zone `volume` — and, decisively, **the keymap object is private to the preset that uses it**, so preset 5 and preset 4 cannot contaminate the reference preset's copy however the samples are shared. All three errors go to zero rather than being redistributed.

**Specified shape (k2kremote's, adopted):** leave the per-sample `volumeAdjust` at the bank-wide mean exactly as now, and write **`zone.volume − sample_gain_db[zone.sample_name]`** into the entry's volume byte. The two then sum to the right level for every zone, and the residual is **identically zero wherever a sample is not shared** — so every bank without this bug stays byte-identical and the HW-verified unity banks cannot regress. `_vol_adjust_byte` already does the signed-i8 encoding.

**One unknown left, and it is small:** the keymap field's step is assumed to be the sample field's 0.5 dB (the panel displays `0.0dB` in the same format, and a signed i8 at 0.5 dB gives ±64 dB, matching the sample editor's documented −64.0..+63.5). That is an inference, not a measurement, and wants one panel check before shipping.

**IMPLEMENTED 2026-09-01.** `_build_keymap_entries` takes a `zone_gain_db` map of `id(zone) -> dB needed on top of the per-sample mean`, and switches the keymap to `method 0x17` / 6-byte entries **only when at least one residual is non-zero**. `write_krz` computes those residuals beside the existing per-sample mean. Verified selective: v13 wrote `0x13` on all 15 keymaps; v14 writes `0x17` on the 8 that need it and `0x13` on the other 7, so **banks without this bug remain byte-identical and the HW-verified unity banks cannot regress.**

Two details that mattered in the implementation:
- The hole-filling pass reads a sample id at a fixed offset within each entry to decide whether a key is empty. That offset is **+2 in the 5-byte form and +3 in the 6-byte form** — getting it wrong would have read the tuning's low byte as half a sample id, made every entry look occupied, and silently disabled the delete-lockup guard. It now follows the layout.
- Clamped to **±127, not ±128**, per k2kremote's panel measurement of the rails (−63.5..+63.5 dB at 0.5 dB/step). `0x80` is the one value the machine cannot produce.

**Measured effect on the reference preset**, per-zone gain as round-tripped from the written file:

| sample | source | v13 wrote | v14 writes |
|---|---|---|---|
| `sample A` | −12.115 dB | −6.461 (**+5.65 too loud**) | **−12.00** |
| `sample B` | −4.846 dB | −0.969 (**+3.88 too loud**) | **−5.00** |
| `sample C` | −12.115 dB | −4.038 (**+8.08 too loud**) | **−12.00** |

The residual error is now just the field's own 0.5 dB quantisation (0.115 and 0.154 dB), against up to 8.08 dB before.

**HARDWARE-CONFIRMED 2026-09-01 (k2kremote), parameters and audio both.** v14 loaded into a verified-empty bank 800 alongside v13 at 702, so both versions were resident simultaneously and could be captured back to back — same chain, same knob, same minute, chain and gain cancelling exactly, with no reference design needed at all.

Parameters: the two fields sum to the source gain on every zone — `sample A` keymap −5.5 + sample −6.5 = −12.00 (source −12.115), `sample B` −4.0 + −1.0 = −5.00 (−4.846), `sample C` −8.0 + −4.0 = −12.00 (−12.115). Max error **0.154 dB** against a 0.5 dB field quantisation. Layer 1's keymap ranges all read 0.0 dB, consistent with the selective `0x17`/`0x13` split.

Audio, layer 2 isolated: **v13→v14 deltas of −5.55 / −4.02 / −8.07 dB at notes 48 / 63 / 80, against predicted −5.65 / −3.88 / −8.08. Max error 0.14 dB across all three zones.**

**And an anomaly that was tested rather than explained away.** The *whole-patch* deltas (−1.55 / −2.57 / −5.33) had the wrong ordering — the zone errors predict 80 > 48 > 63, but 80 > 63 > 48 was observed. Rather than rationalise it, k2kremote muted layer 1 (unchanged by this fix, therefore pure dilution) and re-measured; the ordering was restored exactly and the errors collapsed to ≤0.14 dB. The cause was layer 1's note-dependent share diluting the change unequally: at note 48 the whole-patch delta is only 27 % of the L2 change, against 66 % at notes 63 and 80.

**A correction in our favour, also from that run:** the Volume knob moved *before* the previous evening's captures, not after — program 702 reproduces them to +0.23 dB at v127 and +0.35 dB at v64, inside the 0.5 dB capture spread. So the earlier v13-era absolute levels remain valid and comparable.

**An incidental safety property worth recording**, given this project has been bitten by a destructive load once: for a **verified-empty** target bank the K2000 offers only `Append / Fill / Cancel` — `OvFill`, `Overwrt` and `Merge` are simply absent from the chooser. A load into an empty bank therefore cannot go destructively wrong even if soft-key disambiguation fails.

**A test was pinning the bug rather than the intent.** `test_sample_gain` asserted that two zones sharing a sample at −6 and −18 dB should both read back as their mean −12, with its own comment calling that "the averaging path". It now asserts both round-trip exactly. Worth noting as its own lesson: a test can encode a defect as expected behaviour and pass for years, and this one described what the code did rather than what the format allows.

**Superseded note, kept for the trace:** changing `KEYMAP_ENTRY_SIZE` from 5 to 6 touches `_build_keymap_entries`, the mandatory hole-filling pass (which copies whole entries by size — see the delete-lockup hazard), the shared-keymap dedup, and the golden tests. Well-defined, but wants doing carefully rather than quickly.

**Superseded fix direction, kept for the trace.** The K2000's AMP block `Adjust` is **per layer**, so per-layer gain is fully representable and the per-sample byte is simply the wrong and only place currently used. Carrying the key-span-weighted layer gain in `Adjust` and leaving only the within-layer residual to `volumeAdjust` would make the shared-sample case exact whenever a layer's zones agree on a level — the common shape. the reference preset is harder than that (its L2 zones are −12.115/−4.846/−12.115, not uniform), so some residual would remain, but the bulk would be carried correctly.

**Blocked on** deciding how to split gain between the two destinations, and on the Adjust knee bounding what it can absorb (linear 1:1 to +6, knee at +12, hard clamp from +24 — k2kremote, measured).

**And it contaminates [§KRZVELOFFSET](KRZVELOFFSET)**: a cross-machine *level* comparison would read this as part of the pivot-asymmetry residual, which is a second independent reason that run's number cannot be interpreted until both this and [§AKAIVELARCH](AKAIVELARCH) are settled.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
