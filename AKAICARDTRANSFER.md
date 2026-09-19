# §AKAICARDTRANSFER — an AKAI append wrote source rates instead of resampled ones, off the media path not the converter (2026-08-30)


Full writeup in `TODO.md` under the same tag; this entry exists so the
citation resolves and to record the diagnostic method, since it is reusable.

Two AKAI volumes (`MX1 E4XT V2`, `MX2 KRZ V2`) played mistuned on the card —
up to 655 cents on the KRZ-sourced one, 0-4 cents (masked) on the E4B-sourced
one, same mechanism, different exposure depending on how far the source rate
sat from an AKAI-legal one. Isolated by reading the actual bytes at every
stage rather than trusting logs: `convert.py`'s own build output on disk
(`out_MXKRtoAKAI_v2/*.S3`, `out_MXE4toAKAI_v2/EMU_BANK.hda`) was confirmed
byte-correct (SSRATE + byte 0x01 both right) by two independent reads; the
verbatim block-copy function that writes an image (`append_akai_volumes`,
`writers/akai_s3000_image.py`) was read line by line and confirmed incapable
of touching a header byte. So the corruption was neither the converter nor
the final image-write step — it happened in whatever process moved bytes
between them, run earlier in the session and not recoverable. Fixed by
re-transferring from the already-verified-correct build output via a single
`append_akai_volumes()` call and confirming the result byte-for-byte and,
separately, on the actual hardware (see TODO.md's HW-CONFIRMED entries).

**The method, not just the result:** when a build step's own output and a
later step's own logic are BOTH independently verified correct, the defect
must be off that path entirely — worth checking both ends before assuming
either one lied.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
