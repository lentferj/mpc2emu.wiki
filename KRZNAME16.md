# §KRZNAME16 — a full-length KRZ name picked up the bytes after it (2026-08-09)


**Status: fixed.** `parsers/krz_parser.py` capped at `MAX_NAME`.

A KRZ object name is at most 16 characters and NUL-terminated. A name that
fills the field **exactly** has no room for its terminator, so
`split(b'\x00')[0]` returned everything up to `ofs` — which is padded and
rounded up — and the reader appended whatever followed.

Found in two real banks: `ofs = 20`, name field `b'General MIDI kit\x9d\xdb'`.
Sixteen real characters, then two bytes that belong to the block, not the name.

Why it matters beyond tidiness: those two bytes were **counted as evidence of
a character set**, here and independently in VinSamLib's corpus (it reported
0x9D and 0xDB six times each — the same artefact at a different corpus size).
A reader bug produced data that looked like a format finding, and the finding
would have justified changing the writer.

The general lesson, which is the one worth keeping: **a byte that appears only
at the very end of a maximum-length field is a parsing artefact until proven
otherwise.** Check the field's own length limit before concluding anything
about its contents.

Regression test in `tests/test_krz_roundtrip.py`, confirmed to fail with the
cap reverted (it returns `'General MIDI kit\x9dÛ'`).

---

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
