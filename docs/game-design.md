# Kojiko FPS: game design

Version 1, December 29, 2026. Two teams of three fight over one power cell. Plug it into a socket and keep it charging for 25 seconds, or wipe out the other team, and you win the round. First to 7 rounds wins the match, which takes about 15 minutes.

Every number here is a starting point to playtest. The KR-1 numbers come from [gun-stats.md](gun-stats.md), and the distances come from [map-layout.md](map-layout.md). "The Cell" is a working name.

## Core loop

1. **Buy:** spend your cash, or save it for a stronger round later.
2. **Take ground:** get to the lanes and angles you want before the Cell unlocks.
3. **Fight for the Cell:** take it from mid, choose a socket and defend it, or stop the other team from doing that.
4. **Get paid:** winning, losing and kills all pay, and what you earn decides your next buy.

The tension is the same in every round: careful aim beats spraying, and a bad buy now costs you a good one later.

## Match rules

| Rule | Value | Why |
| --- | --- | --- |
| Team size | 3v3 | Fits the 60 x 42 m map, and a test needs only six people. 1v1 and 2v2 work for early tests |
| Win the match | First to 7 rounds | A clear target, about 15 minutes away |
| Regular rounds | 12 at most, in two halves of 6 | Whoever leads after round 12 wins, even with fewer than 7 |
| Halftime | Swap spawns; cash, guns, vests and loss streaks reset | Both teams get a fresh start and a second pistol round |
| Tied after round 12 | Overtime: two rounds, one from each spawn | Leading after the two rounds wins |
| Still tied | One more pair, then the match is a draw | Keeps matches from running forever |
| Overtime cash | Everyone has 400 each round; nothing carries over | A full buy every round |
| Respawns | None during a round | Every life matters |
| Friendly fire | On, at half damage | Rewards care without ruining tests |
| Empty team | Forfeits after 60 seconds with nobody connected | Nobody is left waiting |

## Round flow

| Phase | Length | What happens |
| --- | --- | --- |
| Buy | 20 s | Players are locked in spawn with the buy menu open. Health and ammo refill |
| Live | 90 s | The barriers drop. The Cell unlocks 10 s in |
| Charging | 25 s | Replaces the live clock once the Cell is plugged in |
| Round end | 5 s | Shows the result and pays out cash |

### The Cell and the sockets

![Where the Cell and the two sockets go on the map](objective-layout.svg)

- **The Cell** starts in the center of the mid courtyard. Either team can take it, so there are no fixed attackers and defenders. That suits a mirrored map.
- **The north socket** is on the back wall of the north room, behind the middle wall. Holding it means long rifle fights.
- **The south socket** is on the outer wall of the south lane, between the pillars. Holding it means close fights.
- **Plugging in** takes 3 s of holding the use key next to a socket. The Cell is then stuck there for the round.
- **Pulling it out** takes 6 s, and only the other team can do it.
- Moving away or letting go of the key cancels either action, and no progress is saved.
- The carrier can shoot and run normally. If the carrier dies, the Cell drops where they fell, and either team can pick it up.
- Both teams hear the Cell unlock and hear it get plugged in. Pulling makes a sound that carries 20 m.

At the KR-1's run speed of 550 uu/s, the shortest runs around the cover look like this:

| Route | Distance | Time |
| --- | --- | --- |
| Spawn exit to the Cell | 2,350 uu | 4.3 s |
| Cell to the south socket | 1,850 uu | 3.4 s |
| Cell to the north socket | 1,950 uu | 3.5 s |
| One socket to the other, through mid | 3,800 uu | 6.9 s |

So a team at the wrong socket needs about 13 s to run over and pull the Cell. That leaves about 12 s of the charge to win the fight.

## How a round is won

Check these in order on the server. The first one that is true ends the round.

1. **The charge finishes:** the team that plugged in wins, even if they are all dead.
2. **The Cell is pulled out:** the team that pulled it wins.
3. **The other team is wiped out:** the surviving team wins. The exception is when the dead team's Cell is still charging: the survivors must pull it in time.
4. **The live clock hits zero with no Cell charging:** the team with more players alive wins. If that is even, nobody scores.

If the last players on both teams die at the same moment, nobody scores, unless the Cell is charging. Then the team that plugged it in wins.

A plug-in has to finish before the live clock runs out. A no-score round still counts toward the 12 rounds.

Rule 4 is there to stop stalling. The team that is behind on players has to go for the Cell, and an even count pays both teams the smallest amount.

## Buy economy

Cash is tracked per player, in steps of 10. You can only buy in the buy phase, and you can refund anything you bought in that same phase.

### Prices

| Item | Cost | What you get |
| --- | --- | --- |
| KP-1 pistol | Free | Everyone always has one |
| KS-1 SMG | 150 | Strong up close, and the budget choice |
| KR-1 rifle | 270 | The best all-round gun |
| Vest | 60 | Cuts body damage by 15% until you die |
| **Full buy** | **330** | KR-1 and vest |
| **Budget buy** | **210** | KS-1 and vest |

### Income

| Event | Cash |
| --- | --- |
| Start of each half | 100 |
| Win a round | 250 |
| Lose a round: 1st, 2nd, then 3rd or more in a row | 150, 190, 230 |
| No-score round | 150 to both teams, and loss streaks stay as they are |
| Kill with the KP-1, KS-1 or KR-1 | 30, 40 or 20 |
| Plug in the Cell | 20 to each player on the team, win or lose |
| Most you can hold | 750 |

- Winning a round resets your loss streak.
- Survivors keep their gun and vest. If you die, you lose both.
- You can carry one main gun plus the pistol. You can drop a gun for a teammate or pick up an enemy's.
- The pistol and SMG pay more per kill than the rifle, so a budget round can still turn things around.

### What this does to a losing team

This is one player who loses every round, gets no kills and always dies. It's the worst case.

| Round | If you save in round 2 | If you spend in round 2 |
| --- | --- | --- |
| 1 | 100: vest | 100: vest |
| 2 | 190: save it all | 190: KS-1 |
| 3 | 380: **full buy** | 230: KS-1 and vest |
| 4 | 280: KR-1, or KS-1 and vest | 250: KS-1 and vest |

Saving once gets you a full buy in round 3. Spending early keeps you armed every round, but a full buy stays out of reach until you save or win.

A winner who survives with one kill a round goes 100, 320, 320, 590. They have a KR-1 and vest from round 2, and money in the bank by round 4.

## The first three guns

Each gun has one job, and each has a weakness the others can use. Health is 100. Every gun does 0.8x damage to legs.

| Stat | KP-1 pistol | KS-1 SMG | KR-1 rifle |
| --- | --- | --- | --- |
| **Job** | Save rounds and finishing kills | Close range and moving fights | Aimed shots at any range |
| **Weakness** | Slow to kill, small magazine | Fades fast past 12 m | Poor on the move, costs the most |
| Cost | Free | 150 | 270 |
| Fire mode | One shot per click | Automatic | Automatic |
| Body damage | 27 | 22 | 30 |
| Head multiplier | 3.5x (94.5) | 3.0x (66) | 3.5x (105) |
| Fire rate | 300 rpm (0.20 s) | 750 rpm (0.08 s) | 600 rpm (0.10 s) |
| Magazine / reserve | 10 / 40 | 28 / 84 | 25 / 75 |
| Reload, rounds left / empty | 1.7 / 1.9 s | 2.0 / 2.3 s | 2.3 / 2.6 s |
| Equip time | 0.45 s | 0.60 s | 0.75 s |
| Full damage up to | 1,500 uu | 1,200 uu | 2,500 uu |
| Lowest damage | 70% from 3,500 uu | 60% from 3,000 uu | 80% from 5,000 uu |
| First shot, standing still | Perfect | 0.5 degrees | Perfect |
| Spread per shot / maximum | 0.4 / 2.5 degrees | 0.15 / 2.5 degrees | 0.3 / 3.0 degrees |
| Spread while moving | 1.8 degrees | 1.2 degrees | 2.5 degrees |
| Spread recovery | 0.30 s | 0.30 s | 0.35 s |
| Vertical recoil per shot | 0.5 degrees | 0.25 degrees | 0.4 degrees, shots 1 to 6 |
| Run speed | 600 uu/s | 580 uu/s | 550 uu/s |

One Unreal unit (uu) is 1 cm. Damage drops evenly between the two distances. Crouching cuts spread by 25%, and walking (300 uu/s) and crouching (200 uu/s) are the same speed for all three.

### Shots to kill

The time is from the first shot to the last, if every shot hits.

| Gun | Body, no vest | Body, with vest | Headshots |
| --- | --- | --- | --- |
| KP-1, close | 4 (0.60 s) | 5 (0.80 s) | 2, or 1 plus a body shot |
| KP-1, far | 6 (1.00 s) | 7 (1.20 s) | 2 |
| KS-1, close | 5 (0.32 s) | 6 (0.40 s) | 2 |
| KS-1, far | 8 (0.56 s) | 9 (0.64 s) | 3 |
| KR-1, close | 4 (0.30 s) | 4 (0.30 s) | **1** |
| KR-1, far | 5 (0.40 s) | 5 (0.40 s) | 2 |

- **The vest** covers the body only, not the head or legs. It costs the KP-1 and KS-1 one extra shot, and it doesn't slow the KR-1 down. That is a big part of what the rifle's price buys.
- **The KR-1 one-shot headshot** works out to about 31 m. The longest view in the north lane is about 32 m, so only the very longest shots need two.
- **Without a vest,** the KS-1 is almost as fast as the KR-1 up close, so a budget team can win the south lane.

## Building it in Lyra

[Month one](month-one-plan.pdf) stays as planned: one gun, two players and no economy. After that, each step below is playable before you start the next.

1. **Round loop:** buy, live and end phases, no respawns, and a win by wiping out the other team. Lyra's game phase system (`ULyraGamePhaseSubsystem`) is made for this. Copy the Elimination experience and take the auto-respawn ability, `GA_AutoRespawn`, out of its ability set.
2. **The Cell:** pick up, plug in, pull out and the four win checks. Lyra's Control mode is the closest sample to study.
3. **Cash and the buy menu:** the server holds each player's cash and checks every purchase.
4. **KP-1, KS-1 and the vest:** duplicate Lyra weapons the same way as the KR-1.
5. **Halves and overtime.**

As a rough guide, steps 1 and 2 are prototype work (months 1 to 3), and steps 3 to 5 belong in the first polished version (months 4 to 6).

The Lyra names come from [Epic's Tour of Lyra](https://dev.epicgames.com/documentation/unreal-engine/tour-of-lyra-in-unreal-engine) and the community notes on [ShooterCore](https://x157.github.io/UE5/LyraStarterGame/ShooterCore/) and [game phases](https://x157.github.io/UE5/LyraStarterGame/GamePhaseSubsystem). They can differ between Lyra versions.

## What to check in playtests

| Check | Healthy | If it's off |
| --- | --- | --- |
| Average live phase | 45 to 70 s | Move the Cell unlock time first |
| No-score rounds | Fewer than 1 in 10 | Unlock the Cell sooner |
| Rounds that end at the Cell | 30% to 60% | Change the 25 s charge |
| Round 1 winner also wins the half | Less than 70% | Raise the first loss payout |
| Rounds won by a team on budget buys | 25% to 35% | Change the KS-1 price or its kill reward |
| Which socket gets used | Neither above 65% | Move cover near the busy one |

## Left out of version 1

Grenades, character abilities, a sniper rifle, more maps and ranked play all wait until this loop is fun. The first thing to try adding is one smoke grenade for 30 cash.

## Choices to confirm

**Settled:** matches are 3v3, confirmed December 29, 2026.

- [ ] **Is the neutral Cell right,** or do you want set attackers and defenders? That would need a map that isn't mirrored.
- [ ] **What is the Cell called in your world?**
