# Month-one map: three-lane blockout

A small, mirrored map for week 3. Build it from plain boxes first (Unreal's modeling tools or simple cube meshes) and only add art once rounds feel good.

![Top-down map layout](map-layout.svg)

Units: Unreal units (1 uu = 1 cm). The whole map fits in 6,000 x 4,200 uu (60 x 42 m). Team A and Team B halves are exact mirror images, so neither side has an advantage.

## Areas and sizes

| Area | Size (uu) | Purpose |
| --- | --- | --- |
| Spawns | 800 x 1,400 each | Safe start; exits to all three lanes |
| North lane | 500 wide, 5,200 long | Long sightlines for rifle duels |
| North room | 1,000 x 700 | Midpoint of the north lane, with one low wall for cover |
| Mid lane | 500 wide, 1,400 long each side | Fastest path to the center, one low crate each side |
| Mid courtyard | 1,200 x 1,300 | Main fight; four full-cover blocks |
| Connectors | 300 wide | Let players rotate between north, mid and south through the courtyard |
| South lane | 600 wide, 5,200 long | Close-range fights around two pillars |

## Heights

| Piece | Height (uu) |
| --- | --- |
| Outer and lane walls | 400 (players can't jump over) |
| Full cover | 200 (hides a standing player) |
| Low cover | 100 (hides a crouching player) |

## Timing targets

At the rifle run speed of 550 uu/s from the gun sheet:

- Spawn exit to the mid courtyard: about 1,400 uu, roughly 2.5 seconds.
- Spawn to the north room: about 2,700 uu, roughly 5 seconds.
- Both teams reach every area at the same time, because the map is mirrored.

If first contact happens before players are ready, stretch the mid lane. If rounds feel empty, shrink the outer lanes.

## Building it in Lyra (week 3)

1. Make a new level and add a Player Start for each team in the spawns.
2. Block out the floor and walls with boxes at the sizes above. Keep the grid snap at 50 or 100 uu so sizes stay exact.
3. Add the cover blocks.
4. Create a new Lyra experience that loads this map with only your KR-1 rifle.
5. Play it with two players and the network emulation turned on, then adjust.
