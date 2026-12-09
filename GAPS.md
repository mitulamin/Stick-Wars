# Stick Wars: Open Questions

v2 answers the items in the first section. The questions under Still open are not settled by the concept. Where this build had to pick a number anyway, the bullet says what it uses. Those picks are also listed in [ASSUMPTIONS.md](ASSUMPTIONS.md). They are not a final ruling.

## Answered by the current concept

- Orange's name is Defender.
- Blue includes the caster, and it sets each affected fighter to 50% of that fighter's max HP. Below half is a heal. Above half is a loss.
- Black is invisible for 5 seconds on a 10 second cooldown. White's combo bonus stops rising at combo 20. Green, Orange, Blue, and Purple are active, with cooldowns of 6, 5, 15, and 10 seconds. Orange blocks for 2 seconds. Deadlock lasts 3 seconds. Red and White are passive.
- Stickmen have knees, elbows, and an idle combat stance.
- Health is shown on a bar above each fighter and in corner panels for each side.

## Still open

### Stats and levels

- What is the maximum of the HP stat? This build uses +2 HP per point, capped at 250 points (+500 HP), so a level 100 fighter who also takes the level HP bonus tops out at 1095.
- How do Strength points and Defence points convert into percentages? This build uses +1% damage per Strength point, capped at 200 points (+200%), and +0.25% damage reduction per Defence point, capped at 200 points (50%).
- Does level affect ranked? Ranked is described as skill over level, and it is not in this build.
- How is XP earned? This build gives the duel winner 25 + 10 × the opponent's level, and the loser 10, when the finishing scene ends. Practice gives none. Going from level L to L+1 costs 20 × L.

### Abilities and combat

- How much does Green heal, and for how long? This build regenerates 6 HP per second for 3 seconds. A teammate within 120 logical pixels would get the same rate. The amount does not scale with max HP.
- How does White's combo damage grow per hit? This build adds 6% per step through combo 20, then stays flat. Combo 1 is ×1. Combo 20 is ×2.14.
- What does "combo" mean exactly? This build counts strikes that dealt damage, with at most 1.2 seconds between them, and clears the count when that fighter takes damage.
- What is Red's damage curve? This build uses × (1 + 1.25 × (1 − current HP / max HP)). Full health is ×1. Near-zero health is ×2.25.
- Is Blue's 250 pixels a fixed logical size? This build treats 250 as units in the 1280×720 logical space, measured chest to chest.
- Does Deadlock stop attacks, or only movement? This build stops walking, jumping, dropping, and lunging for 3 seconds. Attacks and abilities still work. Gravity still applies. The concept gave no radius, so this build uses 180 logical pixels.
- Does Orange's 2 second block on a 5 second cooldown risk near-permanent invulnerability? This build keeps those exact times. Used on cooldown, the block is up for 2 seconds and down for 3.

### Matches, maps, and gear

- What are the revive-diamond rules, including what happens if the carrier dies? Revive diamonds are not in this build.
- What distance forces a 1v1 on Grass Plain? Grass Plain is not in this build.
- How does the finishing move work in team modes, when more than two fighters exist and only the last opposing player has fallen? This build is a duel, so every win plays the scene. The scene is not implemented for teams.
- How are weapons obtained? This build lets each fighter pick one of their style's three weapons before the match. Chests, the Dojo sword, and drops are not in this build.
- What is inside the Windows chests, and what happens to the Dojo sword if the carrier is hit or drops it? Both maps are deferred.
- How is ranked skill measured so that level does not decide it? Ranked is deferred.
