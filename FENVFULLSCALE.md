# §FENVFULLSCALE — two values for one quantity, 41% apart (2026-08-22)


Wiring the KRZ depth surfaced a conflict that predates it. The model carries
**two constants for the same physical quantity** — how many cents a full
FilterEnv→Filter-Freq cord is worth on the E4XT:

    FILTER_ENV_FULL_CENTS  = 4383 ct = 3.65 oct   MOD_DEPTH_CAL, 2026-06-12,
                                                  "four independent cords agree"
    E4B_FENV_OCT_PER_UNIT  -> 6168 ct = 5.14 oct  eosed §46, 12 levels,
                                                  132 captures, median resid 7.4%

They are 41% apart, and **they are on opposite sides of the pipeline**:

- `FILTER_ENV_FULL_CENTS` is the **input** path — `cents_to_filter_env_amount`,
  used by `sfz_parser` for `fileg_depth` and `sf2_parser` for
  `modEnvToFilterFc`.
- `E4B_FENV_OCT_PER_UNIT` is the **output** path — `AKAI_ENV2_DEPTH_MAX` and now
  `KRZ_FENV_FULL_CENTS`.

So the errors **compose rather than cancel**: an SFZ asking for 4383 cents of
filter envelope becomes amount 1.0, and the AKAI or KRZ writer then delivers
6168 — 1.41× what the source asked for. E4B→anything is unaffected, because the
E4B parser reads the cord amount directly and neither constant enters.

**Which is right is not ours to decide alone.** §46 is denser, more recent, and
specifically about the filter envelope; MOD_DEPTH_CAL measured four cords and
may have used a source whose "full unit" is not the envelope's level 100%, in
which case both readings are correct about different things and only the name
`FILTER_ENV_FULL_CENTS` is wrong. **For eosed:** does §46 supersede MOD_DEPTH_CAL
for the FilterEnv→Filter-Freq cord specifically, or do they measure different
paths?

Deliberately **not** changed here: it would move sfz/sf2 input depths by 41% on
the strength of a question nobody has answered yet, and it is a separate claim
from the one k2kremote delivered.

---

*Generated from `docs/RESOLUTION_NOTES.md`. Edits belong in that file, not here.*
