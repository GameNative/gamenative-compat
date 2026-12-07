# GameNative compatibility worklist

Generated: `2026-12-07T04:15:11.812Z` · Ratings since: `2026-09-08T04:15:11.812Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 91 |
| Probably does not work | 148 |
| Fix shipped, waiting for ratings | 16 |
| First launch fails | 273 |
| Mixed | 398 |
| Works | 1028 |
| Total | 1954 |

## Does not work (91)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 295 | 387 | 76% (since fix) | Does not open (90%) | 49% | today | 59% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 29 | 36 | 81% (14d) | Does not open (78%) | 41% | today | 61% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Borderlands 2 (EPIC) | 24 | 29 | 83% (14d) | Does not open (79%) | 42% | today | 46% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 4 | [x] 2026-10-18 | Project Zomboid (STEAM) | 77 | 89 | 87% (since fix) | Does not open (67%) | 28% | 2d ago | 25% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 5 | [ ] | Super Animal Royale (STEAM) | 20 | 21 | 95% (14d) | Does not open (82%) | 41% | today | 38% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 6 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 18 | 22 | 82% (14d) | Does not open (77%) | 47% | today | 34% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 7 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 17 | 21 | 81% (14d) | Does not open (60%) | 33% | 1d ago | 34% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 8 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 48% | 3d ago | 72% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 9 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (92%) | 38% | 1d ago | 53% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 10 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 22% | today | 27% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 11 | [ ] | Until Then (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 55% | 4d ago | 68% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 12 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 35% | 5d ago | 45% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 13 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 40% | 11d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 14 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 45% | today | 43% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 15 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 49% | 2d ago | 62% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 16 | [ ] | Scott Pilgrim vs The World (STEAM) | 8 | 11 | 73% (since fix) | Does not open (71%) | 56% | 4d ago | 62% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 17 | [ ] | Vampire Survivors (EPIC) | 15 | 20 | 75% (last 20) | Does not open (64%) | 48% | today | 60% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 18 | [ ] | Saints Row 2 (GOG) | 17 | 20 | 85% (last 20) | Does not open (90%) | 36% | 1d ago | 35% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 19 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 30% | 1d ago | 30% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 20 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 10% | today | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 21 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 13% | 1d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 22 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 49% | 7d ago | 71% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 23 | [ ] | Phasmophobia (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 38% | 2d ago | 25% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 24 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (75%) | 6% | today | 0% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 25 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 8% | 5d ago | 9% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 26 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (88%) | 59% | today | 50% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 27 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 53% | 1d ago | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 28 | [ ] | Call of Duty: Black Ops II (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 50% | 1d ago | 52% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 29 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 57% | 8d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 30 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 24% | today | 24% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 31 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 38% | 3d ago | 51% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 32 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 59% | 1d ago | 74% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 33 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (76%) | 9% | 3d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 34 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 7% | 23d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 35 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (68%) | 0% | 5d ago | 0% | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 36 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 53% | 6d ago | 57% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 37 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 7% | 1d ago | 6% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 38 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (88%) | 56% | today | 42% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 39 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 18d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 40 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 52% | 2d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 41 | [ ] | Stumble Guys (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 43% | today | 45% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 42 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (83%) | 24% | 13d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 43 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 56% | today | 50% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 44 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (67%) | 13% | 1d ago | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 45 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | 0% | 40d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 46 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 42% | 3d ago | 54% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 47 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 29% | 5d ago | 38% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 48 | [ ] | Dead Space 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 27% | 1d ago | 26% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 49 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 54% | 11d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 50 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 8% | 3d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 51 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | 3d ago | 7% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 52 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 0% | 36d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 53 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 11% | 19d ago | 20% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 54 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 16d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 55 | [ ] | MECCHA CHAMELEON (STEAM) | 16 | 20 | 80% (last 20) | Does not open (70%) | 50% | 1d ago | 46% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 56 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 23% | 3d ago | 20% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 57 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 24% | 10d ago | 33% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 58 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (84%) | 7% | 1d ago | 11% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 59 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (66%) | 9% | 5d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 60 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (75%) | 4% | 10d ago | 0% | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 61 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 11d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 62 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 33% | 9d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 63 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 6% | 1d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 64 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 0% | 22d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 65 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 9% | 8d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 66 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 54% | 16d ago | 69% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 67 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 27% | 11d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 68 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 33% | 6d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 69 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 25% | 2d ago | 8% | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 70 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 10d ago | 10% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 71 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 35% | 8d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 72 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 26% | today | 29% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 73 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 42% | 8d ago | 33% | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 74 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 27% | today | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 75 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 12% | 1d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 76 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 30% | 2d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 77 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 31% | today | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 78 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 27% | 5d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 79 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 54% | 12d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 80 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 47% | today | 55% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 81 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 35% | 10d ago | 31% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 82 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 39% | 17d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 83 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 15d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 84 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 39% | 13d ago | 45% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 85 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 42% | today | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 86 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 50% | 26d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 87 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (69%) | 34% | 10d ago | 60% | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 88 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (64%) | 46% | today | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 89 | [ ] | Insaniquarium! Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 27% | 5d ago | 35% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 90 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 0% | today | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 91 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 40% | 13d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |

## Probably does not work (148)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 8d ago | n/a |  |
| 2 | [ ] | Bully: Scholarship Edition (STEAM) | 18 | 28 | 64% (14d) | Does not open (69%) | 27% | today | 27% |  |
| 3 | [ ] | Metro 2033 Redux (STEAM) | 13 | 25 | 52% (14d) | Does not open (73%) | 53% | today | 58% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 4 | [ ] | Saints Row 2 (STEAM) | 12 | 22 | 55% (14d) | Does not open (96%) | 33% | 2d ago | 43% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 5 | [ ] | Mark of the Deep (EPIC) | 12 | 22 | 55% (14d) | Does not open (87%) | 48% | 2d ago | 90% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 6 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (14d) | Does not open (86%) | 57% | 1d ago | 80% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 7 | [ ] | Garry's Mod (STEAM) | 25 | 43 | 58% (since fix) | Does not open (82%) | 57% | today | 60% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 8 | [ ] | The Sims™ 4 (STEAM) | 23 | 38 | 61% (since fix) | Does not open (86%) | 49% | today | 48% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 9 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 20% | today | 27% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 10 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 24 | 43 | 56% (since fix) | Does not open (77%) | 45% | 1d ago | 53% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 11 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | today | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 12 | [ ] | Watch_Dogs (STEAM) | 7 | 14 | 50% (since fix) | Does not open (86%) | 42% | 3d ago | 54% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 13 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 34d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 14 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 10 | 20 | 50% (last 20) | Does not open (75%) | 54% | today | 43% |  |
| 15 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 31 | 68% (since fix) | Does not open (75%) | 47% | 4d ago | 41% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 16 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 59% | today | 55% |  |
| 17 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 57% | today | 42% |  |
| 18 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 56% | today | 84% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 19 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 55% | 7d ago | 89% |  |
| 20 | [ ] | eFootball™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 58% | today | 53% |  |
| 21 | [ ] | Art of Rally (EPIC) | 13 | 20 | 65% (last 20) | Does not open (79%) | 54% | 3d ago | 93% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 22 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 55% | 8d ago | n/a |  |
| 23 | [ ] | Cat Quest (EPIC) | 12 | 20 | 60% (last 20) | Does not open (45%) | 48% | 1d ago | 75% |  |
| 24 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 20 | 60% (since fix) | Does not open (89%) | 45% | today | 42% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 25 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 58% | today | 53% |  |
| 26 | [ ] | POSTAL 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 57% | today | 58% |  |
| 27 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 59% | today | 94% |  |
| 28 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 59% | 4d ago | 81% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 29 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 35% | 4d ago | 38% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 30 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 18% | 3d ago | 14% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 31 | [ ] | Sonic Adventure™ 2  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 34% | 1d ago | 26% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 32 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 49% | 2d ago | 56% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 33 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 54% | today | 59% |  |
| 34 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 57d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 35 | [ ] | Poppy Playtime (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 59% | today | 62% |  |
| 36 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 16d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 37 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (68%) | n/a | 3d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 38 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 52% | 7d ago | 54% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 39 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 23d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 40 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 12d ago | n/a |  |
| 41 | [ ] | Max Payne 3 (STEAM) | 10 | 15 | 67% (since fix) | Does not open (88%) | 47% | 1d ago | 72% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 42 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 14d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 43 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 6d ago | n/a |  |
| 44 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 41d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (64%) | 38% | 4d ago | 58% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 10d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 47 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 29% | 5d ago | n/a |  |
| 48 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 52% | 4d ago | 63% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 49 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (56%) | n/a | 6d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 50 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 3d ago | n/a |  |
| 51 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 13 | 20 | 65% (last 20) | Does not open (75%) | 55% | today | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 52 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 30d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 53 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 58% | today | 61% |  |
| 54 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (59%) | 59% | today | 70% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 55 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 26d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 56 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 38d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 57 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 14d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 58 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 24d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 59 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (68%) | 9% | 1d ago | 7% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 60 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 8d ago | n/a |  |
| 61 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 5d ago | n/a |  |
| 62 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 19% | 3d ago | 30% |  |
| 63 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (64%) | n/a | 35d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 64 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | n/a | today | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 65 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 15d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 66 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 26d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 67 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 9d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 68 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | n/a | 34d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 69 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | n/a | 22d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 70 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | n/a | 20d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 71 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 11d ago | n/a |  |
| 72 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 45% | 1d ago | 58% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 73 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 48% | 2d ago | 86% |  |
| 74 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 2d ago | n/a |  |
| 75 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | n/a | 35d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 76 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 55d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 77 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | n/a | 14d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 78 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (92%) | n/a | 1d ago | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 79 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | n/a | 4d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 80 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 38% | 2d ago | 43% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 81 | [ ] | Rivals of Aether II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 43% | 2d ago | 73% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 82 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 17% | today | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 83 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 38% | 11d ago | 29% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 84 | [ ] | Path of Exile 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 57% | 1d ago | 67% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 85 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 55% | 4d ago | 59% |  |
| 86 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 47% | today | 62% |  |
| 87 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | n/a | 2d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 88 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 8d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 89 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 59% | 2d ago | 50% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 90 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 58% | today | 62% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 91 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 57% | 5d ago | 45% |  |
| 92 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 12d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 93 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (77%) | n/a | 11d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 94 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | n/a | 2d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 95 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 40d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 96 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 6d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 97 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 12d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 98 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 2d ago | n/a |  |
| 99 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | today | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 100 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 42% | 4d ago | 70% |  |
| 101 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 44% | today | n/a |  |
| 102 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 33% | 5d ago | n/a |  |
| 103 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 28d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 104 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 6d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 105 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 4d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 106 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 47d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 107 | [ ] | Graveyard Keeper 2 (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 108 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 9d ago | n/a |  |
| 109 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 43% | 2d ago | n/a |  |
| 110 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 29d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 111 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 12d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 112 | [ ] | Lost Planet: Extreme Condition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | n/a | 1d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 113 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | n/a | 1d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 114 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 41% | 5d ago | 33% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 115 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | today | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 116 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 59% | today | n/a |  |
| 117 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 53% | today | 60% |  |
| 118 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 45% | today | 62% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 119 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | n/a | 39d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 120 | [ ] | SimCity 4 Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 2d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 121 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 50% | 8d ago | n/a |  |
| 122 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 32d ago | n/a |  |
| 123 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 38% | 5d ago | 54% |  |
| 124 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 5d ago | n/a |  |
| 125 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 37% | 11d ago | n/a |  |
| 126 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 47% | 2d ago | 45% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 127 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 26% | 2d ago | 25% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 128 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | today | n/a |  |
| 129 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 33% | 7d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 130 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 13d ago | n/a |  |
| 131 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 3d ago | n/a |  |
| 132 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (89%) | n/a | 15d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 133 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 53% | 37d ago | n/a |  |
| 134 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (36%) | 53% | 3d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 135 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 136 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 7d ago | n/a |  |
| 137 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 14d ago | n/a |  |
| 138 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 18d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 139 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 140 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 2d ago | n/a |  |
| 141 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 45% | 2d ago | n/a |  |
| 142 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | n/a | 5d ago | n/a |  |
| 143 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (94%) | 52% | 12d ago | 31% (drop) |  |
| 144 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 50% | 3d ago | 69% |  |
| 145 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 1d ago | n/a |  |
| 146 | [ ] | Turnip Boy Robs a Bank (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 50% | 2d ago | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 147 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 19d ago | n/a |  |
| 148 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | n/a | 2d ago | n/a |  |

## Fix shipped, waiting for ratings (16)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 3 | 2 | 2d ago |  |
| 2 | VRChat (STEAM) | 2026-12-01 | 5 | 5 | today | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 3 | Trackmania (STEAM) | n/a | 7 | 1 | 3d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 3d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 20d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 8d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 7d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 7 | 7 | 5d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | Rayman Legends (STEAM) | n/a | 4 | 4 | 1d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 10 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 5d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 11 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 20d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 12 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 10d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 3 | 2 | 3d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | BattleBit Remastered (STEAM) | 2026-12-01 | 0 | 0 | 38d ago | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 15 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 7 | 6 | 3d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 16 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 3d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (273)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 84 | 104 | 81% (14d) | Does not open (60%) | 96% | today | 95% |  |
| 2 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 66 | 85 | 78% (14d) | Does not open (54%) | 84% | today | 89% |  |
| 3 | [ ] | ELDEN RING (STEAM) | 25 | 27 | 93% (since fix) | Does not open (86%) | 60% | today | 57% |  |
| 4 | [ ] | Grand Theft Auto V Legacy (STEAM) | 143 | 195 | 73% (since fix) | Does not open (87%) | 82% | today | 86% |  |
| 5 | [ ] | Slay the Spire (STEAM) | 52 | 94 | 55% (14d) | Does not open (82%) | 67% | today | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 6 | [ ] | MONSTER HUNTER RISE (STEAM) | 51 | 77 | 66% (14d) | Does not open (83%) | 62% | today | 59% |  |
| 7 | [ ] | Grand Theft Auto V (EPIC) | 35 | 37 | 95% (14d) | Does not open (87%) | 82% | today | 86% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 8 | [ ] | Half-Life (STEAM) | 34 | 65 | 52% (14d) | Does not open (58%) | 67% | today | 69% |  |
| 9 | [ ] | Halo: The Master Chief Collection (STEAM) | 13 | 26 | 50% (since fix) | Does not open (49%) | 91% | today | 89% |  |
| 10 | [ ] | Portal (STEAM) | 30 | 60 | 50% (14d) | Graphics glitches (35%) | 91% | today | 91% |  |
| 11 | [ ] | Valheim (STEAM) | 67 | 126 | 53% (since fix) | No graphics (54%) | 79% | today | 77% |  |
| 12 | [ ] | Fallout 3 - Game of the Year Edition (STEAM) | 27 | 53 | 51% (14d) | Does not open (62%) | 66% | today | 69% |  |
| 13 | [ ] | RimWorld (STEAM) | 26 | 35 | 74% (14d) | Does not open (56%) | 68% | today | 58% |  |
| 14 | [ ] | ROB RUN (STEAM) | 24 | 37 | 65% (14d) | Does not open (82%) | 75% | 1d ago | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 15 | [ ] | PEAK (STEAM) | 20 | 34 | 59% (14d) | Does not open (65%) | 78% | 1d ago | 86% |  |
| 16 | [ ] | Counter-Strike 2 (STEAM) | 64 | 105 | 61% (since fix) | Does not open (66%) | 60% | today | 71% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 17 | [ ] | Catherine Classic (STEAM) | 19 | 24 | 79% (14d) | No graphics (34%) | 66% | today | 89% |  |
| 18 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 94% | today | 97% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 19 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 75% | 1d ago | 86% |  |
| 20 | [ ] | Red Dead Redemption 2 (STEAM) | 40 | 80 | 50% (since fix) | Does not open (95%) | 88% | today | 87% |  |
| 21 | [ ] | Assassin's Creed (STEAM) | 17 | 27 | 63% (14d) | Controller issues (70%) | 78% | today | 82% |  |
| 22 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 27 | 63% (14d) | Does not open (59%) | 89% | today | 86% |  |
| 23 | [ ] | DREDGE (EPIC) | 16 | 20 | 80% (14d) | Does not open (81%) | 63% | 1d ago | 84% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 24 | [ ] | Castlevania Advance Collection (STEAM) | 15 | 21 | 71% (14d) | Controller issues (96%) | 91% | today | 94% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 25 | [ ] | Probably Stolen (STEAM) | 15 | 29 | 52% (14d) | Does not open (59%) | 83% | today | 88% |  |
| 26 | [ ] | Devil May Cry 5 (STEAM) | 15 | 24 | 63% (14d) | Does not open (82%) | 71% | today | 69% |  |
| 27 | [ ] | Lethal Company (STEAM) | 15 | 22 | 68% (14d) | Does not open (55%) | 89% | today | 89% |  |
| 28 | [ ] | Pathogenic (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 61% | 1d ago | 62% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 29 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 14 | 23 | 61% (14d) | Does not open (97%) | 67% | 1d ago | 100% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 30 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 70% | 4d ago | 62% |  |
| 31 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 88% | 3d ago | 84% |  |
| 32 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 71% | 4d ago | 73% |  |
| 33 | [ ] | Call of Duty: Black Ops III (STEAM) | 12 | 24 | 50% (14d) | Does not open (78%) | 83% | today | 82% |  |
| 34 | [ ] | Euro Truck Simulator 2 (STEAM) | 12 | 21 | 57% (14d) | Does not open (66%) | 67% | 1d ago | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 35 | [ ] | Quake (STEAM) | 12 | 21 | 57% (14d) | Does not open (60%) | 71% | today | 76% |  |
| 36 | [ ] | Assetto Corsa (STEAM) | 12 | 24 | 50% (14d) | Controller issues (46%) | 83% | today | 84% |  |
| 37 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 20 | 60% (14d) | Does not open (63%) | 78% | today | 75% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 38 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 45 | 60% (since fix) | Does not open (77%) | 85% | 3d ago | 84% |  |
| 39 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 89% | 1d ago | 96% |  |
| 40 | [ ] | Dead Space (STEAM) | 15 | 20 | 75% (last 20) | Does not open (66%) | 69% | today | 70% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 41 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (64%) | 89% | 1d ago | 93% |  |
| 42 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (61%) | 74% | 1d ago | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 43 | [ ] | Moonstone Island (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (58%) | 76% | today | 62% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 44 | [ ] | BeamNG.drive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 66% | today | 67% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 45 | [ ] | FINAL FANTASY (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 76% | today | 77% |  |
| 46 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 71% | today | 75% |  |
| 47 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 9d ago | 100% |  |
| 48 | [ ] | Overcooked! 2 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (92%) | 76% | today | 100% |  |
| 49 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 88% | today | 92% |  |
| 50 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (68%) | 60% | 2d ago | 81% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 51 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 87% | 1d ago | 88% |  |
| 52 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 67% | 2d ago | 83% |  |
| 53 | [ ] | Alabaster Dawn (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (42%) | 86% | today | 76% |  |
| 54 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 68% | 6d ago | 69% |  |
| 55 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 78% | 1d ago | 84% |  |
| 56 | [ ] | Grand Theft Auto: Vice City (STEAM) | 10 | 20 | 50% (last 20) | Does not open (33%) | 89% | today | 96% |  |
| 57 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 71% | 1d ago | 68% |  |
| 58 | [ ] | Far Cry® 3 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 62% | today | 57% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 59 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 97% | 2d ago | 97% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 60 | [ ] | Castlevania Anniversary Collection (EPIC) | 10 | 20 | 50% (last 20) | Does not open (72%) | 62% | today | 90% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 61 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 60% | 2d ago | 71% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 62 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (62%) | 81% | 1d ago | 84% |  |
| 63 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 77% | 1d ago | 85% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 64 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 60% | 4d ago | 88% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 65 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (52%) | 98% | 1d ago | 96% |  |
| 66 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 71% | 1d ago | 62% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 67 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 79% | today | 76% |  |
| 68 | [ ] | Stellar Blade™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (54%) | 89% | today | 94% |  |
| 69 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (64%) | 87% | 1d ago | 87% |  |
| 70 | [ ] | Fallout: New Vegas PCR (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 75% | 5d ago | 91% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 71 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (72%) | 90% | 1d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 72 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (78%) | 81% | 12d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 73 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (44%) | 85% | 4d ago | 92% |  |
| 74 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 81% | 2d ago | 75% |  |
| 75 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 92% | today | 96% |  |
| 76 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 80% | 3d ago | 80% |  |
| 77 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 83% | 6d ago | 96% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 78 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 60% | today | 92% |  |
| 79 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 63% | 2d ago | 88% |  |
| 80 | [ ] | Palia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 67% | 4d ago | 70% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 81 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 85% | 1d ago | 79% |  |
| 82 | [ ] | Resident Evil 4 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 81% | today | 79% |  |
| 83 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 71% | today | 79% |  |
| 84 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 91% | today | 91% |  |
| 85 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 84% | 2d ago | 86% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 86 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 84% | 20d ago | 71% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 87 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (59%) | 78% | today | 74% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 88 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 64% | 1d ago | 77% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 89 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 84% | 1d ago | 81% |  |
| 90 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 82% | today | 82% |  |
| 91 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 80% | today | 83% |  |
| 92 | [ ] | Unturned (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 80% | today | 79% |  |
| 93 | [ ] | PlateUp! (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 84% | 1d ago | 91% |  |
| 94 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 74% | 2d ago | 91% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 95 | [ ] | Chained Echoes (GOG) | 13 | 20 | 65% (last 20) | Does not open (58%) | 69% | 3d ago | 73% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 96 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 91% | 1d ago | n/a |  |
| 97 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 62% | 1d ago | 64% |  |
| 98 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | No graphics (50%) | 91% | today | 82% |  |
| 99 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 76% | today | 73% |  |
| 100 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 77% | 1d ago | 79% |  |
| 101 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 74% | 1d ago | 81% |  |
| 102 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 68% | today | 77% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 103 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (77%) | 62% | 2d ago | 95% |  |
| 104 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 73% | today | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 105 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 75% | 9d ago | 80% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 106 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 85% | 1d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 107 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 81% | 11d ago | 91% |  |
| 108 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (43%) | 94% | 1d ago | 95% |  |
| 109 | [ ] | Dota 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 73% | 3d ago | 83% |  |
| 110 | [ ] | Tails of Iron (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 93% | today | 92% |  |
| 111 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 80% | 3d ago | 71% |  |
| 112 | [ ] | Castlevania Dominus Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (94%) | 97% | today | 100% |  |
| 113 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 65% | 6d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 114 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 75% | 1d ago | 73% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 115 | [ ] | Dead by Daylight (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 63% | 1d ago | 44% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 116 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (85%) | 75% | 4d ago | 100% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 117 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 78% | 3d ago | 100% |  |
| 118 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 90% | 1d ago | n/a |  |
| 119 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 85% | 1d ago | 85% |  |
| 120 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 83% | 2d ago | 80% |  |
| 121 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 64% | 5d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 122 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (40%) | 70% | 1d ago | 72% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 123 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (45%) | 78% | 3d ago | 87% |  |
| 124 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 85% | 2d ago | 95% |  |
| 125 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 1d ago | 92% |  |
| 126 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 75% | 23d ago | 71% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 127 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 62% | 9d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 128 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 84% | 4d ago | 87% |  |
| 129 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 96% | 1d ago | 100% |  |
| 130 | [ ] | Sonic Origins (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 77% | 1d ago | 79% |  |
| 131 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 96% | today | 93% |  |
| 132 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 88% | 17d ago | n/a |  |
| 133 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 89% | 3d ago | 86% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 134 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 76% | today | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 135 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 83% | 1d ago | 90% |  |
| 136 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (46%) | 72% | 1d ago | 60% |  |
| 137 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 67% | 1d ago | 71% |  |
| 138 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (59%) | 100% | 3d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 139 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 90% | 4d ago | 93% |  |
| 140 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (71%) | 87% | 7d ago | 91% |  |
| 141 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (83%) | 65% | 2d ago | 77% |  |
| 142 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (58%) | 87% | 1d ago | 85% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 143 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 75% | 4d ago | 70% |  |
| 144 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (60%) | 80% | 7d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 145 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 62% | 3d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 146 | [ ] | Sonic Generations (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 63% | 1d ago | 72% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 147 | [ ] | Dead Rising 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 70% | today | 65% |  |
| 148 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 90% | 1d ago | 89% |  |
| 149 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 10 | 20 | 50% (last 20) | Does not open (42%) | 89% | today | 92% |  |
| 150 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 85% | 8d ago | 82% |  |
| 151 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 97% | 7d ago | 95% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 152 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 77% | 1d ago | n/a |  |
| 153 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 92% | 6d ago | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 154 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 71% | 14d ago | 85% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 155 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 13d ago | n/a |  |
| 156 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 71% | 4d ago | n/a |  |
| 157 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 65% | 10d ago | n/a |  |
| 158 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 92% | 1d ago | 85% |  |
| 159 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 88% | 6d ago | 95% |  |
| 160 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 85% | today | 87% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 161 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (40%) | 85% | 5d ago | 92% |  |
| 162 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 93% | 2d ago | 88% |  |
| 163 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 78% | 2d ago | 83% |  |
| 164 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (56%) | 67% | 8d ago | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 165 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 88% | 1d ago | 100% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 166 | [ ] | Opus Magnum (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 100% | 1d ago | n/a |  |
| 167 | [ ] | Watch_Dogs 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (97%) | 69% | today | 89% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 168 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 62% | 3d ago | 42% (drop) | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 169 | [ ] | Call of Juarez Gunslinger (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 66% | 3d ago | 62% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 170 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 66% | 2d ago | 65% |  |
| 171 | [ ] | Isekai: Waifu Overlord (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 84% | 1d ago | 87% |  |
| 172 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (40%) | 97% | today | 91% |  |
| 173 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 73% | 7d ago | 83% |  |
| 174 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 62% | 11d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 175 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 76% | 1d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 176 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 86% | 14d ago | 93% |  |
| 177 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (59%) | 64% | 4d ago | 62% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 178 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (59%) | 86% | 5d ago | 73% |  |
| 179 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 83% | 11d ago | 58% (drop) |  |
| 180 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 61% | 6d ago | 71% |  |
| 181 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 1d ago | n/a |  |
| 182 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | 90% | 2d ago | n/a |  |
| 183 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (64%) | 71% | 6d ago | 64% |  |
| 184 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (58%) | 93% | 4d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 185 | [ ] | CrossCode (GOG) | 14 | 20 | 70% (last 20) | Does not open (75%) | 77% | today | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 186 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (45%) | 75% | 10d ago | 70% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 187 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 79% | today | 85% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 188 | [ ] | Torchlight II (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 82% | today | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 189 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 2d ago | 100% |  |
| 190 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 65% | 4d ago | 64% |  |
| 191 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 64% | 7d ago | 69% |  |
| 192 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (68%) | 67% | 2d ago | 81% |  |
| 193 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 79% | 4d ago | 86% |  |
| 194 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | today | 79% |  |
| 195 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 73% | 7d ago | 80% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 196 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 93% | 4d ago | 100% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 197 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 81% | 10d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 198 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 73% | 14d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 199 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 70% | 1d ago | 76% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 200 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 78% | 10d ago | n/a |  |
| 201 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 79% | 8d ago | 67% |  |
| 202 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 67% | 5d ago | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 203 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 88% | today | 80% |  |
| 204 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 92% | 26d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 205 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 63% | 3d ago | 60% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 206 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | 10d ago | n/a |  |
| 207 | [ ] | [REDACTED] (EPIC) | 14 | 20 | 70% (last 20) | No graphics (44%) | 64% | 2d ago | n/a |  |
| 208 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 11d ago | n/a |  |
| 209 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (54%) | 76% | 1d ago | 86% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 210 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 93% | 1d ago | 90% |  |
| 211 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 66% | 3d ago | 65% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 212 | [x] 2026-10-18 | Diablo® IV (STEAM) | 8 | 16 | 50% (since fix) | Does not open (62%) | 62% | today | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 213 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (60%) | 75% | 14d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 214 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (53%) | 62% | 2d ago | 92% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 215 | [ ] | Asphalt Legends  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 61% | 2d ago | 50% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 216 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 80% | 11d ago | n/a |  |
| 217 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 85% | 13d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 218 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (50%) | 93% | 3d ago | 90% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 219 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 90% | 5d ago | 93% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 220 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 92% | 2d ago | 93% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 221 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 60% | today | n/a |  |
| 222 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 88% | today | 92% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 223 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 67% | today | n/a |  |
| 224 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (76%) | 93% | today | 89% |  |
| 225 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 85% | 8d ago | 85% |  |
| 226 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 95% | today | 94% |  |
| 227 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 64% | 10d ago | n/a |  |
| 228 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 69% | today | 50% |  |
| 229 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 62% | 11d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 230 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 73% | 3d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 231 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 89% | 10d ago | 92% | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 232 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 11d ago | n/a |  |
| 233 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 68% | 14d ago | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 234 | [ ] | Nex Machina (STEAM) | 11 | 20 | 55% (last 20) | No graphics (56%) | 93% | 4d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 235 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 80% | 1d ago | 80% |  |
| 236 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 77% | 25d ago | n/a |  |
| 237 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 68% | 1d ago | 68% |  |
| 238 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 73% | 14d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 239 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 67% | 7d ago | n/a |  |
| 240 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 93% | 29d ago | n/a |  |
| 241 | [ ] | Sid Meier's Civilization VI (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 60% | today | 82% |  |
| 242 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 81% | 8d ago | n/a |  |
| 243 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (50%) | 86% | 6d ago | n/a |  |
| 244 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 90% | today | 93% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 245 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 94% | 6d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 246 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 80% | 1d ago | n/a |  |
| 247 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 88% | 8d ago | 80% |  |
| 248 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 86% | 7d ago | 80% |  |
| 249 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 79% | 1d ago | n/a |  |
| 250 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 60% | 2d ago | n/a |  |
| 251 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 83% | 4d ago | n/a |  |
| 252 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 77% | 11d ago | 94% |  |
| 253 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 75% | 2d ago | n/a |  |
| 254 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (55%) | 90% | today | 100% |  |
| 255 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 83% | 3d ago | n/a |  |
| 256 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 75% | 9d ago | n/a |  |
| 257 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (62%) | 69% | 5d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 258 | [ ] | Sonic Frontiers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 86% | today | 88% |  |
| 259 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | 80% | 2d ago | n/a |  |
| 260 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 66% | 7d ago | 69% |  |
| 261 | [ ] | Danganronpa Another Episode: Ultra Despair Girls (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 83% | 2d ago | n/a |  |
| 262 | [ ] | GOD EATER RESURRECTION (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 91% | 1d ago | 90% |  |
| 263 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 80% | 17d ago | n/a |  |
| 264 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 65% | 2d ago | n/a |  |
| 265 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 10 | 20 | 50% (last 20) | Does not open (94%) | 91% | today | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 266 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 71% | 7d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 267 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 82% | 4d ago | 82% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 268 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (70%) | 92% | 4d ago | n/a |  |
| 269 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 92% | 3d ago | 94% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 270 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 90% | 2d ago | 90% |  |
| 271 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 62% | 1d ago | 40% (drop) | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 272 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 87% | 9d ago | n/a |  |
| 273 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 75% | 1d ago | 77% |  |

## Recently recovered (379)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 1060 | 2026-12-04 | 1353 | 67% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Half-Life (STEAM) | 333 | 2026-11-09 | 587 | 67% |  |
| 3 | [x] | Grim Dawn (STEAM) | 332 | 2026-11-08 | 431 | 79% |  |
| 4 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 272 | 2026-11-14 | 450 | 81% |  |
| 5 | [x] | MONSTER HUNTER RISE (STEAM) | 257 | 2026-11-17 | 540 | 62% |  |
| 6 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 207 | 2026-11-09 | 361 | 66% |  |
| 7 | [x] | Counter-Strike 2 (STEAM) | 191 | 2026-12-07 | 274 | 60% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 8 | [x] | Alan Wake (STEAM) | 179 | 2026-11-14 | 219 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | Geometry Dash (STEAM) | 169 | 2026-11-11 | 470 | 72% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 10 | [x] | Buckshot Roulette (STEAM) | 167 | 2026-12-04 | 379 | 65% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 11 | [x] | DREDGE (EPIC) | 167 | 2026-12-06 | 209 | 63% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 12 | [x] | BeamNG.drive (STEAM) | 153 | 2026-11-09 | 197 | 66% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 13 | [x] | Castlevania Advance Collection (STEAM) | 129 | 2026-11-09 | 202 | 91% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 14 | [x] | Team Fortress 2 (STEAM) | 128 | 2026-11-09 | 223 | 80% |  |
| 15 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 124 | 2026-11-09 | 164 | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 16 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 83% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 17 | [x] | Sid Meier's Civilization V (STEAM) | 119 | 2026-11-10 | 143 | 71% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 18 | [x] | BioShock (STEAM) | 118 | 2026-11-09 | 251 | 69% |  |
| 19 | [x] | Hogwarts Legacy (STEAM) | 116 | 2026-12-03 | 177 | 38% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 20 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 115 | 2026-11-29 | 185 | 75% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 21 | [x] | OMORI (STEAM) | 107 | 2026-12-07 | 145 | 53% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 22 | [x] | Euro Truck Simulator 2 (STEAM) | 104 | 2026-11-23 | 191 | 67% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 23 | [x] | Call of Duty: Black Ops (STEAM) | 100 | 2026-11-13 | 125 | 25% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 24 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 94 | 2026-12-07 | 129 | 60% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 25 | [x] | Catherine Classic (STEAM) | 93 | 2026-12-04 | 162 | 66% |  |
| 26 | [x] | Far Cry® 3 (STEAM) | 91 | 2026-12-04 | 105 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 27 | [x] | BioShock Remastered (EPIC) | 89 | 2026-12-07 | 134 | 60% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 28 | [x] | Pathogenic (STEAM) | 86 | 2026-12-07 | 202 | 61% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 29 | [x] | Grand Theft Auto V (EPIC) | 83 | 2026-11-09 | 89 | 82% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 30 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 128 | 68% |  |
| 31 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 76 | 2026-11-09 | 120 | 84% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 32 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 76 | 2026-11-23 | 94 | 77% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 33 | [x] | Cave Story+ (STEAM) | 76 | 2026-11-09 | 82 | 84% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 34 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 80 | 76% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 35 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 75 | 2026-11-15 | 119 | 86% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 36 | [x] | Mirror's Edge (STEAM) | 74 | 2026-11-09 | 148 | 66% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 37 | [x] | Horizon Chase Turbo (EPIC) | 73 | 2026-12-03 | 221 | 71% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 38 | [x] | Transistor (STEAM) | 73 | 2026-12-03 | 82 | 43% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 39 | [x] | Order of the Sinking Star (STEAM) | 72 | 2026-11-09 | 113 | 58% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 40 | [x] | Assassin's Creed II (STEAM) | 71 | 2026-11-10 | 74 | 52% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 41 | [x] | The Witcher: Enhanced Edition (STEAM) | 70 | 2026-11-09 | 96 | 82% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 42 | [x] | DOOM 3: BFG Edition (STEAM) | 69 | 2026-11-09 | 112 | 71% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 43 | [x] | Fallout: New Vegas PCR (STEAM) | 67 | 2026-11-20 | 96 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 44 | [x] | Diablo® IV (STEAM) | 67 | 2026-11-11 | 86 | 62% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 45 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 65 | 2026-11-09 | 112 | 76% |  |
| 46 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 61 | 2026-12-06 | 133 | 66% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 47 | [x] | Stardew Valley (GOG) | 61 | 2026-11-11 | 106 | 79% |  |
| 48 | [x] | American Truck Simulator (STEAM) | 61 | 2026-11-09 | 97 | 71% |  |
| 49 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 91 | 73% |  |
| 50 | [x] | ROB RUN (STEAM) | 61 | 2026-11-17 | 90 | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 51 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 88 | 64% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 52 | [x] | Moonstone Island (STEAM) | 59 | 2026-11-09 | 85 | 76% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 53 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 59 | 2026-11-09 | 78 | 97% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 54 | [x] | Necesse (STEAM) | 59 | 2026-11-22 | 69 | 65% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 55 | [x] | Spyro™ Reignited Trilogy (STEAM) | 57 | 2026-11-09 | 103 | 87% |  |
| 56 | [x] | GRID (STEAM) | 57 | 2026-11-21 | 74 | 45% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 57 | [x] | Quake (STEAM) | 56 | 2026-11-09 | 164 | 71% |  |
| 58 | [x] | Need for Speed: Hot Pursuit (STEAM) | 52 | 2026-11-09 | 86 | 70% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 59 | [x] | Brawlhalla (STEAM) | 51 | 2026-11-09 | 110 | 68% |  |
| 60 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 51 | 2026-11-09 | 94 | 95% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 61 | [x] | Age of Empires II: Definitive Edition (STEAM) | 51 | 2026-11-10 | 73 | 66% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 62 | [x] | Call of Duty: World at War (STEAM) | 51 | 2026-11-09 | 68 | 70% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 63 | [x] | Disgaea 5 Complete (STEAM) | 51 | 2026-11-09 | 58 | 84% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 64 | [x] | MIO: Memories in Orbit (STEAM) | 50 | 2026-11-09 | 101 | 94% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 65 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-05 | 84 | 71% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 66 | [x] | FINAL FANTASY XIII (STEAM) | 49 | 2026-11-22 | 398 | 72% |  |
| 67 | [x] | Psychonauts (STEAM) | 49 | 2026-11-09 | 117 | 93% |  |
| 68 | [x] | Ballionaire (STEAM) | 48 | 2026-11-09 | 96 | 84% |  |
| 69 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 48 | 2026-11-29 | 69 | 65% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 70 | [x] | Moonlighter (EPIC) | 48 | 2026-11-09 | 52 | 90% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 71 | [x] | Caravan SandWitch (EPIC) | 47 | 2026-11-09 | 94 | 68% |  |
| 72 | [x] | Absolute Drift (EPIC) | 46 | 2026-12-05 | 199 | 60% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 73 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 46 | 2026-11-09 | 84 | 54% |  |
| 74 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 78% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 75 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 72 | 75% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 76 | [x] | Watch_Dogs 2 (STEAM) | 46 | 2026-11-30 | 56 | 69% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 77 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 45 | 2026-11-25 | 58 | 89% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 78 | [x] | Fable - The Lost Chapters (STEAM) | 43 | 2026-11-09 | 76 | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 79 | [x] | Borderlands 3 (STEAM) | 42 | 2026-11-09 | 76 | 93% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 80 | [x] | Oxygen Not Included (STEAM) | 42 | 2026-11-11 | 69 | 72% |  |
| 81 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 42 | 2026-11-09 | 59 | 81% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 82 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 41 | 2026-12-06 | 58 | 67% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 83 | [x] | Sifu (EPIC) | 40 | 2026-12-07 | 100 | 52% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 84 | [x] | Castlevania Anniversary Collection (EPIC) | 40 | 2026-12-07 | 99 | 62% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 85 | [x] | Sovereign Tower (STEAM) | 38 | 2026-11-09 | 85 | 81% |  |
| 86 | [x] | STEINS;GATE (STEAM) | 38 | 2026-11-09 | 74 | 83% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 87 | [x] | Hollow Knight: Silksong (GOG) | 38 | 2026-12-04 | 70 | 67% |  |
| 88 | [x] | TBH: Task Bar Hero (STEAM) | 38 | 2026-11-09 | 65 | 78% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 89 | [x] | HELLDIVERS™ (STEAM) | 38 | 2026-11-30 | 51 | 66% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 90 | [x] | A Plague Tale: Innocence (STEAM) | 38 | 2026-12-05 | 42 | 65% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 91 | [x] | Vital Shell (STEAM) | 37 | 2026-11-09 | 88 | 83% |  |
| 92 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 37 | 2026-11-09 | 66 | 85% |  |
| 93 | [x] | METAL SLUG 3 (STEAM) | 37 | 2026-11-24 | 50 | 67% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 94 | [x] | Firewatch (STEAM) | 36 | 2026-11-10 | 95 | 96% |  |
| 95 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 36 | 2026-11-09 | 73 | 78% |  |
| 96 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 36 | 2026-12-03 | 73 | 74% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 97 | [x] | Starbound (STEAM) | 36 | 2026-11-09 | 66 | 93% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 98 | [x] | Street Fighter™ 6 (STEAM) | 36 | 2026-11-09 | 54 | 74% |  |
| 99 | [x] | Alex Kidd in Miracle World DX (EPIC) | 36 | 2026-12-06 | 46 | 75% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 100 | [x] | Sonic Generations (STEAM) | 35 | 2026-12-03 | 43 | 63% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 101 | [x] | Dead by Daylight (STEAM) | 35 | 2026-11-09 | 42 | 63% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 102 | [x] | SurrounDead (STEAM) | 34 | 2026-11-09 | 63 | 85% |  |
| 103 | [x] | Russian Fishing 4 (STEAM) | 34 | 2026-12-01 | 42 | 63% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 104 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 33 | 2026-11-09 | 69 | 83% |  |
| 105 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 54 | 90% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 106 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 43 | 62% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 107 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 58 | 82% |  |
| 108 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 57 | 63% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 109 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 32 | 2026-11-09 | 52 | 94% |  |
| 110 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 32 | 2026-11-09 | 38 | 85% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 111 | [x] | Gunfire Reborn (STEAM) | 32 | 2026-11-09 | 37 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 112 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 104 | 63% |  |
| 113 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 70 | 88% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 114 | [x] | Okami HD (STEAM) | 31 | 2026-11-09 | 63 | 98% |  |
| 115 | [x] | COCOON (STEAM) | 31 | 2026-11-09 | 58 | 86% |  |
| 116 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 52 | 83% |  |
| 117 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 31 | 2026-11-09 | 50 | 74% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 118 | [x] | L.A. Noire (STEAM) | 31 | 2026-11-24 | 42 | 75% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 119 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 73 | 62% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 120 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 72 | 78% |  |
| 121 | [x] | Being a DIK (STEAM) | 30 | 2026-11-09 | 70 | 79% |  |
| 122 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 68 | 80% |  |
| 123 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 30 | 2026-11-09 | 56 | 60% |  |
| 124 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 30 | 2026-11-17 | 52 | 76% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 125 | [x] | Metro 2033 (STEAM) | 30 | 2026-11-29 | 46 | 62% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 126 | [x] | Darksiders (STEAM) | 30 | 2026-11-09 | 43 | 68% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 127 | [x] | Supermarket Together (STEAM) | 30 | 2026-11-18 | 37 | 74% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 128 | [x] | Overwatch® (STEAM) | 30 | 2026-11-10 | 35 | 75% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 129 | [x] | Borderlands: The Pre-Sequel (STEAM) | 29 | 2026-11-09 | 68 | 78% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 130 | [x] | Digimon World: Next Order (STEAM) | 29 | 2026-11-09 | 64 | 94% |  |
| 131 | [x] | Age of Empires II (2013) (STEAM) | 29 | 2026-11-09 | 48 | 81% |  |
| 132 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 54 | 80% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 133 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 28 | 2026-11-09 | 51 | 61% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 134 | [x] | Max Payne (STEAM) | 28 | 2026-11-09 | 44 | 72% |  |
| 135 | [x] | Call of Juarez Gunslinger (STEAM) | 28 | 2026-11-09 | 42 | 66% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 136 | [x] | Prince of Persia: The Sands of Time (STEAM) | 27 | 2026-11-09 | 48 | 83% |  |
| 137 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 27 | 2026-11-09 | 46 | 79% |  |
| 138 | [x] | Breathedge (STEAM) | 27 | 2026-11-23 | 44 | 84% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 139 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 37 | 67% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 140 | [x] | Yakuza: Like a Dragon (STEAM) | 27 | 2026-11-09 | 37 | 67% |  |
| 141 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 27 | 2026-11-09 | 31 | 93% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 142 | [x] | Sable (EPIC) | 26 | 2026-11-29 | 55 | 85% |  |
| 143 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 26 | 2026-11-09 | 50 | 93% |  |
| 144 | [x] | Need for Speed™ Rivals (STEAM) | 26 | 2026-11-10 | 48 | 66% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 145 | [x] | Heavy Rain (STEAM) | 26 | 2026-11-09 | 47 | 88% |  |
| 146 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 26 | 2026-11-09 | 47 | 78% |  |
| 147 | [x] | Sonic Origins (STEAM) | 26 | 2026-11-09 | 45 | 77% |  |
| 148 | [x] | Secrets of Grindea (STEAM) | 26 | 2026-11-09 | 44 | 88% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 149 | [x] | Aggelos (STEAM) | 26 | 2026-11-09 | 43 | 88% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 150 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 37 | 96% |  |
| 151 | [x] | SnowRunner (STEAM) | 26 | 2026-11-09 | 37 | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 152 | [x] | Dishonored 2 (STEAM) | 26 | 2026-11-09 | 36 | 68% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 153 | [x] | CrossCode (GOG) | 26 | 2026-11-09 | 33 | 77% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 154 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 26 | 2026-11-19 | 28 | 75% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 155 | [x] | Monster Hunter Wilds (STEAM) | 26 | 2026-11-09 | 27 | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 156 | [x] | Alien: Isolation (EPIC) | 25 | 2026-12-06 | 61 | 62% |  |
| 157 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 49 | 84% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 158 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 49 | 83% |  |
| 159 | [x] | Resident Evil Village (STEAM) | 25 | 2026-11-09 | 45 | 90% |  |
| 160 | [x] | Dead Rising 2 (STEAM) | 25 | 2026-11-09 | 41 | 70% |  |
| 161 | [x] | Gambonanza (STEAM) | 25 | 2026-11-09 | 40 | 92% |  |
| 162 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 33 | 87% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 163 | [x] | Metro: Last Light Complete Edition (STEAM) | 25 | 2026-11-10 | 33 | 62% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 164 | [x] | Red Dead Redemption (STEAM) | 25 | 2026-11-09 | 26 | 43% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 165 | [x] | Tomb Raider: Anniversary (STEAM) | 24 | 2026-11-09 | 53 | 81% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 166 | [x] | Resident Evil Revelations 2 (STEAM) | 24 | 2026-11-09 | 50 | 91% |  |
| 167 | [x] | Hero Siege (STEAM) | 24 | 2026-11-09 | 45 | 81% |  |
| 168 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 24 | 2026-11-09 | 42 | 86% |  |
| 169 | [x] | FINAL FANTASY VII (2013) (STEAM) | 24 | 2026-11-09 | 41 | 59% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 170 | [x] | Opus Magnum (STEAM) | 24 | 2026-12-05 | 36 | 100% |  |
| 171 | [x] | Return to Monkey Island (STEAM) | 24 | 2026-11-09 | 35 | 71% |  |
| 172 | [x] | Elite Dangerous (STEAM) | 24 | 2026-12-06 | 25 | 64% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 173 | [x] | Amnesia: The Dark Descent (STEAM) | 23 | 2026-11-09 | 61 | 88% |  |
| 174 | [x] | Ace Attorney Investigations Collection (STEAM) | 23 | 2026-11-09 | 46 | 90% |  |
| 175 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 39 | 80% |  |
| 176 | [x] | One-armed robber (STEAM) | 23 | 2026-11-09 | 38 | 66% |  |
| 177 | [x] | Ratatan (STEAM) | 23 | 2026-11-09 | 35 | 84% |  |
| 178 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 73% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 179 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 81 | 60% |  |
| 180 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 22 | 2026-12-05 | 56 | 60% |  |
| 181 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 54 | 79% |  |
| 182 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 22 | 2026-11-09 | 44 | 86% |  |
| 183 | [x] | Gauntlet™  (STEAM) | 22 | 2026-11-11 | 40 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 184 | [x] | Zero Escape: The Nonary Games (STEAM) | 22 | 2026-11-09 | 38 | 79% |  |
| 185 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 32 | 75% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 186 | [x] | Capcom Arcade Stadium (STEAM) | 22 | 2026-11-09 | 30 | 76% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 187 | [x] | Gothic II: Gold Classic (STEAM) | 22 | 2026-11-09 | 30 | 75% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 188 | [x] | Mass Effect (2007) (STEAM) | 22 | 2026-12-05 | 29 | 62% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 189 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 54 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 190 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 21 | 2026-11-09 | 47 | 91% |  |
| 191 | [x] | Chained Echoes (GOG) | 21 | 2026-11-19 | 43 | 69% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 192 | [x] | Earthion (STEAM) | 21 | 2026-11-09 | 43 | 100% |  |
| 193 | [x] | Control Ultimate Edition (GOG) | 21 | 2026-11-09 | 37 | 65% |  |
| 194 | [x] | Trailmakers (STEAM) | 21 | 2026-11-09 | 37 | 97% |  |
| 195 | [x] | Lucid Blocks (STEAM) | 21 | 2026-11-30 | 32 | 67% |  |
| 196 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 21 | 2026-11-15 | 31 | 62% |  |
| 197 | [x] | Hotline Miami (GOG) | 21 | 2026-11-18 | 29 | 85% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 198 | [x] | Blood Omen: Legacy of Kain (GOG) | 21 | 2026-12-07 | 28 | 62% | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 199 | [x] | Cyberpunk 2077 (EPIC) | 21 | 2026-11-29 | 23 | 67% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 200 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 60% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 201 | [x] | Titanfall® 2 (STEAM) | 20 | 2026-11-09 | 46 | 69% |  |
| 202 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 44 | 92% |  |
| 203 | [x] | Sorry We're Closed (EPIC) | 20 | 2026-11-29 | 36 | 69% |  |
| 204 | [x] | No More Heroes (STEAM) | 20 | 2026-12-07 | 32 | 61% |  |
| 205 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 20 | 2026-12-04 | 31 | 91% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 206 | [x] | Ultimate Custom Night (STEAM) | 20 | 2026-11-29 | 31 | 80% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 207 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 208 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 209 | [x] | Deponia (STEAM) | 19 | 2026-11-09 | 48 | 87% |  |
| 210 | [x] | Worms W.M.D (STEAM) | 19 | 2026-11-09 | 40 | 92% |  |
| 211 | [x] | Cat Mail Co. (STEAM) | 19 | 2026-11-09 | 38 | 100% |  |
| 212 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 38 | 79% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 213 | [x] | Limbus Company (STEAM) | 19 | 2026-11-09 | 34 | 88% |  |
| 214 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 91% |  |
| 215 | [x] | Tabletop Simulator (STEAM) | 19 | 2026-11-09 | 32 | 75% |  |
| 216 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 90% |  |
| 217 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 26 | 86% |  |
| 218 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 42% |  |
| 219 | [x] | Overcooked! 2 (EPIC) | 18 | 2026-12-04 | 37 | 76% |  |
| 220 | [x] | Hatred (STEAM) | 18 | 2026-11-09 | 34 | 84% |  |
| 221 | [x] | GOD EATER RESURRECTION (STEAM) | 18 | 2026-11-09 | 32 | 91% |  |
| 222 | [x] | My Summer Car (STEAM) | 18 | 2026-12-07 | 32 | 64% |  |
| 223 | [x] | Subnautica 2 (STEAM) | 18 | 2026-11-15 | 28 | 92% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 224 | [x] | Maneater (STEAM) | 18 | 2026-11-29 | 25 | 70% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 225 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 23 | 64% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 226 | [x] | Crab Game (STEAM) | 18 | 2026-11-09 | 22 | 73% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 227 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 228 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 229 | [x] | Skullgirls 2nd Encore (STEAM) | 17 | 2026-11-10 | 54 | 78% |  |
| 230 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 49 | 53% |  |
| 231 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 17 | 2026-12-03 | 44 | 62% |  |
| 232 | [x] | The Bazaar (STEAM) | 17 | 2026-11-09 | 40 | 70% |  |
| 233 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 39 | 48% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 234 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 2026-11-09 | 37 | 92% |  |
| 235 | [x] | Backpack Battles (STEAM) | 17 | 2026-11-09 | 35 | 80% |  |
| 236 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 17 | 2026-11-09 | 34 | n/a |  |
| 237 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 79% |  |
| 238 | [x] | Guildrun Demo (STEAM) | 17 | 2026-11-09 | 28 | 71% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 239 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 240 | [x] | Dead Island (STEAM) | 17 | 2026-11-09 | 27 | 90% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 241 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 26 | 79% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 242 | [x] | Assassin's Creed IV Black Flag (STEAM) | 17 | 2026-11-29 | 21 | 93% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 243 | [x] | Crusader Kings III (STEAM) | 17 | 2026-11-18 | 21 | 81% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 244 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 245 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 75% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 246 | [x] | Crazy Taxi (STEAM) | 16 | 2026-11-10 | 43 | 87% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 247 | [x] | Battle Brothers (STEAM) | 16 | 2026-11-09 | 34 | 83% |  |
| 248 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 249 | [x] | Big Walk (STEAM) | 16 | 2026-11-29 | 29 | 78% |  |
| 250 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 62% |  |
| 251 | [x] | DRAPLINE (STEAM) | 16 | 2026-12-06 | 27 | 100% |  |
| 252 | [x] | CRUEL (STEAM) | 16 | 2026-11-09 | 26 | 94% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 253 | [x] | DOOM 3: BFG Edition (GOG) | 16 | 2026-12-01 | 25 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 254 | [x] | Torchlight II (EPIC) | 16 | 2026-11-09 | 24 | 82% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 255 | [x] | Super Monkey Ball Banana Mania (STEAM) | 16 | 2026-12-07 | 22 | 62% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 256 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 21 | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 257 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 258 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 37 | 43% |  |
| 259 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 31% |  |
| 260 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 82% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 261 | [x] | Mafia II (Classic) (GOG) | 15 | 2026-11-24 | 25 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 262 | [x] | Tower and Sword of Succubus (STEAM) | 15 | 2026-11-09 | 25 | 90% |  |
| 263 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 264 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 62% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 265 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 266 | [x] | Asphalt Legends  (STEAM) | 15 | 2026-12-06 | 21 | 61% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 267 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 268 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 14 | 2026-11-09 | 33 | 66% |  |
| 269 | [x] | Capcom Fighting Collection 2 (STEAM) | 14 | 2026-11-09 | 32 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 270 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 14 | 2026-11-09 | 28 | 96% |  |
| 271 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 272 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 26 | 100% |  |
| 273 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 79% |  |
| 274 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 90% |  |
| 275 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 24 | 92% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 276 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 277 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 20 | 80% |  |
| 278 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 279 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 280 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 281 | [x] | Mirror's Edge™ (GOG) | 13 | 2026-11-13 | 33 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 282 | [x] | Pinball FX Classic (STEAM) | 13 | 2026-11-09 | 31 | 89% |  |
| 283 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 78% |  |
| 284 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 27 | 69% |  |
| 285 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-12-03 | 25 | 80% |  |
| 286 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 83% |  |
| 287 | [x] | Horny Villa (STEAM) | 13 | 2026-11-09 | 23 | 88% |  |
| 288 | [x] | Nex Machina (STEAM) | 13 | 2026-11-09 | 23 | 93% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 289 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 13 | 2026-11-09 | 22 | 69% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 290 | [x] | Timberborn (STEAM) | 13 | 2026-11-09 | 22 | 86% |  |
| 291 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 22 | 93% |  |
| 292 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 293 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 294 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 295 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 21 | 60% |  |
| 296 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 297 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 21 | 73% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 298 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 93% |  |
| 299 | [x] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 2026-12-06 | 20 | 64% |  |
| 300 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 301 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 302 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 303 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 37 | 73% |  |
| 304 | [x] | sobosuba (STEAM) | 12 | 2026-11-09 | 34 | 83% |  |
| 305 | [x] | Prince of Persia (GOG) | 12 | 2026-11-09 | 33 | 73% |  |
| 306 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 33 | 65% |  |
| 307 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 28 | 64% |  |
| 308 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 28 | n/a |  |
| 309 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 64% |  |
| 310 | [x] | Strider (STEAM) | 12 | 2026-11-20 | 26 | 92% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 311 | [x] | Revolution Idle (STEAM) | 12 | 2026-11-08 | 25 | n/a |  |
| 312 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 313 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 314 | [x] | Goose Goose Duck (STEAM) | 12 | 2026-11-18 | 22 | 62% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 315 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 316 | [x] | Human Resource Machine (EPIC) | 12 | 2026-12-07 | 21 | 80% |  |
| 317 | [x] | Scrap Mechanic (STEAM) | 12 | 2026-11-09 | 21 | 90% |  |
| 318 | [x] | Sons Of The Forest (STEAM) | 12 | 2026-11-09 | 21 | 66% |  |
| 319 | [x] | Sid Meier's Civilization VI (EPIC) | 12 | 2026-12-07 | 20 | 60% |  |
| 320 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 321 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 322 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 323 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 81% |  |
| 324 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 325 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 11 | 2026-11-11 | 31 | 83% |  |
| 326 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 11 | 2026-11-13 | 30 | 83% |  |
| 327 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 11 | 2026-11-09 | 28 | 94% |  |
| 328 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-12-05 | 26 | 60% |  |
| 329 | [x] | Lust Goddess (STEAM) | 11 | 2026-11-09 | 26 | 52% |  |
| 330 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 11 | 2026-11-26 | 25 | 63% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 331 | [x] | Styx: Master of Shadows (EPIC) | 11 | 2026-11-23 | 24 | 62% |  |
| 332 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 77% |  |
| 333 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 11 | 2026-11-09 | 24 | 89% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 334 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 22 | 90% |  |
| 335 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 22 | 75% |  |
| 336 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 337 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 338 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 339 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 340 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 27 | 73% |  |
| 341 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 26 | 71% |  |
| 342 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 22% |  |
| 343 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 344 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 345 | [x] | Castle in the Clouds (STEAM) | 10 | 2026-11-09 | 22 | 75% |  |
| 346 | [x] | Antichamber (STEAM) | 10 | 2026-11-18 | 21 | 82% |  |
| 347 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 348 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 349 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 350 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 351 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 352 | [x] | SWORN (STEAM) | 9 | 2026-11-09 | 23 | 100% |  |
| 353 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 354 | [x] | Intravenous 2 (STEAM) | 9 | 2026-11-09 | 22 | 91% |  |
| 355 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 356 | [x] | Far Far West (STEAM) | 9 | 2026-11-09 | 20 | 50% |  |
| 357 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 20 | 74% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 358 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 359 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 360 | [x] | Ready or Not (STEAM) | 8 | 2026-11-09 | 24 | 85% |  |
| 361 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 95% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 362 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 83% |  |
| 363 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 364 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 365 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 366 | [x] | Rayman Origins (GOG) | 8 | 2026-11-09 | 20 | 38% |  |
| 367 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 368 | [x] | Blaster Master Zero (STEAM) | 7 | 2026-11-11 | 24 | 87% |  |
| 369 | [x] | WORLD OF FINAL FANTASY (STEAM) | 7 | 2026-11-09 | 22 | 87% |  |
| 370 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 7 | 2026-11-09 | 21 | 67% |  |
| 371 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 372 | [x] | GRANDIA HD Remaster (STEAM) | 7 | 2026-11-09 | 20 | 95% |  |
| 373 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 374 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 375 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 376 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 22 | 80% |  |
| 377 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 27 | 91% |  |
| 378 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 21 | 85% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 379 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 84% |  |
