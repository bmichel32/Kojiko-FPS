# Starting gun: KR-1 rifle

These are starting numbers for your first gun in week 2. They aim for a tactical feel: quick kills, rewarding the first accurate shot, punishing spraying while moving. Change them freely once you play.

Units: Unreal units (1 uu = 1 cm). Health is 100 with no armor in month one.

## Damage

| Stat | Value | Why |
| --- | --- | --- |
| Body damage | 30 | 4 body shots to kill |
| Head multiplier | 3.5x (105) | 1 headshot kills, which rewards aim |
| Leg multiplier | 0.8x (24) | 5 leg shots to kill |
| Full damage range | 0 to 2,500 uu (25 m) | Covers most fights on the month-one map |
| Between 2,500 and 5,000 uu | Drops evenly from 100% to 80% | Smooth falloff, no sudden jumps |
| Damage past 5,000 uu | 80% (24 body, 84 head) | Long shots take 5 body hits, and a headshot no longer kills alone |

## Fire rate and ammo

| Stat | Value | Why |
| --- | --- | --- |
| Fire rate | 600 rounds per minute (0.10 s between shots) | Body-shot kill in 0.30 s |
| Magazine | 25 | About 6 kills' worth of body shots if accurate |
| Reserve ammo | 75 | Three reloads per life |
| Reload (rounds left) | 2.3 s | |
| Reload (empty) | 2.6 s | Small penalty for emptying the mag |
| Equip time | 0.75 s | |

## Accuracy and recoil

| Stat | Value | Why |
| --- | --- | --- |
| First 3 shots, standing still | Perfectly accurate | Tactical shooters reward stopping before shooting |
| Spread added per shot | None for shots 1 to 3, 0.9 degrees on shot 4, then 0.3 more each shot | Short bursts stay tight, and spraying gets worse quickly |
| Maximum spread, standing | 3.0 degrees | The full width of the cone, so a shot lands up to 1.5 degrees off your aim |
| Spread recovery | 0.35 s after a short burst, 1.1 s after a full magazine | Encourages short bursts |
| Spread while moving | 5.0 degrees, up to 20 in a long spray | Running and gunning is weak |
| Accurate below | 140 uu/s | You have to nearly stop to shoot straight |
| Crouch bonus | 25% less spread | |
| Vertical recoil | 0.30, 0.36, 0.42, 0.46, 0.46, 0.40 degrees for shots 1 to 6 (2.4 in total) | A pattern players can learn to pull down |
| Horizontal recoil | Fixed pattern after shot 6, up to 0.30 a shot and 1.42 in total, always on the right side of your aim | The same every time, so a player can learn the whole spray |

Every shot of the pattern, called the Crook, is in `spray-patterns.csv`, along with the KS-1's and the KP-1's.

## Movement while holding the rifle

| Stat | Value |
| --- | --- |
| Run speed | 550 uu/s |
| Walk (quiet) speed | 300 uu/s |
| Crouch speed | 200 uu/s |

## Where to change these in Lyra

- Duplicate the rifle first, so Lyra's original stays as a reference. Its weapon instance is `B_WeaponInstance_Rifle` and its fire ability is `GA_Weapon_Fire_Rifle_Auto`, both in the ShooterCore plugin's content.
- Spread and accuracy live on the ranged weapon instance (Lyra drives spread with a "heat" value that rises per shot and cools down).
- Lyra's guns have no recoil of their own. You add it in the fire ability, which reads one row of the pattern per shot.
- Damage is set in a Gameplay Effect for each weapon. The pistol's is `GE_Damage_Pistol`; find the rifle's matching one and duplicate it.
- Fire rate is set on the fire ability or weapon instance; open the duplicated assets and search their Details panel for "rate" or "delay".

Asset names come from the community guide at https://x157.github.io/UE5/LyraStarterGame/Weapons and Epic's Lyra docs. Folder paths can differ between Lyra versions, so use the Content Browser search if a name doesn't show up where you expect.

## Week 2 tuning test

1. Two players in the editor (Play As Listen Server).
2. Check 4 body shots kill and 1 headshot kills, on both the host and the client.
3. Fire a full magazine at a wall from 1,000 uu and look at the spray pattern. It should climb for six shots, curl right and drop, then drift back to the line it climbed.
4. Turn on network emulation and repeat. Hits should still only count when the server agrees.

Tuning values are also in `gun-stats.csv` if you'd rather keep them in a spreadsheet. The other two guns' numbers are in `game-design.md`.
