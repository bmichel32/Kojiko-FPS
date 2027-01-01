# Kojiko FPS

A tactical, round-based first-person shooter by Kojiko Network, built in Unreal Engine 5 on top of Epic's Lyra Starter Game. The game is called Voltcourt for now. It starts as 3v3, a 5v5 mode comes later, and the end goal is Steam.

## What's here

| Path | What it is |
| --- | --- |
| `.gitignore` | Keeps Unreal's generated folders (Binaries, Intermediate, Saved, DerivedDataCache) out of Git |
| `.gitattributes` | Stores Unreal assets (`.uasset`, `.umap`) and art and audio files with Git LFS |
| `docs/month-one-plan.pdf` | The week-by-week plan, with hosting and anti-cheat picks |
| `docs/month-two-plan.md` | Weeks 5 to 8: dedicated servers on Edgegap, then real rounds. Easy Anti-Cheat follows in month three |
| `docs/game-design.md` | Round rules, win conditions, the buy economy and the first three guns, with `objective-layout.svg` |
| `docs/gun-stats.md` | Starting numbers for the KR-1, the first rifle, plus `gun-stats.csv` |
| `docs/spray-patterns.csv` | The recoil pattern of all three guns, shot by shot |
| `docs/map-layout.md` | The three-lane blockout map, with `map-layout.svg` |
| `docs/learning-links.md` | Epic docs and courses for each week of month one |

## Setting up on the build PC

1. Install Git and Git LFS, then run `git lfs install` once.
2. Clone this repo, for example into `C:\Kojiko\Kojiko-FPS`.
3. In the Epic Games Launcher, create the Lyra project from your Fab Library in `C:\Kojiko`. Use Unreal 5.8.
4. Make this repo private. Lyra's files shouldn't go into a public one.
5. Close Unreal and move the whole `LyraStarterGame` folder into the clone, so it sits next to this README.
6. Commit and push. The `.gitignore` and `.gitattributes` here take care of what gets stored and how.

## Storage limits

GitHub's free plan includes 10 GiB of Git LFS storage and 10 GiB of LFS bandwidth a month. Lyra's content is several gigabytes, so the first push uses a big share of that. If you hit the limit, GitHub stops new LFS pushes until the next month. Options then are a paid LFS data pack, or moving to Perforce or a self-hosted Git server.

## Month one goal

One small map, one gun, two players on two PCs, and shooting that feels good. See `docs/month-one-plan.pdf`.
