# §AKAIUNKNOWNDUP — the undecodable-record diagnostic multiplied across reads (2026-08-18, FIXED)


`_unknown_records` is module-level and, until tonight, only the **floppy** path
cleared it. Every hard-disk read therefore re-reported everything the previous
reads had found: sweeping N images printed each finding N, N-1, N-2 … times.

```
before   read #1 of one image -> 9 lines   #2 -> 18   #3 -> 27
after    read #1 -> 9          #2 -> 9     #3 -> 9
```

**The cost was not the noise, it was a number.** A corpus sweep counted those
lines and derived "4267 skipped records across six discs, a 36.5% loss rate",
which sent an investigation after a reader fault that does not exist — three
separate probes, one of which also mistook 3707 empty directory slots for
dropped content because an all-zero name decodes as `'000000000000'` in the AKAI
charset. **A duplicated diagnostic is worse than a missing one: it is
quantitatively believable.**

### What the corpus actually shows, once counted correctly

```
disc 1   read 2458   skipped    9  ( 0.4%)   1350B x4, 2550B x3, 3150B x2
disc 2   read 1936   skipped  100  ( 4.9%)   162B x100
disc 3   read  522   skipped    2  ( 0.4%)
disc 4   read  580   skipped 4155  (87.8%)   249982B x57, 543402B x50, ...
disc 5   read  519   skipped    1  ( 0.2%)
disc 6   read 1396   skipped    0  ( 0.0%)
```

**It is not a 36% loss spread over the corpus — it is one disc in six that we
largely cannot read**, plus a small tail elsewhere. That is a completely
different problem from the one the bad number described, and a far more
tractable one: a single disc to study rather than a systemic reader fault.

* **disc 4** — 87.8% undecodable, and the sizes are *sample-sized* (250 KB,
  543 KB). Something about that disc's authoring is not handled at all.
* **disc 2** — 100 records of exactly **162 bytes**, which is the `DRUM INPUTS.D`
  size. On that disc the aux files carry type `0x00` where elsewhere they carry
  `0x64`.
* **disc 1** — 9 records at 1350 / 2550 / 3150 bytes, all multiples of **150**,
  which is the S1000 program block size rather than the S3000's 192.

The existing decision not to *decode* unknown records stands and is well argued
where it sits: reading a record of unknown layout is how a parser invents data.
This section only corrects what is being counted.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
