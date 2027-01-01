# Month-one map: three-lane blockout

A small, mirrored map for week 3, sized for 3v3. Build it from plain boxes first (Unreal's modeling tools or simple cube meshes) and only add art once rounds feel good.

![Top-down map layout](map-layout.svg)

Units: Unreal units (1 uu = 1 cm). The whole map fits in 6,000 x 4,200 uu (60 x 42 m). The two halves are exact mirror images, so neither side has an advantage.

The names are the ones from [game-design.md](game-design.md): Highline starts on the west side, Low Tide starts on the east side, the Volt sits in the middle, and the two places to plug it in are North Post and South Post. The teams swap sides at halftime.

**Version 3, January 1, 2027.** Version 2 added cover so players can't shoot from one spawn to the other. This version raises the tall cover from 200 to 300 uu, so a jumping player can't see over it, and adds low crates at both posts and at the north and south ends of the courtyard. The lanes, rooms and spawns haven't moved.

## Areas and sizes

| Area | Size (uu) | Purpose |
| --- | --- | --- |
| Spawns | 800 x 1,400 each | Safe start; exits to all three lanes |
| North lane | 500 wide, 5,200 long | Rifle duels up to 32 m, through a 300-wide gate on each side |
| North room | 1,000 x 700 | Midpoint of the north lane, with one tall wall in the middle and two low crates by North Post |
| Mid lane | 500 wide, 1,400 long each side | Fastest path to the center, one low crate each side |
| Mid courtyard | 1,200 x 1,300 | Main fight; a tall screen on each side of the center and a low crate at the north and south ends |
| Connectors | 300 wide | Let players rotate between north, mid and south through the courtyard |
| South lane | 600 wide, 5,200 long | Close-range fights around two staggered pillars on each side, with a low crate by South Post |

## Heights

| Piece | Height (uu) | Why |
| --- | --- | --- |
| Outer and lane walls, north gates | 400 | Players can't jump over |
| Tall cover | 300 | Hides a standing player (180 in Lyra), and stops a jump of up to 128 from seeing over it |
| Low cover | 140 | Hides a crouching player (130 in Lyra). A standing player's eyes are at 170, so they can shoot over it |

## Exact positions

The center of the map is X 0, Y 0. Highline starts on the minus X side, north is minus Y, and the floor's top is at Z 0. Scale is for Unreal's basic cube, which is 100 uu on each side. For Low Tide's copy, change only X to the value in the last column.

### Floor and walls

The floor is at 0, 0, -10 with scale 60, 42, 0.2. Every wall below has Z 200 and scale Z 4.

| Piece | X | Y | Scale X | Scale Y | Low Tide copy |
| --- | --- | --- | --- | --- | --- |
| Wall_North | 0 | -1950 | 60 | 3 | none |
| Wall_South | 0 | 1950 | 60 | 3 | none |
| Wall_NorthLip | -1750 | -1750 | 25 | 1 | X 1750 |
| Wall_WestTop | -2800 | -1200 | 4 | 10 | X 2800 |
| Wall_WestMid | -2900 | 0 | 2 | 14 | X 2900 |
| Wall_WestBottom | -2800 | 1250 | 4 | 11 | X 2800 |
| Fill_North1 | -1350 | -950 | 17 | 5 | X 1350 |
| Fill_North2 | -1300 | -475 | 14 | 4.5 | X 1300 |
| Fill_North3 | -375 | -875 | 4.5 | 4.5 | X 375 |
| Fill_South1 | -1400 | 950 | 16 | 5 | X 1400 |
| Fill_South2 | -1300 | 475 | 14 | 4.5 | X 1300 |
| Fill_South3 | -375 | 925 | 4.5 | 5.5 | X 375 |

### Cover

| Piece | X | Y | Z | Scale X | Scale Y | Scale Z | Low Tide copy |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Mid_BlockNorth | -280 | -280 | 150 | 2 | 2 | 3 | X 280 |
| Mid_BlockSouth | -280 | 280 | 150 | 2 | 2 | 3 | X 280 |
| Mid_Screen | -280 | 0 | 150 | 2 | 3.6 | 3 | X 280 |
| Mid_Crate | -1500 | 0 | 70 | 2 | 2 | 1.4 | X 1500 |
| Mid_CrateNorth | 0 | -460 | 70 | 1.6 | 1 | 1.4 | none |
| Mid_CrateSouth | 0 | 460 | 70 | 1.6 | 1 | 1.4 | none |
| North_GateTop | -1450 | -1650 | 200 | 1 | 1 | 4 | X 1450 |
| North_GateBottom | -1450 | -1250 | 200 | 1 | 1 | 4 | X 1450 |
| North_Wall | 0 | -1450 | 150 | 4 | 3.4 | 3 | none |
| North_SocketCrate | -400 | -1700 | 70 | 1 | 2 | 1.4 | X 400 |
| South_Pillar | -1200 | 1375 | 150 | 2 | 3.5 | 3 | X 1200 |
| South_Pillar2 | -600 | 1625 | 150 | 2 | 3.5 | 3 | X 600 |
| South_Crate | 0 | 1550 | 70 | 3 | 1 | 1.4 | none |

That makes 45 boxes in all. `North_SocketCrate` keeps the name it had before the posts were named, so it matches the build script.

A player is 80 uu wide. The openings to the Volt, beside the courtyard crates, are 104 uu, and every other gap a player walks through is at least 150.

### Player starts

Four Lyra Player Starts for each team, at Z 100. Highline faces yaw 0 and Low Tide faces yaw 180.

| Start | X | Y | Low Tide copy |
| --- | --- | --- | --- |
| 1 | -2700 | -400 | X 2700 |
| 2 | -2700 | -130 | X 2700 |
| 3 | -2700 | 130 | X 2700 |
| 4 | -2700 | 400 | X 2700 |

## Timing targets

At the rifle run speed of 550 uu/s from the gun sheet, along the shortest path around the cover:

| From the nearest spawn door to | Distance | Time |
| --- | --- | --- |
| North gate | 1,350 uu | 2.5 s |
| Courtyard entrance | 1,400 uu | 2.6 s |
| First south pillar | 1,550 uu | 2.8 s |
| North room | 2,300 uu | 4.2 s |
| The Volt, in the center of the courtyard | 2,350 uu | 4.3 s |
| North Post | 2,850 uu | 5.2 s |
| South Post | 2,950 uu | 5.4 s |

If both teams run straight at each other, the earliest they can see each other is:

| Lane | Time | Distance apart |
| --- | --- | --- |
| North | 2.8 s | 32 m |
| Mid | 3.0 s | 11 m |
| South | 3.5 s | 20 m |

Both teams reach every area at the same time, because the map is mirrored. These numbers come from a scale model of the layout. Nobody has measured them in Unreal yet.

If first contact happens before players are ready, stretch the mid lane. If rounds feel empty, shrink the outer lanes.

Three limits to keep when you move cover:

- Don't open the north gates past 340 uu. The wall behind them is 340 deep, so a wider gate brings the full-length shot back.
- Keep the two south pillars on each side overlapping by at least 100 uu.
- Keep the courtyard crates between Y 460 and Y 500, north and south. At 560 they block the connectors.

## Building it in Lyra (week 3)

1. Make a new level and add the Lyra Player Starts above. Lyra needs its own kind, not Unreal's normal Player Start.
2. Place the floor and walls with the positions above. Keep the grid snap at 50 uu for anything you drag.
3. Add the cover blocks.
4. Create a new Lyra experience that loads this map with only your KR-1 rifle.
5. Play it with two players and the network emulation turned on, then adjust.
