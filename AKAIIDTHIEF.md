# §AKAIIDTHIEF — a sidecar file stole the SCSI id and the image was never served (2026-08-18, FIXED — HARDWARE-CONFIRMED)


**Confirmed on the machine 2026-08-18 19:5x:** with the manifests moved out of the root, the S3000XL sees drive 7 and loads volume `CALNOISE`. The disc had existed and been byte-correct for nearly three hours before that; only the id was being taken from it.

**Symptom.** s3ked swept every SCSI id with the sampler and found `CALNOISE` and
`RATECAL` on none of them. Drive 7 returned HD4's twelve volumes on two reads and
errored on a third — an absent device, not a damaged disc.

**Everything we would normally check said the disc was fine.** `HD7.img` was on
the card, 67 108 864 bytes, md5 identical to the local build; `whichcard.py`
reported `id 7: HD7.img` and no collision; the volumes read back correctly
through our own parser. All true, and all irrelevant.

**Cause, from the ZuluSCSI log — the one artefact nobody had read:**

```
-- Opening 'HD7.ratecal.json' for id: 7
---- Configuring as disk drive drive
---- Drive geometry from image size: SectorsPerTrack=1 HeadsPerCylinder=2 total sectors 2
-- Ignoring /HD7.img, SCSI ID 7 is already in use!
```

ZuluSCSI claims an id from **any root file whose name starts `HD<n>` or `CD<n>`**
and does not check that it is an image. The 1245-byte manifest I had deliberately
placed *beside* the image — so that the disc's measured flatness would travel
with it — became a 1 kB disk at id 7, and the real image was refused.

**The manifest discipline defeated itself.** Putting the measurement beside the
artefact was right; putting it in the emulator's scan path was not, and nothing
about the naming looked dangerous. `HD7.manifest.json` had been on the card since
17:03, so the CALNOISE disc was never visible either — the first staging failed
silently too, and was not noticed because Jan happened to be on another volume
both times.

**Fix.** Manifests moved to `/manifests/` on the card; subdirectories are not
scanned, which is what makes that a fix rather than a rename.

**Guard.** `whichcard.py` now enumerates ids by the EMULATOR'S rule — glob
`[HC]D[0-9]*` and judge the extension afterwards — and reports a non-image file
as stealing that id. It previously globbed `CD*.iso`/`HD*.img` only, so the thief
was invisible to it *precisely because it was not an image*. That is the same
structural blindness as the `^CD[0-9]` grep that could not see `HD0.img` owning
id 0: **a check written in terms of what we expect to find cannot see the thing
that does not look like it.** Verified in both directions — it fires on a planted
`HD5.notes.txt` and clears when removed.

**The general lesson, which cost the most.** Three independent verifications
passed (file present, md5 identical, parser reads both volumes) and the disc
still did not exist as far as the sampler was concerned, because every one of
them verified OUR side of the interface. The emulator's log was the only artefact
that described the other side, and it says plainly, on every boot, which file
owns which id. **Read the log of the thing that actually serves the data.**

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
