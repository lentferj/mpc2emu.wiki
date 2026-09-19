# §AKAIVELZONE — overlapping velocity zones LAYER on the S3000XL (2026-08-17)


**Confirmed by ear on the machine: velocity zones inside one keygroup are not
exclusive.** Where two zones' ranges overlap, both sound.

The case that raised it was a converted K2000 program whose three voices are
authored to overlap:

```
zone1  vel  0-63    CYMB.STICK 1
zone2  vel 64-127   CYMB.STICK 2
zone3  vel 96-127   CYMB.STICK M     <- entirely inside zone 2's range
```

That overlap is **in the source** — the K2000 bank layers voices 2 and 3 above
velocity 96 deliberately — and our writer reproduces it as three zones in one
keygroup. The open question was whether the AKAI honours it or picks the first
matching zone, because if it picked one we would be silently dropping a layer:
every sample present, nothing dangling, no error anywhere, just a thinner sound
than the source. Same shape as the `-L`/`-R` defect in [§AKAISTEREO](AKAISTEREO).

It honours it. **So mapping overlapping source voices onto velocity zones within
a keygroup is correct**, and no separate-keygroup workaround is needed for the
overlapping case. The `>4 layers` spill into additional keygroups stays right
for its own reason — a keygroup holds only four zones.

Worth recording as a positive result rather than left as an assumption: the
behaviour was never verified before, and "the zones are all present in the file"
would not have detected the alternative.

### Incidental, from the same program: a keygroup count is not a layer count

The program is named `3-VEL...` and the panel shows **1 keygroup**, which reads
as wrong until you look at the zone page. Three velocity layers live *inside*
one keygroup, four to a keygroup. `KEYGROUPS: 1` is the correct display for a
three-way velocity split.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
