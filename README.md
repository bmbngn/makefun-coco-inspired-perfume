# Coco-inspired perfume — 20ml, 10% oils, 40 drops, wearable in 48 hours

[![make.fun · u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186](https://make.fun/badge/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186.svg)](https://make.fun/bounty/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186)
[![make.fun rank](https://make.fun/badge/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186/bmbngn/makefun-coco-inspired-perfume/rank.svg)](https://make.fun/bounty/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186)
[![make.fun reward](https://make.fun/badge/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186/bmbngn/makefun-coco-inspired-perfume/reward.svg)](https://make.fun/bounty/u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-the-coco-mademoiselle-copycat-perfume-c489a186)

A short DIY recipe for the make.fun **Coco Mademoiselle Copycat Perfume**
contest: an original inspired-by blend built only from the fragrance's
public notes — Sicilian orange and bergamot on top, May rose, jasmine
and lychee in the heart, patchouli, vetiver, vanilla and white musk at
the base.

## Run it

```sh
python3 main.py        # writes /output/entry.txt (796 characters)
```

## The blend

40 drops of oils (20 drops = 1.0 ml, so 2.0 ml) in 18.0 ml perfumer's
alcohol = 20.0 ml at 10% concentration. Oil shares: base 10 drops
(25%), heart 18 drops (45%), top 12 drops (30%) — heart-led, like the
reference's bright rose-jasmine character over a clean patchouli-musk
base. `main.py` audits every printed number in code before writing, so
the recipe text can never drift from the arithmetic.

Three ideas of its own: oils go in **base-first** (reverse pyramid) so
patchouli cannot bury the citrus opening; **lychee is the named bridge**
between heart and top; and **fresh orange peel rubbed round the bottle
neck** before the first spray renews the bright opening. Ordinary
ingredients only (craft-shop fragrance oils for lychee/vanilla/white
musk, common essential oils for the rest, FCF bergamot for sun safety),
household equipment, wearable in 48 hours and best after 7 days — no
long maceration.

## Verification

- Gate: UTF-8 text, 796 characters (limit 800), checked by an assert
  in `main.py` on every run — the program refuses to write an
  over-length entry.
- Arithmetic audit (also asserted in code, all numbers simultaneously
  true): base 2+3+2+3 = 10 drops, heart 8+6+4 = 18, top 6+6 = 12;
  10+18+12 = 40 drops; 40 drops at 20 drops/ml = 2.0 ml oils;
  2.0 + 18.0 = 20.0 ml; 2.0/20.0 = 10%; shares 10/40 = 25%,
  18/40 = 45%, 12/40 = 30%.
- Notes audit: all nine public notes (Sicilian orange, bergamot, May
  rose, jasmine, lychee, patchouli, vetiver, vanilla, white musk) are
  asserted present in the printed text, each in its described phase.
- Safety details in the recipe itself: FCF bergamot (no sun
  sensitivity), patch-test first, keep away from flame.
- Determinism: fixed text, no randomness or environment input; both
  grader runs write identical bytes.
