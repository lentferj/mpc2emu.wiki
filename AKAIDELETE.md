# §AKAIDELETE — the delete-type enum, and why it must never be swept (2026-08-18)


Photographed from the DELETE page. **The type is a five-value enum:**

```
0  cursor item only
1  all programs only
2  all samples
3  ENTIRE VOLUME
4  OPERATING SYSTEM
```

**Value 4 deletes the operating system FILE on the selected medium** — not the
sampler's boot code.

**CORRECTED 2026-08-18, and the overstatement was mine.** I first wrote this as
"not the disc, not a volume — the machine's firmware", and s3ked carried it into
their TODO as erasing the firmware of an irreplaceable instrument. Jan queried
it and was right.

The evidence was already in our own code: `LOAD_TYPES[6] = "Operating System"`.
**An OS that can be LOADED FROM a medium is a file on that medium**, so the
symmetric delete removes that file. `bridge.py` has guarded load type 6 behind
an explicit flag all along for exactly that reason. The `BOOT SYSTEM#` volume's
nine directory entries contain no OS-typed file either, so the OS sits outside
the volume directory.

**A warning is a claim, and being cautious does not exempt it from having to be
true.** An overstated hazard spends the same credibility as an overstated
finding, and the next warning is read in its light. This is the purest instance
of that on this project: the measurement was right, the alarm was not, and the
alarm is what would have been remembered.

**The conclusion is unchanged at the corrected size.** Value 3, `ENTIRE
VOLUME`, destroys a volume outright, and value 4 can strip a boot medium's OS,
recoverable only if an OS file exists elsewhere. Neither is a power-cycle
recovery, and one of them is one integer from the other.

s3ked's untried next step for the remote delete hunt was *"byte[8]/byte[9] at
values other than 0 and 1"*. A five-value type field adjacent to a delete action
is exactly the shape that hunt expected to find, and **an unbounded sweep of it
reaches value 4.** Warned before they resumed; recorded here so the reason
survives the conversation.

This is §105's "a reachable page does not imply a reachable softkey" with much
sharper teeth: an inert-looking value is not merely inert. It is also the
strongest possible case for the asymmetry argument ([§KRZF3](KRZF3)-era): a moderate
convenience against an unrecoverable outcome is the wrong trade, and here the
unrecoverable outcome is one integer away from the useful one.

**Two structural results better than the enum itself.** `ENTIRE VOLUME` exists,
so the capability is real and only the remote route is missing — that reframes
the hunt from *does it exist* to *where is it*. And **the trigger is a separate
key**: type selection, then `GO` on F8, unlike the load and save registers where
the write IS the operation. If the remote form mirrors the panel there is an
arm-then-fire pair, and **the arming half is safe to hunt while the firing half
is not** — a way to make progress without ever writing a value that could act.

Page also confirms that
that its softkeys are `SAVE VOLS REN DEL SCSI FORM` with `GO` on F8 — **`FORM`
(format) on F6**, with the trigger a separate key.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
