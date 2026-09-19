# §KRZKEYMAP — per-entry sample assignment: the entry index is off by 12 (FIXED 2026-08-02)


A keymap with distinct samples on adjacent keys played only the **first**,
key-tracked. The cause: **the K2000 sounds keymap entry `i` at key `i + 12`**,
and mpc2emu wrote each zone into `entry[key]`. The keys actually played
therefore read entries 12 below the ones we filled — whatever the surrounding
fill had put there, almost always the first sample.

### Evidence

A commercial bank whose entries 0..47 reference an absent ROM sample and whose
real samples begin at entry 48 is silent below key 60, sounds from key 60 up,
and its run boundary at entry 52 lands on key 64.

A four-tone test bank (mono, 440/550/660/880, one per key on 48..51) written
the old way measured **440/466/494/524** — indistinguishable from the
single-sample control, because that is what it was. Written as
`entry[key - 12]` the same bank measures **440/550/660/880** while the control
is unchanged.

### Consequences

- **Every multisample KRZ bank produced before this fix is wrong on hardware**
  and must be regenerated; the file looks correct and re-reads correctly,
  because the reader carried the matching offset. See the README.
- With `basePitch = 0` the 128 entries cover keys **12..139**, so keys 0..11
  cannot be addressed and a zone asked for from key 0 starts at 12.
- This settles the entry-index base question open since the ConvertWithMoss
  crosscheck: their `12 + ...` form is right. The earlier corpus-only reading
  (root-inside-zone, 39.6% vs 26.4%) picked the other one — that margin was
  never strong enough to decide it either way.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
