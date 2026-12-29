# Kojiko FPS: month-two plan

Weeks 5 to 8 take the game from a listen server to a dedicated server on Edgegap, then add Easy Anti-Cheat before anyone you don't know plays. Month two should cost $0 if you stay on Edgegap's free tier. Easy Anti-Cheat is the riskiest part because it needs C++, so it comes second and can move to month three.

Checked against Edgegap's and Epic's own docs on December 28 and 29, 2026. Plan on 10 to 15 hours a week, and keep 2 or 3 of them for fixing whatever felt worst in the week 4 playtest.

## Before week 5

- [ ] Finish month one: two people on two PCs have played a full round on a listen server.
- [ ] Make the Kojiko-FPS repo private before Lyra's files or any keys go in. It's public today, and it isn't confirmed that Epic's license allows posting Lyra publicly.
- [ ] Check your engine version. Edgegap's Lyra sample is built for Unreal 5.8 and tested on 5.8.4. On another version, the engine image has to match yours, and you'd be adapting the sample.
- [ ] Free up about 200 GB on an SSD. Epic's engine image alone is about 80 GB; the rest is an estimate for your project and builds.
- [ ] Install Visual Studio with Unreal's C++ tools. Weeks 6 to 8 add C++ plugins.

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

## Week 7: Easy Anti-Cheat, first in Epic's sample, then in yours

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

## Week 8: turn protection on and playtest

- [ ] Run the sample's `ProtectEOSPackage` step after every new build. Anti-cheat checks game files against a signed list, so an old list blocks players.
- [ ] Give testers a small installer that runs `EasyAntiCheat_EOS_Setup.exe install <your product ID>`. It needs admin rights once.
- [ ] Set the portal to Enable All, then test both ways: a game started normally must be refused, and one started through the launcher must get in.
- [ ] Try to cheat your own server. Change ammo, speed and fire rate on a client and confirm the server ignores it.
- [ ] Put the protected build on Edgegap and play with four to six invited testers. Keep each session under 60 minutes, the free tier's limit.
- [ ] Write down the three worst problems and your real hosting numbers, then plan month three.

**Done when:** invited testers finish a round on an Edgegap server with anti-cheat on, and an unprotected copy can't join.

## If you fall behind

- **Week 5 or 6 runs long:** move Easy Anti-Cheat to month three. Tests with friends don't need it.
- **Week 7 runs long:** hold the week 8 playtest anyway, with friends only and anti-cheat off.
- **Never skip:** the server deciding hits, ammo and movement. Epic's docs say anti-cheat has to sit on top of that.

## What it costs

| Item | Month two | Later |
| --- | --- | --- |
| Edgegap server | $0: one server at a time (1.5 vCPU, 3 GB), 60 minutes per session, 2 saved versions | $0.00115 per vCPU per minute, about $0.10 an hour for this server, plus $0.10 per GB of traffic |
| Edgegap matchmaker | $0: skipped | From $0.0312 an hour, about $22 a month if always on |
| Epic Online Services and Easy Anti-Cheat | $0 | $0; extra detection and support are paid, by quote |
| Docker Desktop | $0 | $0 under 250 employees and $10 million in yearly revenue |

After the free tier, 16 hours of 10-player tests would cost about $5: $1.66 for the server and $2.88 for traffic. That assumes 50 KB a second per player, so replace it with what you measure in week 6.

## Keys that never go in the repo

- The server client's secret. It goes in Edgegap as a hidden variable.
- `base_private.key` from Epic. Anyone who has it can get around the file checks.
- Your GitHub token, and `Config/UserEngine.ini`. Add `Config/User*.ini` to `.gitignore`.

## What isn't proven yet

- Nobody documents Edgegap's Lyra sample and Epic's anti-cheat sample working together. Each works alone, so joining them is your real week 7 work.
- Epic's anti-cheat sample gives only Windows build steps, and Edgegap servers run Linux. Test that early in week 7.
- Free Easy Anti-Cheat blocks common cheating methods, but Epic doesn't guarantee it will detect specific cheats. To get detections at all, the game also needs player reports, which is a month-three job.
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
