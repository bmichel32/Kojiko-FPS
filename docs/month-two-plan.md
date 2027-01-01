# Kojiko FPS: month-two plan

Weeks 5 to 8 take the game from a listen server to a dedicated server on Edgegap, then add real rounds: buy time, a live round, a winner and a score. The game stays 3v3 for now, and a 5v5 mode comes later. Easy Anti-Cheat follows in month three, before anyone you don't know plays. Month two should cost $0 if you stay on Edgegap's free tier.

Checked against Edgegap's and Epic's own docs on December 28 and 29, 2026. Plan on 10 to 15 hours a week, and keep 2 or 3 of them for fixing whatever felt worst in the week 4 playtest.

The end goal is to release the game, called Voltcourt for now, on Steam. Nothing in this plan depends on that yet.

## Before week 5

- [ ] Finish month one: two people on two PCs have played a full round on a listen server.
- [ ] Make the Kojiko-FPS repo private before Lyra's files or any keys go in. It's public today, and it isn't confirmed that Epic's license allows posting Lyra publicly.
- [ ] Check your engine version. Edgegap's Lyra sample is built for Unreal 5.8 and tested on 5.8.4. On another version, the engine image has to match yours, and you'd be adapting the sample.
- [ ] Free up about 200 GB on an SSD. Epic's engine image alone is about 80 GB; the rest is an estimate for your project and builds.
- [ ] Check that Visual Studio is in place with Unreal's C++ tools. Packaging in week 4 already needs it, week 6 adds a C++ plugin, and month three needs more C++.

## Week 5: a dedicated server on your own PC

Epic's docs ask for a source build of the engine to make a dedicated server. Edgegap avoids that by building inside Epic's ready-made engine image, so you can keep the Launcher version.

- [ ] Install Docker Desktop and Edgegap's Quickstart extension for it.
- [ ] Link your GitHub account to your Epic account, then make a classic GitHub token with only `read:packages`. Epic's engine image needs it.
- [ ] In `Config/DefaultEngine.ini`, make the changes in Edgegap's guide: turn off the version check, use `IpNetDriver`, and set `DefaultServerTarget=LyraServer`.
- [ ] Set your three-lane map as the server's default map and turn the bots off.
- [ ] Build the Linux server image. The first build takes about 40 minutes, after the big download.
- [ ] Start it locally on UDP port 7777 and join with two game clients, using `open 127.0.0.1:<port>` in the console. Docker shows the port.

If the build fails on Lyra's own code, the README in Edgegap's sample repo lists the fixes: two files in the CommonUser plugin, one line in `LyraServer.Target.cs`, and a `-NoUBA` build flag.

**Done when:** two clients play a round on a server that isn't either player's game.

## Week 6: the server on Edgegap

- [ ] Create a free Edgegap account. It doesn't ask for a card.
- [ ] Upload your server image and create an app version with 1.5 vCPU, 3 GB of memory and UDP port 7777 named `gameport`.
- [ ] Deploy it and join from two different homes with `open <host>:<external port>`.
- [ ] Create your product in the Epic Developer Portal, with one client for players and one for the server.
- [ ] Add the `EdgegapIntegration` plugin from Edgegap's Lyra sample, so players sign in with Epic and the server shuts itself down after the last player leaves.
- [ ] Play a 30-minute test with two to four friends. Write down each player's ping and the server's CPU use.

Skip the matchmaker this month. The free one runs for only 3 hours, and friends can join by address.

**Done when:** friends in different homes finish a round on an Edgegap server, and the server stops by itself afterward.

## Week 7: the round clock

This is pieces 1 to 3 of the round system build plan, all in Blueprints. That plan has the full steps; this is the checklist. Test each piece with two players before you start the next.

- [ ] **Piece 1, your own mode:** copy your week 3 experience as `B_Kojiko_Rounds`, take out auto-respawn, and add your round manager. Point the map's menu tile at it too, or the menu keeps loading the old mode.
- [ ] **Piece 2, the clock:** the server runs Buy for 20 seconds, Live for 90 and Round End for 5. Barriers hold players in spawn during Buy.
- [ ] **Piece 3, a fresh start:** every round, everyone gets a new character at full health on their own side, survivors included.

**Done when:** ten rounds run in a row, nobody comes back mid-round, and everyone starts each round on their own side at full health.

## Week 8: a winner, a score and a 3v3 playtest

- [ ] **Piece 4, who won:** the server ends the round when a team is wiped out or time runs out, then counts round wins. Play to 2 wins while you test and 7 for real games.
- [ ] **Piece 5, the screen:** show the clock, the score, players alive and who won. Every player's screen has to match.
- [ ] Rebuild the server image with the new mode and put it on Edgegap. The free tier keeps 2 versions, so delete the oldest first.
- [ ] Play 3v3 with friends on that server. Keep each session under 60 minutes, the free tier's limit.
- [ ] Write down the three worst problems and your real hosting numbers, then start month three.

**Done when:** six friends finish a 3v3 match to 7 on an Edgegap server, and every screen shows the same score.

## Month three: the Volt, then Easy Anti-Cheat

Do these in order. Tests with friends don't need anti-cheat, but it has to be on before anyone you don't know plays.

### First: pieces 6 and 7 of the round system

- [ ] **Piece 6, spawn and damage rules:** keep late joiners out until the next round, and set friendly fire to half damage. This is the first piece that needs C++.
- [ ] **Piece 7, the Volt:** pick it up, plug it into a post and pull it out, with the server checking every step. In Unreal its files are still called `B_Kojiko_Cell` and `B_Kojiko_Socket`.

### Next: two fixes the rifle guide left for later

- [ ] Make the fire rate the same at every frame rate. This also brings the KS-1 up to its 750 rounds a minute.
- [ ] Have the server refuse shots that arrive faster than the gun can fire.

### Easy Anti-Cheat, part 1: Epic's sample, then your game

Learn it in Epic's small sample project first, so you're not debugging Lyra and anti-cheat at the same time.

- [ ] Get Epic's EOS-Getting-Started project (Unreal 5.8, works with the Launcher engine) and run its anti-cheat tutorial in dedicated server mode: `P2PMODE=0` and `ACMODE=1`.
- [ ] In the Developer Portal, open Game Services > Anti-Cheat. Activate a Windows client module and download your integrity keys.
- [ ] Allow anti-cheat in the policies for both your player client and your server client.
- [ ] Bring the sample's `EOSAntiCheat` plugin into your game and connect four things:
  - Start a protected session on the client just before it joins.
  - Register each player on the server once their map has finished loading.
  - Pass anti-cheat messages both ways between client and server.
  - Kick a player when the server is told to.
- [ ] Leave Server Kicks off in the portal while you test, so a mistake in your setup doesn't lock everyone out.

Keep a normal build without anti-cheat for daily work. It doesn't run in the editor, and debuggers don't work while it's on.

**Done when:** your game, started through `start_protected_game.exe`, shows as fully authenticated in the server log.

### Easy Anti-Cheat, part 2: turn protection on and playtest

- [ ] Run the sample's `ProtectEOSPackage` step after every new build. Anti-cheat checks game files against a signed list, so an old list blocks players.
- [ ] Give testers a small installer that runs `EasyAntiCheat_EOS_Setup.exe install <your product ID>`. It needs admin rights once.
- [ ] Set the portal to Enable All, then test both ways: a game started normally must be refused, and one started through the launcher must get in.
- [ ] Try to cheat your own server. Change ammo, speed and fire rate on a client and confirm the server ignores it.
- [ ] Put the protected build on Edgegap and play 3v3 with invited testers. Keep each session under 60 minutes, the free tier's limit.
- [ ] Write down the three worst problems and your real hosting numbers, then plan month four.

**Done when:** invited testers finish a round on an Edgegap server with anti-cheat on, and an unprotected copy can't join.

## If you fall behind

- **Week 5 or 6 runs long:** build the rounds anyway and test them on a listen server. Edgegap can wait.
- **Week 7 runs long:** finish pieces 3 and 4 before piece 5. A plain score on the screen is enough for a playtest.
- **Month three runs long:** keep playing with friends only until Easy Anti-Cheat is on.
- **Never skip:** the server deciding hits, ammo and movement. Epic's docs say anti-cheat has to sit on top of that.

## What it costs

| Item | Month two | Later |
| --- | --- | --- |
| Edgegap server | $0: one server at a time (1.5 vCPU, 3 GB), 60 minutes per session, 2 saved versions | $0.00115 per vCPU per minute, about $0.10 an hour for this server, plus $0.10 per GB of traffic |
| Edgegap matchmaker | $0: skipped | From $0.0312 an hour, about $22 a month if always on |
| Epic Online Services and Easy Anti-Cheat | $0 | $0; extra detection and support are paid, by quote |
| Docker Desktop | $0 | $0 under 250 employees and $10 million in yearly revenue |

After the free tier, 16 hours of 3v3 tests would cost about $3.40: $1.66 for the server and $1.73 for traffic. That assumes 50 KB a second per player, so replace it with what you measure in week 6.

## Keys that never go in the repo

- The server client's secret. It goes in Edgegap as a hidden variable.
- `base_private.key` from Epic. Anyone who has it can get around the file checks.
- Your GitHub token, and `Config/UserEngine.ini`. Add `Config/User*.ini` to `.gitignore`.

## What isn't proven yet

- The round pieces come from Lyra's documentation and code, and nobody has run them in Unreal yet. Commit before each piece.
- Nobody documents Edgegap's Lyra sample and Epic's anti-cheat sample working together. Each works alone, so joining them is the real anti-cheat work.
- Epic's anti-cheat sample gives only Windows build steps, and Edgegap servers run Linux. Test that first when you start anti-cheat.
- Free Easy Anti-Cheat blocks common cheating methods, but Epic doesn't guarantee it will detect specific cheats. To get detections at all, the game also needs player reports, which come after this plan.
- Edgegap's pricing page says the free tier has 1 app, and its docs say 2. This plan needs only 1.

## Sources

- [Edgegap: Unreal Engine getting started](https://docs.edgegap.com/unreal-engine)
- [Edgegap: Lyra sample guide](https://docs.edgegap.com/docs/sample-projects/unreal-engine/lyra-sample) and [its GitHub repo](https://github.com/edgegap/game-sample-unreal-engine-lyra)
- [Edgegap: pricing](https://edgegap.com/pricing), [deployments](https://docs.edgegap.com/learn/orchestration/deployments.md) and [apps and versions](https://docs.edgegap.com/learn/orchestration/application-and-versions.md)
- [Epic: setting up dedicated servers](https://dev.epicgames.com/documentation/unreal-engine/setting-up-dedicated-servers-in-unreal-engine?lang=en-US)
- [Epic: Anti-Cheat Interfaces](https://dev.epicgames.com/docs/epic-online-services/trust-and-safety/anti-cheat-interfaces/anti-cheat-interfaces), [how to use them](https://dev.epicgames.com/docs/epic-online-services/trust-and-safety/anti-cheat-interfaces/using-anti-cheat) and [the release checklist](https://dev.epicgames.com/docs/epic-online-services/trust-and-safety/anti-cheat-interfaces/anti-cheat-integration-check-list)
- [Epic: EOS-Getting-Started sample](https://github.com/EpicGames/EOS-Getting-Started/blob/main/OnlineSubsystemEOS/README.md) and [its anti-cheat plugin](https://github.com/EpicGames/EOS-Getting-Started/blob/main/OnlineSubsystemEOS/Plugins/EOSAntiCheat/README.md)
- [Epic Online Services licensing](https://onlineservices.epicgames.com/licensing) and [Easy Anti-Cheat licensing](https://easy.ac/licensing)
- [Docker Desktop license](https://docs.docker.com/subscription/desktop-license/)
