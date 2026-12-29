# Kojiko FPS

A tactical, round-based first-person shooter by Kojiko Network, built in Unreal Engine 5 on top of Epic's Lyra Starter Game.

## What's here

| Path | What it is |
| --- | --- |
| `.gitignore` | Keeps Unreal's generated folders (Binaries, Intermediate, Saved, DerivedDataCache) out of Git |
| `.gitattributes` | Stores Unreal assets (`.uasset`, `.umap`) and art and audio files with Git LFS |
| `docs/month-one-plan.pdf` | The week-by-week plan, with hosting and anti-cheat picks |
| `docs/month-two-plan.md` | Weeks 5 to 8: dedicated servers on Edgegap, then Easy Anti-Cheat |
| `docs/game-design.md` | Round rules, win conditions, the buy economy and the first three guns, with `objective-layout.svg` |
| `docs/gun-stats.md` | Starting numbers for the first rifle, plus `gun-stats.csv` |
| `docs/map-layout.md` | The three-lane blockout map, with `map-layout.svg` |
| `docs/learning-links.md` | Epic docs and courses for each week of month one |

## Setting up on the build PC

1. Install Git and Git LFS, then run `git lfs install` once.
2. Clone this repo, for example into `C:\Kojiko\Kojiko-FPS`.
3. In the Epic Games Launcher, create the Lyra project from your Fab Library **inside the cloned folder**, so `LyraStarterGame.uproject` sits next to this README. (You can rename the project later.)
4. Commit and push. The `.gitignore` and `.gitattributes` here take care of what gets stored and how.

## Storage limits

GitHub's free plan includes 10 GiB of Git LFS storage and 10 GiB of LFS bandwidth a month. Lyra's content is several gigabytes, so the first push uses a big share of that. If you hit the limit, GitHub stops new LFS pushes until the next month. Options then are a paid LFS data pack, or moving to Perforce or a self-hosted Git server.

## Month one goal

One small map, one gun, two players on two PCs, and shooting that feels good. See `docs/month-one-plan.pdf`.
