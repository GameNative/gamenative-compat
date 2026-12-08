# GameNative compatibility worklist

Generated: `2026-12-08T04:15:11.851Z` · Ratings since: `2026-09-09T04:15:11.851Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 136 |
| Fix shipped, waiting for ratings | 15 |
| First launch fails | 275 |
| Mixed | 392 |
| Works | 1039 |
| Total | 1947 |

## Does not work (90)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 301 | 399 | 75% (since fix) | Does not open (90%) | 50% | today | 60% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 34 | 36 | 94% (since fix) | Does not open (86%) | 58% | today | 55% |  |
| 3 | [ ] | Rocket League® (EPIC) | 28 | 38 | 74% (14d) | Does not open (79%) | 42% | today | 63% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 4 | [x] 2026-10-18 | Project Zomboid (STEAM) | 80 | 93 | 86% (since fix) | Does not open (67%) | 30% | today | 26% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 5 | [ ] | Super Animal Royale (STEAM) | 20 | 21 | 95% (14d) | Does not open (82%) | 41% | 1d ago | 36% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 6 | [ ] | VRChat (STEAM) | 9 | 11 | 82% (since fix) | Does not open (82%) | 27% | today | 21% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 7 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 18 | 22 | 82% (14d) | Does not open (77%) | 45% | today | 36% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 8 | [ ] | Borderlands 2 (EPIC) | 17 | 21 | 81% (14d) | Does not open (79%) | 44% | 1d ago | 49% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 9 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 17 | 21 | 81% (14d) | Does not open (60%) | 32% | 2d ago | 34% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 10 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 41% | today | 56% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 11 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 49% | 4d ago | 74% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 12 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 23% | 1d ago | 25% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 13 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 38% | today | 45% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 14 | [ ] | Phasmophobia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 40% | today | 26% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 15 | [ ] | Scott Pilgrim vs The World (STEAM) | 9 | 12 | 75% (since fix) | Does not open (71%) | 56% | today | 62% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 16 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 45% | today | 45% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 17 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 40% | 12d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 18 | [ ] | Saints Row 2 (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 37% | today | 33% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 19 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 47% | 3d ago | 60% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 20 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 35% | 2d ago | 30% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 21 | [ ] | Vampire Survivors (EPIC) | 15 | 20 | 75% (last 20) | Does not open (64%) | 48% | 1d ago | 57% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 22 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | 13% | 2d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 23 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 9% | 1d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 24 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 51% | 8d ago | 72% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 25 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 12% | today | 8% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 26 | [ ] | eFootball™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 56% | today | 53% |  |
| 27 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 8% | 6d ago | 9% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 28 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 56% | 2d ago | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 29 | [ ] | Call of Duty: Black Ops II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 51% | today | 56% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 30 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 57% | 9d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 31 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 26% | 1d ago | 24% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 32 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 41% | 4d ago | 51% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 33 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (69%) | 0% | 6d ago | 0% | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 34 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (76%) | 9% | 4d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 35 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 56% | today | 50% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 36 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 7% | 24d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 37 | [ ] | Stumble Guys (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | 44% | today | 45% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 38 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 53% | 7d ago | 57% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 39 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 7% | 2d ago | 6% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 40 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 56% | 3d ago | 40% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 41 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (86%) | 56% | 1d ago | 42% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 42 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 18% | 19d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 43 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 25% | 14d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 44 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (66%) | 12% | 2d ago | 13% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 45 | [ ] | Dead Space 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 26% | 2d ago | 26% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 46 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 58% | 12d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 47 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | 0% | 41d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 48 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 8% | 4d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 49 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 30% | 6d ago | 38% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 50 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 0% | 37d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 51 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 10% | 20d ago | 18% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 52 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (56%) | 10% | 7d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 53 | [ ] | MECCHA CHAMELEON (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 51% | 2d ago | 50% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 54 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | 4d ago | 6% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 55 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (84%) | 7% | 2d ago | 11% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 56 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 0% | today | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 57 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (66%) | 8% | 6d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 58 | [ ] | Happy Wheels (STEAM) | 15 | 20 | 75% (last 20) | No graphics (52%) | 45% | today | 56% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 59 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (71%) | 21% | today | 19% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 60 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 28% | 11d ago | 35% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 61 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | 4% | 11d ago | 0% | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 62 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 12d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 63 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 6% | 2d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 64 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 0% | 23d ago | 0% | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 65 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 33% | 10d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 66 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 53% | 17d ago | 71% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 67 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 23% | today | 7% | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 68 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 33% | 9d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 69 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 8% | 16d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 70 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 18% | 5d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 71 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 27% | 1d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 72 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 12% | 2d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 73 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 30% | 3d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 74 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 29% | today | 40% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 75 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 11d ago | 10% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 76 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 26% | 1d ago | 29% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 77 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 46% | 9d ago | 38% | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 78 | [ ] | My Singing Monsters (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | 31% | today | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 79 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 48% | 1d ago | 55% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 80 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 45% | today | 40% | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 81 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 54% | 13d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 82 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 16d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 83 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 45% | 1d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 84 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 32% | 11d ago | 31% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 85 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (69%) | 34% | 11d ago | 55% | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 86 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 39% | 14d ago | 45% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 87 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (64%) | 46% | 1d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 88 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 0% | 1d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 89 | [ ] | [REDACTED] (EPIC) | 14 | 20 | 70% (last 20) | No graphics (44%) | 59% | 3d ago | 90% |  |
| 90 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 47% | 14d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |

## Probably does not work (136)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 22 | 23 | 96% (14d) | Does not open (100%) | n/a | today | n/a |  |
| 2 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 9d ago | n/a |  |
| 3 | [ ] | Counter-Strike 2 (STEAM) | 64 | 105 | 61% (since fix) | Does not open (67%) | 59% | 1d ago | 68% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [ ] | Bully: Scholarship Edition (STEAM) | 18 | 31 | 58% (14d) | Does not open (69%) | 27% | today | 26% |  |
| 5 | [ ] | Metro 2033 Redux (STEAM) | 13 | 25 | 52% (14d) | Does not open (75%) | 56% | 1d ago | 59% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 6 | [ ] | The Sims™ 4 (STEAM) | 25 | 42 | 60% (since fix) | Does not open (84%) | 52% | today | 52% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 7 | [ ] | Garry's Mod (STEAM) | 26 | 44 | 59% (since fix) | Does not open (83%) | 55% | today | 59% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 8 | [ ] | Mark of the Deep (EPIC) | 11 | 20 | 55% (last 20) | Does not open (87%) | 48% | 3d ago | 90% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 9 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 58% | today | 81% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 10 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 22% | 1d ago | 27% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 11 | [ ] | Until Then (STEAM) | 13 | 20 | 65% (last 20) | Does not open (90%) | 56% | today | 69% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 12 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 24 | 45 | 53% (since fix) | Does not open (77%) | 44% | today | 52% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 1d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 59% | 3d ago | 71% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 55% | today | 84% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 16 | [ ] | Watch_Dogs (STEAM) | 7 | 14 | 50% (since fix) | Does not open (86%) | 41% | 4d ago | 50% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 17 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 35d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 18 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | 46% | 1d ago | 40% |  |
| 19 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 31 | 68% (since fix) | Does not open (75%) | 47% | 5d ago | 41% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 20 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 57% | 8d ago | 89% |  |
| 21 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 13 | 22 | 59% (since fix) | Does not open (90%) | 43% | today | 38% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 22 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | 9d ago | n/a |  |
| 23 | [ ] | Art of Rally (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 55% | today | 91% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 24 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 58% | 1d ago | 53% |  |
| 25 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (45%) | 51% | today | 78% |  |
| 26 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 35% | 5d ago | 38% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 27 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 51% | today | 54% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 28 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 18% | 4d ago | 13% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 29 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 50% | 3d ago | 56% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 30 | [ ] | Max Payne 3 (STEAM) | 11 | 17 | 65% (since fix) | Does not open (88%) | 50% | today | 74% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 31 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 53% | 1d ago | 61% |  |
| 32 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 17d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 33 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 58d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 34 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 35% | today | 28% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 35 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 4d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 36 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 24d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 37 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 7d ago | n/a |  |
| 38 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 13d ago | n/a |  |
| 39 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 15d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 40 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 42d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 41 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 11d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 42 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (64%) | 38% | 5d ago | 58% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 43 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 37% | 6d ago | n/a |  |
| 44 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 50% | 5d ago | 63% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 45 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 31d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 46 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 4d ago | n/a |  |
| 47 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 39d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 48 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 57% | 1d ago | 61% |  |
| 49 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 27d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 50 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 25d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 51 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 15d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 52 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | 9d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 53 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 10% | 2d ago | 7% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 54 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (64%) | n/a | 36d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 55 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 27d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 56 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | n/a | 23d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 57 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 21d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 58 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | n/a | 12d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 59 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (78%) | n/a | 12d ago | n/a |  |
| 60 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 9d ago | n/a |  |
| 61 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 47% | 2d ago | 58% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 62 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 50% | 3d ago | 86% |  |
| 63 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 28% | 4d ago | 30% |  |
| 64 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | n/a | 1d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 65 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 10d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 66 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | n/a | 35d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 67 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (92%) | n/a | 2d ago | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 68 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | n/a | 15d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 69 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | n/a | 6d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 70 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 17% | 1d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 71 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 33% | 12d ago | 29% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 72 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 3d ago | n/a |  |
| 73 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 9d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 74 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 39% | 3d ago | 43% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 75 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 52% | today | 73% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 76 | [ ] | Path of Exile 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 54% | 2d ago | 67% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 77 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 46% | 1d ago | 62% |  |
| 78 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (77%) | n/a | 12d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 79 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | n/a | 3d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 80 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | n/a | 3d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 81 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 41d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 82 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | n/a | today | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 83 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | today | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 84 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 13d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 85 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 56% | today | 47% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 86 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 48% | 5d ago | 73% |  |
| 87 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 47% | 1d ago | n/a |  |
| 88 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 52% | 6d ago | 36% |  |
| 89 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 29d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 90 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 7d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 91 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 5d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 92 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 48d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 93 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 3d ago | n/a |  |
| 94 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 55% | 3d ago | 90% |  |
| 95 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 1d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 96 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 30d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 97 | [ ] | Metro Last Light Redux (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 22% | today | 13% |  |
| 98 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 32% | 6d ago | 30% |  |
| 99 | [ ] | Graveyard Keeper 2 (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 100 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 10d ago | n/a |  |
| 101 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 50% | today | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 102 | [ ] | Lost Planet: Extreme Condition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | n/a | 2d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 103 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 42% | 6d ago | 31% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 104 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 13d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 105 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 1d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 106 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | n/a | 2d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 107 | [ ] | SimCity 4 Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 3d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 108 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 33% | today | 41% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 109 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 57% | 1d ago | 60% |  |
| 110 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 47% | 1d ago | 62% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 111 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 6d ago | n/a |  |
| 112 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 47% | today | 45% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 113 | [ ] | Asphalt Legends  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (90%) | 56% | today | 45% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 114 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 50% | 9d ago | n/a |  |
| 115 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 33d ago | n/a |  |
| 116 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (58%) | 29% | today | 31% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 117 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 1d ago | n/a |  |
| 118 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 38% | 8d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 119 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 38% | today | 52% |  |
| 120 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 14d ago | n/a |  |
| 121 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 33% | 12d ago | n/a |  |
| 122 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 4d ago | n/a |  |
| 123 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (36%) | 53% | 4d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 124 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 56% | 38d ago | n/a |  |
| 125 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 15d ago | n/a |  |
| 126 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 19d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 127 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 128 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 3d ago | n/a |  |
| 129 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 8d ago | n/a |  |
| 130 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 36% | 3d ago | n/a |  |
| 131 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (94%) | 54% | 13d ago | 31% (drop) |  |
| 132 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 50% | 4d ago | 62% |  |
| 133 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 2d ago | n/a |  |
| 134 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 59% | today | 73% |  |
| 135 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 20d ago | n/a |  |
| 136 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | n/a | 3d ago | n/a |  |

## Fix shipped, waiting for ratings (15)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 3 | 2 | 3d ago |  |
| 2 | Trackmania (STEAM) | n/a | 7 | 1 | 4d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 3 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 4d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 21d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 5 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 9d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 6 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 8d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 7 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | today | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 8 | Rayman Legends (STEAM) | n/a | 4 | 4 | 2d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 6d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 21d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 11 | XCOM: Enemy Unknown (STEAM) | n/a | 3 | 2 | 4d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 12 | BattleBit Remastered (STEAM) | 2026-12-01 | 0 | 0 | 39d ago | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 13 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 1 | 1 | 5d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 14 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 7 | 6 | 4d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 15 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 4d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (275)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 76 | 101 | 75% (14d) | Does not open (60%) | 96% | today | 96% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 145 | 198 | 73% (since fix) | Does not open (87%) | 83% | today | 86% |  |
| 3 | [ ] | MONSTER HUNTER RISE (STEAM) | 52 | 79 | 66% (14d) | Does not open (81%) | 61% | today | 59% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 51 | 69 | 74% (14d) | Does not open (54%) | 86% | today | 89% |  |
| 5 | [ ] | Slay the Spire (STEAM) | 50 | 92 | 54% (14d) | Does not open (83%) | 67% | today | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 6 | [ ] | Halo: The Master Chief Collection (STEAM) | 19 | 35 | 54% (since fix) | Does not open (49%) | 90% | today | 90% |  |
| 7 | [ ] | Grand Theft Auto V (EPIC) | 32 | 34 | 94% (14d) | Does not open (88%) | 82% | 1d ago | 87% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 8 | [ ] | Valheim (STEAM) | 74 | 133 | 56% (since fix) | No graphics (53%) | 79% | today | 77% |  |
| 9 | [ ] | RimWorld (STEAM) | 29 | 38 | 76% (14d) | Does not open (57%) | 64% | today | 54% |  |
| 10 | [ ] | PEAK (STEAM) | 22 | 36 | 61% (14d) | Does not open (65%) | 78% | today | 86% |  |
| 11 | [ ] | ROB RUN (STEAM) | 21 | 35 | 60% (14d) | Does not open (80%) | 76% | today | 77% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 12 | [ ] | Assassin's Creed (STEAM) | 19 | 30 | 63% (14d) | Controller issues (70%) | 77% | today | 82% |  |
| 13 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 18 | 20 | 90% (14d) | Does not open (85%) | 75% | today | 84% |  |
| 14 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (34%) | 68% | 1d ago | 88% |  |
| 15 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 27 | 63% (14d) | Does not open (57%) | 88% | 1d ago | 85% |  |
| 16 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 96% | 1d ago | 97% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 17 | [ ] | DREDGE (EPIC) | 16 | 21 | 76% (14d) | Does not open (81%) | 63% | today | 84% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 18 | [ ] | Castlevania Advance Collection (STEAM) | 16 | 22 | 73% (14d) | Controller issues (96%) | 93% | today | 95% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 19 | [ ] | Lethal Company (STEAM) | 16 | 22 | 73% (14d) | Does not open (56%) | 87% | today | 85% |  |
| 20 | [ ] | Devil May Cry 5 (STEAM) | 15 | 24 | 63% (14d) | Does not open (82%) | 71% | today | 69% |  |
| 21 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 15 | 24 | 63% (14d) | Does not open (97%) | 62% | today | 100% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 22 | [ ] | Probably Stolen (STEAM) | 14 | 28 | 50% (14d) | Does not open (59%) | 83% | 1d ago | 89% |  |
| 23 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 87% | today | 85% |  |
| 24 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 67% | 5d ago | 64% |  |
| 25 | [ ] | Pathogenic (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 64% | 2d ago | 62% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 26 | [ ] | Overcooked! 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (93%) | 73% | today | 100% |  |
| 27 | [ ] | Euro Truck Simulator 2 (STEAM) | 12 | 21 | 57% (14d) | Does not open (66%) | 66% | 2d ago | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 28 | [ ] | Assetto Corsa (STEAM) | 12 | 24 | 50% (14d) | Controller issues (46%) | 82% | today | 85% |  |
| 29 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 20 | 60% (14d) | Does not open (64%) | 77% | 1d ago | 74% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 30 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 45 | 60% (since fix) | Does not open (77%) | 84% | 4d ago | 84% |  |
| 31 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (62%) | 71% | 5d ago | 72% |  |
| 32 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 69% | today | 71% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 33 | [ ] | Call of Duty: Black Ops III (STEAM) | 11 | 22 | 50% (14d) | Does not open (77%) | 84% | today | 82% |  |
| 34 | [ ] | Quake (STEAM) | 11 | 21 | 52% (14d) | Does not open (60%) | 70% | today | 75% |  |
| 35 | [ ] | WendyQuest (STEAM) | 11 | 22 | 50% (14d) | Does not open (79%) | 75% | today | 57% |  |
| 36 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (90%) | 89% | 2d ago | 96% |  |
| 37 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (34%) | 72% | today | 75% |  |
| 38 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 66% | today | 81% |  |
| 39 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (63%) | 90% | 2d ago | 93% |  |
| 40 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (61%) | 74% | 2d ago | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 41 | [ ] | Moonstone Island (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (60%) | 78% | 1d ago | 62% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 42 | [ ] | FINAL FANTASY (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 80% | 1d ago | 80% |  |
| 43 | [ ] | BeamNG.drive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 68% | 1d ago | 69% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 44 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 72% | today | 69% |  |
| 45 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 10d ago | 100% |  |
| 46 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 87% | today | 88% |  |
| 47 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (68%) | 61% | 3d ago | 81% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 48 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 85% | 1d ago | 85% |  |
| 49 | [ ] | Alabaster Dawn (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (42%) | 84% | 1d ago | 76% |  |
| 50 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (52%) | 67% | 7d ago | 67% |  |
| 51 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 76% | 2d ago | 84% |  |
| 52 | [ ] | Grand Theft Auto: Vice City (STEAM) | 10 | 20 | 50% (last 20) | Does not open (35%) | 89% | 1d ago | 97% |  |
| 53 | [ ] | Far Cry® 3 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 61% | 1d ago | 57% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 54 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 97% | 3d ago | 97% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 55 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (65%) | 86% | today | 73% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 56 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (61%) | 82% | today | 85% |  |
| 57 | [ ] | Castlevania Anniversary Collection (EPIC) | 10 | 20 | 50% (last 20) | Does not open (72%) | 65% | 1d ago | 91% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 58 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 77% | 2d ago | 85% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 59 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 63% | 5d ago | 88% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 60 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (52%) | 98% | 2d ago | 96% |  |
| 61 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 71% | 2d ago | 61% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 62 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (88%) | 61% | 1d ago | 54% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 63 | [ ] | Stellar Blade™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (54%) | 88% | 1d ago | 95% |  |
| 64 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (64%) | 87% | 2d ago | 87% |  |
| 65 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 78% | 1d ago | 76% |  |
| 66 | [ ] | Fallout: New Vegas PCR (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 76% | today | 89% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 67 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 80% | today | 81% |  |
| 68 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (78%) | 84% | 13d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 69 | [ ] | SurrounDead (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 81% | today | 77% |  |
| 70 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (66%) | 61% | today | 85% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 71 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (44%) | 87% | 5d ago | 93% |  |
| 72 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 91% | today | 93% |  |
| 73 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 84% | 7d ago | 97% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 74 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 64% | 1d ago | 93% |  |
| 75 | [ ] | Loftia (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 62% | today | 55% |  |
| 76 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 75% | 4d ago | 76% |  |
| 77 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 65% | 3d ago | 88% |  |
| 78 | [ ] | Hollow Knight: Silksong (GOG) | 11 | 20 | 55% (last 20) | Does not open (70%) | 69% | today | 80% |  |
| 79 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (70%) | 62% | today | 65% |  |
| 80 | [ ] | Resident Evil 4 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 80% | 1d ago | 78% |  |
| 81 | [ ] | In Stars And Time (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (47%) | 81% | today | 64% |  |
| 82 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 86% | today | 88% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 83 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 84% | 21d ago | 71% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 84 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 67% | today | 73% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 85 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 66% | 2d ago | 79% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 86 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 89% | 1d ago | 89% |  |
| 87 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 64% | 1d ago | 95% |  |
| 88 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 60% | 2d ago | 74% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 89 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 71% | today | 77% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 90 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 76% | 1d ago | 75% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 91 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 80% | 1d ago | 80% |  |
| 92 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 62% | 5d ago | 82% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 93 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 76% | today | 82% |  |
| 94 | [ ] | Unturned (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 77% | 1d ago | 76% |  |
| 95 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 82% | 2d ago | 79% |  |
| 96 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 76% | today | 92% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 97 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 73% | today | 79% |  |
| 98 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 91% | 2d ago | n/a |  |
| 99 | [ ] | Poppy Playtime (STEAM) | 12 | 20 | 60% (last 20) | Does not open (59%) | 62% | 1d ago | 64% |  |
| 100 | [ ] | Chained Echoes (GOG) | 12 | 20 | 60% (last 20) | Does not open (60%) | 70% | today | 69% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 101 | [ ] | PlateUp! (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 85% | 2d ago | 91% |  |
| 102 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 74% | 2d ago | 81% |  |
| 103 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | No graphics (50%) | 92% | 1d ago | 82% |  |
| 104 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (77%) | 65% | 3d ago | 95% |  |
| 105 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 75% | 1d ago | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 106 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (56%) | 66% | today | 79% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 107 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 79% | 2d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 108 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 94% | today | 95% |  |
| 109 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 71% | 10d ago | 73% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 110 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 81% | 12d ago | 91% |  |
| 111 | [ ] | Tails of Iron (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 93% | 1d ago | 92% |  |
| 112 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 77% | 4d ago | 73% |  |
| 113 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 90% | 2d ago | n/a |  |
| 114 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 83% | 3d ago | 80% |  |
| 115 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 64% | 6d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 116 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 67% | 7d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 117 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 76% | 2d ago | 76% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 118 | [ ] | Dead by Daylight (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 62% | 2d ago | 47% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 119 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 68% | 2d ago | 71% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 120 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (85%) | 75% | 5d ago | 100% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 121 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 62% | today | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 122 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 82% | 4d ago | 100% |  |
| 123 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 84% | 2d ago | 85% |  |
| 124 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 81% | 3d ago | 90% |  |
| 125 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 2d ago | 92% |  |
| 126 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 86% | 5d ago | 87% |  |
| 127 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (45%) | 81% | 4d ago | 87% |  |
| 128 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 93% | 18d ago | n/a |  |
| 129 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 95% | today | 95% |  |
| 130 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 76% | 24d ago | 71% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 131 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 62% | 10d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 132 | [ ] | Sonic Origins (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 77% | 2d ago | 79% |  |
| 133 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (85%) | 96% | 1d ago | 93% |  |
| 134 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 71% | 2d ago | 62% |  |
| 135 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 68% | 2d ago | 67% |  |
| 136 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 74% | today | 84% |  |
| 137 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (40%) | 81% | today | 81% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 138 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 89% | 4d ago | 86% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 139 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (40%) | 86% | today | 92% |  |
| 140 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (56%) | 100% | 4d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 141 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 75% | 1d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 142 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (56%) | 88% | 2d ago | 86% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 143 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 75% | 5d ago | 70% |  |
| 144 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 88% | today | 92% |  |
| 145 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 67% | 4d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 146 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 97% | today | 100% |  |
| 147 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 79% | 2d ago | 90% |  |
| 148 | [ ] | Dead Rising 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 71% | today | 67% |  |
| 149 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 89% | 2d ago | 89% |  |
| 150 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 10 | 20 | 50% (last 20) | Does not open (43%) | 93% | today | 92% |  |
| 151 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 72% | today | 85% |  |
| 152 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 93% | 7d ago | 93% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 153 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 89% | 5d ago | 93% |  |
| 154 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (83%) | 62% | 3d ago | 73% |  |
| 155 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (60%) | 80% | 8d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 156 | [ ] | Sonic Generations (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 65% | 2d ago | 74% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 157 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (76%) | 76% | 5d ago | 70% |  |
| 158 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 61% | 11d ago | n/a |  |
| 159 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 92% | 2d ago | 85% |  |
| 160 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 70% | 6d ago | n/a |  |
| 161 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 88% | 7d ago | 90% |  |
| 162 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 86% | 9d ago | 83% |  |
| 163 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 97% | 8d ago | 95% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 164 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 75% | 3d ago | 79% |  |
| 165 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 77% | 2d ago | n/a |  |
| 166 | [ ] | Opus Magnum (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 100% | 2d ago | n/a |  |
| 167 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 72% | today | 80% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 168 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 61% | today | 42% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 169 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 14d ago | n/a |  |
| 170 | [ ] | Call of Juarez Gunslinger (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 65% | 4d ago | 62% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 171 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 69% | 3d ago | 71% |  |
| 172 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (52%) | 60% | 5d ago | 59% |  |
| 173 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (76%) | 63% | today | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 174 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 88% | 2d ago | 100% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 175 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 67% | today | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 176 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | 1d ago | 64% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 177 | [ ] | Isekai: Waifu Overlord (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 84% | 2d ago | 87% |  |
| 178 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (40%) | 97% | 1d ago | 92% |  |
| 179 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 74% | 8d ago | 85% |  |
| 180 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 76% | 2d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 181 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 83% | 12d ago | 58% (drop) |  |
| 182 | [ ] | Torchlight II (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 82% | today | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 183 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 61% | 7d ago | 71% |  |
| 184 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 83% | today | 88% |  |
| 185 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (64%) | 75% | 7d ago | 64% |  |
| 186 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (57%) | 93% | 5d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 187 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 84% | 15d ago | 93% |  |
| 188 | [ ] | CrossCode (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 73% | 1d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 189 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 78% | 1d ago | 85% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 190 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | today | n/a |  |
| 191 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (45%) | 79% | 11d ago | 70% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 192 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (59%) | 81% | 6d ago | 71% |  |
| 193 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 2d ago | n/a |  |
| 194 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 3d ago | 100% |  |
| 195 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | 90% | 3d ago | n/a |  |
| 196 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 65% | 5d ago | 64% |  |
| 197 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 61% | 8d ago | 64% |  |
| 198 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 82% | 1d ago | 79% |  |
| 199 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 91% | today | 86% |  |
| 200 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 67% | 8d ago | 75% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 201 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 81% | 11d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 202 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 87% | 5d ago | 100% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 203 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 70% | today | 73% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 204 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 78% | 9d ago | 69% |  |
| 205 | [ ] | Warframe (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 84% | today | 88% |  |
| 206 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 88% | today | 86% |  |
| 207 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 79% | 5d ago | 86% |  |
| 208 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 67% | 6d ago | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 209 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 93% | 27d ago | 90% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 210 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 63% | 4d ago | 60% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 211 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 86% | today | 87% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 212 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 78% | 11d ago | n/a |  |
| 213 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (54%) | 73% | 2d ago | 86% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 214 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 65% | 1d ago | 60% |  |
| 215 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 93% | 2d ago | 90% |  |
| 216 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 63% | today | 62% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 217 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (60%) | 71% | 15d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 218 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 62% | 3d ago | 92% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 219 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 80% | 12d ago | n/a |  |
| 220 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (90%) | 77% | 14d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 221 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 12d ago | n/a |  |
| 222 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (50%) | 92% | 4d ago | 91% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 223 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 96% | 3d ago | 100% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 224 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 62% | 1d ago | n/a |  |
| 225 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 88% | today | 92% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 226 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 64% | 1d ago | n/a |  |
| 227 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (76%) | 93% | 1d ago | 89% |  |
| 228 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 94% | 1d ago | 95% |  |
| 229 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (71%) | 67% | 11d ago | n/a |  |
| 230 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 64% | 12d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 231 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 70% | 4d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 232 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 89% | 11d ago | 93% | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 233 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 12d ago | n/a |  |
| 234 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 68% | 15d ago | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 235 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 77% | 26d ago | n/a |  |
| 236 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 68% | 2d ago | 68% |  |
| 237 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 93% | 30d ago | n/a |  |
| 238 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 83% | 9d ago | n/a |  |
| 239 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (53%) | 86% | 7d ago | n/a |  |
| 240 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 90% | 1d ago | 93% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 241 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | 80% | 2d ago | n/a |  |
| 242 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 70% | today | n/a |  |
| 243 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 80% | 8d ago | 80% |  |
| 244 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 88% | 9d ago | 80% |  |
| 245 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 76% | 2d ago | 91% |  |
| 246 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 60% | 3d ago | n/a |  |
| 247 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 65% | today | 60% |  |
| 248 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 83% | 5d ago | n/a |  |
| 249 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 73% | 12d ago | 89% |  |
| 250 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 81% | 2d ago | 82% |  |
| 251 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 75% | 3d ago | n/a |  |
| 252 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 73% | 15d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 253 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 67% | 8d ago | n/a |  |
| 254 | [ ] | Sid Meier's Civilization VI (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 64% | 1d ago | 83% |  |
| 255 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 82% | 4d ago | n/a |  |
| 256 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 75% | 10d ago | n/a |  |
| 257 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 92% | 7d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 258 | [ ] | Sonic Frontiers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 84% | 1d ago | 83% |  |
| 259 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 70% | today | 69% |  |
| 260 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | 80% | 3d ago | n/a |  |
| 261 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (73%) | 75% | 6d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 262 | [ ] | GOD EATER RESURRECTION (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 92% | 2d ago | 91% |  |
| 263 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 80% | 18d ago | n/a |  |
| 264 | [ ] | Nex Machina (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 94% | today | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 265 | [ ] | Shank 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 90% | today | n/a |  |
| 266 | [ ] | Danganronpa Another Episode: Ultra Despair Girls (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 83% | 3d ago | n/a |  |
| 267 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 10 | 20 | 50% (last 20) | Does not open (94%) | 100% | 1d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 268 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 84% | 5d ago | 82% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 269 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 69% | 8d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 270 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 92% | 4d ago | 94% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 271 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 87% | 3d ago | 90% |  |
| 272 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 73% | today | 79% |  |
| 273 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 88% | 10d ago | n/a |  |
| 274 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (70%) | 90% | 5d ago | n/a |  |
| 275 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 62% | 2d ago | 36% (drop) | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |

## Recently recovered (394)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 1037 | 2026-12-04 | 1326 | 67% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Half-Life (STEAM) | 331 | 2026-11-09 | 583 | 67% |  |
| 3 | [x] | Grim Dawn (STEAM) | 324 | 2026-11-08 | 424 | 78% |  |
| 4 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 274 | 2026-11-14 | 456 | 81% |  |
| 5 | [x] | MONSTER HUNTER RISE (STEAM) | 249 | 2026-11-17 | 529 | 61% |  |
| 6 | [x] | Welcome to Elderfield (STEAM) | 248 | 2026-12-08 | 312 | 53% |  |
| 7 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 202 | 2026-11-09 | 351 | 69% |  |
| 8 | [x] | Alan Wake (STEAM) | 173 | 2026-11-14 | 213 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | Geometry Dash (STEAM) | 168 | 2026-11-11 | 470 | 72% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 10 | [x] | DREDGE (EPIC) | 166 | 2026-12-06 | 209 | 63% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 11 | [x] | Buckshot Roulette (STEAM) | 165 | 2026-12-04 | 379 | 66% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 12 | [x] | BeamNG.drive (STEAM) | 151 | 2026-11-09 | 194 | 68% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 13 | [x] | Castlevania Advance Collection (STEAM) | 128 | 2026-11-09 | 200 | 93% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 14 | [x] | Team Fortress 2 (STEAM) | 125 | 2026-11-09 | 219 | 79% |  |
| 15 | [x] | Hogwarts Legacy (STEAM) | 119 | 2026-12-03 | 179 | 39% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 16 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 84% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 17 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 119 | 2026-11-09 | 156 | 96% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 18 | [x] | Sid Meier's Civilization V (STEAM) | 119 | 2026-11-10 | 143 | 71% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 19 | [x] | BioShock (STEAM) | 118 | 2026-11-09 | 252 | 69% |  |
| 20 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 115 | 2026-11-29 | 187 | 78% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 21 | [x] | Euro Truck Simulator 2 (STEAM) | 103 | 2026-11-23 | 190 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 22 | [x] | OMORI (STEAM) | 103 | 2026-12-07 | 141 | 51% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 23 | [x] | Saints Row 2 (STEAM) | 101 | 2026-12-08 | 123 | 33% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 24 | [x] | Call of Duty: Black Ops (STEAM) | 95 | 2026-11-13 | 120 | 25% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 25 | [x] | Catherine Classic (STEAM) | 92 | 2026-12-04 | 159 | 68% |  |
| 26 | [x] | Far Cry® 3 (STEAM) | 90 | 2026-12-04 | 104 | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 27 | [x] | BioShock Remastered (EPIC) | 86 | 2026-12-07 | 131 | 61% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 28 | [x] | Pathogenic (STEAM) | 85 | 2026-12-07 | 200 | 64% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 29 | [x] | Peggle Deluxe (STEAM) | 84 | 2026-12-08 | 112 | 61% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 30 | [x] | Grand Theft Auto V (EPIC) | 79 | 2026-11-09 | 85 | 82% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 31 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 129 | 68% |  |
| 32 | [x] | Cave Story+ (STEAM) | 77 | 2026-11-09 | 83 | 86% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 33 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 76 | 2026-11-23 | 93 | 77% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 34 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 80 | 76% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 35 | [x] | Mirror's Edge (STEAM) | 74 | 2026-11-09 | 147 | 66% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 36 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 74 | 2026-11-15 | 117 | 85% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 37 | [x] | Order of the Sinking Star (STEAM) | 73 | 2026-11-09 | 114 | 56% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 38 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 72 | 2026-11-09 | 116 | 78% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 39 | [x] | Horizon Chase Turbo (EPIC) | 71 | 2026-12-03 | 215 | 70% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 40 | [x] | Assassin's Creed II (STEAM) | 70 | 2026-11-10 | 73 | 52% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 41 | [x] | DOOM 3: BFG Edition (STEAM) | 69 | 2026-11-09 | 112 | 71% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 42 | [x] | The Witcher: Enhanced Edition (STEAM) | 68 | 2026-11-09 | 92 | 82% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 43 | [x] | Transistor (STEAM) | 68 | 2026-12-03 | 77 | 50% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 44 | [x] | Fallout: New Vegas PCR (STEAM) | 67 | 2026-11-20 | 98 | 76% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 45 | [x] | Diablo® IV (STEAM) | 67 | 2026-11-11 | 87 | 57% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 46 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 62 | 2026-11-09 | 113 | 74% |  |
| 47 | [x] | ROB RUN (STEAM) | 62 | 2026-11-17 | 93 | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 48 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 61 | 2026-12-06 | 132 | 68% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 49 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 93 | 74% |  |
| 50 | [x] | Stardew Valley (GOG) | 60 | 2026-11-11 | 105 | 78% |  |
| 51 | [x] | American Truck Simulator (STEAM) | 60 | 2026-11-09 | 96 | 71% |  |
| 52 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 87 | 66% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 53 | [x] | Necesse (STEAM) | 60 | 2026-11-22 | 70 | 67% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 54 | [x] | MapleStory (STEAM) | 60 | 2026-12-08 | 65 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 55 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 59 | 2026-11-09 | 78 | 97% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 56 | [x] | POSTAL 2 (STEAM) | 58 | 2026-12-08 | 110 | 57% |  |
| 57 | [x] | Spyro™ Reignited Trilogy (STEAM) | 57 | 2026-11-09 | 103 | 85% |  |
| 58 | [x] | Moonstone Island (STEAM) | 57 | 2026-11-09 | 83 | 78% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 59 | [x] | Quake (STEAM) | 56 | 2026-11-09 | 161 | 70% |  |
| 60 | [x] | GRID (STEAM) | 54 | 2026-11-21 | 72 | 42% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 61 | [x] | Moonlighter (EPIC) | 53 | 2026-11-09 | 56 | 86% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 62 | [x] | Need for Speed: Hot Pursuit (STEAM) | 52 | 2026-11-09 | 86 | 74% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 63 | [x] | Brawlhalla (STEAM) | 51 | 2026-11-09 | 110 | 64% |  |
| 64 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 51 | 2026-11-09 | 94 | 93% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 65 | [x] | A Plague Tale: Innocence (EPIC) | 51 | 2026-12-05 | 86 | 72% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 66 | [x] | Age of Empires II: Definitive Edition (STEAM) | 51 | 2026-11-10 | 73 | 68% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 67 | [x] | Disgaea 5 Complete (STEAM) | 51 | 2026-11-09 | 58 | 84% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 68 | [x] | MIO: Memories in Orbit (STEAM) | 49 | 2026-11-09 | 99 | 94% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 69 | [x] | Call of Duty: World at War (STEAM) | 49 | 2026-11-09 | 65 | 68% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 70 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 396 | 74% |  |
| 71 | [x] | Ballionaire (STEAM) | 48 | 2026-11-09 | 96 | 85% |  |
| 72 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 48 | 2026-11-29 | 69 | 63% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 73 | [x] | Absolute Drift (EPIC) | 46 | 2026-12-05 | 199 | 62% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 74 | [x] | Psychonauts (STEAM) | 46 | 2026-11-09 | 114 | 92% |  |
| 75 | [x] | Caravan SandWitch (EPIC) | 46 | 2026-11-09 | 93 | 67% |  |
| 76 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 46 | 2026-11-09 | 84 | 55% |  |
| 77 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 82% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 78 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 46 | 2026-12-08 | 76 | 62% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 79 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 72 | 74% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 80 | [x] | Watch_Dogs 2 (STEAM) | 46 | 2026-11-30 | 57 | 71% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 81 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 45 | 2026-11-25 | 58 | 89% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 82 | [x] | Bloodstained: Ritual of the Night (EPIC) | 44 | 2026-12-08 | 93 | 61% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 83 | [x] | Fable - The Lost Chapters (STEAM) | 44 | 2026-11-09 | 77 | 81% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 84 | [x] | Poppy Playtime (STEAM) | 43 | 2026-12-08 | 80 | 62% |  |
| 85 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 42 | 2026-12-06 | 59 | 62% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 86 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 42 | 2026-11-09 | 58 | 84% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 87 | [x] | Hollow Knight: Silksong (GOG) | 41 | 2026-12-04 | 73 | 69% |  |
| 88 | [x] | Castlevania Anniversary Collection (EPIC) | 40 | 2026-12-07 | 99 | 65% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 89 | [x] | Oxygen Not Included (STEAM) | 40 | 2026-11-11 | 67 | 73% |  |
| 90 | [x] | STEINS;GATE (STEAM) | 38 | 2026-11-09 | 74 | 84% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 91 | [x] | Fallout (STEAM) | 38 | 2026-12-08 | 68 | 60% |  |
| 92 | [x] | HELLDIVERS™ (STEAM) | 38 | 2026-11-30 | 51 | 63% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 93 | [x] | Sovereign Tower (STEAM) | 37 | 2026-11-09 | 83 | 82% |  |
| 94 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 37 | 2026-11-09 | 66 | 87% |  |
| 95 | [x] | METAL SLUG 3 (STEAM) | 37 | 2026-11-24 | 49 | 67% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 96 | [x] | A Plague Tale: Innocence (STEAM) | 37 | 2026-12-05 | 41 | 67% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 97 | [x] | Firewatch (STEAM) | 36 | 2026-11-10 | 95 | 95% |  |
| 98 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 36 | 2026-11-09 | 74 | 77% |  |
| 99 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 36 | 2026-12-03 | 73 | 74% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 100 | [x] | Starbound (STEAM) | 36 | 2026-11-09 | 67 | 91% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 101 | [x] | Street Fighter™ 6 (STEAM) | 36 | 2026-11-09 | 54 | 74% |  |
| 102 | [x] | Alex Kidd in Miracle World DX (EPIC) | 36 | 2026-12-06 | 46 | 75% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 103 | [x] | SurrounDead (STEAM) | 35 | 2026-11-09 | 64 | 81% |  |
| 104 | [x] | TBH: Task Bar Hero (STEAM) | 35 | 2026-11-09 | 61 | 76% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 105 | [x] | Sonic Generations (STEAM) | 35 | 2026-12-03 | 43 | 65% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 106 | [x] | Dead by Daylight (STEAM) | 35 | 2026-11-09 | 42 | 62% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 107 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 33 | 2026-11-09 | 69 | 82% |  |
| 108 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 33 | 2026-11-09 | 53 | 94% |  |
| 109 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 53 | 89% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 110 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 43 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 111 | [x] | Vital Shell (STEAM) | 32 | 2026-11-09 | 83 | 82% |  |
| 112 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 58 | 87% |  |
| 113 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 56 | 65% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 114 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 32 | 2026-11-09 | 38 | 79% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 115 | [x] | Gunfire Reborn (STEAM) | 32 | 2026-11-09 | 37 | 93% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 116 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 103 | 65% |  |
| 117 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 69 | 86% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 118 | [x] | Okami HD (STEAM) | 31 | 2026-11-09 | 63 | 98% |  |
| 119 | [x] | COCOON (STEAM) | 31 | 2026-11-09 | 58 | 86% |  |
| 120 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 52 | 79% |  |
| 121 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 31 | 2026-11-09 | 51 | 76% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 122 | [x] | L.A. Noire (STEAM) | 31 | 2026-11-24 | 41 | 71% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 123 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 73 | 66% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 124 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 73 | 80% |  |
| 125 | [x] | Being a DIK (STEAM) | 30 | 2026-11-09 | 70 | 80% |  |
| 126 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 68 | 79% |  |
| 127 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 30 | 2026-11-09 | 56 | 62% |  |
| 128 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 30 | 2026-11-17 | 52 | 73% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 129 | [x] | Darksiders (STEAM) | 30 | 2026-11-09 | 43 | 68% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 130 | [x] | Supermarket Together (STEAM) | 30 | 2026-11-18 | 38 | 76% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 131 | [x] | Overwatch® (STEAM) | 30 | 2026-11-10 | 35 | 71% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 132 | [x] | Digimon World: Next Order (STEAM) | 29 | 2026-11-09 | 64 | 94% |  |
| 133 | [x] | Age of Empires II (2013) (STEAM) | 29 | 2026-11-09 | 48 | 81% |  |
| 134 | [x] | Metro 2033 (STEAM) | 29 | 2026-11-29 | 45 | 69% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 135 | [x] | Borderlands: The Pre-Sequel (STEAM) | 28 | 2026-11-09 | 64 | 78% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 136 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 54 | 79% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 137 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 28 | 2026-11-09 | 50 | 53% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 138 | [x] | Borderlands 3 (STEAM) | 27 | 2026-11-09 | 62 | 92% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 139 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 56 | 86% |  |
| 140 | [x] | River City Girls (EPIC) | 27 | 2026-12-08 | 55 | 62% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 141 | [x] | Prince of Persia: The Sands of Time (STEAM) | 27 | 2026-11-09 | 48 | 83% |  |
| 142 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 27 | 2026-11-09 | 46 | 82% |  |
| 143 | [x] | Breathedge (STEAM) | 27 | 2026-11-23 | 44 | 83% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 144 | [x] | Max Payne (STEAM) | 27 | 2026-11-09 | 43 | 71% |  |
| 145 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 38 | 67% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 146 | [x] | Yakuza: Like a Dragon (STEAM) | 27 | 2026-11-09 | 37 | 68% |  |
| 147 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 26 | 2026-11-09 | 50 | 93% |  |
| 148 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 26 | 2026-11-09 | 47 | 81% |  |
| 149 | [x] | Sonic Origins (STEAM) | 26 | 2026-11-09 | 45 | 77% |  |
| 150 | [x] | Secrets of Grindea (STEAM) | 26 | 2026-11-09 | 44 | 88% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 151 | [x] | Aggelos (STEAM) | 26 | 2026-11-09 | 43 | 88% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 152 | [x] | Dead Rising 2 (STEAM) | 26 | 2026-11-09 | 41 | 71% |  |
| 153 | [x] | Gambonanza (STEAM) | 26 | 2026-11-09 | 41 | 91% |  |
| 154 | [x] | Dishonored 2 (STEAM) | 26 | 2026-11-09 | 37 | 71% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 155 | [x] | Metro: Last Light Complete Edition (STEAM) | 26 | 2026-11-10 | 34 | 61% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 156 | [x] | Russian Fishing 4 (STEAM) | 26 | 2026-12-01 | 32 | 63% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 157 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 26 | 2026-11-09 | 30 | 93% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 158 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 26 | 2026-11-19 | 28 | 76% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 159 | [x] | Alien: Isolation (EPIC) | 25 | 2026-12-06 | 61 | 65% |  |
| 160 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 83% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 161 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 48 | 83% |  |
| 162 | [x] | Need for Speed™ Rivals (STEAM) | 25 | 2026-11-10 | 47 | 65% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 163 | [x] | Heavy Rain (STEAM) | 25 | 2026-11-09 | 46 | 88% |  |
| 164 | [x] | Call of Juarez Gunslinger (STEAM) | 25 | 2026-11-09 | 39 | 65% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 165 | [x] | Digimon Survive (STEAM) | 25 | 2026-11-09 | 36 | 96% |  |
| 166 | [x] | CrossCode (GOG) | 25 | 2026-11-09 | 32 | 73% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 167 | [x] | Monster Hunter Wilds (STEAM) | 25 | 2026-11-09 | 26 | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 168 | [x] | Red Dead Redemption (STEAM) | 25 | 2026-11-09 | 25 | 38% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 169 | [x] | Resident Evil Revelations 2 (STEAM) | 24 | 2026-11-09 | 50 | 91% |  |
| 170 | [x] | Resident Evil Village (STEAM) | 24 | 2026-11-09 | 43 | 89% |  |
| 171 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 24 | 2026-11-09 | 42 | 81% |  |
| 172 | [x] | Opus Magnum (STEAM) | 24 | 2026-12-05 | 36 | 100% |  |
| 173 | [x] | SnowRunner (STEAM) | 24 | 2026-11-09 | 35 | 86% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 174 | [x] | Jade Empire: Special Edition (GOG) | 24 | 2026-11-09 | 32 | 88% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 175 | [x] | Elite Dangerous (STEAM) | 24 | 2026-12-06 | 25 | 64% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 176 | [x] | Tomb Raider: Anniversary (STEAM) | 23 | 2026-11-09 | 52 | 85% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 177 | [x] | Ace Attorney Investigations Collection (STEAM) | 23 | 2026-11-09 | 46 | 88% |  |
| 178 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 39 | 77% |  |
| 179 | [x] | One-armed robber (STEAM) | 23 | 2026-11-09 | 38 | 69% |  |
| 180 | [x] | Romestead (STEAM) | 23 | 2026-12-08 | 36 | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 181 | [x] | Ratatan (STEAM) | 23 | 2026-11-09 | 35 | 86% |  |
| 182 | [x] | Loftia (STEAM) | 23 | 2026-12-08 | 34 | 62% |  |
| 183 | [x] | Return to Monkey Island (STEAM) | 23 | 2026-11-09 | 34 | 76% |  |
| 184 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 23 | 2026-11-15 | 33 | 62% |  |
| 185 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 186 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 81 | 64% |  |
| 187 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 56 | 81% |  |
| 188 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 22 | 2026-12-05 | 55 | 64% |  |
| 189 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 22 | 2026-11-09 | 48 | 91% |  |
| 190 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 45 | 70% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 191 | [x] | Gauntlet™  (STEAM) | 22 | 2026-11-11 | 40 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 192 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 62% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 193 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 67% |  |
| 194 | [x] | FINAL FANTASY VII (2013) (STEAM) | 22 | 2026-11-09 | 39 | 64% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 195 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 32 | 76% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 196 | [x] | Capcom Arcade Stadium (STEAM) | 22 | 2026-11-09 | 30 | 75% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 197 | [x] | Mass Effect (2007) (STEAM) | 22 | 2026-12-05 | 29 | 67% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 198 | [x] | Amnesia: The Dark Descent (STEAM) | 21 | 2026-11-09 | 58 | 88% |  |
| 199 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 53 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 200 | [x] | Earthion (STEAM) | 21 | 2026-11-09 | 43 | 100% |  |
| 201 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 21 | 2026-11-15 | 39 | 74% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 202 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 21 | 2026-11-09 | 38 | 86% |  |
| 203 | [x] | Control Ultimate Edition (GOG) | 21 | 2026-11-09 | 37 | 62% |  |
| 204 | [x] | Trailmakers (STEAM) | 21 | 2026-11-09 | 37 | 97% |  |
| 205 | [x] | Zero Escape: The Nonary Games (STEAM) | 21 | 2026-11-09 | 36 | 76% |  |
| 206 | [x] | Lucid Blocks (STEAM) | 21 | 2026-11-30 | 32 | 64% |  |
| 207 | [x] | Blood Omen: Legacy of Kain (GOG) | 21 | 2026-12-07 | 28 | 62% | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 208 | [x] | Cyberpunk 2077 (EPIC) | 21 | 2026-11-29 | 24 | 66% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 209 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 63% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 210 | [x] | Titanfall® 2 (STEAM) | 20 | 2026-11-09 | 46 | 68% |  |
| 211 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 44 | 90% |  |
| 212 | [x] | Hero Siege (STEAM) | 20 | 2026-11-09 | 41 | 78% |  |
| 213 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 73% |  |
| 214 | [x] | Limbus Company (STEAM) | 20 | 2026-11-09 | 35 | 91% |  |
| 215 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 20 | 2026-12-04 | 31 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 216 | [x] | Ultimate Custom Night (STEAM) | 20 | 2026-11-29 | 31 | 80% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 217 | [x] | Hotline Miami (GOG) | 20 | 2026-11-18 | 28 | 77% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 218 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 219 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 220 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 91% |  |
| 221 | [x] | Tabletop Simulator (STEAM) | 19 | 2026-11-09 | 32 | 75% |  |
| 222 | [x] | No More Heroes (STEAM) | 19 | 2026-12-07 | 31 | 61% |  |
| 223 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 89% |  |
| 224 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 26 | 84% |  |
| 225 | [x] | Maneater (STEAM) | 19 | 2026-11-29 | 25 | 70% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 226 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 58% |  |
| 227 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 42% |  |
| 228 | [x] | Worms W.M.D (STEAM) | 18 | 2026-11-09 | 40 | 96% |  |
| 229 | [x] | Cat Mail Co. (STEAM) | 18 | 2026-11-09 | 37 | 100% |  |
| 230 | [x] | Hatred (STEAM) | 18 | 2026-11-09 | 34 | 83% |  |
| 231 | [x] | Subnautica 2 (STEAM) | 18 | 2026-11-15 | 28 | 96% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 232 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 23 | 56% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 233 | [x] | Crab Game (STEAM) | 18 | 2026-11-09 | 22 | 67% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 234 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 235 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 236 | [x] | Saints Row IV Re-Elected (EPIC) | 17 | 2026-12-08 | 60 | 64% |  |
| 237 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 46 | 53% |  |
| 238 | [x] | Deponia (STEAM) | 17 | 2026-11-09 | 46 | 86% |  |
| 239 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 39 | 52% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 240 | [x] | The Bazaar (STEAM) | 17 | 2026-11-09 | 39 | 78% |  |
| 241 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 2026-11-09 | 37 | 92% |  |
| 242 | [x] | Backpack Battles (STEAM) | 17 | 2026-11-09 | 34 | 82% |  |
| 243 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 17 | 2026-11-09 | 34 | n/a |  |
| 244 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 34 | 65% |  |
| 245 | [x] | GOD EATER RESURRECTION (STEAM) | 17 | 2026-11-09 | 31 | 92% |  |
| 246 | [x] | My Summer Car (STEAM) | 17 | 2026-12-07 | 31 | 61% |  |
| 247 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 248 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 26 | 78% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 249 | [x] | Crusader Kings III (STEAM) | 17 | 2026-11-18 | 21 | 81% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 250 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 251 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 75% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 252 | [x] | Skullgirls 2nd Encore (STEAM) | 16 | 2026-11-10 | 54 | 77% |  |
| 253 | [x] | Battle Brothers (STEAM) | 16 | 2026-11-09 | 33 | 88% |  |
| 254 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 255 | [x] | Big Walk (STEAM) | 16 | 2026-11-29 | 29 | 78% |  |
| 256 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 62% |  |
| 257 | [x] | DRAPLINE (STEAM) | 16 | 2026-12-06 | 27 | 100% |  |
| 258 | [x] | CRUEL (STEAM) | 16 | 2026-11-09 | 26 | 92% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 259 | [x] | Dead Island (STEAM) | 16 | 2026-11-09 | 26 | 90% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 260 | [x] | DOOM 3: BFG Edition (GOG) | 16 | 2026-12-01 | 24 | 92% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 261 | [x] | Gothic II: Gold Classic (STEAM) | 16 | 2026-11-09 | 23 | 79% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 262 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 21 | 93% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 263 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 264 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 265 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 42 | 90% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 266 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 37 | 46% |  |
| 267 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 31% |  |
| 268 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 84% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 269 | [x] | Tower and Sword of Succubus (STEAM) | 15 | 2026-11-09 | 25 | 90% |  |
| 270 | [x] | Torchlight II (EPIC) | 15 | 2026-11-09 | 24 | 82% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 271 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 272 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 273 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 274 | [x] | Super Monkey Ball Banana Mania (STEAM) | 15 | 2026-12-07 | 21 | 62% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 275 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 276 | [x] | Capcom Fighting Collection 2 (STEAM) | 14 | 2026-11-09 | 32 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 277 | [x] | MX Bikes (STEAM) | 14 | 2026-11-09 | 30 | 71% |  |
| 278 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 14 | 2026-11-09 | 29 | 92% |  |
| 279 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 280 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 26 | 100% |  |
| 281 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 25 | 90% |  |
| 282 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 283 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 78% |  |
| 284 | [x] | Guildrun Demo (STEAM) | 14 | 2026-11-09 | 25 | 69% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 285 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 286 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 287 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 20 | 80% |  |
| 288 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 289 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 290 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 291 | [x] | Mirror's Edge™ (GOG) | 13 | 2026-11-13 | 33 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 292 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 13 | 2026-11-09 | 31 | 63% |  |
| 293 | [x] | Pinball FX Classic (STEAM) | 13 | 2026-11-09 | 31 | 93% |  |
| 294 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 82% |  |
| 295 | [x] | Strider (STEAM) | 13 | 2026-11-20 | 28 | 85% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 296 | [x] | Mini Metro (STEAM) | 13 | 2026-11-16 | 27 | 79% |  |
| 297 | [x] | Katana ZERO (GOG) | 13 | 2026-12-08 | 25 | 70% |  |
| 298 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 83% |  |
| 299 | [x] | Nex Machina (STEAM) | 13 | 2026-11-09 | 24 | 94% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 300 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 301 | [x] | Capcom Fighting Collection (STEAM) | 13 | 2026-11-09 | 23 | 92% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 302 | [x] | Sons Of The Forest (STEAM) | 13 | 2026-11-09 | 22 | 70% |  |
| 303 | [x] | Timberborn (STEAM) | 13 | 2026-11-09 | 22 | 80% |  |
| 304 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 22 | 93% |  |
| 305 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 306 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 307 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 308 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 21 | 62% |  |
| 309 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 310 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 21 | 70% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 311 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 93% |  |
| 312 | [x] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 2026-12-06 | 20 | 64% |  |
| 313 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 314 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 315 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 316 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 38 | 75% |  |
| 317 | [x] | sobosuba (STEAM) | 12 | 2026-11-09 | 35 | 81% |  |
| 318 | [x] | Prince of Persia (GOG) | 12 | 2026-11-09 | 33 | 74% |  |
| 319 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 33 | 65% |  |
| 320 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 70% |  |
| 321 | [x] | Revolution Idle (STEAM) | 12 | 2026-11-08 | 25 | n/a |  |
| 322 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 323 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 324 | [x] | Goose Goose Duck (STEAM) | 12 | 2026-11-18 | 22 | 62% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 325 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 326 | [x] | Human Resource Machine (EPIC) | 12 | 2026-12-07 | 21 | 80% |  |
| 327 | [x] | Scrap Mechanic (STEAM) | 12 | 2026-11-09 | 21 | 90% |  |
| 328 | [x] | Sid Meier's Civilization VI (EPIC) | 12 | 2026-12-07 | 20 | 64% |  |
| 329 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 330 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 331 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 332 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 83% |  |
| 333 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 334 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 11 | 2026-11-13 | 30 | 83% |  |
| 335 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 11 | 2026-11-09 | 28 | 91% |  |
| 336 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-07 | 27 | 67% |  |
| 337 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 27 | n/a |  |
| 338 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-12-05 | 26 | 60% |  |
| 339 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 11 | 2026-11-26 | 25 | 71% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 340 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 73% |  |
| 341 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 11 | 2026-11-09 | 24 | 89% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 342 | [x] | A Plague Tale: Innocence (GOG) | 11 | 2026-12-03 | 23 | 80% |  |
| 343 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 22 | 87% |  |
| 344 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 22 | 75% |  |
| 345 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 22 | 70% |  |
| 346 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 347 | [x] | Horny Villa (STEAM) | 11 | 2026-11-09 | 21 | 88% |  |
| 348 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 349 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 350 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 2026-11-09 | 20 | 75% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 351 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 352 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 10 | 2026-11-11 | 30 | 83% |  |
| 353 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 27 | 73% |  |
| 354 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 27 | 74% |  |
| 355 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 22% |  |
| 356 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 357 | [x] | Lust Goddess (STEAM) | 10 | 2026-11-09 | 24 | 54% |  |
| 358 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 359 | [x] | Castle in the Clouds (STEAM) | 10 | 2026-11-09 | 22 | 75% |  |
| 360 | [x] | Antichamber (STEAM) | 10 | 2026-11-18 | 21 | 80% |  |
| 361 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 362 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 363 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 364 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 365 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 366 | [x] | SWORN (STEAM) | 9 | 2026-11-09 | 24 | 100% |  |
| 367 | [x] | Styx: Master of Shadows (EPIC) | 9 | 2026-11-23 | 22 | 68% |  |
| 368 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 369 | [x] | Intravenous 2 (STEAM) | 9 | 2026-11-09 | 22 | 86% |  |
| 370 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 371 | [x] | Far Far West (STEAM) | 9 | 2026-11-09 | 20 | 58% |  |
| 372 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 20 | 74% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 373 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 374 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 375 | [x] | Ready or Not (STEAM) | 8 | 2026-11-09 | 24 | 82% |  |
| 376 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 95% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 377 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 83% |  |
| 378 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 379 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 380 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 381 | [x] | Rayman Origins (GOG) | 8 | 2026-11-09 | 20 | 38% |  |
| 382 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 383 | [x] | Blaster Master Zero (STEAM) | 7 | 2026-11-11 | 24 | 87% |  |
| 384 | [x] | WORLD OF FINAL FANTASY (STEAM) | 7 | 2026-11-09 | 22 | 87% |  |
| 385 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 7 | 2026-11-09 | 21 | 74% |  |
| 386 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 387 | [x] | GRANDIA HD Remaster (STEAM) | 7 | 2026-11-09 | 20 | 94% |  |
| 388 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 389 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 390 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 391 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 22 | 73% |  |
| 392 | [x] | Life is Strange Remastered (STEAM) | 6 | 2026-11-09 | 22 | 89% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 393 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 27 | 91% |  |
| 394 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 83% |  |
