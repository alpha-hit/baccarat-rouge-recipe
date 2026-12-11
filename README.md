# Baccarat Rouge 540 — The Home Recipe

[![make.fun · u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)
[![rank](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/alpha-hit/baccarat-rouge-recipe/rank.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)
[![reward](https://make.fun/badge/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670/alpha-hit/baccarat-rouge-recipe/reward.svg)](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670?utm_source=github&utm_medium=readme&utm_campaign=u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670)

A home perfume recipe recreating the Baccarat Rouge 540 profile — saffron
and jasmine up top, a warm mineral amber heart, cedarwood and fir balsam
underneath: airy, sweet, and built to last all day. A perfumer's bench
formula: exact drops and percentages for a 10 ml / 20% EDP, a reason for
every material, a two-stage maceration (fixative layer first, 14 + 14
days), a cost table ($0.43/ml vs ~$3.25/ml retail), and a skin-and-fabric
wear test with a pass bar. Entry for the make.fun bounty
[Baccarat Rouge 540: Write the Home Recipe](https://make.fun/bounty/u-goldbars-baccarat-rouge-540-write-the-home-recipe-a622d670).

## What the program does

`main.py` (stdlib-only, deterministic) prints the chosen recipe to stdout,
writes it byte-for-byte to `entry.txt`, then self-verifies: pinned line
count, word and character counts, a 40-drop concentrate guard, and a
read-back round-trip check of `entry.txt`.

## How to run

```sh
python3 main.py
```

## The recipe

```
Baccarat Rouge 540 -- The Home Recipe, v2: The Perfumer's Bench Formula (10 ml, 20% EDP)

THE PROFILE
Saffron and jasmine up top, hedione lift in the middle, a mineral-amber
heart of ambroxan, cedarwood and fir balsam underneath -- airy, sweet,
and still there at midnight.

THE FORMULA -- 10 ml at 20% concentrate (40 drops = 2.0 ml, rest alcohol)
Base -- the fixative layer:
- Ambroxan, 10% dilution -- 8 drops, 4.0% of bottle (0.4% pure): the
  ambergris-mineral glow; the soul of the scent, and the fixative that
  holds everything else down.
- Benzoin resinoid, 50% dilution -- 4 drops, 2.0%: warm vanilla-resin
  glue; rounds the ambroxan's sharp mineral edge.
- Cedarwood Virginia -- 5 drops, 2.5%: dry pencil-shavings wood; the
  backbone the amber sits on.
- Fir balsam absolute -- 4 drops, 2.0%: sweet pine-resin warmth; the
  part that smells like a forest floor in winter.
Heart:
- Hedione -- 6 drops, 3.0%: the airy lift; a jasmine-air molecule that
  makes the blend float instead of sitting heavy.
- Jasmine sambac absolute -- 4 drops, 2.0%: the indolic white-floral
  heart; real jasmine, not a synthetic guess.
- Ethyl maltol, 10% dilution -- 3 drops, 1.5%: spun-sugar sweetness;
  one drop too many and it turns to candy floss -- 3 is the ceiling.
Top:
- Saffron absolute, 10% dilution -- 6 drops, 3.0%: leathery, honeyed
  spice; the first thing you smell and the signature of the original.
Top up with perfumer's alcohol to 10 ml (8.0 ml).

THE METHOD -- TWO-STAGE MACERATION
1. Stage 1, the fixative layer: blend the four base materials in 4 ml
   of the alcohol. Cap, shake 30 seconds, and leave 14 days in a cool
   dark place, shaking once a week. The ambroxan-benzoin accord fuses
   first, so it anchors the blend instead of fighting it.
2. Stage 2: add the heart and top materials plus the remaining 4 ml of
   alcohol. Shake, and macerate 14 more days the same way.
3. Chill-filter through a coffee filter if cloudy, then bottle.
   Wearable in 48 hours at 80% -- but the saffron-ambergris accord only
   truly fuses at week three, and the full 28 days is the recipe.

THE COST
About $4.30 for the bottle -- $0.43/ml. Retail BR540 runs about
$3.25/ml, so the home bottle costs roughly one-eighth of the original.

THE TEST -- SKIN AND FABRIC
Spray once on the inside of your wrist and once on a cotton shirt.
Check at 1 hour (saffron should still be speaking), 4 hours (jasmine
and hedione should be carrying it) and 8 hours (only ambroxan, cedar
and benzoin should remain). Pass bar: still clearly present at 8 hours
on fabric, 6 on skin. If the saffron shouts at hour one, add one more
drop of ambroxan -- never more saffron. If it fades before hour six,
your Stage 1 was too short: give it another week.
```

## License

MIT — see [LICENSE](LICENSE).
