# GameNative compatibility worklist

Generated: `2026-12-24T04:15:12.067Z` · Ratings since: `2026-09-25T04:15:12.067Z` · Telemetry window: `21` days on `Adreno + Turnip`

This file is rewritten every night. To mark a game as fixed, tick its box in the checklist issue linked under each section (or change `[ ]` to `[x]` on its row here). The sync remembers the tick with its date until the data agrees and the game leaves the list. Untick to undo. See the [README](README.md) for how to read it and how to help.

## How a game lands here

- **Does not work**: 20+ ratings, 70%+ one-star in the deciding window, and under 60% of users ever rendered a game window on Adreno + Turnip in the telemetry window.
- **Probably does not work**: 50%+ one-star in the deciding window and under 60% rendered, or 70%+ one-star with no telemetry (under 10 users).
- **Works, but the first launch usually fails**: 50%+ one-star but 60%+ of users render the game eventually.
- **Which ratings count**: the one-star columns show the ratings that decided the row: `(14d)` the last 14 days, `(last 20)` the newest ratings at any age, `(since fix)` ratings given after a fix shipped. "Newest rating" says how old the newest of them is.
- **Recovered**: the 90-day history alone would put the game on a broken list, but the deciding window (5+ ratings) is under 50% one-star.

"Users rendered" is the share of users on Adreno GPUs with the Turnip driver who got the game to put a frame on screen at least once in the telemetry window, on any app version. Other GPUs are not counted. "n/a" means no telemetry for that game yet.

"Newest release rendered" is the same share counted on the newest app release only. "(drop)" marks a game that renders for far fewer users on that release than across all versions, which usually points at a regression in the release.

## Counts

| Verdict | Games |
|---|---:|
| Does not work | 79 |
| Probably does not work | 104 |
| Fix shipped, waiting for ratings | 8 |
| First launch fails | 232 |
| Mixed | 396 |
| Works | 996 |
| Total | 1815 |

## Does not work (79)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 432 | 552 | 78% (since fix) | Does not open (88%) | 54% | today | 53% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Silver Palace (EPIC) | 66 | 69 | 96% (14d) | Does not open (91%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 3 | [ ] | BioShock (STEAM) | 61 | 79 | 77% (14d) | Does not open (56%) | 46% | 5d ago | 42% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 4 | [ ] | RimWorld (STEAM) | 61 | 61 | 100% (14d) | Does not open (76%) | 25% | today | 21% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 5 | [ ] | Path of Exile 2 (STEAM) | 40 | 54 | 74% (14d) | Does not open (71%) | 58% | today | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 6 | [ ] | ELDEN RING (STEAM) | 58 | 63 | 92% (since fix) | Does not open (87%) | 51% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 7 | [ ] | The Witcher: Enhanced Edition (GOG) | 31 | 31 | 100% (14d) | Does not open (75%) | 11% | today | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 26 | 33 | 79% (14d) | Does not open (85%) | 54% | today | 51% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [ ] | Dead by Daylight (STEAM) | 40 | 53 | 75% (since fix) | Does not open (85%) | 51% | today | 53% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 10 | [ ] | Dungeon Clawler (EPIC) | 25 | 31 | 81% (14d) | Does not open (95%) | 36% | today | 32% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 11 | [x] 2026-10-18 | Project Zomboid (STEAM) | 112 | 135 | 83% (since fix) | Does not open (71%) | 31% | today | 33% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 12 | [ ] | Bloons TD 6 (EPIC) | 21 | 25 | 84% (14d) | Does not open (89%) | 36% | today | 32% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 13 | [ ] | VRChat (STEAM) | 25 | 30 | 83% (since fix) | Does not open (82%) | 25% | today | 26% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 14 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (72%) | 57% | 2d ago | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 15 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (14d) | Does not open (74%) | 52% | 2d ago | 41% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 16 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 22 | 30 | 73% (since fix) | Controller issues (53%) | 54% | today | 55% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 17 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 39% | today | 36% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 18 | [ ] | Bread and Fred (EPIC) | 15 | 20 | 75% (last 20) | Does not open (62%) | 56% | today | 39% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 19 | [ ] | [REDACTED] (EPIC) | 18 | 20 | 90% (last 20) | Does not open (65%) | 34% | 1d ago | 23% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 20 | [ ] | Saints Row 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (98%) | 34% | today | 37% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 21 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 49% | today | 46% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 22 | [ ] | Hogwarts Legacy (EPIC) | 17 | 20 | 85% (last 20) | Does not open (85%) | 33% | today | 20% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 23 | [ ] | Castlevania Anniversary Collection (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 44% | 2d ago | 30% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 24 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 36% | today | 40% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 25 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 1% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 26 | [ ] | DOOM 3: BFG Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 59% | today | 57% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 27 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 32% | 1d ago | 37% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 28 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 39% | today | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 29 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 14% | 1d ago | 15% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 30 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (73%) | 54% | 2d ago | 62% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 31 | [ ] | Path of Exile (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 26% | today | 15% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 32 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 25% | today | 24% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 33 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (74%) | 12% | today | 20% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 34 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (63%) | 44% | 5d ago | 45% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 35 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (88%) | 0% | 1d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 36 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 11% | today | 15% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 37 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 45% | 3d ago | 42% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 38 | [ ] | Rayman Legends (STEAM) | 9 | 10 | 90% (since fix) | Does not open (94%) | 23% | 4d ago | 23% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 39 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 30% | 11d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 40 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 17% | 17d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 41 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 18 | 20 | 90% (last 20) | Does not open (100%) | 50% | 2d ago | 40% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 42 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 57% | 15d ago | 25% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 43 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 55% | 9d ago | 29% (drop) | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 44 | [ ] | Metro 2033 Redux (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 26% | 1d ago | 28% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 45 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 43% | today | 23% (drop) | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 46 | [ ] | DAEMON X MACHINA (EPIC) | 16 | 20 | 80% (last 20) | Does not open (93%) | 59% | today | 57% |  |
| 47 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 22% | today | 12% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 48 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 18% | 14d ago | 21% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 49 | [ ] | Blood West (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 47% | 2d ago | 40% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 50 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (79%) | 14% | 1d ago | 17% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 51 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | 1d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 52 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 9% | 3d ago | 9% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 53 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | 0% | 10d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 54 | [ ] | Metro Last Light Redux (EPIC) | 16 | 20 | 80% (last 20) | Does not open (80%) | 32% | today | 33% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 55 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 0% | 40d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 56 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 22% | 8d ago | 24% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 57 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 42% | 3d ago | 35% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 58 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 1d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 59 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 8d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 60 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 6d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 61 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (79%) | 26% | 2d ago | 20% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 62 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 15% | 1d ago | 20% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 63 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 17% | 24d ago | 21% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 64 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (95%) | 14% | 2d ago | 10% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 65 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 57% | 1d ago | 58% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 66 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 49% | today | 46% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 67 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 38% | today | 9% (drop) |  |
| 68 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 23% | 6d ago | 30% | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 69 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 6% | 11d ago | 9% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 70 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (78%) | 40% | today | 28% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 71 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (71%) | 15% | 5d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 72 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (92%) | 15% | today | 6% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 73 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (79%) | 4% | 7d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 74 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 18% | 4d ago | 15% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 75 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 0% | 1d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 76 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 35% | 10d ago | 38% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 77 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 35% | today | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 78 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 18% | 4d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 79 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 46% | 3d ago | 48% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (104)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 28 | 68% (14d) | Does not open (80%) | 48% | today | 45% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 2 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 3 | [ ] | BioShock (2007) (STEAM) | 15 | 28 | 54% (14d) | Does not open (93%) | 53% | today | 53% |  |
| 4 | [ ] | Hogwarts Legacy (STEAM) | 23 | 45 | 51% (since fix) | Does not open (76%) | 58% | 1d ago | 61% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 5 | [ ] | Control (EPIC) | 13 | 20 | 65% (last 20) | Does not open (55%) | 55% | today | 54% |  |
| 6 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 25d ago | n/a |  |
| 7 | [ ] | BeamNG.drive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 56% | 3d ago | 53% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 8 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 59% | today | 51% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 9 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 12% | 4d ago | 14% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 10 | [ ] | eFootball™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (74%) | 52% | today | 56% |  |
| 11 | [ ] | Sifu (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 57% | today | 46% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 12 | [ ] | Hello Kitty Island Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 59% | today | 61% |  |
| 13 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (52%) | 51% | today | 66% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 14 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 7d ago | n/a |  |
| 15 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 48% | 2d ago | 47% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 16 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 22 | 38 | 58% (since fix) | Does not open (77%) | 48% | today | 44% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 17 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 49% | 1d ago | 52% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 18 | [ ] | L.A. Noire (STEAM) | 16 | 25 | 64% (since fix) | Does not open (92%) | 47% | today | 55% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 19 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 1d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 20 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (60%) | 57% | today | 53% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 21 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 45% | 8d ago | 45% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 22 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 43% | 5d ago | 41% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 23 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 51d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 24 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (68%) | 46% | 5d ago | 31% |  |
| 25 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 49% | 4d ago | 46% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 26 | [ ] | Max Payne 3 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (84%) | 39% | today | 37% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 27 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 3d ago | n/a |  |
| 28 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 29 | [ ] | Mafia II (Classic) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 23% | today | 23% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 30 | [ ] | South Park The Fractured But Whole (STEAM) | 9 | 13 | 69% (since fix) | Does not open (89%) | 32% | today | 30% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 31 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 5d ago | n/a |  |
| 32 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 37% | 3d ago | 38% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 33 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 5d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 34 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 42% | 11d ago | 17% (drop) |  |
| 35 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 33d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 36 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | n/a | today | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 37 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 40d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 38 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 6d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 39 | [ ] | Delver (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 3d ago | n/a |  |
| 40 | [ ] | Sol Cesto (EPIC) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 41 | [ ] | Cassette Beasts (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 58% | 2d ago | 46% |  |
| 42 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 58d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 43 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 31d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 44 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 23d ago | n/a |  |
| 45 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 29% | 3d ago | n/a |  |
| 46 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 55% | today | 51% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 47 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 4d ago | n/a | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 48 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 9d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 49 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 27d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 50 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | n/a | 8d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 51 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 4d ago | n/a |  |
| 52 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 7d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 53 | [ ] | Counter-Strike:Global Offensive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 45% | today | 39% |  |
| 54 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 22d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 55 | [ ] | Counter-Strike: Condition Zero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 49% | today | 44% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 56 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (64%) | 43% | 7d ago | 47% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 57 | [ ] | Cat Quest II (EPIC) | 12 | 20 | 60% (last 20) | Does not open (38%) | 59% | 4d ago | 48% |  |
| 58 | [ ] | Sorry We're Closed (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 40% | today | 31% |  |
| 59 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 4d ago | n/a |  |
| 60 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 58% | 1d ago | 61% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 61 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 28d ago | n/a |  |
| 62 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 15d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 63 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 9d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 64 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 9d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 65 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 26% | 3d ago | 29% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 66 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 25% | 2d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 67 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 56% | 2d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 68 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 57% | 10d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 69 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | n/a | today | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 70 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 25d ago | n/a |  |
| 71 | [ ] | Backpack Hero (EPIC) | 12 | 20 | 60% (last 20) | Does not open (85%) | 34% | today | 22% |  |
| 72 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 22d ago | n/a |  |
| 73 | [ ] | Happy Wheels (STEAM) | 11 | 20 | 55% (last 20) | No graphics (48%) | 56% | today | 50% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 74 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 43d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 75 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 17d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 76 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 23% | 3d ago | 20% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 77 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 41% | 7d ago | 41% |  |
| 78 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 17d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 79 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 6d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 80 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 58% | today | 65% |  |
| 81 | [ ] | Overwatch® (STEAM) | 10 | 16 | 63% (since fix) | Does not open (68%) | 52% | today | 52% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 82 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 16d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 83 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | n/a | 4d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 84 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 14d ago | n/a |  |
| 85 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 57% | 5d ago | 64% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 86 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | today | n/a |  |
| 87 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 56% | 2d ago | 69% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 88 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 10d ago | n/a |  |
| 89 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 44% | 4d ago | 47% |  |
| 90 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 15d ago | n/a |  |
| 91 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 2d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 92 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 58% | 5d ago | 48% |  |
| 93 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | 1d ago | n/a |  |
| 94 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 43% | today | 27% |  |
| 95 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 56% | today | 50% |  |
| 96 | [ ] | Eastern Exorcist (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | 5d ago | n/a |  |
| 97 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 1d ago | n/a |  |
| 98 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (91%) | 39% | 2d ago | 35% |  |
| 99 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 35% | 17d ago | 25% |  |
| 100 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 5d ago | n/a |  |
| 101 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 1d ago | n/a |  |
| 102 | [ ] | Barotrauma (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 48% | 2d ago | 54% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 103 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | n/a | 15d ago | n/a |  |
| 104 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 1d ago | n/a |  |

## Fix shipped, waiting for ratings (8)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 2026-12-21 | 4 | 2 | today | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 3 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 4d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 4 | Assassin's Creed II (STEAM) | n/a | 7 | 6 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 19d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 6 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 10d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 7 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 0 | 0 | 8d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 8 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 4 | 2 | today | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |

## Works, but the first launch usually fails (232)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Blasphemous (STEAM) | 82 | 149 | 55% (14d) | Does not open (56%) | 81% | today | 78% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 75 | 118 | 64% (14d) | Does not open (75%) | 89% | today | 89% |  |
| 3 | [ ] | Terraria (STEAM) | 57 | 87 | 66% (14d) | Does not open (51%) | 65% | today | 69% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 90 | 152 | 59% (since fix) | Does not open (47%) | 73% | today | 69% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 192 | 258 | 74% (since fix) | Does not open (86%) | 86% | today | 85% |  |
| 6 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 52 | 78 | 67% (14d) | Does not open (60%) | 94% | today | 94% |  |
| 7 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 49 | 71 | 69% (14d) | Does not open (56%) | 84% | today | 81% |  |
| 8 | [ ] | Call of Duty: Black Ops III (STEAM) | 41 | 52 | 79% (14d) | Does not open (83%) | 71% | today | 69% |  |
| 9 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 39 | 56 | 70% (14d) | Does not open (49%) | 72% | today | 76% |  |
| 10 | [ ] | Baldur's Gate 3 (STEAM) | 35 | 53 | 66% (14d) | Does not open (74%) | 77% | today | 79% |  |
| 11 | [ ] | Valheim (STEAM) | 118 | 199 | 59% (since fix) | Does not open (53%) | 80% | today | 81% |  |
| 12 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 28 | 34 | 82% (14d) | Does not open (55%) | 91% | today | 94% |  |
| 13 | [ ] | Half-Life (STEAM) | 27 | 50 | 54% (14d) | Does not open (60%) | 78% | today | 78% |  |
| 14 | [ ] | ASTRONEER (STEAM) | 26 | 52 | 50% (14d) | Does not open (72%) | 79% | today | 77% |  |
| 15 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 23 | 24 | 96% (14d) | Does not open (89%) | 80% | today | 82% |  |
| 16 | [ ] | Red Dead Redemption 2 (STEAM) | 76 | 129 | 59% (since fix) | Does not open (91%) | 81% | today | 81% |  |
| 17 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 20 | 31 | 65% (14d) | Does not open (66%) | 83% | today | 87% |  |
| 18 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 20 | 23 | 87% (14d) | Controller issues (35%) | 64% | today | 57% |  |
| 19 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 19 | 30 | 63% (14d) | Does not open (46%) | 80% | 1d ago | 75% |  |
| 20 | [ ] | Counter-Strike 2 (STEAM) | 84 | 135 | 62% (since fix) | Does not open (69%) | 63% | today | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 21 | [ ] | Tetris® Effect: Connected (STEAM) | 18 | 30 | 60% (14d) | Does not open (69%) | 93% | today | 93% |  |
| 22 | [ ] | Assetto Corsa (STEAM) | 18 | 33 | 55% (14d) | Does not open (44%) | 77% | 1d ago | 76% |  |
| 23 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 79% | 1d ago | 78% |  |
| 24 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 17 | 29 | 59% (14d) | Does not open (82%) | 70% | 1d ago | 61% |  |
| 25 | [ ] | ROB RUN (STEAM) | 17 | 34 | 50% (14d) | Does not open (75%) | 77% | 1d ago | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 26 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 17 | 26 | 65% (14d) | Does not open (73%) | 73% | today | 77% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 27 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 61% | 6d ago | 64% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 28 | [ ] | The Sims™ 4 (STEAM) | 52 | 75 | 69% (since fix) | Does not open (86%) | 61% | today | 63% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 29 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 76% | today | 75% |  |
| 30 | [ ] | Devil May Cry 5 (STEAM) | 15 | 27 | 56% (14d) | Does not open (86%) | 68% | today | 71% |  |
| 31 | [ ] | The Forest (STEAM) | 15 | 20 | 75% (14d) | Does not open (63%) | 87% | today | 86% |  |
| 32 | [ ] | Graveyard Keeper (EPIC) | 14 | 21 | 67% (14d) | Does not open (83%) | 61% | today | 58% |  |
| 33 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 97% | 2d ago | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 34 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 85% | today | 87% |  |
| 35 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (51%) | 94% | today | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 36 | [ ] | Garry's Mod (STEAM) | 40 | 71 | 56% (since fix) | Does not open (77%) | 67% | today | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 37 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (63%) | 94% | today | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 38 | [ ] | Factorio (STEAM) | 11 | 21 | 52% (14d) | Does not open (53%) | 85% | today | 83% |  |
| 39 | [ ] | BioShock: Legacy Edition (EPIC) | 11 | 22 | 50% (14d) | Does not open (50%) | 75% | today | 74% |  |
| 40 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (89%) | 69% | 1d ago | 53% |  |
| 41 | [ ] | Ultra Street Fighter IV (STEAM) | 12 | 20 | 60% (last 20) | Does not open (52%) | 86% | today | 88% |  |
| 42 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 36 | 68 | 53% (since fix) | Does not open (59%) | 90% | today | 92% |  |
| 43 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 90% | 5d ago | 87% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 44 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 64% | today | 61% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 45 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 71% | 3d ago | 71% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 46 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 79% | 1d ago | 78% |  |
| 47 | [ ] | Dumpster Gang (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 77% | 2d ago | 88% |  |
| 48 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 87% | today | 88% |  |
| 49 | [ ] | Lethal Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 81% | 3d ago | 82% |  |
| 50 | [ ] | American Truck Simulator (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 79% | today | 72% |  |
| 51 | [ ] | Control Ultimate Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 80% | today | 77% |  |
| 52 | [ ] | Door Kickers: Action Squad (STEAM) | 12 | 20 | 60% (last 20) | No graphics (58%) | 97% | today | 96% |  |
| 53 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (68%) | 66% | today | 70% |  |
| 54 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 90% | today | 94% |  |
| 55 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 74% | today | 75% |  |
| 56 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 68% | 4d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 57 | [ ] | Injustice™ 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 61% | today | 54% |  |
| 58 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (50%) | 79% | 3d ago | 75% |  |
| 59 | [ ] | SurrounDead (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (73%) | 91% | today | 96% |  |
| 60 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (96%) | 97% | today | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 61 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 95% | today | 96% |  |
| 62 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (68%) | 81% | today | 88% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 63 | [ ] | Crypt of the NecroDancer (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 85% | today | 84% |  |
| 64 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 73% | today | 59% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 65 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 80% | today | 85% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 66 | [ ] | Grand Theft Auto: Vice City (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | 67% | today | 57% |  |
| 67 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 74% | 1d ago | 73% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 68 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 68% | 2d ago | 69% |  |
| 69 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (37%) | 64% | today | 67% |  |
| 70 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (49%) | 78% | today | 73% |  |
| 71 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (92%) | 85% | today | 82% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 72 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 83% | 10d ago | 75% |  |
| 73 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 87% | 3d ago | 93% |  |
| 74 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 70% | today | 58% |  |
| 75 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 100% | 1d ago | 100% |  |
| 76 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 83% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 77 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (47%) | 67% | 1d ago | n/a |  |
| 78 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 62% | 2d ago | 63% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 79 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 93% | today | 94% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 80 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 71% | 9d ago | 78% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 81 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 64% | today | 61% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 82 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 32 | 56% (since fix) | Controller issues (73%) | 89% | 1d ago | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 83 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 90% | 1d ago | 87% |  |
| 84 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 68% | 1d ago | 57% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 85 | [ ] | Astral Party  (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 89% | today | 88% |  |
| 86 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (57%) | 75% | 4d ago | 65% |  |
| 87 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 69% | 10d ago | 63% |  |
| 88 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 97% | 3d ago | 95% |  |
| 89 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 62% | 3d ago | 64% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 90 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 81% | today | 75% |  |
| 91 | [ ] | Rune Factory 3 Special (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 95% | 2d ago | 100% |  |
| 92 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 67% | 4d ago | 68% |  |
| 93 | [ ] | Prey (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 76% | today | 76% |  |
| 94 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 61% | 3d ago | 75% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 95 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 67% | 21d ago | 60% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 96 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 93% | 5d ago | n/a |  |
| 97 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (41%) | 81% | today | 79% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 98 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (61%) | 92% | 8d ago | 97% |  |
| 99 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 64% | 6d ago | 50% |  |
| 100 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 61% | 1d ago | 74% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 101 | [ ] | Fallout 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 67% | 1d ago | 60% |  |
| 102 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 84% | 12d ago | 85% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 103 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (50%) | 92% | today | 90% |  |
| 104 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 86% | 5d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 105 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 76% | 1d ago | 74% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 106 | [ ] | Peggle Deluxe (STEAM) | 12 | 22 | 55% (since fix) | Does not open (88%) | 69% | today | 65% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 107 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 75% | 11d ago | 64% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 108 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 82% | today | 76% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 109 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 87% | 3d ago | 92% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 110 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (36%) | 60% | 1d ago | 70% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 111 | [ ] | Dishonored 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (95%) | 76% | 1d ago | 72% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 112 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 70% | 8d ago | n/a |  |
| 113 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (90%) | 76% | 5d ago | 71% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 114 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 68% | 6d ago | 74% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 115 | [ ] | SnowRunner (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 79% | 1d ago | 84% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 116 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (53%) | 88% | 5d ago | 93% |  |
| 117 | [ ] | Being a DIK (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 79% | 1d ago | 76% |  |
| 118 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 79% | today | 87% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 119 | [ ] | Caravan SandWitch (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 77% | 1d ago | 81% |  |
| 120 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 91% | 2d ago | 91% |  |
| 121 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 78% | today | 80% |  |
| 122 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 64% | 2d ago | 62% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 123 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 73% | 16d ago | 74% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 124 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 80% | 5d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 125 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 79% | 3d ago | 77% |  |
| 126 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 11 | 20 | 55% (last 20) | No graphics (62%) | 76% | 3d ago | 74% |  |
| 127 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (100%) | 82% | 2d ago | n/a |  |
| 128 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 60% | 2d ago | 57% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 129 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 88% | 2d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 130 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 95% | today | 96% |  |
| 131 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 83% | 3d ago | 82% |  |
| 132 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 79% | 5d ago | 83% |  |
| 133 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 60% | today | 58% |  |
| 134 | [ ] | Call of Duty: World at War (STEAM) | 10 | 20 | 50% (last 20) | Does not open (48%) | 70% | today | 66% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 135 | [ ] | Unturned (STEAM) | 12 | 20 | 60% (last 20) | Does not open (58%) | 80% | today | 81% |  |
| 136 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 68% | 2d ago | 77% |  |
| 137 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | 4d ago | n/a |  |
| 138 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 61% | 12d ago | 70% |  |
| 139 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 65% | today | 57% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 140 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 71% | 1d ago | 68% |  |
| 141 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 73% | 4d ago | 64% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 142 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (69%) | 75% | 4d ago | n/a |  |
| 143 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 83% | 1d ago | 85% |  |
| 144 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 88% | 2d ago | 85% |  |
| 145 | [ ] | MX Bikes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 78% | 1d ago | 91% |  |
| 146 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 68% | 1d ago | 65% |  |
| 147 | [ ] | Elite Dangerous (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 77% | 2d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 148 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (33%) | 83% | 6d ago | 81% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 149 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (61%) | 68% | today | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 150 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 74% | 1d ago | 77% |  |
| 151 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 72% | 10d ago | 85% |  |
| 152 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 2d ago | 100% |  |
| 153 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 76% | 11d ago | 78% |  |
| 154 | [ ] | STAR WARS™ Republic Commando (STEAM) | 18 | 20 | 90% (last 20) | Does not open (87%) | 91% | 2d ago | 91% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 155 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (81%) | 85% | 1d ago | 93% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 156 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 62% | 26d ago | 73% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 157 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 73% | 2d ago | 79% |  |
| 158 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (88%) | 93% | 3d ago | 95% |  |
| 159 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 64% | 8d ago | 62% |  |
| 160 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 92% | 4d ago | 91% |  |
| 161 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 71% | 1d ago | 67% |  |
| 162 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 96% | 5d ago | 95% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 163 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 75% | 11d ago | 67% |  |
| 164 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 80% | 10d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 165 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 92% | 2d ago | 84% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 166 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 73% | 11d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 167 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 73% | 5d ago | 75% |  |
| 168 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 85% | 1d ago | 84% |  |
| 169 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 83% | today | 85% |  |
| 170 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (73%) | 97% | 5d ago | 95% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 171 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 83% | 2d ago | 83% |  |
| 172 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 82% | 3d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 173 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 92% | 12d ago | n/a |  |
| 174 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 3d ago | n/a |  |
| 175 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 67% | 4d ago | 85% |  |
| 176 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 83% | 1d ago | 83% |  |
| 177 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (56%) | 82% | today | 93% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 178 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 86% | 11d ago | 83% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 179 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (60%) | 88% | 18d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 180 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (81%) | 76% | 11d ago | 73% |  |
| 181 | [ ] | Capcom Arcade Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 94% | 2d ago | 91% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 182 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 97% | 1d ago | 97% |  |
| 183 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 67% | 3d ago | 69% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 184 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 65% | 6d ago | 77% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 185 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 68% | 1d ago | 88% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 186 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 80% | 1d ago | 76% |  |
| 187 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 74% | today | 75% |  |
| 188 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 94% | 3d ago | 92% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 189 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 90% | 5d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 190 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 73% | 2d ago | n/a |  |
| 191 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (69%) | 81% | 5d ago | 80% |  |
| 192 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 85% | 10d ago | n/a |  |
| 193 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 62% | 12d ago | 58% |  |
| 194 | [ ] | Tabletop Simulator (STEAM) | 11 | 20 | 55% (last 20) | Does not open (40%) | 67% | today | 76% |  |
| 195 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 86% | today | 80% |  |
| 196 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 83% | today | 88% |  |
| 197 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 69% | 2d ago | 67% |  |
| 198 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 63% | 4d ago | 65% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 199 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 89% | today | 88% |  |
| 200 | [ ] | Darksiders (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 70% | today | 74% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 201 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 92% | 14d ago | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 202 | [ ] | Sonic Superstars (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 76% | 2d ago | 75% |  |
| 203 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (69%) | 81% | 2d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 204 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 63% | 3d ago | 77% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 205 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 60% | 4d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 206 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | 14d ago | 77% |  |
| 207 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 91% | 1d ago | 86% |  |
| 208 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 63% | 13d ago | 62% |  |
| 209 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 73% | 10d ago | n/a |  |
| 210 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 65% | today | 60% |  |
| 211 | [ ] | Assault Android Cactus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 76% | today | 75% |  |
| 212 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 76% | 6d ago | 86% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 213 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 60% | 1d ago | 70% |  |
| 214 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 96% | 4d ago | 89% |  |
| 215 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 64% | 8d ago | 70% |  |
| 216 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 74% | today | 67% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 217 | [ ] | Subnautica 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 93% | 2d ago | 93% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 218 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 11 | 20 | 55% (last 20) | Does not open (45%) | 78% | today | 80% |  |
| 219 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (64%) | 60% | 6d ago | 61% |  |
| 220 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 74% | 2d ago | 69% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 221 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 88% | 10d ago | 88% |  |
| 222 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 86% | 1d ago | 90% |  |
| 223 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 87% | 4d ago | 87% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 224 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 95% | 1d ago | 94% |  |
| 225 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 77% | 12d ago | 82% |  |
| 226 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 80% | 4d ago | 77% |  |
| 227 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 82% | today | 80% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 228 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 79% | 7d ago | 71% |  |
| 229 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 73% | 5d ago | n/a |  |
| 230 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 71% | 4d ago | n/a |  |
| 231 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 64% | today | 60% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 232 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (33%) | 60% | 1d ago | n/a |  |

## Recently recovered (172)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 741 | 2026-12-04 | 998 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 273 | 2026-12-17 | 466 | 65% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 259 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 173 | 2026-12-04 | 401 | 80% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 68% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 129 | 2026-12-09 | 244 | 70% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 127 | 2026-12-06 | 168 | 62% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Welcome to Elderfield (STEAM) | 110 | 2026-12-08 | 164 | 58% |  |
| 9 | [x] | Just Cause 2 (STEAM) | 103 | 2026-12-24 | 141 | 55% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 10 | [x] | Garry's Mod (STEAM) | 99 | 2026-12-14 | 167 | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 87 | 2026-12-23 | 133 | 66% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 12 | [x] | Catherine Classic (STEAM) | 85 | 2026-12-04 | 152 | 86% |  |
| 13 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 82 | 2026-11-29 | 174 | 79% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 14 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 79 | 2026-12-23 | 89 | 62% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 15 | [x] | Bully: Scholarship Edition (STEAM) | 73 | 2026-12-11 | 208 | 70% |  |
| 16 | [x] | The Sims™ 4 (STEAM) | 71 | 2026-12-24 | 110 | 61% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 17 | [x] | Pathogenic (STEAM) | 70 | 2026-12-07 | 200 | 77% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 18 | [x] | Horizon Chase Turbo (EPIC) | 70 | 2026-12-03 | 190 | 52% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 19 | [x] | OMORI (STEAM) | 69 | 2026-12-07 | 106 | 42% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 20 | [x] | Sonic Adventure™ 2  (STEAM) | 68 | 2026-12-18 | 117 | 34% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 21 | [x] | Cry of Fear (STEAM) | 64 | 2026-12-16 | 99 | 68% |  |
| 22 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 57 | 2026-12-09 | 73 | 83% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 23 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 61 | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 24 | [x] | Last Epoch (STEAM) | 53 | 2026-12-18 | 84 | 74% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 25 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 52 | 2026-12-06 | 118 | 84% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 26 | [x] | Peggle Deluxe (STEAM) | 52 | 2026-12-21 | 79 | 69% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 27 | [x] | Far Cry® 3 (STEAM) | 50 | 2026-12-19 | 71 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 28 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 49 | 2026-12-08 | 78 | 81% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 29 | [x] | Transistor (STEAM) | 48 | 2026-12-03 | 59 | 53% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 30 | [x] | Detroit: Become Human (STEAM) | 46 | 2026-12-24 | 48 | 61% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 31 | [x] | POSTAL 2 (STEAM) | 45 | 2026-12-13 | 96 | 63% |  |
| 32 | [x] | Moonstone Island (STEAM) | 44 | 2026-12-21 | 75 | 46% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 33 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 74 | 86% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 34 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 43 | 2026-12-03 | 72 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 35 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 79 | 69% |  |
| 36 | [x] | Hollow Knight: Silksong (GOG) | 39 | 2026-12-04 | 87 | 78% |  |
| 37 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 172 | 91% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 38 | [x] | Call of Duty: World at War (STEAM) | 36 | 2026-12-22 | 56 | 70% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 39 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 57 | 58% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 40 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 35 | 2026-11-25 | 47 | 86% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 41 | [x] | Art of Rally (EPIC) | 34 | 2026-12-10 | 73 | 83% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 42 | [x] | Hi-Fi RUSH (STEAM) | 33 | 2026-12-12 | 67 | 63% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 43 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 77 | 79% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 44 | [x] | Slow Roads (STEAM) | 31 | 2026-12-24 | 59 | 60% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 45 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 31 | 2026-11-29 | 52 | 68% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 46 | [x] | Black Mesa (STEAM) | 31 | 2026-12-20 | 44 | 68% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 47 | [x] | Watch_Dogs (STEAM) | 30 | 2026-12-13 | 53 | 69% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 48 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 114 | 61% |  |
| 49 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 47 | 65% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 50 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 40 | 92% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 51 | [x] | Saints Row: The Third (STEAM) | 29 | 2026-12-16 | 29 | 64% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 52 | [x] | Cat Quest (EPIC) | 28 | 2026-12-19 | 61 | 29% |  |
| 53 | [x] | One More Lawn (STEAM) | 28 | 2026-12-21 | 40 | 64% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 54 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 34 | 61% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 55 | [x] | Mortal Kombat Komplete Edition (STEAM) | 27 | 2026-12-16 | 77 | 76% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 56 | [x] | Watch_Dogs 2 (STEAM) | 27 | 2026-11-30 | 72 | 82% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 57 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 48 | 88% |  |
| 58 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 47 | 53% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 59 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 38 | 64% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 60 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 42 | 68% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 61 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 71% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 62 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 69% |  |
| 63 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 39 | 61% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 64 | [x] | A Plague Tale: Innocence (STEAM) | 24 | 2026-12-05 | 26 | 79% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 65 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 98 | 58% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 66 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 69% |  |
| 67 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 53 | 61% |  |
| 68 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 23 | 2026-12-24 | 39 | 63% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 69 | [x] | Borderlands GOTY (STEAM) | 23 | 2026-12-23 | 33 | 60% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 70 | [x] | Changed (STEAM) | 23 | 2026-12-21 | 28 | 68% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 71 | [x] | METAL SLUG 3 (STEAM) | 22 | 2026-11-24 | 39 | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 72 | [x] | Deliver At All Costs (EPIC) | 22 | 2026-12-16 | 38 | 82% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 73 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 38 | 73% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 74 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 33 | 73% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 75 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 87% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 76 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 97% |  |
| 77 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 37 | 39% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 78 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-21 | 36 | 55% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 79 | [x] | Rivals of Aether II (STEAM) | 21 | 2026-12-19 | 36 | 63% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 80 | [x] | One-armed robber (STEAM) | 21 | 2026-12-24 | 31 | 62% |  |
| 81 | [x] | Beat Saber (STEAM) | 21 | 2026-12-24 | 24 | 60% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 82 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 20 | 2026-12-11 | 51 | 50% |  |
| 83 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 67% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 84 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 37 | 83% |  |
| 85 | [x] | Injustice™ 2 (STEAM) | 20 | 2026-12-22 | 36 | 61% |  |
| 86 | [x] | Big Walk (STEAM) | 20 | 2026-11-29 | 27 | 74% |  |
| 87 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 77% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 88 | [x] | Dungeon Rampage Remastered (STEAM) | 20 | 2026-12-23 | 21 | 67% |  |
| 89 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 31 | 67% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 90 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 54 | 86% |  |
| 91 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 68% |  |
| 92 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 28 | 62% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 93 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 62% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 94 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 73% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 95 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 20 | 91% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 96 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 32 | 53% |  |
| 97 | [x] | Metro: Last Light Complete Edition (STEAM) | 17 | 2026-12-16 | 26 | 65% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 98 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 67% |  |
| 99 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 23 | 80% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 100 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 53 | 74% |  |
| 101 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 33 | 52% |  |
| 102 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 68% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 103 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 16 | 2026-12-23 | 29 | 60% |  |
| 104 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 77% |  |
| 105 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 16 | 2026-12-11 | 29 | 58% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 106 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 74% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 107 | [x] | Opus Magnum (STEAM) | 16 | 2026-12-05 | 23 | 92% |  |
| 108 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 82% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 109 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 110 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 88% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 111 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 46 | 80% |  |
| 112 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 37 | 47% |  |
| 113 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 32 | 29% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 114 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 62% |  |
| 115 | [x] | My Summer Car (STEAM) | 15 | 2026-12-24 | 27 | 63% |  |
| 116 | [x] | CrossCode (GOG) | 15 | 2026-12-16 | 26 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 117 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 83% |  |
| 118 | [x] | PAYDAY 2 (STEAM) | 15 | 2026-12-19 | 25 | 73% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 119 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 64% |  |
| 120 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 121 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 122 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 22 | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 123 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 124 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 125 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-20 | 32 | 70% |  |
| 126 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 27 | 86% |  |
| 127 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 128 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 129 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 90% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 130 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 131 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 132 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 133 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 134 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 39 | 79% |  |
| 135 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 36 | 86% |  |
| 136 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 93% |  |
| 137 | [x] | Faster Than Light (EPIC) | 13 | 2026-12-17 | 26 | 100% |  |
| 138 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 71% |  |
| 139 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 90% |  |
| 140 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 141 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 2026-12-24 | 23 | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 142 | [x] | Lost Planet: Extreme Condition (STEAM) | 13 | 2026-12-20 | 23 | 64% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 143 | [x] | Darksiders (STEAM) | 13 | 2026-12-16 | 21 | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 144 | [x] | State of Decay 2 (STEAM) | 13 | 2026-12-14 | 21 | 76% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 145 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 146 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 147 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 148 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 27 | 95% |  |
| 149 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 26 | 77% |  |
| 150 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 21 | 64% |  |
| 151 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 152 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 153 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 20 | 60% |  |
| 154 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 155 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 26 | 74% |  |
| 156 | [x] | No Socks RPG (STEAM) | 11 | 2026-12-22 | 26 | 82% |  |
| 157 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 55% |  |
| 158 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 159 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 73% |  |
| 160 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 161 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 31 | n/a |  |
| 162 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 163 | [x] | Asphalt Legends  (STEAM) | 10 | 2026-12-22 | 24 | 33% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 164 | [x] | Antichamber (STEAM) | 10 | 2026-12-24 | 21 | 60% |  |
| 165 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 166 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 167 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 25 | 92% |  |
| 168 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 169 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 170 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 21 | 87% |  |
| 171 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 172 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 21 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
