# GameNative compatibility worklist

Generated: `2026-12-06T04:15:11.878Z` · Ratings since: `2026-09-07T04:15:11.878Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 93 |
| Probably does not work | 152 |
| Fix shipped, waiting for ratings | 17 |
| First launch fails | 271 |
| Mixed | 395 |
| Works | 1030 |
| Total | 1958 |

## Does not work (93)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 289 | 379 | 76% (since fix) | Does not open (90%) | 48% | today | 60% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 34 | 41 | 83% (14d) | Does not open (78%) | 40% | today | 61% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Borderlands 2 (EPIC) | 22 | 27 | 81% (14d) | Does not open (79%) | 43% | today | 46% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 4 | [x] 2026-10-18 | Project Zomboid (STEAM) | 77 | 89 | 87% (since fix) | Does not open (67%) | 29% | 1d ago | 26% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 5 | [ ] | Super Animal Royale (STEAM) | 20 | 21 | 95% (14d) | Does not open (81%) | 44% | 1d ago | 45% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 6 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 17 | 21 | 81% (14d) | Does not open (77%) | 47% | 2d ago | 33% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 7 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 17 | 21 | 81% (14d) | Does not open (60%) | 34% | today | 34% |  |
| 8 | [ ] | Pathogenic (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 59% | today | 59% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 9 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 48% | 2d ago | 79% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 10 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (92%) | 34% | today | 44% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 11 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 19% | 9d ago | 24% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 12 | [ ] | Until Then (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 53% | 3d ago | 67% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 13 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 35% | 4d ago | 44% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 14 | [ ] | Scott Pilgrim vs The World (STEAM) | 8 | 11 | 73% (since fix) | Does not open (71%) | 50% | 3d ago | 60% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 15 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 45% | today | 43% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 16 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 38% | 10d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 17 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (65%) | 58% | 1d ago | 83% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 18 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 47% | 1d ago | 59% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 19 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (64%) | 48% | 6d ago | 67% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 20 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (87%) | 0% | 3d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 21 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 29% | today | 30% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 22 | [ ] | Saints Row 2 (GOG) | 17 | 20 | 85% (last 20) | Does not open (90%) | 32% | today | 32% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 23 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 12% | today | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 24 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 50% | 6d ago | 71% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 25 | [ ] | Phasmophobia (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 36% | 1d ago | 21% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 26 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 57% | 3d ago | 87% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 27 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | 7% | 8d ago | 0% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 28 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 9% | 4d ago | 10% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 29 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 52% | today | 57% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 30 | [ ] | Call of Duty: Black Ops II (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | 48% | today | 52% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 31 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 50% | 7d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 32 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 17% | 1d ago | 20% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 33 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 38% | 2d ago | 52% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 34 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 12% | 22d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 35 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (68%) | 0% | 4d ago | 0% | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 36 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (76%) | 9% | 2d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 37 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 57% | 5d ago | 57% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 38 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 17d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 39 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 4% | today | 0% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 40 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 52% | 1d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 41 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (83%) | 23% | 12d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 42 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 58% | 6d ago | 55% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 43 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 39% | 2d ago | 50% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 44 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (70%) | 17% | today | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 45 | [ ] | Dead Space 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (66%) | 27% | today | 24% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 46 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 50% | 10d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 47 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 9% | 2d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 48 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 27% | 4d ago | 38% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 49 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 10% | 18d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 50 | [ ] | MECCHA CHAMELEON (STEAM) | 16 | 20 | 80% (last 20) | Does not open (70%) | 52% | today | 50% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 51 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | 2d ago | 8% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 52 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 25% | 9d ago | 38% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 53 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 0% | 35d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 54 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (56%) | 18% | 5d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 55 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 15d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 56 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 10% | 4d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 57 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 21% | 2d ago | 15% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 58 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (79%) | 9% | today | 11% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 59 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (86%) | 59% | 2d ago | 45% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 60 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 8% | 9d ago | 0% | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 61 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 10d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 62 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 53% | 8d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 63 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 0% | 21d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 64 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 10% | 7d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 65 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 36% | 8d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 66 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 7% | today | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 67 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 55% | 15d ago | 71% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 68 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 35% | 7d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 69 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 30% | 10d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 70 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 31% | 5d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 71 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 7% | today | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 72 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 30% | 1d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 73 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 25% | 1d ago | 8% | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 74 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 9d ago | 10% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 75 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 27% | 4d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 76 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 27% | 5d ago | 27% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 77 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 44% | 7d ago | 33% | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 78 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 20% | 3d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 79 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (60%) | 29% | 14d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 80 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 54% | 11d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 81 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | Does not open (61%) | 42% | 5d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 82 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 48% | 7d ago | 45% | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 83 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 31% | 9d ago | 25% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 84 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 44% | 16d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 85 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (69%) | 32% | 9d ago | 60% | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 86 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 39% | 12d ago | 50% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 87 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 14d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 88 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 50% | 25d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 89 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 0% | 2d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 90 | [ ] | Insaniquarium! Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 26% | 4d ago | 36% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 91 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (56%) | 56% | 1d ago | 92% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 92 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 36% | 5d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 93 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 40% | 12d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |

## Probably does not work (152)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 7d ago | n/a |  |
| 2 | [ ] | Counter-Strike 2 (STEAM) | 61 | 101 | 60% (since fix) | Does not open (67%) | 59% | today | 72% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 3 | [ ] | Bully: Scholarship Edition (STEAM) | 16 | 26 | 62% (14d) | Does not open (70%) | 27% | 1d ago | 28% |  |
| 4 | [ ] | Metro 2033 Redux (STEAM) | 13 | 22 | 59% (14d) | Does not open (74%) | 52% | today | 57% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 5 | [ ] | Saints Row 2 (STEAM) | 13 | 23 | 57% (14d) | Does not open (96%) | 33% | 1d ago | 44% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 6 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 12 | 21 | 57% (14d) | Does not open (86%) | 56% | today | 79% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 7 | [ ] | Mark of the Deep (EPIC) | 12 | 22 | 55% (14d) | Does not open (87%) | 48% | 1d ago | 90% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 8 | [ ] | The Sims™ 4 (STEAM) | 22 | 37 | 59% (since fix) | Does not open (89%) | 51% | today | 50% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 9 | [ ] | Garry's Mod (STEAM) | 23 | 41 | 56% (since fix) | Does not open (82%) | 55% | today | 57% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 10 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 19% | 2d ago | 30% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 11 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (72%) | 58% | 1d ago | 89% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 12 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 24 | 43 | 56% (since fix) | Does not open (78%) | 46% | today | 54% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | today | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 14 | [ ] | Sifu (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 50% | 2d ago | 81% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 15 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 59% | 1d ago | 73% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 16 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 11 | 20 | 55% (last 20) | Does not open (75%) | 52% | 7d ago | 42% |  |
| 17 | [ ] | Watch_Dogs (STEAM) | 7 | 14 | 50% (since fix) | Does not open (86%) | 40% | 2d ago | 48% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 18 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 33d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 19 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 31 | 68% (since fix) | Does not open (75%) | 46% | 3d ago | 40% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 20 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 58% | 6d ago | 89% |  |
| 21 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 54% | 4d ago | 38% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 22 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 49% | 1d ago | 82% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 23 | [ ] | Art of Rally (EPIC) | 13 | 20 | 65% (last 20) | Does not open (80%) | 53% | 2d ago | 96% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 24 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 59% | 1d ago | 61% |  |
| 25 | [ ] | Cat Quest (EPIC) | 12 | 20 | 60% (last 20) | Does not open (45%) | 46% | today | 75% |  |
| 26 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (89%) | 41% | 7d ago | 36% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 27 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 57% | today | 50% |  |
| 28 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 58% | 3d ago | 81% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 29 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 37% | 3d ago | 43% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 30 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 56% | today | 90% |  |
| 31 | [ ] | Peggle Deluxe (STEAM) | 9 | 14 | 64% (since fix) | Does not open (89%) | 57% | today | 47% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 32 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 17% | 2d ago | 12% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 33 | [ ] | Sonic Adventure™ 2  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 36% | today | 27% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 34 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 45% | 1d ago | 50% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 35 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 56d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 36 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 15d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 37 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (68%) | n/a | 2d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 38 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 51% | 6d ago | 54% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 39 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 11d ago | n/a |  |
| 40 | [ ] | Max Payne 3 (STEAM) | 10 | 15 | 67% (since fix) | Does not open (88%) | 49% | today | 71% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 41 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 22d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 42 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 5d ago | n/a |  |
| 43 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 13d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 44 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 40d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (64%) | 38% | 3d ago | 58% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | n/a | 39d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 47 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 9d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 48 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 47% | today | 48% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 49 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 31% | 4d ago | n/a |  |
| 50 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 54% | 3d ago | 69% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 51 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 2d ago | n/a |  |
| 52 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 29d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 53 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 25d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 54 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (59%) | 57% | 3d ago | 78% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 55 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 56% | 1d ago | 94% |  |
| 56 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 37d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 57 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 58% | today | 62% |  |
| 58 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 13d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 59 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (68%) | 8% | today | 7% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 60 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (73%) | 45% | 7d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 61 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (65%) | n/a | 34d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 62 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 23d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 63 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 10d ago | n/a |  |
| 64 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 7d ago | n/a |  |
| 65 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 37% | today | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 66 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 45% | 1d ago | 86% |  |
| 67 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 13% | 2d ago | n/a |  |
| 68 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | n/a | today | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 69 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 14d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 70 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 25d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 71 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 8d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 72 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | n/a | 33d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 73 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | n/a | 34d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 74 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 54d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 75 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | n/a | 19d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 76 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | n/a | 21d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 77 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | n/a | 13d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 78 | [ ] | Rivals of Aether II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 43% | 1d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 79 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 55% | 3d ago | 60% |  |
| 80 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 1d ago | n/a |  |
| 81 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (92%) | n/a | today | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 82 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 7d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 83 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 37% | 1d ago | 41% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 84 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (53%) | 20% | today | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 85 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 39% | 10d ago | 29% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 86 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 58% | 10d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 87 | [ ] | Path of Exile 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 57% | today | 69% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 88 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | n/a | 1d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 89 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | n/a | 1d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 90 | [ ] | Romestead (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 57% | 2d ago | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 91 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 58% | 5d ago | 75% |  |
| 92 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 47% | 5d ago | 64% |  |
| 93 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 11d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 94 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (77%) | n/a | 10d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 95 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 39d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 96 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 5d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 97 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 11d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 98 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 46d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 99 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 1d ago | n/a |  |
| 100 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (69%) | 45% | today | 58% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 101 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 4d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 102 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 39% | 3d ago | n/a |  |
| 103 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 57% | 6d ago | 58% |  |
| 104 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 28% | 7d ago | n/a |  |
| 105 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 33% | 4d ago | n/a |  |
| 106 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 27d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 107 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 5d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 108 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 3d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 109 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 8d ago | n/a |  |
| 110 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 42% | 1d ago | n/a |  |
| 111 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (33%) | n/a | 28d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 112 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 41d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 113 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 39% | 4d ago | 33% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 114 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | n/a | 11d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 115 | [ ] | Lost Planet: Extreme Condition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | n/a | today | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 116 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 12 | 20 | 60% (last 20) | Does not open (50%) | 54% | today | n/a |  |
| 117 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 42% | 3d ago | 54% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 118 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | n/a | today | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 119 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 13d ago | n/a |  |
| 120 | [ ] | SimCity 4 Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | n/a | 1d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 121 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | n/a | 38d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 122 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 55% | 7d ago | n/a |  |
| 123 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 31d ago | n/a |  |
| 124 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 36% | 4d ago | 52% |  |
| 125 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 4d ago | n/a |  |
| 126 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 37% | 10d ago | n/a |  |
| 127 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 56% | 9d ago | n/a |  |
| 128 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 32% | 1d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 129 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 57% | 1d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 130 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 25% | 10d ago | n/a |  |
| 131 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 25% | 6d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 132 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 12d ago | n/a |  |
| 133 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 1d ago | n/a |  |
| 134 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 2d ago | n/a |  |
| 135 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (89%) | n/a | 14d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 136 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 53% | 36d ago | n/a |  |
| 137 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (46%) | 50% | 2d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 138 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 139 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 6d ago | n/a |  |
| 140 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 13d ago | n/a |  |
| 141 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 17d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 142 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (94%) | 50% | 11d ago | 29% (drop) |  |
| 143 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 48% | 2d ago | 69% |  |
| 144 | [ ] | Audiosurf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (45%) | 9% | 6d ago | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 145 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | 1d ago | n/a |  |
| 146 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | n/a | 4d ago | n/a |  |
| 147 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | 1d ago | n/a |  |
| 148 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | today | n/a |  |
| 149 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 59% | 1d ago | n/a |  |
| 150 | [ ] | Turnip Boy Robs a Bank (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 50% | 1d ago | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 151 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 18d ago | n/a |  |
| 152 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | n/a | 1d ago | n/a |  |

## Fix shipped, waiting for ratings (17)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 3 | 2 | 1d ago |  |
| 2 | VRChat (STEAM) | 2026-12-01 | 4 | 4 | 4d ago | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 3 | Trackmania (STEAM) | n/a | 7 | 1 | 2d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 2d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 19d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 6d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 7 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 7d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 7 | 7 | 4d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 4d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | Rayman Legends (STEAM) | n/a | 4 | 4 | today | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 11 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 19d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 12 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 9d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 13 | BattleBit Remastered (STEAM) | 2026-12-01 | 0 | 0 | 37d ago | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 14 | XCOM: Enemy Unknown (STEAM) | n/a | 3 | 2 | 2d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 15 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 7 | 6 | 2d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 16 | DayZ (STEAM) | 2026-12-01 | 0 | 0 | 8d ago | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 17 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 2d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (271)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 92 | 111 | 83% (14d) | Does not open (60%) | 96% | today | 95% |  |
| 2 | [ ] | ELDEN RING (STEAM) | 23 | 24 | 96% (since fix) | Does not open (85%) | 60% | today | 57% |  |
| 3 | [ ] | Slay the Spire (STEAM) | 65 | 103 | 63% (14d) | Does not open (83%) | 64% | today | 79% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 61 | 80 | 76% (14d) | Does not open (56%) | 83% | today | 87% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 135 | 186 | 73% (since fix) | Does not open (88%) | 81% | today | 84% |  |
| 6 | [ ] | MONSTER HUNTER RISE (STEAM) | 46 | 70 | 66% (14d) | Does not open (83%) | 63% | today | 60% |  |
| 7 | [ ] | Half-Life (STEAM) | 37 | 68 | 54% (14d) | Does not open (58%) | 67% | today | 69% |  |
| 8 | [ ] | Halo: The Master Chief Collection (STEAM) | 12 | 22 | 55% (since fix) | Does not open (49%) | 91% | today | 89% |  |
| 9 | [ ] | Grand Theft Auto V (EPIC) | 34 | 36 | 94% (14d) | Does not open (87%) | 82% | today | 89% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 10 | [ ] | Buckshot Roulette (STEAM) | 30 | 59 | 51% (14d) | Does not open (72%) | 64% | today | 85% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 11 | [ ] | Valheim (STEAM) | 64 | 120 | 53% (since fix) | No graphics (54%) | 79% | today | 79% |  |
| 12 | [ ] | RimWorld (STEAM) | 27 | 37 | 73% (14d) | Does not open (56%) | 72% | today | 65% |  |
| 13 | [ ] | ROB RUN (STEAM) | 25 | 42 | 60% (14d) | Does not open (82%) | 75% | today | 77% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 14 | [ ] | PEAK (STEAM) | 23 | 37 | 62% (14d) | Does not open (65%) | 78% | today | 86% |  |
| 15 | [ ] | Palworld (STEAM) | 22 | 40 | 55% (14d) | Does not open (71%) | 84% | today | 86% |  |
| 16 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 19 | 22 | 86% (14d) | Does not open (85%) | 74% | today | 87% |  |
| 17 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (14d) | Does not open (66%) | 94% | 1d ago | 96% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 18 | [ ] | DREDGE (EPIC) | 17 | 22 | 77% (14d) | Does not open (81%) | 60% | today | 86% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 19 | [ ] | Euro Truck Simulator 2 (STEAM) | 17 | 29 | 59% (14d) | Does not open (67%) | 66% | today | 67% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 20 | [ ] | Catherine Classic (STEAM) | 17 | 21 | 81% (14d) | No graphics (31%) | 63% | 1d ago | 85% |  |
| 21 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 26 | 65% (14d) | Does not open (59%) | 89% | today | 88% |  |
| 22 | [ ] | Red Dead Redemption 2 (STEAM) | 37 | 74 | 50% (since fix) | Does not open (95%) | 87% | 1d ago | 85% |  |
| 23 | [ ] | Ori and the Will of the Wisps (STEAM) | 16 | 30 | 53% (14d) | Does not open (73%) | 91% | today | 92% |  |
| 24 | [ ] | Assassin's Creed (STEAM) | 16 | 26 | 62% (14d) | Controller issues (71%) | 77% | today | 81% |  |
| 25 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 15 | 24 | 63% (14d) | Does not open (97%) | 60% | today | 100% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 26 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 70% | 3d ago | 60% |  |
| 27 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (43%) | 90% | 2d ago | 86% |  |
| 28 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (14d) | Controller issues (96%) | 89% | 1d ago | 94% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 29 | [ ] | Devil May Cry 5 (STEAM) | 14 | 23 | 61% (14d) | Does not open (82%) | 72% | today | 70% |  |
| 30 | [ ] | Probably Stolen (STEAM) | 14 | 27 | 52% (14d) | Does not open (60%) | 82% | today | 86% |  |
| 31 | [ ] | Assetto Corsa (STEAM) | 14 | 26 | 54% (14d) | Controller issues (46%) | 83% | 1d ago | 84% |  |
| 32 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 69% | 3d ago | 70% |  |
| 33 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 45 | 60% (since fix) | Does not open (77%) | 83% | 2d ago | 82% |  |
| 34 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 20 | 60% (14d) | Does not open (63%) | 81% | today | 77% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 35 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 89% | today | 95% |  |
| 36 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (65%) | 88% | today | 93% |  |
| 37 | [ ] | FINAL FANTASY (STEAM) | 16 | 20 | 80% (last 20) | Does not open (90%) | 77% | today | 78% |  |
| 38 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (61%) | 68% | today | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 39 | [ ] | BeamNG.drive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 65% | today | 70% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 40 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 73% | today | 76% |  |
| 41 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 68% | 1d ago | 72% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 42 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 8d ago | 100% |  |
| 43 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (92%) | 71% | 1d ago | 100% |  |
| 44 | [ ] | Quake (STEAM) | 12 | 20 | 60% (last 20) | Does not open (59%) | 70% | today | 75% |  |
| 45 | [ ] | Call of Duty: Black Ops III (STEAM) | 10 | 20 | 50% (14d) | Does not open (77%) | 83% | 1d ago | 82% |  |
| 46 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (14d) | Does not open (79%) | 80% | today | 61% |  |
| 47 | [ ] | Grand Theft Auto: Vice City (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 90% | today | 98% |  |
| 48 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 87% | today | 89% |  |
| 49 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 67% | 1d ago | 82% |  |
| 50 | [ ] | Dressmaker (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 70% | 2d ago | 74% |  |
| 51 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 77% | today | 86% |  |
| 52 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 68% | 5d ago | 67% |  |
| 53 | [ ] | Moonstone Island (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (61%) | 78% | 5d ago | 65% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 54 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 72% | today | 69% |  |
| 55 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (42%) | 88% | 5d ago | 80% |  |
| 56 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 95% | 1d ago | 94% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 57 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 88% | today | 93% |  |
| 58 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (62%) | 82% | today | 83% |  |
| 59 | [ ] | Far Cry® 3 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 62% | 1d ago | 57% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 60 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 78% | today | 91% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 61 | [ ] | Team Fortress 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 78% | today | 82% |  |
| 62 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (52%) | 98% | today | 96% |  |
| 63 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 71% | today | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 64 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 78% | 1d ago | 71% |  |
| 65 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (63%) | 86% | today | 86% |  |
| 66 | [ ] | Fallout: New Vegas PCR (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 73% | 4d ago | 90% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 67 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (72%) | 90% | today | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 68 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 81% | 11d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 69 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (43%) | 85% | 3d ago | 96% |  |
| 70 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 89% | 1d ago | n/a |  |
| 71 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 62% | 5d ago | 43% |  |
| 72 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 62% | 7d ago | 61% |  |
| 73 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 61% | today | 56% |  |
| 74 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 80% | 2d ago | 83% |  |
| 75 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 83% | 5d ago | 96% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 76 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 62% | 7d ago | n/a |  |
| 77 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 61% | 1d ago | 87% |  |
| 78 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (47%) | 82% | 1d ago | 85% |  |
| 79 | [ ] | Guild Wars 2® (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 84% | 3d ago | 84% |  |
| 80 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 84% | today | 79% |  |
| 81 | [ ] | Resident Evil 4 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 80% | today | 77% |  |
| 82 | [ ] | Palia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 65% | 3d ago | 70% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 83 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 87% | today | 94% |  |
| 84 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (68%) | 92% | 1d ago | 96% |  |
| 85 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 84% | 1d ago | 85% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 86 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (77%) | 84% | 19d ago | 71% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 87 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 81% | today | 77% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 88 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 63% | today | 77% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 89 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 60% | today | 73% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 90 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 86% | today | 85% |  |
| 91 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 90% | 1d ago | 90% |  |
| 92 | [ ] | PlateUp! (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 82% | today | 90% |  |
| 93 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 74% | 1d ago | 90% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 94 | [ ] | Chained Echoes (GOG) | 13 | 20 | 65% (last 20) | Does not open (58%) | 70% | 2d ago | 85% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 95 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 91% | today | n/a |  |
| 96 | [ ] | Poppy Playtime (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 60% | today | 62% |  |
| 97 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 77% | today | 78% |  |
| 98 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 68% | 2d ago | 77% |  |
| 99 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 62% | today | 62% |  |
| 100 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 75% | today | 80% |  |
| 101 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (77%) | 60% | 1d ago | 94% |  |
| 102 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (94%) | 97% | 1d ago | 100% |  |
| 103 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 85% | today | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 104 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 75% | 1d ago | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 105 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 76% | 8d ago | 80% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 106 | [ ] | Tails of Iron (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 93% | 1d ago | 92% |  |
| 107 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (41%) | 93% | today | 95% |  |
| 108 | [ ] | Dota 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 74% | 2d ago | 86% |  |
| 109 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 81% | 10d ago | 90% |  |
| 110 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 73% | today | 70% |  |
| 111 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 83% | 2d ago | 77% |  |
| 112 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 92% | today | n/a |  |
| 113 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 83% | 1d ago | 80% |  |
| 114 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 60% | 4d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 115 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 64% | 5d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 116 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 73% | today | 71% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 117 | [ ] | Dead by Daylight (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 67% | today | 50% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 118 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (39%) | 68% | today | 75% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 119 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (85%) | 64% | 3d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 120 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 78% | 2d ago | 77% |  |
| 121 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 78% | 2d ago | n/a |  |
| 122 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 86% | today | 80% |  |
| 123 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 83% | 1d ago | 95% |  |
| 124 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 100% | today | 100% |  |
| 125 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | No graphics (50%) | 91% | 5d ago | n/a |  |
| 126 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 3d ago | 86% |  |
| 127 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (45%) | 82% | 2d ago | 92% |  |
| 128 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 88% | 16d ago | n/a |  |
| 129 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 10 | 20 | 50% (last 20) | Does not open (69%) | 62% | 6d ago | n/a |  |
| 130 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 73% | 22d ago | 67% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 131 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 96% | today | 100% |  |
| 132 | [ ] | Sonic Origins (STEAM) | 13 | 20 | 65% (last 20) | Does not open (68%) | 76% | today | 77% |  |
| 133 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (46%) | 73% | today | 61% |  |
| 134 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 65% | today | 67% |  |
| 135 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 69% | 9d ago | 80% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 136 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 85% | 2d ago | 86% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 137 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (56%) | 100% | 2d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 138 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (71%) | 88% | 6d ago | 91% |  |
| 139 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 73% | 3d ago | 68% |  |
| 140 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 62% | 2d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 141 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 82% | today | 89% |  |
| 142 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 89% | today | 89% |  |
| 143 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 83% | 7d ago | 79% |  |
| 144 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 92% | 5d ago | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 145 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 95% | 3d ago | 93% |  |
| 146 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (79%) | 68% | 1d ago | 77% |  |
| 147 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (58%) | 86% | today | 83% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 148 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 80% | 6d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 149 | [ ] | Sonic Generations (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 61% | today | 74% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 150 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 68% | 3d ago | n/a |  |
| 151 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 65% | 9d ago | n/a |  |
| 152 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 91% | today | 83% |  |
| 153 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 60% | 4d ago | n/a |  |
| 154 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 88% | 5d ago | 94% |  |
| 155 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 97% | 6d ago | 94% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 156 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 75% | 4d ago | 91% |  |
| 157 | [ ] | State of Decay: Year-One (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 83% | 2d ago | 83% |  |
| 158 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 96% | 1d ago | 93% |  |
| 159 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 75% | 1d ago | 82% |  |
| 160 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 69% | today | n/a |  |
| 161 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 67% | 13d ago | 83% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 162 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 12d ago | n/a |  |
| 163 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 79% | today | 77% |  |
| 164 | [ ] | Call of Juarez Gunslinger (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 64% | 2d ago | 61% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 165 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 70% | 1d ago | 76% |  |
| 166 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (86%) | 96% | today | 100% |  |
| 167 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 74% | 7d ago | 73% |  |
| 168 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (39%) | 83% | today | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 169 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 68% | 7d ago | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 170 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 88% | today | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 171 | [ ] | Opus Magnum (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 100% | today | n/a |  |
| 172 | [ ] | Watch_Dogs 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (97%) | 67% | 1d ago | 88% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 173 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 65% | 2d ago | 42% (drop) | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 174 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 68% | 1d ago | 60% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 175 | [ ] | Isekai: Waifu Overlord (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 84% | today | 85% |  |
| 176 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 97% | 3d ago | 90% |  |
| 177 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 69% | 6d ago | 80% |  |
| 178 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 76% | today | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 179 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (75%) | 77% | 7d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 180 | [ ] | Capcom Arcade Stadium (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 73% | today | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 181 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 78% | 6d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 182 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 68% | 5d ago | 60% |  |
| 183 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 65% | 4d ago | n/a |  |
| 184 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (60%) | 92% | 3d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 185 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 86% | 13d ago | 92% |  |
| 186 | [ ] | Party Animals (STEAM) | 15 | 20 | 75% (last 20) | Does not open (55%) | 75% | 4d ago | 80% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 187 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (59%) | 73% | 3d ago | 70% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 188 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 74% | 9d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 189 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (57%) | 89% | 4d ago | 77% |  |
| 190 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 77% | 10d ago | n/a |  |
| 191 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (80%) | 91% | 1d ago | n/a |  |
| 192 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | today | n/a |  |
| 193 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 1d ago | 100% |  |
| 194 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 67% | 3d ago | 67% |  |
| 195 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (68%) | 64% | 1d ago | 80% |  |
| 196 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 87% | 3d ago | 100% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 197 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 80% | 9d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 198 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 78% | 3d ago | 86% |  |
| 199 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 72% | 6d ago | 82% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 200 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 73% | 13d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 201 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 82% | 25d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 202 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 62% | 2d ago | 60% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 203 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 70% | today | 75% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 204 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 78% | 9d ago | n/a |  |
| 205 | [ ] | Secrets of Grindea (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 84% | 5d ago | 90% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 206 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 81% | 7d ago | 67% |  |
| 207 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 11 | 20 | 55% (last 20) | No graphics (76%) | 93% | 6d ago | 89% |  |
| 208 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (80%) | 94% | 2d ago | 93% |  |
| 209 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 70% | 4d ago | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 210 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (60%) | 79% | 13d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 211 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | 9d ago | n/a |  |
| 212 | [ ] | Asphalt Legends  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 67% | 1d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 213 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 82% | 10d ago | n/a |  |
| 214 | [ ] | [REDACTED] (EPIC) | 14 | 20 | 70% (last 20) | No graphics (44%) | 64% | 1d ago | n/a |  |
| 215 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 10d ago | n/a |  |
| 216 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (53%) | 76% | today | 85% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 217 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 62% | 8d ago | n/a |  |
| 218 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 93% | today | 90% |  |
| 219 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 64% | 2d ago | 67% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 220 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 86% | 12d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 221 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (53%) | 93% | 2d ago | 90% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 222 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 60% | 7d ago | n/a |  |
| 223 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 89% | 4d ago | 91% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 224 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 91% | 1d ago | 92% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 225 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 69% | 16d ago | n/a |  |
| 226 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 85% | 7d ago | 83% |  |
| 227 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 69% | 18d ago | 47% (drop) |  |
| 228 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 69% | 10d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 229 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 73% | 2d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 230 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 64% | 11d ago | n/a |  |
| 231 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 90% | 9d ago | 92% | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 232 | [ ] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 81% | 4d ago | 70% |  |
| 233 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | 7d ago | 92% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 234 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 10d ago | n/a |  |
| 235 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 68% | 13d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 236 | [ ] | Nex Machina (STEAM) | 11 | 20 | 55% (last 20) | No graphics (56%) | 93% | 3d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 237 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 80% | today | 80% |  |
| 238 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 79% | 24d ago | n/a |  |
| 239 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 69% | today | 68% |  |
| 240 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 71% | 13d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 241 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 84% | 6d ago | n/a |  |
| 242 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 62% | 6d ago | n/a |  |
| 243 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 94% | 28d ago | n/a |  |
| 244 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 82% | 7d ago | n/a |  |
| 245 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (48%) | 81% | 5d ago | n/a |  |
| 246 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 73% | 8d ago | n/a |  |
| 247 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 94% | 5d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 248 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 80% | today | n/a |  |
| 249 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 87% | 7d ago | 77% |  |
| 250 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 88% | 6d ago | 80% |  |
| 251 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 75% | today | n/a |  |
| 252 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 62% | 1d ago | n/a |  |
| 253 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 91% | 3d ago | n/a |  |
| 254 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 73% | 10d ago | 94% |  |
| 255 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 69% | 1d ago | n/a |  |
| 256 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 83% | 2d ago | n/a |  |
| 257 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 90% | 2d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 258 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (57%) | 69% | 4d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 259 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 69% | 6d ago | 67% |  |
| 260 | [ ] | Danganronpa Another Episode: Ultra Despair Girls (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 83% | 1d ago | n/a |  |
| 261 | [ ] | GOD EATER RESURRECTION (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 85% | today | 90% |  |
| 262 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 80% | 16d ago | n/a |  |
| 263 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 71% | 6d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 264 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 82% | 3d ago | 82% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 265 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (70%) | 100% | 3d ago | n/a |  |
| 266 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 92% | 2d ago | 94% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 267 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 90% | 1d ago | 90% |  |
| 268 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 65% | today | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 269 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 71% | today | 75% |  |
| 270 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | 8d ago | n/a |  |
| 271 | [ ] | Sonic Frontiers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 85% | today | 87% |  |

## Recently recovered (367)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 1071 | 2026-12-04 | 1366 | 64% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Grim Dawn (STEAM) | 342 | 2026-11-08 | 438 | 78% |  |
| 3 | [x] | Half-Life (STEAM) | 336 | 2026-11-09 | 589 | 67% |  |
| 4 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 271 | 2026-11-14 | 449 | 81% |  |
| 5 | [x] | MONSTER HUNTER RISE (STEAM) | 252 | 2026-11-17 | 532 | 63% |  |
| 6 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 205 | 2026-11-09 | 358 | 66% |  |
| 7 | [x] | Alan Wake (STEAM) | 183 | 2026-11-14 | 221 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 8 | [x] | DREDGE (EPIC) | 172 | 2026-12-06 | 214 | 60% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 9 | [x] | Buckshot Roulette (STEAM) | 171 | 2026-12-04 | 378 | 64% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 10 | [x] | Geometry Dash (STEAM) | 167 | 2026-11-11 | 465 | 72% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 11 | [x] | BeamNG.drive (STEAM) | 153 | 2026-11-09 | 199 | 65% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 12 | [x] | Castlevania Advance Collection (STEAM) | 131 | 2026-11-09 | 205 | 89% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 13 | [x] | Team Fortress 2 (STEAM) | 130 | 2026-11-09 | 224 | 78% |  |
| 14 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 127 | 2026-11-09 | 167 | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 15 | [x] | BioShock (STEAM) | 120 | 2026-11-09 | 254 | 68% |  |
| 16 | [x] | Sid Meier's Civilization V (STEAM) | 120 | 2026-11-10 | 142 | 72% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 17 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 83% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 18 | [x] | Hogwarts Legacy (STEAM) | 118 | 2026-12-03 | 180 | 36% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 19 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 116 | 2026-11-29 | 184 | 74% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 20 | [x] | Euro Truck Simulator 2 (STEAM) | 105 | 2026-11-23 | 192 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 21 | [x] | Call of Duty: Black Ops (STEAM) | 102 | 2026-11-13 | 127 | 24% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 22 | [x] | Far Cry® 3 (STEAM) | 96 | 2026-12-04 | 109 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 23 | [x] | Catherine Classic (STEAM) | 93 | 2026-12-04 | 161 | 63% |  |
| 24 | [x] | Cave Story+ (STEAM) | 84 | 2026-11-09 | 91 | 84% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 25 | [x] | Grand Theft Auto V (EPIC) | 81 | 2026-11-09 | 87 | 82% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 26 | [x] | Mirror's Edge (STEAM) | 78 | 2026-11-09 | 152 | 65% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 27 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 127 | 67% |  |
| 28 | [x] | Fallout: New Vegas PCR (STEAM) | 78 | 2026-11-20 | 108 | 73% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 29 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 77 | 2026-11-09 | 117 | 84% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 30 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 76 | 2026-11-23 | 94 | 78% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 31 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 80 | 76% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 32 | [x] | Horizon Chase Turbo (EPIC) | 75 | 2026-12-03 | 223 | 70% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 33 | [x] | Transistor (STEAM) | 75 | 2026-12-03 | 84 | 40% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 34 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 74 | 2026-11-15 | 118 | 87% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 35 | [x] | Assassin's Creed II (STEAM) | 73 | 2026-11-10 | 76 | 56% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 36 | [x] | Order of the Sinking Star (STEAM) | 72 | 2026-11-09 | 113 | 59% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 37 | [x] | DOOM 3: BFG Edition (STEAM) | 70 | 2026-11-09 | 113 | 71% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 38 | [x] | The Witcher: Enhanced Edition (STEAM) | 69 | 2026-11-09 | 94 | 76% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 39 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 67 | 2026-11-09 | 113 | 73% |  |
| 40 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 85 | 73% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 41 | [x] | Necesse (STEAM) | 66 | 2026-11-22 | 76 | 66% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 42 | [x] | Moonstone Island (STEAM) | 64 | 2026-11-09 | 91 | 78% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 43 | [x] | Borderlands 3 (STEAM) | 63 | 2026-11-09 | 98 | 95% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 44 | [x] | Stardew Valley (GOG) | 61 | 2026-11-11 | 105 | 78% |  |
| 45 | [x] | American Truck Simulator (STEAM) | 61 | 2026-11-09 | 98 | 69% |  |
| 46 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 91 | 74% |  |
| 47 | [x] | ROB RUN (STEAM) | 61 | 2026-11-17 | 90 | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 48 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 61 | 2026-11-09 | 80 | 95% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 49 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 91 | 63% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 50 | [x] | MapleStory (STEAM) | 60 | 2026-12-04 | 65 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 51 | [x] | GRID (STEAM) | 59 | 2026-11-21 | 76 | 43% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 52 | [x] | Spyro™ Reignited Trilogy (STEAM) | 58 | 2026-11-09 | 105 | 88% |  |
| 53 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 56 | 2026-12-06 | 128 | 65% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 54 | [x] | Quake (STEAM) | 55 | 2026-11-09 | 165 | 70% |  |
| 55 | [x] | Brawlhalla (STEAM) | 53 | 2026-11-09 | 111 | 68% |  |
| 56 | [x] | Age of Empires II: Definitive Edition (STEAM) | 53 | 2026-11-10 | 75 | 64% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 57 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 52 | 2026-11-09 | 95 | 95% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 58 | [x] | Need for Speed: Hot Pursuit (STEAM) | 52 | 2026-11-09 | 87 | 65% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 59 | [x] | Call of Duty: World at War (STEAM) | 52 | 2026-11-09 | 69 | 68% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 60 | [x] | Disgaea 5 Complete (STEAM) | 52 | 2026-11-09 | 59 | 84% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 61 | [x] | Psychonauts (STEAM) | 51 | 2026-11-09 | 119 | 94% |  |
| 62 | [x] | MIO: Memories in Orbit (STEAM) | 50 | 2026-11-09 | 101 | 95% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 63 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-05 | 84 | 67% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 64 | [x] | Ballionaire (STEAM) | 49 | 2026-11-09 | 97 | 82% |  |
| 65 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 398 | 70% |  |
| 66 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 48 | 2026-11-29 | 69 | 66% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 67 | [x] | Moonlighter (EPIC) | 48 | 2026-11-09 | 52 | 90% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 68 | [x] | Caravan SandWitch (EPIC) | 47 | 2026-11-09 | 95 | 68% |  |
| 69 | [x] | Absolute Drift (EPIC) | 46 | 2026-12-05 | 203 | 56% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 70 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 46 | 2026-11-09 | 84 | 54% |  |
| 71 | [x] | Poppy Playtime (STEAM) | 46 | 2026-12-04 | 83 | 60% |  |
| 72 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 74% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 73 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 73 | 77% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 74 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 46 | 2026-11-25 | 60 | 85% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 75 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 54 | 67% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 76 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 43 | 2026-11-09 | 60 | 81% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 77 | [x] | Vital Shell (STEAM) | 42 | 2026-11-09 | 95 | 84% |  |
| 78 | [x] | Fable - The Lost Chapters (STEAM) | 42 | 2026-11-09 | 75 | 83% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 79 | [x] | Oxygen Not Included (STEAM) | 41 | 2026-11-11 | 68 | 72% |  |
| 80 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 41 | 2026-12-06 | 59 | 60% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 81 | [x] | TBH: Task Bar Hero (STEAM) | 40 | 2026-11-09 | 66 | 81% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 82 | [x] | HELLDIVERS™ (STEAM) | 40 | 2026-11-30 | 53 | 64% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 83 | [x] | A Plague Tale: Innocence (STEAM) | 39 | 2026-12-05 | 43 | 64% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 84 | [x] | Sovereign Tower (STEAM) | 38 | 2026-11-09 | 85 | 80% |  |
| 85 | [x] | STEINS;GATE (STEAM) | 38 | 2026-11-09 | 72 | 82% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 86 | [x] | Hollow Knight: Silksong (GOG) | 38 | 2026-12-04 | 70 | 64% |  |
| 87 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 38 | 2026-11-09 | 67 | 85% |  |
| 88 | [x] | METAL SLUG 3 (STEAM) | 38 | 2026-11-24 | 51 | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 89 | [x] | Firewatch (STEAM) | 37 | 2026-11-10 | 95 | 97% |  |
| 90 | [x] | Starbound (STEAM) | 37 | 2026-11-09 | 64 | 94% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 91 | [x] | Street Fighter™ 6 (STEAM) | 37 | 2026-11-09 | 55 | 75% |  |
| 92 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 36 | 2026-11-09 | 73 | 79% |  |
| 93 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 36 | 2026-12-03 | 73 | 68% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 94 | [x] | Alex Kidd in Miracle World DX (EPIC) | 36 | 2026-12-06 | 46 | 64% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 95 | [x] | Sonic Generations (STEAM) | 36 | 2026-12-03 | 44 | 61% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 96 | [x] | Dead by Daylight (STEAM) | 35 | 2026-11-09 | 42 | 67% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 97 | [x] | SurrounDead (STEAM) | 34 | 2026-11-09 | 63 | 84% |  |
| 98 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 34 | 2026-11-17 | 59 | 76% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 99 | [x] | Russian Fishing 4 (STEAM) | 34 | 2026-12-01 | 42 | 62% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 100 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 33 | 2026-11-09 | 69 | 86% |  |
| 101 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 33 | 2026-11-09 | 54 | 93% |  |
| 102 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 54 | 91% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 103 | [x] | L.A. Noire (STEAM) | 33 | 2026-11-24 | 44 | 76% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 104 | [x] | Gunfire Reborn (STEAM) | 33 | 2026-11-09 | 38 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 105 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 32 | 2026-11-09 | 59 | 58% |  |
| 106 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 58 | 82% |  |
| 107 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 57 | 64% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 108 | [x] | Metro 2033 (STEAM) | 32 | 2026-11-29 | 48 | 58% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 109 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 32 | 2026-11-09 | 38 | 85% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 110 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 105 | 61% |  |
| 111 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 74 | 60% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 112 | [x] | Borderlands: The Pre-Sequel (STEAM) | 31 | 2026-11-09 | 73 | 75% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 113 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 70 | 90% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 114 | [x] | Digimon World: Next Order (STEAM) | 31 | 2026-11-09 | 67 | 94% |  |
| 115 | [x] | Okami HD (STEAM) | 31 | 2026-11-09 | 62 | 95% |  |
| 116 | [x] | COCOON (STEAM) | 31 | 2026-11-09 | 58 | 86% |  |
| 117 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 52 | 82% |  |
| 118 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 31 | 2026-11-09 | 50 | 76% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 119 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 72 | 76% |  |
| 120 | [x] | Being a DIK (STEAM) | 30 | 2026-11-09 | 71 | 76% |  |
| 121 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 68 | 82% |  |
| 122 | [x] | Darksiders (STEAM) | 30 | 2026-11-09 | 43 | 68% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 123 | [x] | Supermarket Together (STEAM) | 30 | 2026-11-18 | 37 | 74% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 124 | [x] | Overwatch® (STEAM) | 30 | 2026-11-10 | 35 | 79% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 125 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 29 | 2026-11-09 | 53 | 62% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 126 | [x] | Age of Empires II (2013) (STEAM) | 29 | 2026-11-09 | 48 | 81% |  |
| 127 | [x] | Breathedge (STEAM) | 29 | 2026-11-23 | 46 | 80% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 128 | [x] | Call of Juarez Gunslinger (STEAM) | 29 | 2026-11-09 | 43 | 64% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 129 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 54 | 78% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 130 | [x] | Prince of Persia: The Sands of Time (STEAM) | 28 | 2026-11-09 | 49 | 83% |  |
| 131 | [x] | Max Payne (STEAM) | 28 | 2026-11-09 | 44 | 73% |  |
| 132 | [x] | Yakuza: Like a Dragon (STEAM) | 28 | 2026-11-09 | 38 | 65% |  |
| 133 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 28 | 2026-11-09 | 32 | 92% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 134 | [x] | Amnesia: The Dark Descent (STEAM) | 27 | 2026-11-09 | 64 | 87% |  |
| 135 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 57 | 75% |  |
| 136 | [x] | Sonic Origins (STEAM) | 27 | 2026-11-09 | 49 | 76% |  |
| 137 | [x] | Heavy Rain (STEAM) | 27 | 2026-11-09 | 48 | 88% |  |
| 138 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 27 | 2026-11-09 | 44 | 79% |  |
| 139 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 37 | 65% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 140 | [x] | Monster Hunter Wilds (STEAM) | 27 | 2026-11-09 | 28 | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 141 | [x] | Alien: Isolation (EPIC) | 26 | 2026-12-06 | 63 | 60% |  |
| 142 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 26 | 2026-11-09 | 49 | 93% |  |
| 143 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 26 | 2026-11-09 | 47 | 82% |  |
| 144 | [x] | Need for Speed™ Rivals (STEAM) | 26 | 2026-11-10 | 47 | 64% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 145 | [x] | Aggelos (STEAM) | 26 | 2026-11-09 | 43 | 88% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 146 | [x] | Secrets of Grindea (STEAM) | 26 | 2026-11-09 | 43 | 84% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 147 | [x] | Plague Inc: Evolved (STEAM) | 26 | 2026-11-16 | 40 | 68% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 148 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 37 | 96% |  |
| 149 | [x] | SnowRunner (STEAM) | 26 | 2026-11-09 | 37 | 89% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 150 | [x] | CrossCode (GOG) | 26 | 2026-11-09 | 32 | 77% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 151 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 26 | 2026-11-19 | 28 | 73% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 152 | [x] | Red Dead Redemption (STEAM) | 26 | 2026-11-09 | 27 | 44% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 153 | [x] | Tomb Raider: Anniversary (STEAM) | 25 | 2026-11-09 | 54 | 74% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 154 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 49 | 83% |  |
| 155 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 84% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 156 | [x] | Resident Evil Village (STEAM) | 25 | 2026-11-09 | 46 | 89% |  |
| 157 | [x] | Hero Siege (STEAM) | 25 | 2026-11-09 | 45 | 83% |  |
| 158 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 25 | 2026-11-09 | 43 | 89% |  |
| 159 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 33 | 86% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 160 | [x] | Metro: Last Light Complete Edition (STEAM) | 25 | 2026-11-10 | 33 | 65% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 161 | [x] | Resident Evil Revelations 2 (STEAM) | 24 | 2026-11-09 | 50 | 89% |  |
| 162 | [x] | Ace Attorney Investigations Collection (STEAM) | 24 | 2026-11-09 | 49 | 90% |  |
| 163 | [x] | FINAL FANTASY VII (2013) (STEAM) | 24 | 2026-11-09 | 41 | 61% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 164 | [x] | Dead Rising 2 (STEAM) | 24 | 2026-11-09 | 40 | 74% |  |
| 165 | [x] | Opus Magnum (STEAM) | 24 | 2026-12-05 | 36 | 100% |  |
| 166 | [x] | Return to Monkey Island (STEAM) | 24 | 2026-11-09 | 35 | 68% |  |
| 167 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 33 | 74% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 168 | [x] | Elite Dangerous (STEAM) | 24 | 2026-12-06 | 25 | 60% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 169 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 23 | 2026-11-09 | 45 | 81% |  |
| 170 | [x] | One-armed robber (STEAM) | 23 | 2026-11-09 | 39 | 70% |  |
| 171 | [x] | Gambonanza (STEAM) | 23 | 2026-11-09 | 38 | 92% |  |
| 172 | [x] | Ratatan (STEAM) | 23 | 2026-11-09 | 35 | 83% |  |
| 173 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 34 | 69% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 174 | [x] | Changed (STEAM) | 23 | 2026-11-23 | 33 | 73% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 175 | [x] | Maneater (STEAM) | 23 | 2026-11-29 | 31 | 70% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 176 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 22 | 2026-12-05 | 56 | 57% |  |
| 177 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 55 | 82% |  |
| 178 | [x] | Gauntlet™  (STEAM) | 22 | 2026-11-11 | 40 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 179 | [x] | Control Ultimate Edition (GOG) | 22 | 2026-11-09 | 38 | 68% |  |
| 180 | [x] | Zero Escape: The Nonary Games (STEAM) | 22 | 2026-11-09 | 38 | 75% |  |
| 181 | [x] | Unturned (STEAM) | 22 | 2026-11-09 | 35 | 78% |  |
| 182 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 183 | [x] | Mass Effect (2007) (STEAM) | 22 | 2026-12-05 | 30 | 62% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 184 | [x] | Cyberpunk 2077 (EPIC) | 22 | 2026-11-29 | 24 | 68% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 185 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 58 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 186 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 21 | 2026-11-09 | 47 | 92% |  |
| 187 | [x] | Chained Echoes (GOG) | 21 | 2026-11-19 | 43 | 70% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 188 | [x] | Earthion (STEAM) | 21 | 2026-11-09 | 43 | 100% |  |
| 189 | [x] | Ultimate Custom Night (STEAM) | 21 | 2026-11-29 | 32 | 80% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 190 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 21 | 2026-11-15 | 31 | 62% |  |
| 191 | [x] | Hotline Miami (GOG) | 21 | 2026-11-18 | 29 | 86% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 192 | [x] | Capcom Arcade Stadium (STEAM) | 21 | 2026-11-09 | 28 | 73% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 193 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 45 | 84% |  |
| 194 | [x] | Titanfall® 2 (STEAM) | 20 | 2026-11-09 | 45 | 70% |  |
| 195 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 20 | 2026-11-09 | 40 | 91% |  |
| 196 | [x] | Trailmakers (STEAM) | 20 | 2026-11-09 | 36 | 97% |  |
| 197 | [x] | Sorry We're Closed (EPIC) | 20 | 2026-11-29 | 35 | 67% |  |
| 198 | [x] | Lucid Blocks (STEAM) | 20 | 2026-11-30 | 31 | 69% |  |
| 199 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 20 | 2026-12-04 | 30 | 90% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 200 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 201 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 202 | [x] | Skullgirls 2nd Encore (STEAM) | 19 | 2026-11-10 | 56 | 79% |  |
| 203 | [x] | Worms W.M.D (STEAM) | 19 | 2026-11-09 | 41 | 91% |  |
| 204 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 39 | 79% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 205 | [x] | Cat Mail Co. (STEAM) | 19 | 2026-11-09 | 36 | 100% |  |
| 206 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 91% |  |
| 207 | [x] | Tabletop Simulator (STEAM) | 19 | 2026-11-09 | 32 | 73% |  |
| 208 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 95% |  |
| 209 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 26 | 86% |  |
| 210 | [x] | Deponia (STEAM) | 18 | 2026-11-09 | 48 | 84% |  |
| 211 | [x] | The Bazaar (STEAM) | 18 | 2026-11-09 | 42 | 75% |  |
| 212 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 41% |  |
| 213 | [x] | Overcooked! 2 (EPIC) | 18 | 2026-12-04 | 36 | 71% |  |
| 214 | [x] | Battle Brothers (STEAM) | 18 | 2026-11-09 | 36 | 81% |  |
| 215 | [x] | Hatred (STEAM) | 18 | 2026-11-09 | 34 | 87% |  |
| 216 | [x] | Sol Cesto (STEAM) | 18 | 2026-12-06 | 34 | 62% |  |
| 217 | [x] | Limbus Company (STEAM) | 18 | 2026-11-09 | 33 | 88% |  |
| 218 | [x] | GOD EATER RESURRECTION (STEAM) | 18 | 2026-11-09 | 32 | 85% |  |
| 219 | [x] | Subnautica 2 (STEAM) | 18 | 2026-11-15 | 28 | 91% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 220 | [x] | Tower and Sword of Succubus (STEAM) | 18 | 2026-11-09 | 28 | 91% |  |
| 221 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 23 | 73% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 222 | [x] | Crab Game (STEAM) | 18 | 2026-11-09 | 22 | 72% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 223 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 224 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 225 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 49 | 50% |  |
| 226 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 17 | 2026-12-03 | 44 | 62% |  |
| 227 | [x] | Prince of Persia (GOG) | 17 | 2026-11-09 | 38 | 73% |  |
| 228 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 38 | 43% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 229 | [x] | Backpack Battles (STEAM) | 17 | 2026-11-09 | 36 | 83% |  |
| 230 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 17 | 2026-11-09 | 34 | n/a |  |
| 231 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 80% |  |
| 232 | [x] | Guildrun Demo (STEAM) | 17 | 2026-11-09 | 28 | 71% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 233 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 234 | [x] | DOOM 3: BFG Edition (GOG) | 17 | 2026-12-01 | 26 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 235 | [x] | Dead Island (STEAM) | 17 | 2026-11-09 | 26 | 90% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 236 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 25 | 75% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 237 | [x] | Assassin's Creed IV Black Flag (STEAM) | 17 | 2026-11-29 | 21 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 238 | [x] | Crusader Kings III (STEAM) | 17 | 2026-11-18 | 21 | 80% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 239 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 240 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 75% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 241 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 242 | [x] | Big Walk (STEAM) | 16 | 2026-11-29 | 29 | 78% |  |
| 243 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 62% |  |
| 244 | [x] | DRAPLINE (STEAM) | 16 | 2026-12-06 | 27 | 100% |  |
| 245 | [x] | CRUEL (STEAM) | 16 | 2026-11-09 | 26 | 94% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 246 | [x] | Torchlight II (EPIC) | 16 | 2026-11-09 | 23 | 78% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 247 | [x] | Asphalt Legends  (STEAM) | 16 | 2026-12-06 | 22 | 67% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 248 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 22 | 82% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 249 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 250 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 42 | 83% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 251 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 38 | 40% |  |
| 252 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 15 | 2026-11-09 | 36 | 63% |  |
| 253 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 25% |  |
| 254 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 15 | 2026-11-09 | 30 | 91% |  |
| 255 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 15 | 2026-11-26 | 28 | 70% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 256 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 82% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 257 | [x] | Mafia II (Classic) (GOG) | 15 | 2026-11-24 | 25 | 71% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 258 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 259 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 69% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 260 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 261 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 262 | [x] | Mirror's Edge™ (GOG) | 14 | 2026-11-13 | 34 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 263 | [x] | Capcom Fighting Collection 2 (STEAM) | 14 | 2026-11-09 | 31 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 264 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 28 | 65% |  |
| 265 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 266 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 27 | 100% |  |
| 267 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 81% |  |
| 268 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 90% |  |
| 269 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 24 | 92% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 270 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 271 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 14 | 2026-11-09 | 23 | 69% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 272 | [x] | Timberborn (STEAM) | 14 | 2026-11-09 | 23 | 88% |  |
| 273 | [x] | Scrap Mechanic (STEAM) | 14 | 2026-11-09 | 22 | 84% |  |
| 274 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 21 | 82% |  |
| 275 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 276 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 277 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 278 | [x] | sobosuba (STEAM) | 13 | 2026-11-09 | 35 | 84% |  |
| 279 | [x] | Pinball FX Classic (STEAM) | 13 | 2026-11-09 | 31 | 89% |  |
| 280 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 78% |  |
| 281 | [x] | Katana ZERO (GOG) | 13 | 2026-12-06 | 27 | 60% |  |
| 282 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 69% |  |
| 283 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-12-03 | 25 | 80% |  |
| 284 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 91% |  |
| 285 | [x] | Goose Goose Duck (STEAM) | 13 | 2026-11-18 | 23 | 65% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 286 | [x] | Horny Villa (STEAM) | 13 | 2026-11-09 | 23 | 87% |  |
| 287 | [x] | Nex Machina (STEAM) | 13 | 2026-11-09 | 23 | 93% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 288 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 22 | 93% |  |
| 289 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 62% |  |
| 290 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 291 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 292 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 293 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 21 | 73% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 294 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 94% |  |
| 295 | [x] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 2026-12-06 | 20 | 64% |  |
| 296 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 20 | 60% |  |
| 297 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 298 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 299 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 300 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 37 | 73% |  |
| 301 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 12 | 2026-11-11 | 33 | 81% |  |
| 302 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 33 | 67% |  |
| 303 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 30 | 83% |  |
| 304 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 28 | n/a |  |
| 305 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 64% |  |
| 306 | [x] | Strider (STEAM) | 12 | 2026-11-20 | 26 | 83% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 307 | [x] | Styx: Master of Shadows (EPIC) | 12 | 2026-11-23 | 25 | 59% |  |
| 308 | [x] | Castle in the Clouds (STEAM) | 12 | 2026-11-09 | 25 | 71% |  |
| 309 | [x] | Revolution Idle (STEAM) | 12 | 2026-11-08 | 25 | n/a |  |
| 310 | [x] | Cruelty Squad (STEAM) | 12 | 2026-11-09 | 24 | 90% |  |
| 311 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 312 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 313 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 314 | [x] | Sons Of The Forest (STEAM) | 12 | 2026-11-09 | 21 | 69% |  |
| 315 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 316 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 317 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 318 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 82% |  |
| 319 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 320 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 11 | 2026-11-09 | 28 | 94% |  |
| 321 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-12-05 | 26 | 62% |  |
| 322 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 73% |  |
| 323 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 11 | 2026-11-09 | 24 | 91% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 324 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 22 | 82% |  |
| 325 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 22 | 69% |  |
| 326 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 327 | [x] | Moonlight Peaks (STEAM) | 11 | 2026-11-09 | 22 | 71% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 328 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 329 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 330 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 73% |  |
| 331 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 26 | 69% |  |
| 332 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 24% |  |
| 333 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 334 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 23 | 100% |  |
| 335 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 336 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 337 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 338 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 339 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 340 | [x] | Lust Goddess (STEAM) | 9 | 2026-11-09 | 24 | 57% |  |
| 341 | [x] | SWORN (STEAM) | 9 | 2026-11-09 | 23 | 100% |  |
| 342 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 343 | [x] | Intravenous 2 (STEAM) | 9 | 2026-11-09 | 22 | 91% |  |
| 344 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 345 | [x] | Far Far West (STEAM) | 9 | 2026-11-09 | 20 | 50% |  |
| 346 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 347 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 348 | [x] | Ready or Not (STEAM) | 8 | 2026-11-09 | 24 | 86% |  |
| 349 | [x] | WORLD OF FINAL FANTASY (STEAM) | 8 | 2026-11-09 | 23 | 87% |  |
| 350 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 95% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 351 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 83% |  |
| 352 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 353 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 354 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 355 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 70% |  |
| 356 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 357 | [x] | Blaster Master Zero (STEAM) | 7 | 2026-11-11 | 23 | 86% |  |
| 358 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 359 | [x] | GRANDIA HD Remaster (STEAM) | 7 | 2026-11-09 | 20 | 95% |  |
| 360 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 361 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 362 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 363 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 22 | n/a |  |
| 364 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 38% |  |
| 365 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 27 | 91% |  |
| 366 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 21 | 88% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 367 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 88% |  |
