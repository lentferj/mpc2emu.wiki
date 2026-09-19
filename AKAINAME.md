# §AKAINAME — one sample, one name, and the cached directory that hid it (2026-08-16)


**The defect.** `build_akai_volume` sanitised the AKAI *directory entry* with
`safe_filename`, a HOST filesystem helper. It turned `#` into `_`; `_` is absent
from the AKAI charset (`0123456789 A-Z#+-.`) so the encoder wrote a **space**.
One sample, two names: header `5BSHRDF#1`, directory `5BSHRDF 1`.

**Why every check passed anyway.** Zones reference the HEADER form, so a
disc-side audit resolved 100% and a zone-by-zone diff against RAM came back
70/70 identical. Neither asks whether the named samples are **resident**. A
volume can have every zone byte-identical and still be silent.

**What it cost on hardware.** `ALL PROGS+SAMPLES` resolves references by the
**directory** name; `ENTIRE VOLUME` loads every file and takes the resident name
from the **header**. Under the first, 15 samples never loaded and every sharp in
the volume was silent — reported by ear, then wrongly retracted on the strength
of the passing checks.

**Fixed** by writing the AKAI name into both fields. `.` needs no escaping either
(the reader derives the extension from the file-TYPE byte, never by splitting the
string) — an interim `.`→`-` attempt simply moved the defect, 15 sharps becoming
9 dots.

**Confirmed on hardware 2026-08-16:** directory re-read shows 15 entries
containing `#`; after `ALL PROGS+SAMPLES`, 6 programs and **30 samples resident,
15 containing `#`**, with one dangling reference belonging to `clear_memory`'s own
`TEST PROGRAM`. **`#` in a directory entry loads** — charset index 37, previously
inferred and now demonstrated.

### The cached directory, which nearly produced the opposite conclusion

A card swapped while the sampler is POWERED leaves a stale directory in place:

```
select_volume(0) alone            30 samples,  0 containing '#'   <- the OLD card
select_drive(0) then volume(0)    30 samples, 15 containing '#'   <- the card in the drive
```

`select_drive` forces a re-read; `select_volume` does not. Reading the machine
after a swap without forcing the re-read describes the previous card, and
everything downstream — browsers, loads, our own audits — inherits that.

This produced a reading that looked exactly like *"the loader rejects `#`, the fix
is wrong"*, on the strength of which a correct writer would have been rewritten.
What stopped it was refusing to conclude from a machine state whose provenance had
not been established, and s3ked reading their own data rather than sending the
verdict line their script had printed.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
