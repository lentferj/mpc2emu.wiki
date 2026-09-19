# §AKAIAUXDEFAULT — `.X` and `.T` do not need decoding to be written correctly (2026-08-18)


[§AKAIAUX](AKAIAUX) has blocked type-0 volume support on *"deciding what to write into
`.X`/`.M3`/`.D`/`.T` — an aux file with invented contents is worse than an absent
one."* That framing assumed the choice was between decoding the formats and
inventing plausible values. **There is a third option, and the corpus supplies
it: reproduce what the machine itself writes.**

Measured across 45 specimens — the S3000XL's own saves (`VOLUME 001`,
`XCROSS 1`, `XCROSS 2`) plus six factory discs:

```
.T   160 bytes    45 specimens, ONE distinct content     -> a format CONSTANT
.X  7312 bytes    45 specimens, 9 distinct contents      -> varies with content
                  but the machine's own default (md5 dc6a0c4d) appears in
                  exactly the three machine-written volumes and nowhere else
.D   162 bytes    78 specimens, 2 distinct               -> already decoded
.M3 4096 bytes     3 specimens, 2 distinct               -> already decoded
```

**`.T` is invariant.** Every take-list file on every disc examined — the
machine's and the factory's — is byte-identical, 160 bytes with 34 non-zero. So
writing a correct one requires no understanding of it at all, only reproduction.
That is not a decode, and it should not be recorded as one; it is the weaker and
sufficient claim that the file does not vary.

**`.X` varies, but the right value for a volume WE create is not in question.**
A converted volume has no effects assigned, so the machine's own power-on default
is exactly right — and we have it, from three independently saved volumes that
agree.

### Why this is a real unblock rather than a shortcut

The objection [§AKAIAUX](AKAIAUX) raised was against *invented* contents, and it was
correct. Reproducing bytes the instrument itself wrote is the opposite of
invention: it is the same standard as the golden `akaiutil` hashes, or as
copying an existing volume, which we already round-trip byte-identically.

**What it does not buy:** any ability to write a *meaningful* effects file, or a
take list that reflects real takes. A user who wants effects still has to set
them on the machine. The claim is only that a volume we create will carry the
four files a type-0 save carries, with the contents the machine would have put
there itself, instead of lacking them.

### Implementation note, before anyone builds it

The blobs are ~7.5 KB together. They are machine-default configuration from
Jan's own instrument, not third-party library content, so embedding them is a
licensing non-issue — but they should be embedded with their provenance recorded
next to them (which machine, which OS version, extracted when and from which
volumes), because a default that silently belongs to one OS release is exactly
the kind of thing that ages badly and cannot be diagnosed later.

**Still genuinely undecoded:** what the fields inside `.X` and `.T` MEAN. This
section deliberately does not claim otherwise. `.X`'s nine distinct contents
across the corpus are the material for that decode whenever someone wants it,
and they are a far better starting point than the two identical specimens we had
this morning.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
