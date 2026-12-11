# GameNative compatibility worklist

Generated: `2026-12-11T04:15:11.818Z` · Ratings since: `2026-09-12T04:15:11.818Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 90 |
| Probably does not work | 126 |
| Fix shipped, waiting for ratings | 17 |
| First launch fails | 252 |
| Mixed | 403 |
| Works | 1013 |
| Total | 1901 |

## Does not work (90)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 331 | 436 | 76% (since fix) | Does not open (89%) | 53% | today | 62% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 41 | 44 | 93% (since fix) | Does not open (86%) | 57% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | RimWorld (STEAM) | 38 | 44 | 86% (14d) | Does not open (64%) | 56% | today | 14% (drop) |  |
| 4 | [x] 2026-10-18 | Project Zomboid (STEAM) | 87 | 100 | 87% (since fix) | Does not open (68%) | 31% | today | 40% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 5 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 21 | 27 | 78% (14d) | Does not open (78%) | 49% | today | n/a | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 6 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 20 | 28 | 71% (14d) | Does not open (61%) | 43% | today | 61% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 7 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (14d) | Does not open (81%) | 42% | 4d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 8 | [ ] | VRChat (STEAM) | 13 | 16 | 81% (since fix) | Does not open (82%) | 31% | today | 39% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 9 | [ ] | Order of the Sinking Star (STEAM) | 17 | 20 | 85% (14d) | Does not open (70%) | 57% | 1d ago | n/a | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 10 | [ ] | Borderlands 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (75%) | 42% | 1d ago | 40% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 11 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 57% | 1d ago | 50% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 12 | [ ] | Hogwarts Legacy (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 46% | today | 19% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 13 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 37% | 3d ago | n/a | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 14 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (80%) | 44% | today | 28% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 15 | [ ] | Phasmophobia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 42% | today | 58% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 16 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 21% | 4d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 17 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 33% | 2d ago | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 18 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 42% | 3d ago | n/a | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 19 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (72%) | 52% | 2d ago | n/a | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 20 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 45% | 3d ago | n/a | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 21 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (65%) | 44% | 1d ago | n/a | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 22 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 41% | today | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 23 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 31% | today | 20% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 24 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 53% | today | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 25 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 20% | 5d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 26 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 47% | 11d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 27 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 11% | 3d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 28 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 33 | 70% (since fix) | Does not open (74%) | 51% | 2d ago | n/a | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 29 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 46% | today | 64% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 30 | [ ] | Stumble Guys (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 43% | 1d ago | n/a | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 31 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 7% | 9d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 32 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (90%) | 55% | 4d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 33 | [ ] | Call of Duty: Black Ops II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 54% | 2d ago | 64% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 34 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 6% | 1d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 35 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 30% | 4d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 36 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 45% | 12d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 37 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 17% | today | n/a | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 38 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 44% | 1d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 39 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (72%) | 10% | 7d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 40 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 53% | 3d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 41 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 51% | today | n/a | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 42 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 45% | today | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 43 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 36% | 22d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 44 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 8% | 5d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 45 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (66%) | 25% | today | n/a | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 46 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (83%) | 35% | 17d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 47 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (66%) | 11% | 1d ago | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 48 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (58%) | 0% | 44d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 49 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 9% | 7d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 50 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 17% | 1d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 51 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 33% | 9d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 52 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 28% | 1d ago | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 53 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 10% | 11d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 54 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 0% | 2d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 55 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 58% | 9d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 56 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (97%) | 12% | 23d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 57 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 9% | 10d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 58 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (69%) | 0% | 3d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 59 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 7% | 9d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 60 | [ ] | MECCHA CHAMELEON (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 50% | 5d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 61 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (84%) | 7% | today | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 62 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (75%) | 12% | 3d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 63 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 4% | 14d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 64 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 15d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 65 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (70%) | 18% | today | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 66 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | Does not open (54%) | 54% | 13d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 67 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (52%) | 44% | today | n/a | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 68 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (83%) | 0% | 26d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 69 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 38% | 13d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 70 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 49% | 20d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 71 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 19% | 3d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 72 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 45% | 2d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 73 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 35% | 12d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 74 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 10% | 18d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 75 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 23% | 2d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 76 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 12% | 5d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 77 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 29% | 3d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 78 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 14d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 79 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 23% | 4d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 80 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 50% | 4d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 81 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | 18% | 6d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 82 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 39% | 3d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 83 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 0% | 3d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 84 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 10% | 1d ago | n/a | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 85 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 38% | 17d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 86 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 40% | 4d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 87 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (62%) | 54% | 4d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 88 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 0% | 4d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 89 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 54% | 17d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 90 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (63%) | 58% | 18d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |

## Probably does not work (126)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 2 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 12d ago | n/a |  |
| 3 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 21% | 2d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 4 | [ ] | The Sims™ 4 (STEAM) | 26 | 44 | 59% (since fix) | Does not open (83%) | 56% | today | 83% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 5 | [ ] | Saints Row 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (98%) | 36% | today | 47% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 6 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 54% | 1d ago | 44% |  |
| 7 | [ ] | Mark of the Deep (EPIC) | 11 | 20 | 55% (last 20) | Does not open (87%) | 53% | 2d ago | n/a | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 8 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 28 | 51 | 55% (since fix) | Does not open (75%) | 46% | today | 73% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 9 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 27 | 67% (since fix) | Does not open (89%) | 56% | 1d ago | 91% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 10 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 4d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 11 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 4d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 12 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 48% | today | n/a |  |
| 13 | [ ] | Watch_Dogs (STEAM) | 8 | 16 | 50% (since fix) | Does not open (83%) | 45% | 1d ago | 71% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 14 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 38d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 15 | [ ] | eFootball™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 54% | today | 52% |  |
| 16 | [ ] | Path of Exile 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 59% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 17 | [ ] | Counter-Strike (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 34% | today | 22% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 18 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 50% | 12d ago | n/a |  |
| 19 | [ ] | Loftia (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 59% | 3d ago | n/a |  |
| 20 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 55% | 2d ago | n/a |  |
| 21 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (45%) | 49% | 1d ago | n/a |  |
| 22 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 27d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 23 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 48% | 1d ago | 25% (drop) | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 24 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 61d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 25 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 58% | 2d ago | n/a |  |
| 26 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (63%) | n/a | 7d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 27 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | No graphics (45%) | n/a | 20d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 28 | [ ] | Max Payne 3 (STEAM) | 11 | 18 | 61% (since fix) | Does not open (87%) | 42% | 1d ago | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 29 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 27d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 30 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 33% | 3d ago | 60% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 31 | [ ] | Hi-Fi RUSH (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 55% | today | n/a | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 32 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 56% | today | n/a | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 33 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 18d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 34 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 10d ago | n/a |  |
| 35 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 16d ago | n/a |  |
| 36 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 45d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 37 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 14d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 38 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 48% | today | n/a |  |
| 39 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 7d ago | n/a |  |
| 40 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 5d ago | n/a |  |
| 41 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 42d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 42 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | n/a | 1d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 43 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 34d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 44 | [ ] | Slow Roads (STEAM) | 12 | 20 | 60% (last 20) | Does not open (36%) | 30% | today | n/a |  |
| 45 | [ ] | Deliver At All Costs (EPIC) | 13 | 20 | 65% (last 20) | Does not open (63%) | 57% | 2d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 46 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 30d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 47 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 28d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 48 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | 12d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 49 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | n/a | 39d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 50 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | n/a | 1d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 51 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 24d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 52 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | n/a | 15d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 53 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 15d ago | n/a |  |
| 54 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 6% | 5d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 55 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 56% | 14d ago | n/a |  |
| 56 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 12d ago | n/a |  |
| 57 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 9d ago | n/a |  |
| 58 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | n/a | 4d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 59 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 6d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 60 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | n/a | 9d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 61 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 17% | 4d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 62 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 56% | 2d ago | n/a |  |
| 63 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 6d ago | n/a |  |
| 64 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | n/a | 6d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 65 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 12d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 66 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 2d ago | n/a |  |
| 67 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 43% | 6d ago | n/a | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 68 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 35% | 15d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 69 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (52%) | 57% | 8d ago | n/a |  |
| 70 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 53% | 4d ago | n/a |  |
| 71 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 15d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 72 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 44d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 73 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 3d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 74 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 16d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 75 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 51d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 76 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 47% | 1d ago | 60% |  |
| 77 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 4d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 78 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 6d ago | n/a |  |
| 79 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 54% | 8d ago | n/a |  |
| 80 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 32d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 81 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 8d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 82 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | n/a | 10d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 83 | [ ] | Graveyard Keeper 2 (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 84 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 13d ago | n/a |  |
| 85 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | n/a | 3d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 86 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 33d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 87 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 88 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 56% | today | n/a |  |
| 89 | [ ] | Metro Last Light Redux (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 23% | 3d ago | n/a |  |
| 90 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 53% | 4d ago | n/a |  |
| 91 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 27% | 9d ago | n/a |  |
| 92 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 57% | 1d ago | n/a |  |
| 93 | [ ] | CrossCode (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | n/a | today | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 94 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 46% | 9d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 95 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 16d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 96 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 1d ago | n/a |  |
| 97 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 31% | 3d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 98 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 4d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 99 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 50% | 2d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 100 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 101 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 57% | 4d ago | n/a |  |
| 102 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (44%) | 56% | 2d ago | n/a |  |
| 103 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 42% | 12d ago | n/a |  |
| 104 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 50% | 3d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 105 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 36d ago | n/a |  |
| 106 | [ ] | SimCity 4 Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | today | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 107 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 25% | 3d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 108 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 56% | 4d ago | n/a |  |
| 109 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | 4d ago | n/a |  |
| 110 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 9d ago | n/a |  |
| 111 | [ ] | Asphalt Legends  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 50% | 2d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 112 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (22%) | 53% | 1d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 113 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 4d ago | n/a |  |
| 114 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 53% | 41d ago | n/a |  |
| 115 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 59% | 18d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 116 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 17d ago | n/a |  |
| 117 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 6d ago | n/a |  |
| 118 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 7d ago | n/a |  |
| 119 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 56% | today | n/a |  |
| 120 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 121 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 21d ago | n/a |  |
| 122 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 50% | 6d ago | n/a |  |
| 123 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | n/a | 1d ago | n/a |  |
| 124 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 38% | 2d ago | n/a |  |
| 125 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | 23d ago | n/a |  |
| 126 | [ ] | Crystar (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (44%) | n/a | 2d ago | n/a |  |

## Fix shipped, waiting for ratings (17)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | 1d ago | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 5 | 3 | 1d ago |  |
| 3 | Trackmania (STEAM) | n/a | 7 | 1 | 7d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 9d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 5 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 7d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 6 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 6d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 7 | Red Dead Redemption (STEAM) | 2026-11-04 | 3 | 3 | 2d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 8 | South Park The Fractured But Whole (STEAM) | n/a | 7 | 7 | today | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 3d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | Rayman Legends (STEAM) | n/a | 6 | 6 | 1d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 11 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 9d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 12 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 24d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 4 | 2 | 2d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | 1d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 15 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 1d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 16 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 7d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 17 | Goose Goose Duck (STEAM) | 2026-12-01 | 1 | 1 | 5d ago | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |

## Works, but the first launch usually fails (252)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 73 | 96 | 76% (14d) | Does not open (59%) | 96% | today | 95% |  |
| 2 | [ ] | Borderlands 2 (STEAM) | 58 | 113 | 51% (14d) | Does not open (76%) | 75% | today | 68% |  |
| 3 | [ ] | Grand Theft Auto V Legacy (STEAM) | 150 | 204 | 74% (since fix) | Does not open (87%) | 85% | today | 89% |  |
| 4 | [ ] | MONSTER HUNTER RISE (STEAM) | 50 | 88 | 57% (14d) | Does not open (81%) | 63% | today | 72% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 49 | 65 | 75% (14d) | Does not open (55%) | 84% | today | 74% |  |
| 6 | [ ] | Halo: The Master Chief Collection (STEAM) | 28 | 53 | 53% (since fix) | Does not open (46%) | 87% | today | 69% |  |
| 7 | [ ] | Slay the Spire (STEAM) | 39 | 75 | 52% (14d) | Does not open (83%) | 70% | today | 77% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 8 | [ ] | Absolum (STEAM) | 38 | 71 | 54% (14d) | Does not open (81%) | 82% | today | 86% |  |
| 9 | [ ] | Valheim (STEAM) | 75 | 137 | 55% (since fix) | Does not open (48%) | 78% | 1d ago | 66% |  |
| 10 | [ ] | Grand Theft Auto V (EPIC) | 28 | 32 | 88% (14d) | Does not open (88%) | 81% | 1d ago | 75% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 11 | [ ] | Assassin's Creed (STEAM) | 21 | 36 | 58% (14d) | Controller issues (70%) | 81% | today | 91% |  |
| 12 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 20 | 21 | 95% (14d) | Does not open (72%) | 94% | today | n/a | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 13 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 20 | 29 | 69% (14d) | Does not open (45%) | 72% | today | 71% |  |
| 14 | [ ] | Counter-Strike 2 (STEAM) | 64 | 105 | 61% (since fix) | Does not open (67%) | 60% | 4d ago | 53% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 15 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 25 | 68% (14d) | Does not open (59%) | 87% | today | 75% |  |
| 16 | [ ] | ROB RUN (STEAM) | 17 | 32 | 53% (14d) | Does not open (79%) | 76% | today | 81% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 17 | [ ] | Lethal Company (STEAM) | 16 | 21 | 76% (14d) | Does not open (59%) | 84% | today | 64% |  |
| 18 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 78% | 1d ago | 87% |  |
| 19 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (35%) | 71% | today | 91% |  |
| 20 | [ ] | Devil May Cry 5 (STEAM) | 14 | 24 | 58% (14d) | Does not open (82%) | 67% | 1d ago | 56% |  |
| 21 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 14 | 20 | 70% (last 20) | Does not open (37%) | 74% | today | 82% |  |
| 22 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (48%) | 86% | today | 89% |  |
| 23 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 93% | 1d ago | n/a | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 24 | [ ] | Garry's Mod (STEAM) | 32 | 50 | 64% (since fix) | Does not open (83%) | 60% | today | 74% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 25 | [ ] | Probably Stolen (STEAM) | 12 | 23 | 52% (14d) | Does not open (61%) | 82% | today | 78% |  |
| 26 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 21 | 57% (14d) | Does not open (68%) | 76% | 2d ago | 86% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 27 | [ ] | DREDGE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (83%) | 65% | today | 47% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 28 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 70% | today | 62% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 29 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 64% | 8d ago | n/a |  |
| 30 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 64% | today | 40% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 31 | [ ] | BeamNG.drive (STEAM) | 11 | 22 | 50% (14d) | Does not open (78%) | 64% | today | 55% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 32 | [ ] | Euro Truck Simulator 2 (STEAM) | 11 | 20 | 55% (14d) | Does not open (68%) | 66% | today | 67% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 33 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 11 | 20 | 55% (14d) | Does not open (79%) | 86% | today | 90% |  |
| 34 | [ ] | just volleyball (STEAM) | 11 | 22 | 50% (14d) | Does not open (69%) | 78% | today | 100% |  |
| 35 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (91%) | 88% | today | n/a |  |
| 36 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 67% | 1d ago | 53% |  |
| 37 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 48 | 56% (since fix) | Does not open (73%) | 87% | today | 100% |  |
| 38 | [ ] | Overcooked! 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (93%) | 79% | 3d ago | n/a |  |
| 39 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 73% | today | n/a |  |
| 40 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 88% | 1d ago | 71% |  |
| 41 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 78% | today | 81% |  |
| 42 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 71% | today | n/a |  |
| 43 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (97%) | 73% | 3d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 44 | [ ] | Dead by Daylight (STEAM) | 6 | 12 | 50% (since fix) | Does not open (67%) | 61% | today | 65% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 45 | [ ] | FINAL FANTASY (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 80% | 2d ago | 82% |  |
| 46 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 72% | 1d ago | 89% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 47 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (61%) | 88% | today | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 48 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (62%) | 88% | 5d ago | n/a |  |
| 49 | [ ] | 7 Days to Die (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 86% | today | 94% |  |
| 50 | [ ] | Fallout: New Vegas (EPIC) | 20 | 20 | 100% (last 20) | Does not open (59%) | 85% | today | 73% |  |
| 51 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 72% | 3d ago | 78% |  |
| 52 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (61%) | 83% | 2d ago | n/a | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 53 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 71% | 1d ago | n/a |  |
| 54 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (41%) | 80% | 1d ago | n/a |  |
| 55 | [ ] | Until Then (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 62% | today | 92% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 56 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (58%) | 67% | today | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 57 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 13d ago | n/a |  |
| 58 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 60% | 2d ago | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 59 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 66% | 2d ago | n/a |  |
| 60 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 13 | 20 | 65% (last 20) | Does not open (82%) | 74% | today | n/a | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 61 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 94% | 2d ago | n/a | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 62 | [ ] | Hello Kitty Island Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (91%) | 74% | today | 41% (drop) |  |
| 63 | [ ] | Alien: Isolation (EPIC) | 13 | 20 | 65% (last 20) | Does not open (75%) | 74% | today | n/a |  |
| 64 | [ ] | Team Fortress 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 76% | today | 66% |  |
| 65 | [ ] | Borderlands 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 87% | today | 79% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 66 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 61% | 6d ago | n/a | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 67 | [ ] | SurrounDead (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (76%) | 80% | today | n/a |  |
| 68 | [ ] | No, I'm not a Human (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 89% | today | n/a |  |
| 69 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 81% | 5d ago | n/a |  |
| 70 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 74% | today | n/a |  |
| 71 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (52%) | 100% | 2d ago | n/a |  |
| 72 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (72%) | 61% | 1d ago | 35% (drop) | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 73 | [ ] | Far Cry® 3 (STEAM) | 7 | 10 | 70% (since fix) | Does not open (83%) | 60% | today | 57% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 74 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 63% | 8d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 75 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 69% | 2d ago | n/a | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 76 | [ ] | Resident Evil 4 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 78% | 1d ago | 78% |  |
| 77 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (63%) | 89% | today | n/a |  |
| 78 | [ ] | L.A. Noire (STEAM) | 12 | 18 | 67% (since fix) | Does not open (96%) | 60% | 2d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 79 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 27 | 56% (since fix) | Controller issues (75%) | 87% | today | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 80 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 83% | today | n/a | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 81 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 65% | today | 55% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 82 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 88% | 10d ago | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 83 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (46%) | 87% | 8d ago | n/a |  |
| 84 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 93% | 3d ago | n/a |  |
| 85 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 61% | 11d ago | n/a |  |
| 86 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 78% | 4d ago | 100% |  |
| 87 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 65% | 6d ago | n/a |  |
| 88 | [ ] | Art of Rally (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 66% | 2d ago | n/a | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 89 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (38%) | 80% | today | n/a | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 90 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 81% | today | 93% |  |
| 91 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 84% | 1d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 92 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (74%) | 67% | 3d ago | n/a |  |
| 93 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 66% | 3d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 94 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 64% | 5d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 95 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 83% | today | n/a |  |
| 96 | [ ] | Rocket League (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 81% | 1d ago | 56% (drop) |  |
| 97 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (68%) | 67% | 1d ago | 67% |  |
| 98 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 88% | 2d ago | 91% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 99 | [ ] | Last Epoch (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 60% | today | n/a |  |
| 100 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (52%) | 75% | 4d ago | 75% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 101 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 74% | 2d ago | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 102 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 61% | today | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 103 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 81% | 2d ago | n/a |  |
| 104 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 71% | 4d ago | n/a |  |
| 105 | [ ] | Escape from Duckov (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (77%) | 95% | today | 92% |  |
| 106 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 77% | 3d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 107 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 76% | 3d ago | n/a |  |
| 108 | [ ] | Age of Empires II (2013) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 83% | today | n/a |  |
| 109 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | No graphics (50%) | 89% | 4d ago | n/a |  |
| 110 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 5d ago | n/a |  |
| 111 | [ ] | Chained Echoes (GOG) | 12 | 20 | 60% (last 20) | Does not open (58%) | 68% | 3d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 112 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 70% | 3d ago | 70% |  |
| 113 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 65% | 3d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 114 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 76% | 4d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 115 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 73% | 5d ago | n/a |  |
| 116 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 67% | 5d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 117 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 93% | 3d ago | n/a |  |
| 118 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 11 | 20 | 55% (last 20) | Does not open (43%) | 91% | 2d ago | n/a |  |
| 119 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (44%) | 82% | today | 59% (drop) |  |
| 120 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 67% | 15d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 121 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 74% | today | n/a | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 122 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 79% | today | 64% |  |
| 123 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (61%) | 76% | 7d ago | n/a |  |
| 124 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | 2d ago | n/a |  |
| 125 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 67% | 2d ago | 60% |  |
| 126 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (72%) | 76% | 10d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 127 | [ ] | Sable (EPIC) | 12 | 20 | 60% (last 20) | No graphics (38%) | 89% | today | n/a |  |
| 128 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 80% | 6d ago | n/a |  |
| 129 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 75% | 1d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 130 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (85%) | 71% | 1d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 131 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 62% | 3d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 132 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 66% | 1d ago | n/a |  |
| 133 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 82% | 7d ago | n/a |  |
| 134 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 73% | 5d ago | n/a |  |
| 135 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 79% | today | n/a |  |
| 136 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (47%) | 97% | 1d ago | n/a |  |
| 137 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 82% | 6d ago | n/a |  |
| 138 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 5d ago | n/a |  |
| 139 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 73% | 27d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 140 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 100% | 1d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 141 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 89% | 8d ago | n/a |  |
| 142 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (81%) | 97% | 4d ago | n/a |  |
| 143 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 79% | 4d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 144 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (36%) | 72% | 8d ago | n/a |  |
| 145 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 89% | 3d ago | n/a |  |
| 146 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 69% | 7d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 147 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 83% | today | n/a |  |
| 148 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 79% | 2d ago | n/a |  |
| 149 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 62% | 5d ago | n/a |  |
| 150 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 77% | today | n/a |  |
| 151 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (52%) | 85% | 1d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 152 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 81% | 1d ago | n/a |  |
| 153 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 80% | 5d ago | n/a |  |
| 154 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 90% | 10d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 155 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 90% | 8d ago | n/a |  |
| 156 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (82%) | 65% | 6d ago | n/a |  |
| 157 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (57%) | 73% | 11d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 158 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (63%) | 82% | 5d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 159 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (71%) | 74% | today | n/a |  |
| 160 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 76% | today | n/a |  |
| 161 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 64% | 2d ago | n/a | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 162 | [ ] | Dead Rising 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 72% | 3d ago | n/a |  |
| 163 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 91% | 5d ago | n/a |  |
| 164 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 88% | 10d ago | n/a |  |
| 165 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 88% | 12d ago | n/a |  |
| 166 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 67% | today | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 167 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 64% | 3d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 168 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 85% | 2d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 169 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 17d ago | n/a |  |
| 170 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 64% | 6d ago | n/a |  |
| 171 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 90% | 2d ago | n/a |  |
| 172 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 88% | 5d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 173 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 82% | 2d ago | n/a |  |
| 174 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 100% | today | n/a |  |
| 175 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 62% | 3d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 176 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | 4d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 177 | [ ] | Limbus Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 88% | today | 82% |  |
| 178 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 71% | 2d ago | n/a |  |
| 179 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 69% | 11d ago | n/a |  |
| 180 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (77%) | 62% | 3d ago | n/a | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 181 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (64%) | 75% | 1d ago | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 182 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 81% | 5d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 183 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (57%) | 92% | 8d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 184 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 85% | today | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 185 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 63% | 3d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 186 | [ ] | Isekai: Waifu Overlord (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 89% | 1d ago | 100% |  |
| 187 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 76% | 2d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 188 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 83% | 2d ago | n/a |  |
| 189 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 64% | 4d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 190 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 64% | 3d ago | n/a |  |
| 191 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 67% | 14d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 192 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (63%) | 74% | 9d ago | 60% |  |
| 193 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 73% | 6d ago | n/a |  |
| 194 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 94% | 1d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 195 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 73% | 2d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 196 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 92% | 2d ago | n/a |  |
| 197 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 67% | 1d ago | n/a |  |
| 198 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 82% | 8d ago | 93% |  |
| 199 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 78% | 4d ago | n/a |  |
| 200 | [ ] | Metro Exodus (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 83% | 2d ago | n/a |  |
| 201 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 70% | 3d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 202 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 65% | 7d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 203 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 74% | 12d ago | n/a |  |
| 204 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (65%) | 70% | 5d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 205 | [ ] | Warframe (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 86% | 3d ago | 82% |  |
| 206 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 64% | today | n/a |  |
| 207 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 83% | 15d ago | n/a |  |
| 208 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Does not open (46%) | 62% | 6d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 209 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 15d ago | n/a |  |
| 210 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 62% | 4d ago | n/a |  |
| 211 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 92% | 5d ago | n/a |  |
| 212 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 60% | 3d ago | n/a | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 213 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 82% | 2d ago | n/a |  |
| 214 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (50%) | 93% | 7d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 215 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 67% | 7d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 216 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 96% | 6d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 217 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 82% | 1d ago | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 218 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 87% | 3d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 219 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (79%) | 93% | 4d ago | n/a |  |
| 220 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (71%) | 69% | 14d ago | n/a |  |
| 221 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 95% | 4d ago | n/a |  |
| 222 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 82% | 2d ago | n/a |  |
| 223 | [ ] | Sonic Frontiers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 86% | today | n/a |  |
| 224 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (89%) | 75% | 1d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 225 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 68% | 5d ago | n/a |  |
| 226 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 15d ago | n/a |  |
| 227 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 94% | 33d ago | n/a |  |
| 228 | [ ] | Devil Daggers (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 75% | today | n/a |  |
| 229 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 70% | 1d ago | n/a |  |
| 230 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (53%) | 85% | 10d ago | n/a |  |
| 231 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 11d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 232 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 88% | 1d ago | n/a |  |
| 233 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (78%) | 77% | 11d ago | n/a |  |
| 234 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 81% | 2d ago | n/a |  |
| 235 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 92% | 10d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 236 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 4d ago | n/a |  |
| 237 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 91% | 4d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 238 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 70% | 3d ago | n/a |  |
| 239 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 80% | 6d ago | n/a |  |
| 240 | [ ] | Magicraft (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 87% | 1d ago | n/a |  |
| 241 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 81% | 5d ago | n/a |  |
| 242 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 70% | 2d ago | n/a |  |
| 243 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 77% | 1d ago | 70% |  |
| 244 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | 2d ago | n/a |  |
| 245 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 80% | 7d ago | n/a |  |
| 246 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 67% | 3d ago | n/a |  |
| 247 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (33%) | 76% | 8d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 248 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (73%) | 70% | 2d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 249 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 70% | 3d ago | n/a |  |
| 250 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 64% | 11d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 251 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | 13d ago | n/a |  |
| 252 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 92% | 7d ago | n/a | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |

## Recently recovered (178)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 960 | 2026-12-04 | 1243 | 70% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 284 | 2026-11-14 | 471 | 83% |  |
| 3 | [x] | MONSTER HUNTER RISE (STEAM) | 241 | 2026-11-17 | 521 | 63% |  |
| 4 | [x] | Welcome to Elderfield (STEAM) | 216 | 2026-12-08 | 278 | 51% |  |
| 5 | [x] | Counter-Strike 2 (STEAM) | 185 | 2026-12-10 | 266 | 60% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 6 | [x] | Geometry Dash (STEAM) | 169 | 2026-11-11 | 463 | 73% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 7 | [x] | Buckshot Roulette (STEAM) | 165 | 2026-12-04 | 376 | 73% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 8 | [x] | Alan Wake (STEAM) | 165 | 2026-11-14 | 207 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | DREDGE (EPIC) | 162 | 2026-12-06 | 207 | 65% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 10 | [x] | Garry's Mod (STEAM) | 141 | 2026-12-11 | 216 | 60% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | Metro 2033 Redux (STEAM) | 136 | 2026-12-09 | 266 | 55% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 12 | [x] | Hogwarts Legacy (STEAM) | 120 | 2026-12-03 | 176 | 42% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 13 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 110 | 2026-11-29 | 186 | 76% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 14 | [x] | Euro Truck Simulator 2 (STEAM) | 101 | 2026-11-23 | 186 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 15 | [x] | OMORI (STEAM) | 94 | 2026-12-07 | 131 | 51% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 16 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 88 | 2026-12-09 | 122 | 61% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 17 | [x] | Far Cry® 3 (STEAM) | 87 | 2026-12-04 | 99 | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 18 | [x] | Catherine Classic (STEAM) | 85 | 2026-12-04 | 150 | 71% |  |
| 19 | [x] | Pathogenic (STEAM) | 83 | 2026-12-07 | 202 | 68% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 20 | [x] | BioShock Remastered (EPIC) | 81 | 2026-12-11 | 127 | 60% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 21 | [x] | Call of Duty: Black Ops (STEAM) | 78 | 2026-11-13 | 102 | 29% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 22 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 73 | 2026-11-23 | 92 | 74% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 23 | [x] | Horizon Chase Turbo (EPIC) | 71 | 2026-12-03 | 209 | 66% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 24 | [x] | Bully: Scholarship Edition (STEAM) | 68 | 2026-12-11 | 200 | 34% |  |
| 25 | [x] | ROB RUN (STEAM) | 67 | 2026-11-17 | 99 | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 26 | [x] | Fallout: New Vegas PCR (STEAM) | 66 | 2026-11-20 | 97 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 27 | [x] | Transistor (STEAM) | 66 | 2026-12-03 | 75 | 50% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 28 | [x] | Diablo® IV (STEAM) | 64 | 2026-11-11 | 83 | 53% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 29 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 61 | 2026-11-15 | 105 | 78% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 30 | [x] | Stardew Valley (GOG) | 61 | 2026-11-11 | 104 | 74% |  |
| 31 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 58 | 2026-12-06 | 129 | 72% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 32 | [x] | Until Then (STEAM) | 56 | 2026-12-10 | 87 | 62% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 33 | [x] | MapleStory (STEAM) | 56 | 2026-12-08 | 61 | 64% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 34 | [x] | Last Epoch (STEAM) | 53 | 2026-12-11 | 80 | 60% |  |
| 35 | [x] | GRID (STEAM) | 53 | 2026-11-21 | 71 | 43% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 36 | [x] | Necesse (STEAM) | 53 | 2026-11-22 | 62 | 71% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 37 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 52 | 2026-12-09 | 63 | 72% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 38 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-05 | 85 | 67% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 39 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 388 | 75% |  |
| 40 | [x] | Absolute Drift (EPIC) | 47 | 2026-12-05 | 193 | 71% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 41 | [x] | Castlevania Anniversary Collection (EPIC) | 47 | 2026-12-07 | 106 | 64% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 42 | [x] | Bloodstained: Ritual of the Night (EPIC) | 46 | 2026-12-08 | 94 | 65% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 43 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 86% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 44 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 46 | 2026-11-29 | 67 | 62% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 45 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 45 | 2026-12-08 | 75 | 69% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 46 | [x] | Sifu (EPIC) | 44 | 2026-12-11 | 96 | 61% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 47 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 44 | 2026-11-25 | 58 | 85% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 48 | [x] | Poppy Playtime (STEAM) | 43 | 2026-12-08 | 79 | 67% |  |
| 49 | [x] | Watch_Dogs 2 (STEAM) | 43 | 2026-11-30 | 55 | 76% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 50 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 42 | 2026-12-06 | 58 | 73% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 51 | [x] | Hollow Knight: Silksong (GOG) | 39 | 2026-12-04 | 68 | 67% |  |
| 52 | [x] | HELLDIVERS™ (STEAM) | 37 | 2026-11-30 | 49 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 53 | [x] | Alex Kidd in Miracle World DX (EPIC) | 36 | 2026-12-06 | 46 | 71% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 54 | [x] | A Plague Tale: Innocence (STEAM) | 36 | 2026-12-05 | 40 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 55 | [x] | Oxygen Not Included (STEAM) | 35 | 2026-11-11 | 60 | 75% |  |
| 56 | [x] | Grim Dawn (GOG) | 35 | 2026-12-11 | 56 | 70% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 57 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 34 | 2026-12-03 | 71 | 83% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 58 | [x] | Rivals of Aether II (STEAM) | 34 | 2026-12-09 | 49 | 62% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 59 | [x] | L.A. Noire (STEAM) | 34 | 2026-11-24 | 46 | 60% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 60 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 44 | 73% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 61 | [x] | Sonic Generations (STEAM) | 33 | 2026-12-03 | 42 | 64% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 62 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 54 | 62% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 63 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 94 | 65% |  |
| 64 | [x] | METAL SLUG 3 (STEAM) | 31 | 2026-11-24 | 44 | 76% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 65 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 73 | 75% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 66 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 30 | 2026-11-17 | 48 | 72% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 67 | [x] | Alien: Isolation (EPIC) | 29 | 2026-12-06 | 64 | 74% |  |
| 68 | [x] | Sable (EPIC) | 29 | 2026-11-29 | 56 | 89% |  |
| 69 | [x] | Art of Rally (EPIC) | 28 | 2026-12-10 | 71 | 66% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 70 | [x] | River City Girls (EPIC) | 28 | 2026-12-08 | 55 | 61% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 71 | [x] | Breathedge (STEAM) | 27 | 2026-11-23 | 46 | 85% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 72 | [x] | Supermarket Together (STEAM) | 27 | 2026-11-18 | 34 | 77% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 73 | [x] | Metro 2033 (STEAM) | 26 | 2026-11-29 | 42 | 69% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 74 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 25 | 2026-12-11 | 56 | 54% |  |
| 75 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 25 | 2026-11-19 | 27 | 73% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 76 | [x] | Opus Magnum (STEAM) | 24 | 2026-12-05 | 36 | 100% |  |
| 77 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 24 | 2026-12-10 | 30 | 67% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 78 | [x] | Plague Inc: Evolved (STEAM) | 23 | 2026-12-09 | 37 | 63% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 79 | [x] | Romestead (STEAM) | 23 | 2026-12-08 | 35 | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 80 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 76% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 81 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 77 | 78% |  |
| 82 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 62% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 83 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 71% |  |
| 84 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 33 | 75% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 85 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 22 | 2026-11-15 | 32 | 67% |  |
| 86 | [x] | Chained Echoes (GOG) | 21 | 2026-11-19 | 41 | 68% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 87 | [x] | Gauntlet™  (STEAM) | 21 | 2026-11-11 | 39 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 88 | [x] | Mass Effect (2007) (STEAM) | 21 | 2026-12-05 | 28 | 69% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 89 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 63% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 90 | [x] | Flotsam (EPIC) | 20 | 2026-11-20 | 44 | 47% |  |
| 91 | [x] | MudRunner (EPIC) | 20 | 2026-12-11 | 40 | 61% |  |
| 92 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 38 | 79% |  |
| 93 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 94 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 19 | 2026-12-05 | 51 | 69% |  |
| 95 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 96 | [x] | No More Heroes (STEAM) | 19 | 2026-12-07 | 32 | 67% |  |
| 97 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 29 | 73% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 98 | [x] | Hotline Miami (GOG) | 19 | 2026-11-18 | 28 | 75% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 99 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 46 | 71% |  |
| 100 | [x] | Dying Light (EPIC) | 18 | 2026-12-06 | 43 | 63% |  |
| 101 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 18 | 2026-12-11 | 30 | 53% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 102 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 56% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 103 | [x] | Maneater (STEAM) | 18 | 2026-11-29 | 24 | 70% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 104 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 21 | 65% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 105 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 106 | [x] | Saints Row IV Re-Elected (EPIC) | 17 | 2026-12-08 | 54 | 71% |  |
| 107 | [x] | Goat Simulator (STEAM) | 17 | 2026-12-09 | 35 | 45% |  |
| 108 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 33 | 62% |  |
| 109 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 30 | 82% |  |
| 110 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 111 | [x] | Russian Fishing 4 (STEAM) | 17 | 2026-12-01 | 23 | 65% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 112 | [x] | DAEMON X MACHINA (EPIC) | 16 | 2026-12-05 | 38 | 55% |  |
| 113 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 16 | 2026-11-15 | 32 | 73% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 114 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 115 | [x] | Football Manager 2024 (EPIC) | 16 | 2026-12-10 | 29 | 41% |  |
| 116 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 16 | 2026-12-09 | 27 | 73% |  |
| 117 | [x] | Drop Duchy (EPIC) | 16 | 2026-12-11 | 25 | 60% |  |
| 118 | [x] | Subnautica 2 (STEAM) | 16 | 2026-11-15 | 25 | 96% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 119 | [x] | DOOM 3: BFG Edition (GOG) | 16 | 2026-12-01 | 23 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 120 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 23 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 121 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 122 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 123 | [x] | Counter-Strike: Condition Zero (STEAM) | 15 | 2026-11-11 | 37 | 56% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 124 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 27% |  |
| 125 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-11 | 25 | 60% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 126 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 127 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 128 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-12-09 | 27 | 54% |  |
| 129 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 25 | 64% |  |
| 130 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 131 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 25 | 100% |  |
| 132 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 133 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 134 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 20 | 62% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 135 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 136 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 82% |  |
| 137 | [x] | Mini Metro (STEAM) | 13 | 2026-11-16 | 27 | 67% |  |
| 138 | [x] | Formula Legends (STEAM) | 13 | 2026-11-11 | 26 | 100% |  |
| 139 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 13 | 2026-12-04 | 25 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 140 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 141 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 142 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 143 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 144 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 145 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 34 | 73% |  |
| 146 | [x] | Mirror's Edge™ (GOG) | 12 | 2026-11-13 | 33 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 147 | [x] | Strider (STEAM) | 12 | 2026-11-20 | 28 | 77% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 148 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 25 | n/a |  |
| 149 | [x] | Sid Meier's Civilization VI (EPIC) | 12 | 2026-12-07 | 20 | 64% |  |
| 150 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 151 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 152 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 70% |  |
| 153 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 154 | [x] | CS2D (STEAM) | 11 | 2026-11-29 | 35 | 75% |  |
| 155 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-07 | 27 | 69% |  |
| 156 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 11 | 2026-11-26 | 25 | 69% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 157 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 73% |  |
| 158 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 23 | 85% |  |
| 159 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 21 | 70% |  |
| 160 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 80% |  |
| 161 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 162 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 163 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 10 | 2026-11-11 | 30 | 93% |  |
| 164 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 25 | 78% |  |
| 165 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | n/a |  |
| 166 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 21 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 167 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 20 | 42% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 168 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 169 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 170 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 97% |  |
| 171 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 172 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 9 | 2026-11-16 | 20 | 86% |  |
| 173 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 8 | 2026-11-13 | 32 | 77% |  |
| 174 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 59% |  |
| 175 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 176 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 177 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 178 | [x] | Blaster Master Zero (STEAM) | 6 | 2026-11-11 | 22 | 86% |  |
