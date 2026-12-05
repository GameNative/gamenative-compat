# GameNative compatibility worklist

Generated: `2026-12-05T04:15:11.878Z` · Ratings since: `2026-09-06T04:15:11.878Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 95 |
| Probably does not work | 163 |
| Fix shipped, waiting for ratings | 18 |
| First launch fails | 271 |
| Mixed | 405 |
| Works | 1031 |
| Total | 1983 |

## Does not work (95)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 285 | 372 | 77% (since fix) | Does not open (90%) | 46% | today | 59% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 39 | 48 | 81% (14d) | Does not open (79%) | 37% | today | 62% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | DREDGE (EPIC) | 24 | 30 | 80% (14d) | Does not open (80%) | 58% | today | 84% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 4 | [ ] | Borderlands 2 (EPIC) | 23 | 28 | 82% (14d) | Does not open (80%) | 43% | 2d ago | 47% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 5 | [x] 2026-10-18 | Project Zomboid (STEAM) | 77 | 89 | 87% (since fix) | Does not open (67%) | 28% | today | 24% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 6 | [ ] | Super Animal Royale (STEAM) | 21 | 22 | 95% (14d) | Does not open (81%) | 42% | today | 45% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 7 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 18 | 23 | 78% (14d) | Does not open (78%) | 46% | 1d ago | 32% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 8 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (14d) | Does not open (74%) | 49% | 1d ago | 82% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 9 | [ ] | Pathogenic (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 56% | 1d ago | 52% |  |
| 10 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (92%) | 37% | 3d ago | 50% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 11 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 16% | 8d ago | 21% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 12 | [ ] | Until Then (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 52% | 2d ago | 59% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 13 | [ ] | Scott Pilgrim vs The World (STEAM) | 8 | 11 | 73% (since fix) | Does not open (71%) | 46% | 2d ago | 62% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 14 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 30% | 3d ago | 32% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 15 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 46% | today | 64% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 16 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 38% | 9d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 17 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (65%) | 56% | today | 84% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 18 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (65%) | 47% | 5d ago | 65% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 19 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 47% | 3d ago | 45% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 20 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 33% | today | 39% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 21 | [ ] | Saints Row 2 (GOG) | 17 | 20 | 85% (last 20) | Does not open (90%) | 28% | 1d ago | 24% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 22 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 43% | 5d ago | 64% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 23 | [ ] | Phasmophobia (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 37% | today | 21% |  |
| 24 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 56% | 2d ago | 86% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 25 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 13% | 5d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 26 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 9% | 3d ago | 11% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 27 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 7% | 7d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 28 | [ ] | Call of Duty: Black Ops II (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 45% | 2d ago | 50% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 29 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (86%) | 50% | 6d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 30 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 17% | today | 21% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 31 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 36% | 1d ago | 50% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 32 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 56% | today | 57% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 33 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 12% | 21d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 34 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (68%) | 0% | 3d ago | 0% | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 35 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (77%) | 8% | 1d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 36 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 59% | 4d ago | 57% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 37 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 16d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 38 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 52% | today | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 39 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (83%) | 19% | 11d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 40 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 59% | 5d ago | 58% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 41 | [ ] | Stumble Guys (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 50% | 1d ago | 48% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 42 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (63%) | 4% | 1d ago | 0% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 43 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 50% | 9d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 44 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 41% | 1d ago | 52% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 45 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (73%) | 17% | 1d ago | 15% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 46 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 29% | 3d ago | 42% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 47 | [ ] | Dead Space 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 26% | today | 23% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 48 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 10% | 1d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 49 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | 1d ago | 0% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 50 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 25% | 8d ago | 38% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 51 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 0% | 34d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 52 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 11% | 17d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 53 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (56%) | 20% | 4d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 54 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 14d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 55 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 20% | 1d ago | 15% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 56 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (83%) | 7% | 4d ago | 7% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 57 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 9% | 3d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 58 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 50% | 7d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 59 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 52% | 17d ago | 45% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 60 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 8% | 8d ago | 0% | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 61 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 9d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 62 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 36% | 7d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 63 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 0% | 20d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 64 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 9% | 6d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 65 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 29% | 4d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 66 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 52% | 14d ago | 67% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 67 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 36% | 6d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 68 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 20% | 12d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 69 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 20% | 2d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 70 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 8% | 7d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 71 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 25% | today | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 72 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 29% | today | 8% (drop) | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 73 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 8d ago | 10% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 74 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 27% | 3d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 75 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 25% | 4d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 76 | [ ] | Spec Ops: The Line (STEAM) | 20 | 20 | 100% (last 20) | Does not open (53%) | 32% | 2d ago | n/a | [#61](https://github.com/GameNative/gamenative-compat/issues/61) |
| 77 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 46% | 6d ago | 40% | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 78 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 8% | 4d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 79 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 29% | 13d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 80 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 54% | 10d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 81 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | Does not open (63%) | 38% | 4d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 82 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 13d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 83 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 40% | 24d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 84 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 47% | 6d ago | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 85 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 31% | 8d ago | 27% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 86 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 47% | 15d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 87 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (69%) | 28% | 8d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 88 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (62%) | 37% | 11d ago | 50% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 89 | [ ] | Rune Factory 5 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 15% | 2d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 90 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 0% | 1d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 91 | [ ] | Insaniquarium! Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 28% | 3d ago | 36% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 92 | [ ] | Asphalt Legends  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 58% | today | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 93 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (56%) | 56% | today | 92% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 94 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 36% | 4d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 95 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 35% | 11d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |

## Probably does not work (163)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 6d ago | n/a |  |
| 2 | [ ] | Mark of the Deep (EPIC) | 19 | 29 | 66% (14d) | Does not open (87%) | 45% | today | 86% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 3 | [ ] | Counter-Strike 2 (STEAM) | 61 | 100 | 61% (since fix) | Does not open (67%) | 57% | 1d ago | 71% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [ ] | Bully: Scholarship Edition (STEAM) | 16 | 27 | 59% (14d) | Does not open (70%) | 27% | today | 30% |  |
| 5 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 16 | 24 | 67% (14d) | Does not open (97%) | 52% | 4d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 6 | [ ] | Saints Row 2 (STEAM) | 14 | 24 | 58% (14d) | Does not open (96%) | 32% | today | 45% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 7 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 14 | 22 | 64% (14d) | Does not open (86%) | 56% | 1d ago | 79% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 8 | [ ] | Metro 2033 Redux (STEAM) | 12 | 20 | 60% (14d) | Does not open (74%) | 49% | today | 52% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 9 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 11 | 21 | 52% (14d) | Does not open (100%) | 20% | 1d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 10 | [ ] | The Sims™ 4 (STEAM) | 22 | 36 | 61% (since fix) | Does not open (89%) | 50% | today | 50% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 11 | [ ] | Garry's Mod (STEAM) | 23 | 40 | 58% (since fix) | Does not open (81%) | 55% | 1d ago | 55% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 12 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (72%) | 58% | today | 92% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 13 | [ ] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (82%) | 58% | today | 82% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 14 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (82%) | n/a | 2d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 15 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 24 | 42 | 57% (since fix) | Does not open (79%) | 44% | today | 51% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 16 | [ ] | Sifu (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 46% | 1d ago | 81% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 17 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | 31d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 18 | [ ] | Watch_Dogs (STEAM) | 7 | 14 | 50% (since fix) | Does not open (86%) | 41% | 1d ago | 50% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 19 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 58% | today | 72% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 20 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 11 | 20 | 55% (last 20) | Does not open (75%) | 52% | 6d ago | 36% |  |
| 21 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 32d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 22 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 31 | 68% (since fix) | Does not open (75%) | 46% | 2d ago | 42% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 23 | [ ] | Cat Quest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (43%) | 45% | 6d ago | 79% |  |
| 24 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 57% | 5d ago | 88% |  |
| 25 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 56% | 3d ago | 43% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 26 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (66%) | 51% | today | 81% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 27 | [ ] | Art of Rally (EPIC) | 13 | 20 | 65% (last 20) | Does not open (80%) | 51% | 1d ago | 95% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 28 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 52% | today | 79% |  |
| 29 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (89%) | 41% | 6d ago | 36% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 30 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 55% | today | 49% |  |
| 31 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 55% | 2d ago | 80% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 32 | [ ] | Sonic Adventure™ 2  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 36% | today | 28% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 33 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 35% | 2d ago | 43% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 34 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | 54% | today | 90% |  |
| 35 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 18% | 1d ago | 13% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 36 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 47% | today | 50% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 37 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 55d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 38 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 53% | 5d ago | 56% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 39 | [ ] | Peggle Deluxe (STEAM) | 8 | 12 | 67% (since fix) | Does not open (89%) | 57% | today | 50% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 40 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 14d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 41 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (66%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 42 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (77%) | 55% | today | 94% |  |
| 43 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 21d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 44 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 10d ago | n/a |  |
| 45 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (88%) | n/a | 12d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 46 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 4d ago | n/a |  |
| 47 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 39d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 48 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (64%) | 41% | 2d ago | 70% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 49 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 56% | 2d ago | 71% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 50 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (55%) | n/a | 38d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 51 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 8d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 52 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 34% | 3d ago | n/a |  |
| 53 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 1d ago | n/a |  |
| 54 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 55% | 2d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 55 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 53% | today | 94% |  |
| 56 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | n/a | 3d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 57 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 28d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 58 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 57% | 3d ago | 56% |  |
| 59 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (61%) | 58% | 2d ago | 78% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 60 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 24d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 61 | [ ] | Max Payne 3 (STEAM) | 8 | 13 | 62% (since fix) | Does not open (88%) | 52% | 4d ago | 80% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 62 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 36d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 63 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 22d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 64 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 12d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 65 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (69%) | 42% | 6d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 66 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 55% | 3d ago | n/a |  |
| 67 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 13% | 1d ago | n/a |  |
| 68 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (65%) | n/a | 33d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 69 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 9d ago | n/a |  |
| 70 | [ ] | Transformers: Fall of Cybertron (STEAM) | 14 | 20 | 70% (last 20) | Does not open (53%) | n/a | 27d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 71 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 9% | 2d ago | 8% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 72 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 6d ago | n/a |  |
| 73 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 34% | 2d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 74 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 41% | today | 85% |  |
| 75 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 13d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 76 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 44d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 77 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 24d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 78 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 7d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 79 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | n/a | 32d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 80 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | n/a | 33d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 81 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 53d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 82 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | n/a | 18d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 83 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | n/a | 20d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 84 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | n/a | 9d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 85 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 35% | today | 39% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 86 | [ ] | Rivals of Aether II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 43% | today | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 87 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 38% | 9d ago | 25% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 88 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 54% | 2d ago | 58% |  |
| 89 | [ ] | STAR WARS Zero Company™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (62%) | n/a | 1d ago | n/a | [#107](https://github.com/GameNative/gamenative-compat/issues/107) |
| 90 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (91%) | n/a | 1d ago | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 91 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 6d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 92 | [ ] | DRAPLINE (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 93 | [ ] | Path of Exile 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 59% | 1d ago | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 94 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 46% | 4d ago | 60% |  |
| 95 | [ ] | STAR WARS™ Episode I Racer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | n/a | 21d ago | n/a | [#122](https://github.com/GameNative/gamenative-compat/issues/122) |
| 96 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 10d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 97 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (77%) | n/a | 9d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 98 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | n/a | today | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 99 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | n/a | today | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 100 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 4d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 101 | [ ] | Romestead (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 57% | 1d ago | 61% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 102 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 53% | 4d ago | 73% |  |
| 103 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 39% | 2d ago | n/a |  |
| 104 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 37% | 3d ago | n/a |  |
| 105 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 38d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 106 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 10d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 107 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 2d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 108 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 45d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 109 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | today | n/a |  |
| 110 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 37% | today | n/a |  |
| 111 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 3d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 112 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (38%) | n/a | 27d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 113 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 24% | 6d ago | n/a |  |
| 114 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | n/a | 4d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 115 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 26d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 116 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 7d ago | n/a |  |
| 117 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 40d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 118 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 48% | today | 67% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 119 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 39% | 2d ago | 50% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 120 | [ ] | Lost Planet: Extreme Condition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 20d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 121 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 36% | 3d ago | 29% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 122 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | n/a | 10d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 123 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | n/a | 5d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 124 | [ ] | Gargoyles Remastered (AMAZON) | 15 | 20 | 75% (last 20) | Directx error (57%) | n/a | 5d ago | n/a |  |
| 125 | [ ] | SimCity 4 Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | n/a | today | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 126 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 53% | 7d ago | n/a |  |
| 127 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 12d ago | n/a |  |
| 128 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | n/a | 37d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 129 | [ ] | 3on3 FreeStyle: Rebound (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | n/a | 17d ago | n/a | [#410](https://github.com/GameNative/gamenative-compat/issues/410) |
| 130 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 24% | today | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 131 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 30d ago | n/a |  |
| 132 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 37% | 3d ago | 52% |  |
| 133 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (54%) | 57% | today | n/a |  |
| 134 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 3d ago | n/a |  |
| 135 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 35% | 9d ago | n/a |  |
| 136 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 56% | 8d ago | n/a |  |
| 137 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 57% | today | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 138 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 54% | 10d ago | n/a |  |
| 139 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (100%) | n/a | 13d ago | n/a |  |
| 140 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (53%) | 44% | 1d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 141 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 50% | 35d ago | n/a |  |
| 142 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 27% | 9d ago | n/a |  |
| 143 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 25% | 5d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 144 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | today | n/a |  |
| 145 | [ ] | Dying Light (EPIC) | 10 | 20 | 50% (last 20) | Does not open (73%) | 50% | 12d ago | 92% |  |
| 146 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 1d ago | n/a |  |
| 147 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 13d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 148 | [ ] | Sapphire Safari (GOG) | 13 | 20 | 65% (last 20) | Does not open (77%) | n/a | 15d ago | n/a | [#385](https://github.com/GameNative/gamenative-compat/issues/385) |
| 149 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | n/a | 2d ago | n/a |  |
| 150 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (56%) | n/a | 12d ago | n/a |  |
| 151 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 5d ago | n/a |  |
| 152 | [ ] | Audiosurf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (45%) | 8% | 5d ago | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 153 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 16d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 154 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (94%) | 48% | 10d ago | 29% |  |
| 155 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 44% | 1d ago | 75% |  |
| 156 | [ ] | Wizardry: Proving Grounds of the Mad Overlord (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (64%) | n/a | 6d ago | n/a |  |
| 157 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | today | n/a |  |
| 158 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 59% | today | n/a |  |
| 159 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | today | n/a |  |
| 160 | [ ] | Turnip Boy Robs a Bank (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 50% | today | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 161 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 19d ago | n/a |  |
| 162 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 17d ago | n/a |  |
| 163 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | n/a | today | n/a |  |

## Fix shipped, waiting for ratings (18)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 3 | 2 | today |  |
| 2 | VRChat (STEAM) | 2026-12-01 | 4 | 4 | 3d ago | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 3 | Trackmania (STEAM) | n/a | 7 | 1 | 1d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 18d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 6d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 5d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 7 | 7 | 3d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 3d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | Rayman Legends (STEAM) | n/a | 2 | 2 | today | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 11 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 18d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 12 | Grand Theft Auto III - The Definitive Edition (STEAM) | 2026-11-04 | 4 | 4 | 5d ago | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 13 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 8d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 14 | XCOM: Enemy Unknown (STEAM) | n/a | 3 | 2 | 1d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 15 | BattleBit Remastered (STEAM) | 2026-12-01 | 0 | 0 | 36d ago | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 16 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 7 | 6 | 1d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 17 | DayZ (STEAM) | 2026-12-01 | 0 | 0 | 7d ago | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 18 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 1d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (271)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 98 | 115 | 85% (14d) | Does not open (60%) | 95% | today | 95% |  |
| 2 | [ ] | ELDEN RING (STEAM) | 21 | 22 | 95% (since fix) | Does not open (85%) | 61% | today | 59% |  |
| 3 | [ ] | Slay the Spire (STEAM) | 65 | 102 | 64% (14d) | Does not open (82%) | 62% | today | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 61 | 79 | 77% (14d) | Does not open (56%) | 83% | today | 88% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 129 | 178 | 72% (since fix) | Does not open (88%) | 80% | today | 84% |  |
| 6 | [ ] | Halo: The Master Chief Collection (STEAM) | 10 | 14 | 71% (since fix) | Does not open (49%) | 92% | 1d ago | 89% |  |
| 7 | [ ] | Half-Life (STEAM) | 36 | 66 | 55% (14d) | Does not open (58%) | 67% | today | 67% |  |
| 8 | [ ] | MONSTER HUNTER RISE (STEAM) | 34 | 55 | 62% (14d) | Does not open (84%) | 63% | today | 61% |  |
| 9 | [ ] | Buckshot Roulette (STEAM) | 32 | 60 | 53% (14d) | Does not open (73%) | 62% | today | 84% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 10 | [ ] | Grand Theft Auto V (EPIC) | 30 | 32 | 94% (14d) | Does not open (86%) | 81% | today | 88% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 11 | [ ] | Valheim (STEAM) | 61 | 116 | 53% (since fix) | No graphics (54%) | 81% | today | 81% |  |
| 12 | [ ] | ROB RUN (STEAM) | 25 | 39 | 64% (14d) | Does not open (85%) | 74% | today | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 13 | [ ] | RimWorld (STEAM) | 24 | 35 | 69% (14d) | Does not open (55%) | 77% | today | 74% |  |
| 14 | [ ] | PEAK (STEAM) | 23 | 37 | 62% (14d) | Does not open (64%) | 79% | today | 86% |  |
| 15 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 20 | 23 | 87% (14d) | Does not open (86%) | 73% | today | 87% |  |
| 16 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 21 | 90% (14d) | Does not open (66%) | 94% | today | 96% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 17 | [ ] | Catherine Classic (STEAM) | 18 | 22 | 82% (14d) | No graphics (31%) | 61% | today | 86% |  |
| 18 | [ ] | Palworld (STEAM) | 17 | 34 | 50% (14d) | Does not open (70%) | 84% | today | 85% |  |
| 19 | [ ] | Red Dead Redemption 2 (STEAM) | 37 | 74 | 50% (since fix) | Does not open (95%) | 88% | today | 86% |  |
| 20 | [ ] | Castlevania Advance Collection (STEAM) | 16 | 25 | 64% (14d) | Controller issues (96%) | 90% | today | 93% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 21 | [ ] | Euro Truck Simulator 2 (STEAM) | 16 | 29 | 55% (14d) | Does not open (66%) | 66% | 1d ago | 67% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 22 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 75% | 2d ago | 59% |  |
| 23 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (42%) | 91% | 1d ago | 87% |  |
| 24 | [ ] | Assassin's Creed (STEAM) | 15 | 25 | 60% (14d) | Controller issues (71%) | 80% | today | 85% |  |
| 25 | [ ] | Assetto Corsa (STEAM) | 14 | 27 | 52% (14d) | Controller issues (46%) | 82% | today | 83% |  |
| 26 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 69% | 2d ago | 70% |  |
| 27 | [ ] | Call of Duty: Black Ops III (STEAM) | 13 | 25 | 52% (14d) | Does not open (77%) | 83% | today | 82% |  |
| 28 | [ ] | Probably Stolen (STEAM) | 13 | 25 | 52% (14d) | Does not open (61%) | 83% | 1d ago | 87% |  |
| 29 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 13 | 21 | 62% (14d) | Does not open (61%) | 81% | 2d ago | 77% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 30 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 45 | 60% (since fix) | Does not open (77%) | 82% | 1d ago | 83% |  |
| 31 | [ ] | BeamNG.drive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 65% | 3d ago | 70% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 32 | [ ] | WendyQuest (STEAM) | 12 | 20 | 60% (14d) | Does not open (79%) | 78% | 1d ago | 57% (drop) |  |
| 33 | [ ] | Tales of ARISE (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (66%) | 88% | 4d ago | 92% |  |
| 34 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (92%) | 67% | today | n/a |  |
| 35 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 11 | 20 | 55% (14d) | Does not open (74%) | 87% | 1d ago | 89% |  |
| 36 | [ ] | Cassette Beasts (STEAM) | 11 | 21 | 52% (14d) | Does not open (62%) | 93% | 1d ago | 92% |  |
| 37 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 71% | today | 76% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 38 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 7d ago | 100% |  |
| 39 | [ ] | Grand Theft Auto: Vice City (STEAM) | 12 | 20 | 60% (last 20) | Does not open (33%) | 88% | 2d ago | 98% |  |
| 40 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 73% | today | 76% |  |
| 41 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 89% | 3d ago | 95% |  |
| 42 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (63%) | 68% | 1d ago | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 43 | [ ] | Dressmaker (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 70% | 1d ago | 75% |  |
| 44 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 65% | today | 78% |  |
| 45 | [ ] | The Forest (STEAM) | 10 | 20 | 50% (14d) | Does not open (67%) | 75% | 1d ago | 77% |  |
| 46 | [ ] | Selaco (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 77% | 2d ago | 88% |  |
| 47 | [ ] | Quake (STEAM) | 12 | 20 | 60% (last 20) | Does not open (58%) | 68% | 4d ago | 70% |  |
| 48 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 68% | 4d ago | 67% |  |
| 49 | [ ] | Moonstone Island (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (60%) | 78% | 4d ago | 67% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 50 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (41%) | 72% | 2d ago | 71% |  |
| 51 | [ ] | FINAL FANTASY (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 76% | today | 79% |  |
| 52 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (41%) | 87% | 4d ago | 80% |  |
| 53 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (88%) | 98% | today | 100% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 54 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 15 | 20 | 75% (last 20) | Does not open (78%) | 76% | 4d ago | 89% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 55 | [ ] | Far Cry® 3 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 61% | today | 56% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 56 | [ ] | DARK SOULS™: Prepare To Die Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 91% | today | 95% |  |
| 57 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 87% | 2d ago | 95% |  |
| 58 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (64%) | 83% | 3d ago | 87% |  |
| 59 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 74% | today | 69% |  |
| 60 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (61%) | 88% | 8d ago | 84% |  |
| 61 | [ ] | Fallout: New Vegas PCR (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 75% | 3d ago | 92% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 62 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (54%) | 96% | today | 91% |  |
| 63 | [ ] | Library Of Ruina (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 92% | 4d ago | 86% |  |
| 64 | [ ] | Devil May Cry 5 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (81%) | 74% | today | 71% |  |
| 65 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 79% | 10d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 66 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 89% | today | n/a |  |
| 67 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 63% | 4d ago | 43% (drop) |  |
| 68 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 83% | 1d ago | 81% |  |
| 69 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (71%) | 91% | 5d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 70 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (41%) | 87% | 2d ago | 100% |  |
| 71 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 62% | today | 56% |  |
| 72 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 81% | 4d ago | 77% |  |
| 73 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 62% | 6d ago | 59% |  |
| 74 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 62% | today | 64% |  |
| 75 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 85% | 4d ago | 100% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 76 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 62% | 6d ago | n/a |  |
| 77 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (47%) | 83% | today | 83% |  |
| 78 | [ ] | Guild Wars 2® (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 85% | 2d ago | 84% |  |
| 79 | [ ] | DOOM 3: BFG Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 73% | 1d ago | 62% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 80 | [ ] | Palia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 67% | 2d ago | 70% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 81 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (68%) | 94% | today | 100% |  |
| 82 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 87% | 18d ago | 75% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 83 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 84% | today | 84% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 84 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 60% | 3d ago | 74% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 85 | [ ] | Stellar Blade™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (52%) | 87% | 2d ago | 96% |  |
| 86 | [ ] | Asterigos: Curse of the Stars (STEAM) | 14 | 20 | 70% (last 20) | Graphics glitches (73%) | 92% | today | n/a |  |
| 87 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 87% | today | 89% |  |
| 88 | [ ] | TBH: Task Bar Hero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 82% | 4d ago | 82% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 89 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 73% | today | 90% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 90 | [ ] | Chained Echoes (GOG) | 13 | 20 | 65% (last 20) | Does not open (60%) | 70% | 1d ago | 75% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 91 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | 76% | today | 76% |  |
| 92 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 85% | 5d ago | 83% |  |
| 93 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 66% | 1d ago | 75% |  |
| 94 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 65% | 1d ago | 75% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 95 | [ ] | Poppy Playtime (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 60% | 2d ago | 59% |  |
| 96 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (94%) | 97% | today | 100% |  |
| 97 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 70% | today | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 98 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 76% | 7d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 99 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 71% | today | 69% |  |
| 100 | [ ] | Tails of Iron (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 95% | today | 96% |  |
| 101 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 80% | 1d ago | 94% |  |
| 102 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 83% | 9d ago | 90% |  |
| 103 | [ ] | Dota 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 73% | 1d ago | 83% |  |
| 104 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 92% | 12d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 105 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (44%) | 93% | 1d ago | 94% |  |
| 106 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 83% | 1d ago | 73% |  |
| 107 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 84% | today | 80% |  |
| 108 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (77%) | 61% | 4d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 109 | [ ] | Dead by Daylight (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 72% | today | 50% (drop) | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 110 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 79% | 1d ago | 79% |  |
| 111 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 82% | 1d ago | n/a |  |
| 112 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 83% | today | 94% |  |
| 113 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (86%) | 64% | 1d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 114 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | No graphics (50%) | 91% | 4d ago | n/a |  |
| 115 | [ ] | Street Fighter™ 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 73% | today | 77% |  |
| 116 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (41%) | 83% | 1d ago | 100% |  |
| 117 | [ ] | Resident Evil Village (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 88% | 1d ago | 88% |  |
| 118 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 10 | 20 | 50% (last 20) | Does not open (69%) | 62% | 5d ago | n/a |  |
| 119 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 85% | 2d ago | 89% |  |
| 120 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 83% | today | 88% |  |
| 121 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 89% | 15d ago | n/a |  |
| 122 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | No graphics (44%) | 76% | today | 64% |  |
| 123 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 83% | 2d ago | n/a |  |
| 124 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 67% | 8d ago | 75% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 125 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 91% | today | n/a |  |
| 126 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 85% | 1d ago | 82% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 127 | [ ] | SurrounDead (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 86% | today | 81% |  |
| 128 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 77% | 21d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 129 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 73% | 1d ago | 69% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 130 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 68% | today | 75% |  |
| 131 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 68% | 7d ago | 73% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 132 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (56%) | 93% | 1d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 133 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (71%) | 88% | 5d ago | 90% |  |
| 134 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (79%) | 68% | today | 77% |  |
| 135 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 62% | 1d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 136 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 76% | 2d ago | 75% |  |
| 137 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 95% | 1d ago | 100% |  |
| 138 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 83% | today | 83% |  |
| 139 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 83% | 6d ago | 78% |  |
| 140 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 97% | 5d ago | 93% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 141 | [ ] | State of Decay: Year-One (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 86% | 1d ago | 81% |  |
| 142 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (96%) | 92% | 4d ago | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 143 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 91% | 2d ago | 92% |  |
| 144 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 79% | 5d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 145 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 11d ago | n/a |  |
| 146 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 71% | 2d ago | n/a |  |
| 147 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 71% | 8d ago | n/a |  |
| 148 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 77% | 4d ago | 81% |  |
| 149 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 89% | 4d ago | 94% |  |
| 150 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (41%) | 82% | today | 84% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 151 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 68% | 3d ago | 90% |  |
| 152 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 100% | 3d ago | 100% |  |
| 153 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 96% | today | 93% |  |
| 154 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 74% | today | 82% |  |
| 155 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | 100% | today | n/a |  |
| 156 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 71% | 6d ago | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 157 | [ ] | Aggelos (STEAM) | 16 | 20 | 80% (last 20) | No graphics (70%) | 86% | 5d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 158 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 62% | 12d ago | 82% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 159 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 68% | 1d ago | 50% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 160 | [ ] | Sonic Generations (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 60% | 2d ago | 73% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 161 | [ ] | Call of Juarez Gunslinger (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 67% | 1d ago | 64% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 162 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 71% | today | 75% |  |
| 163 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (86%) | 96% | 1d ago | 100% |  |
| 164 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 76% | 6d ago | 74% |  |
| 165 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 97% | 2d ago | n/a |  |
| 166 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 70% | 5d ago | n/a |  |
| 167 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (50%) | 69% | 1d ago | n/a |  |
| 168 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 78% | 15d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 169 | [ ] | Opus Magnum (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 100% | today | n/a |  |
| 170 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 64% | today | 64% |  |
| 171 | [ ] | Watch_Dogs 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (97%) | 66% | today | 87% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 172 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 68% | today | 60% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 173 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 67% | 9d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 174 | [ ] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 73% | 23d ago | n/a | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 175 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (72%) | 77% | 6d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 176 | [ ] | Party Animals (STEAM) | 15 | 20 | 75% (last 20) | Does not open (55%) | 73% | 3d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 177 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (59%) | 82% | 2d ago | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 178 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 79% | 5d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 179 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 70% | 4d ago | 60% |  |
| 180 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 64% | 3d ago | n/a |  |
| 181 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (58%) | 92% | 2d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 182 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 85% | 12d ago | 92% |  |
| 183 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 72% | 8d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 184 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (57%) | 85% | 3d ago | 67% |  |
| 185 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 74% | 9d ago | n/a |  |
| 186 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (82%) | 85% | today | n/a |  |
| 187 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | today | n/a |  |
| 188 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 60% | 5d ago | 60% |  |
| 189 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 62% | 2d ago | 64% |  |
| 190 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (68%) | 62% | today | 79% |  |
| 191 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 77% | 2d ago | 85% |  |
| 192 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 63% | 5d ago | 80% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 193 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 73% | 2d ago | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 194 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 81% | 8d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 195 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (50%) | 85% | 1d ago | 82% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 196 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (53%) | 79% | 7d ago | 88% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 197 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 95% | 2d ago | n/a |  |
| 198 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 11 | 20 | 55% (last 20) | No graphics (74%) | 97% | 5d ago | 94% |  |
| 199 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 73% | 3d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 200 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 73% | 12d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 201 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 82% | 24d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 202 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 70% | 1d ago | 60% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 203 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 73% | 9d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 204 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | 8d ago | n/a |  |
| 205 | [ ] | [REDACTED] (EPIC) | 14 | 20 | 70% (last 20) | No graphics (44%) | 63% | today | n/a |  |
| 206 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 79% | 8d ago | n/a |  |
| 207 | [ ] | Secrets of Grindea (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 80% | 4d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 208 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 81% | 6d ago | 67% |  |
| 209 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (80%) | 92% | 1d ago | 92% |  |
| 210 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 63% | 1d ago | 67% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 211 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (62%) | 79% | 12d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 212 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 72% | today | 79% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 213 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 81% | 9d ago | n/a |  |
| 214 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 86% | 11d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 215 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 9d ago | n/a |  |
| 216 | [ ] | Turbo Overkill (STEAM) | 12 | 20 | 60% (last 20) | No graphics (91%) | 92% | 4d ago | n/a |  |
| 217 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 85% | 6d ago | 83% |  |
| 218 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (53%) | 93% | 1d ago | 90% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 219 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 64% | 6d ago | n/a |  |
| 220 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 73% | 1d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 221 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 64% | 6d ago | n/a |  |
| 222 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 90% | 3d ago | 100% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 223 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 95% | today | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 224 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 67% | 15d ago | n/a |  |
| 225 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 92% | 11d ago | n/a |  |
| 226 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 80% | today | 80% |  |
| 227 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 82% | today | 86% |  |
| 228 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 75% | 17d ago | 53% (drop) |  |
| 229 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 80% | 23d ago | n/a |  |
| 230 | [x] 2026-10-18 | Diablo® IV (STEAM) | 7 | 14 | 50% (since fix) | Does not open (61%) | 82% | 1d ago | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 231 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 69% | 9d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 232 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 89% | 8d ago | 90% | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 233 | [ ] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 81% | 3d ago | 70% |  |
| 234 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 86% | 6d ago | 92% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 235 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 9d ago | n/a |  |
| 236 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 94% | 27d ago | n/a |  |
| 237 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (43%) | 81% | 4d ago | n/a |  |
| 238 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 68% | 12d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 239 | [ ] | GOD EATER RESURRECTION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 82% | 2d ago | n/a |  |
| 240 | [ ] | Nex Machina (STEAM) | 11 | 20 | 55% (last 20) | No graphics (56%) | 93% | 2d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 241 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 88% | 5d ago | 80% |  |
| 242 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 61% | today | n/a |  |
| 243 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 60% | today | n/a |  |
| 244 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 71% | 12d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 245 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 81% | 5d ago | n/a |  |
| 246 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 60% | 5d ago | n/a |  |
| 247 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 76% | 6d ago | n/a |  |
| 248 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 80% | 1d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 249 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 69% | 7d ago | n/a |  |
| 250 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 89% | 4d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 251 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 83% | 6d ago | 75% |  |
| 252 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (57%) | 71% | 3d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 253 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 73% | 14d ago | n/a |  |
| 254 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 75% | 15d ago | n/a |  |
| 255 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 85% | 2d ago | n/a |  |
| 256 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 70% | 9d ago | 92% |  |
| 257 | [ ] | Warhammer 40,000: Boltgun (GOG) | 12 | 20 | 60% (last 20) | Does not open (60%) | 100% | 22d ago | n/a |  |
| 258 | [ ] | Forgive Me Father (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 85% | 7d ago | n/a |  |
| 259 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 83% | 1d ago | n/a |  |
| 260 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 80% | 2d ago | n/a |  |
| 261 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 71% | 4d ago | 71% |  |
| 262 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 60% | 3d ago | n/a |  |
| 263 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 68% | 5d ago | 73% |  |
| 264 | [ ] | Danganronpa Another Episode: Ultra Despair Girls (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 91% | today | n/a |  |
| 265 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (77%) | 100% | 2d ago | n/a |  |
| 266 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 68% | 5d ago | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 267 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 77% | 5d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 268 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 87% | 2d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 269 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 91% | 1d ago | 92% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 270 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 86% | today | 89% |  |
| 271 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 88% | 7d ago | n/a |  |

## Recently recovered (362)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 1088 | 2026-12-04 | 1387 | 62% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Grim Dawn (STEAM) | 353 | 2026-11-08 | 450 | 80% |  |
| 3 | [x] | Half-Life (STEAM) | 343 | 2026-11-09 | 592 | 67% |  |
| 4 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 271 | 2026-11-14 | 447 | 80% |  |
| 5 | [x] | MONSTER HUNTER RISE (STEAM) | 241 | 2026-11-17 | 518 | 63% |  |
| 6 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 207 | 2026-11-09 | 362 | 66% |  |
| 7 | [x] | Alan Wake (STEAM) | 186 | 2026-11-14 | 224 | 95% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 8 | [x] | Buckshot Roulette (STEAM) | 176 | 2026-12-04 | 382 | 62% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 9 | [x] | Geometry Dash (STEAM) | 168 | 2026-11-11 | 469 | 70% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 10 | [x] | BeamNG.drive (STEAM) | 154 | 2026-11-09 | 198 | 65% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 11 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 143 | 2026-11-09 | 184 | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 12 | [x] | Castlevania Advance Collection (STEAM) | 132 | 2026-11-09 | 208 | 90% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 13 | [x] | Team Fortress 2 (STEAM) | 129 | 2026-11-09 | 223 | 79% |  |
| 14 | [x] | BioShock (STEAM) | 120 | 2026-11-09 | 256 | 69% |  |
| 15 | [x] | Hogwarts Legacy (STEAM) | 119 | 2026-12-03 | 184 | 36% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 16 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 85% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 17 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 118 | 2026-11-29 | 184 | 73% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 18 | [x] | Sid Meier's Civilization V (STEAM) | 117 | 2026-11-10 | 139 | 70% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 19 | [x] | Call of Duty: Black Ops (STEAM) | 106 | 2026-11-13 | 131 | 23% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 20 | [x] | Euro Truck Simulator 2 (STEAM) | 104 | 2026-11-23 | 192 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 21 | [x] | Far Cry® 3 (STEAM) | 100 | 2026-12-04 | 113 | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 22 | [x] | Catherine Classic (STEAM) | 94 | 2026-12-04 | 164 | 61% |  |
| 23 | [x] | Cave Story+ (STEAM) | 88 | 2026-11-09 | 95 | 84% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 24 | [x] | Mirror's Edge (STEAM) | 82 | 2026-11-09 | 156 | 66% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 25 | [x] | Fallout: New Vegas PCR (STEAM) | 79 | 2026-11-20 | 109 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 26 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 127 | 68% |  |
| 27 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 78 | 2026-11-09 | 121 | 85% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 28 | [x] | Assassin's Creed II (STEAM) | 77 | 2026-11-10 | 80 | 57% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 29 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 76 | 2026-11-23 | 96 | 76% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 30 | [x] | Grand Theft Auto V (EPIC) | 76 | 2026-11-09 | 82 | 81% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 31 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 79 | 78% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 32 | [x] | Horizon Chase Turbo (EPIC) | 75 | 2026-12-03 | 223 | 64% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 33 | [x] | Transistor (STEAM) | 75 | 2026-12-03 | 84 | 40% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 34 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 74 | 2026-11-15 | 118 | 89% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 35 | [x] | Order of the Sinking Star (STEAM) | 72 | 2026-11-09 | 113 | 57% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 36 | [x] | The Witcher: Enhanced Edition (STEAM) | 71 | 2026-11-09 | 96 | 73% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 37 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 70 | 2026-11-09 | 115 | 71% |  |
| 38 | [x] | DOOM 3: BFG Edition (STEAM) | 70 | 2026-11-09 | 113 | 73% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 39 | [x] | POSTAL 2 (STEAM) | 66 | 2026-12-03 | 121 | 62% |  |
| 40 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 84 | 82% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 41 | [x] | Necesse (STEAM) | 66 | 2026-11-22 | 76 | 67% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 42 | [x] | Moonstone Island (STEAM) | 65 | 2026-11-09 | 93 | 78% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 43 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 62 | 2026-11-09 | 82 | 98% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 44 | [x] | Stardew Valley (GOG) | 61 | 2026-11-11 | 107 | 74% |  |
| 45 | [x] | American Truck Simulator (STEAM) | 61 | 2026-11-09 | 98 | 69% |  |
| 46 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 93 | 73% |  |
| 47 | [x] | Borderlands 3 (STEAM) | 60 | 2026-11-09 | 95 | 95% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 48 | [x] | Mini Motorways (STEAM) | 59 | 2026-11-09 | 90 | 65% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 49 | [x] | GRID (STEAM) | 59 | 2026-11-21 | 76 | 53% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 50 | [x] | Spyro™ Reignited Trilogy (STEAM) | 58 | 2026-11-09 | 105 | 87% |  |
| 51 | [x] | ROB RUN (STEAM) | 58 | 2026-11-17 | 84 | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 52 | [x] | MapleStory (STEAM) | 58 | 2026-12-04 | 63 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 53 | [x] | Brawlhalla (STEAM) | 56 | 2026-11-09 | 115 | 69% |  |
| 54 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 55 | 2026-11-09 | 93 | 58% |  |
| 55 | [x] | Age of Empires II: Definitive Edition (STEAM) | 55 | 2026-11-10 | 77 | 62% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 56 | [x] | Quake (STEAM) | 54 | 2026-11-09 | 162 | 68% |  |
| 57 | [x] | Psychonauts (STEAM) | 54 | 2026-11-09 | 121 | 94% |  |
| 58 | [x] | Disgaea 5 Complete (STEAM) | 54 | 2026-11-09 | 62 | 87% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 59 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 53 | 2026-11-09 | 95 | 93% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 60 | [x] | Need for Speed: Hot Pursuit (STEAM) | 52 | 2026-11-09 | 88 | 67% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 61 | [x] | Call of Duty: World at War (STEAM) | 52 | 2026-11-09 | 71 | 68% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 62 | [x] | MIO: Memories in Orbit (STEAM) | 50 | 2026-11-09 | 103 | 95% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 63 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-05 | 84 | 62% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 64 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 49 | 2026-11-29 | 70 | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 65 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 396 | 67% |  |
| 66 | [x] | Ballionaire (STEAM) | 48 | 2026-11-09 | 97 | 81% |  |
| 67 | [x] | Caravan SandWitch (EPIC) | 47 | 2026-11-09 | 95 | 67% |  |
| 68 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 47 | 2026-11-25 | 61 | 85% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 69 | [x] | Absolute Drift (EPIC) | 46 | 2026-12-05 | 202 | 55% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 70 | [x] | Poppy Playtime (STEAM) | 46 | 2026-12-04 | 82 | 60% |  |
| 71 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 72% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 72 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 73 | 77% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 73 | [x] | Moonlighter (EPIC) | 46 | 2026-11-09 | 50 | 91% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 74 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 54 | 66% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 75 | [x] | Vital Shell (STEAM) | 43 | 2026-11-09 | 96 | 86% |  |
| 76 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 43 | 2026-11-09 | 60 | 79% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 77 | [x] | Fable - The Lost Chapters (STEAM) | 41 | 2026-11-09 | 75 | 82% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 78 | [x] | STEINS;GATE (STEAM) | 41 | 2026-11-09 | 75 | 82% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 79 | [x] | Oxygen Not Included (STEAM) | 41 | 2026-11-11 | 65 | 72% |  |
| 80 | [x] | HELLDIVERS™ (STEAM) | 41 | 2026-11-30 | 54 | 63% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 81 | [x] | METAL SLUG 3 (STEAM) | 41 | 2026-11-24 | 54 | 73% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 82 | [x] | A Plague Tale: Innocence (STEAM) | 41 | 2026-12-05 | 45 | 61% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 83 | [x] | TBH: Task Bar Hero (STEAM) | 40 | 2026-11-09 | 66 | 82% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 84 | [x] | Sovereign Tower (STEAM) | 39 | 2026-11-09 | 86 | 81% |  |
| 85 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 39 | 2026-11-09 | 68 | 87% |  |
| 86 | [x] | Firewatch (STEAM) | 38 | 2026-11-10 | 94 | 97% |  |
| 87 | [x] | Hollow Knight: Silksong (GOG) | 38 | 2026-12-04 | 70 | 62% |  |
| 88 | [x] | Starbound (STEAM) | 38 | 2026-11-09 | 65 | 96% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 89 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 38 | 2026-11-09 | 59 | 93% |  |
| 90 | [x] | Borderlands GOTY (STEAM) | 38 | 2026-12-01 | 48 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 91 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 36 | 2026-11-09 | 73 | 79% |  |
| 92 | [x] | Street Fighter™ 6 (STEAM) | 35 | 2026-11-09 | 53 | 73% |  |
| 93 | [x] | L.A. Noire (STEAM) | 35 | 2026-11-24 | 46 | 76% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 94 | [x] | Gunfire Reborn (STEAM) | 35 | 2026-11-09 | 41 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 95 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 35 | 2026-11-09 | 41 | 92% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 96 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 34 | 2026-11-17 | 58 | 79% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 97 | [x] | VALORANT (EPIC) | 34 | 2026-12-03 | 49 | 64% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 98 | [x] | Russian Fishing 4 (STEAM) | 34 | 2026-12-01 | 42 | 70% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 99 | [x] | Dead by Daylight (STEAM) | 34 | 2026-11-09 | 41 | 72% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 100 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 33 | 2026-12-03 | 70 | 68% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 101 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 33 | 2026-11-09 | 68 | 85% |  |
| 102 | [x] | SurrounDead (STEAM) | 33 | 2026-11-09 | 61 | 86% |  |
| 103 | [x] | Yume Nikki (STEAM) | 33 | 2026-11-20 | 58 | 65% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 104 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 56 | 91% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 105 | [x] | Metro 2033 (STEAM) | 33 | 2026-11-29 | 49 | 55% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 106 | [x] | Sonic Generations (STEAM) | 33 | 2026-12-03 | 41 | 60% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 107 | [x] | Owlboy (STEAM) | 32 | 2026-12-03 | 73 | 61% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 108 | [x] | Digimon World: Next Order (STEAM) | 32 | 2026-11-09 | 70 | 91% |  |
| 109 | [x] | Okami HD (STEAM) | 32 | 2026-11-09 | 63 | 95% |  |
| 110 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 32 | 2026-11-09 | 59 | 60% |  |
| 111 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 58 | 81% |  |
| 112 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 32 | 2026-11-09 | 56 | 67% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 113 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 72 | 90% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 114 | [x] | Borderlands: The Pre-Sequel (STEAM) | 31 | 2026-11-09 | 72 | 75% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 115 | [x] | COCOON (STEAM) | 31 | 2026-11-09 | 57 | 85% |  |
| 116 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 51 | 83% |  |
| 117 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 31 | 2026-11-09 | 50 | 76% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 118 | [x] | Breathedge (STEAM) | 31 | 2026-11-23 | 48 | 78% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 119 | [x] | Plague Inc: Evolved (STEAM) | 31 | 2026-11-16 | 48 | 68% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 120 | [x] | Darksiders (STEAM) | 31 | 2026-11-09 | 44 | 68% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 121 | [x] | Overwatch® (STEAM) | 31 | 2026-11-10 | 36 | 79% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 122 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 74 | 74% |  |
| 123 | [x] | Being a DIK (STEAM) | 30 | 2026-11-09 | 71 | 75% |  |
| 124 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 69 | 82% |  |
| 125 | [x] | Amnesia: The Dark Descent (STEAM) | 30 | 2026-11-09 | 67 | 88% |  |
| 126 | [x] | Call of Juarez Gunslinger (STEAM) | 30 | 2026-11-09 | 45 | 67% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 127 | [x] | Supermarket Together (STEAM) | 30 | 2026-11-18 | 37 | 73% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 128 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 29 | 2026-11-09 | 53 | 97% |  |
| 129 | [x] | Age of Empires II (2013) (STEAM) | 29 | 2026-11-09 | 53 | 83% |  |
| 130 | [x] | Yakuza: Like a Dragon (STEAM) | 29 | 2026-11-09 | 39 | 68% |  |
| 131 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 29 | 2026-11-09 | 33 | 92% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 132 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 54 | 79% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 133 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 28 | 2026-11-09 | 51 | 83% |  |
| 134 | [x] | Sonic Origins (STEAM) | 28 | 2026-11-09 | 51 | 77% |  |
| 135 | [x] | Prince of Persia: The Sands of Time (STEAM) | 28 | 2026-11-09 | 50 | 84% |  |
| 136 | [x] | Aggelos (STEAM) | 28 | 2026-11-09 | 44 | 86% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 137 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 62 | 68% |  |
| 138 | [x] | Tomb Raider: Anniversary (STEAM) | 27 | 2026-11-09 | 55 | 74% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 139 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 27 | 2026-11-09 | 51 | 81% |  |
| 140 | [x] | Heavy Rain (STEAM) | 27 | 2026-11-09 | 48 | 89% |  |
| 141 | [x] | Max Payne (STEAM) | 27 | 2026-11-09 | 43 | 76% |  |
| 142 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 37 | 67% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 143 | [x] | CrossCode (GOG) | 27 | 2026-11-09 | 33 | 77% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 144 | [x] | Monster Hunter Wilds (STEAM) | 27 | 2026-11-09 | 28 | 93% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 145 | [x] | Need for Speed™ Rivals (STEAM) | 26 | 2026-11-10 | 47 | 64% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 146 | [x] | Resident Evil Village (STEAM) | 26 | 2026-11-09 | 46 | 88% |  |
| 147 | [x] | Secrets of Grindea (STEAM) | 26 | 2026-11-09 | 43 | 80% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 148 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 26 | 2026-11-09 | 42 | 83% |  |
| 149 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 37 | 96% |  |
| 150 | [x] | SnowRunner (STEAM) | 26 | 2026-11-09 | 37 | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 151 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 26 | 2026-11-19 | 28 | 77% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 152 | [x] | Red Dead Redemption (STEAM) | 26 | 2026-11-09 | 27 | 45% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 153 | [x] | Ace Attorney Investigations Collection (STEAM) | 25 | 2026-11-09 | 50 | 86% |  |
| 154 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 50 | 81% |  |
| 155 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 84% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 156 | [x] | Hero Siege (STEAM) | 25 | 2026-11-09 | 44 | 83% |  |
| 157 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 25 | 2026-11-09 | 43 | 85% |  |
| 158 | [x] | FINAL FANTASY VII (2013) (STEAM) | 25 | 2026-11-09 | 42 | 58% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 159 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 33 | 85% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 160 | [x] | Metro: Last Light Complete Edition (STEAM) | 25 | 2026-11-10 | 33 | 68% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 161 | [x] | Resident Evil Revelations 2 (STEAM) | 24 | 2026-11-09 | 51 | 91% |  |
| 162 | [x] | Dead Rising 2 (STEAM) | 24 | 2026-11-09 | 41 | 76% |  |
| 163 | [x] | Return to Monkey Island (STEAM) | 24 | 2026-11-09 | 35 | 71% |  |
| 164 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 33 | 72% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 165 | [x] | Mass Effect (2007) (STEAM) | 24 | 2026-12-05 | 32 | 62% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 166 | [x] | One-armed robber (STEAM) | 23 | 2026-11-09 | 39 | 71% |  |
| 167 | [x] | Gambonanza (STEAM) | 23 | 2026-11-09 | 38 | 94% |  |
| 168 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 37 | 79% |  |
| 169 | [x] | Opus Magnum (STEAM) | 23 | 2026-12-05 | 35 | 100% |  |
| 170 | [x] | Ratatan (STEAM) | 23 | 2026-11-09 | 35 | 85% |  |
| 171 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 34 | 67% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 172 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 33 | 70% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 173 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 22 | 2026-12-05 | 56 | 57% |  |
| 174 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 56 | 82% |  |
| 175 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 44 | 70% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 176 | [x] | Earthion (STEAM) | 22 | 2026-11-09 | 44 | 100% |  |
| 177 | [x] | Gauntlet™  (STEAM) | 22 | 2026-11-11 | 40 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 178 | [x] | Control Ultimate Edition (GOG) | 22 | 2026-11-09 | 38 | 68% |  |
| 179 | [x] | Zero Escape: The Nonary Games (STEAM) | 22 | 2026-11-09 | 38 | 73% |  |
| 180 | [x] | My Summer Car (STEAM) | 22 | 2026-12-05 | 36 | 60% |  |
| 181 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 32 | 73% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 182 | [x] | Hotline Miami (GOG) | 22 | 2026-11-18 | 30 | 86% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 183 | [x] | Maneater (STEAM) | 22 | 2026-11-29 | 30 | 72% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 184 | [x] | Cyberpunk 2077 (EPIC) | 22 | 2026-11-29 | 24 | 71% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 185 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 58 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 186 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 21 | 2026-11-09 | 46 | 92% |  |
| 187 | [x] | Trailmakers (STEAM) | 21 | 2026-11-09 | 37 | 97% |  |
| 188 | [x] | Ultimate Custom Night (STEAM) | 21 | 2026-11-29 | 33 | 79% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 189 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 21 | 2026-11-15 | 31 | 64% |  |
| 190 | [x] | Skullgirls 2nd Encore (STEAM) | 20 | 2026-11-10 | 56 | 81% |  |
| 191 | [x] | Deponia (STEAM) | 20 | 2026-11-09 | 50 | 87% |  |
| 192 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 46 | 83% |  |
| 193 | [x] | Titanfall® 2 (STEAM) | 20 | 2026-11-09 | 42 | 69% |  |
| 194 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 20 | 2026-11-09 | 39 | 95% |  |
| 195 | [x] | Tower and Sword of Succubus (STEAM) | 20 | 2026-11-09 | 39 | 85% |  |
| 196 | [x] | Hatred (STEAM) | 20 | 2026-11-09 | 37 | 86% |  |
| 197 | [x] | Sorry We're Closed (EPIC) | 20 | 2026-11-29 | 35 | 69% |  |
| 198 | [x] | Lucid Blocks (STEAM) | 20 | 2026-11-30 | 32 | 67% |  |
| 199 | [x] | Goose Goose Duck (STEAM) | 20 | 2026-11-18 | 30 | 68% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 200 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 20 | 2026-12-04 | 30 | 80% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 201 | [x] | Capcom Arcade Stadium (STEAM) | 20 | 2026-11-09 | 27 | 73% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 202 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 203 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 204 | [x] | Worms W.M.D (STEAM) | 19 | 2026-11-09 | 41 | 92% |  |
| 205 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 39 | 79% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 206 | [x] | Cat Mail Co. (STEAM) | 19 | 2026-11-09 | 36 | 97% |  |
| 207 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 32 | 92% |  |
| 208 | [x] | Tabletop Simulator (STEAM) | 19 | 2026-11-09 | 32 | 76% |  |
| 209 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 91% |  |
| 210 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 27 | 85% |  |
| 211 | [x] | The Bazaar (STEAM) | 18 | 2026-11-09 | 42 | 78% |  |
| 212 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 40% |  |
| 213 | [x] | Overcooked! 2 (EPIC) | 18 | 2026-12-04 | 36 | 67% |  |
| 214 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 18 | 2026-11-09 | 35 | 80% |  |
| 215 | [x] | Limbus Company (STEAM) | 18 | 2026-11-09 | 33 | 90% |  |
| 216 | [x] | GOD EATER RESURRECTION (STEAM) | 18 | 2026-11-09 | 31 | 82% |  |
| 217 | [x] | Subnautica 2 (STEAM) | 18 | 2026-11-15 | 28 | 95% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 218 | [x] | Dead Island (STEAM) | 18 | 2026-11-09 | 27 | 86% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 219 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 23 | 82% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 220 | [x] | Crab Game (STEAM) | 18 | 2026-11-09 | 22 | 63% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 221 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 222 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 223 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 17 | 2026-12-03 | 44 | 62% |  |
| 224 | [x] | Prince of Persia (GOG) | 17 | 2026-11-09 | 39 | 70% |  |
| 225 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 38 | 38% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 226 | [x] | Mirror's Edge™ (GOG) | 17 | 2026-11-13 | 37 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 227 | [x] | Backpack Battles (STEAM) | 17 | 2026-11-09 | 36 | 82% |  |
| 228 | [x] | Battle Brothers (STEAM) | 17 | 2026-11-09 | 35 | 84% |  |
| 229 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 80% |  |
| 230 | [x] | Guildrun Demo (STEAM) | 17 | 2026-11-09 | 29 | 77% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 231 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 232 | [x] | CRUEL (STEAM) | 17 | 2026-11-09 | 27 | 89% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 233 | [x] | DOOM 3: BFG Edition (GOG) | 17 | 2026-12-01 | 26 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 234 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 25 | 73% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 235 | [x] | Assassin's Creed IV Black Flag (STEAM) | 17 | 2026-11-29 | 21 | 73% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 236 | [x] | Crusader Kings III (STEAM) | 17 | 2026-11-18 | 21 | 81% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 237 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 238 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 75% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 239 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 240 | [x] | Big Walk (STEAM) | 16 | 2026-11-29 | 29 | 79% |  |
| 241 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 62% |  |
| 242 | [x] | Torchlight II (EPIC) | 16 | 2026-11-09 | 23 | 79% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 243 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 22 | 82% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 244 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 245 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 39 | 82% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 246 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 37 | 35% |  |
| 247 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 15 | 2026-11-09 | 36 | 58% |  |
| 248 | [x] | Pinball FX Classic (STEAM) | 15 | 2026-11-09 | 34 | 88% |  |
| 249 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 25% |  |
| 250 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 15 | 2026-11-09 | 31 | 90% |  |
| 251 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 15 | 2026-11-26 | 28 | 70% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 252 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 87% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 253 | [x] | Mafia II (Classic) (GOG) | 15 | 2026-11-24 | 25 | 71% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 254 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 255 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 69% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 256 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 257 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 258 | [x] | Capcom Fighting Collection 2 (STEAM) | 14 | 2026-11-09 | 31 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 259 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 29 | 64% |  |
| 260 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 261 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 27 | 100% |  |
| 262 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 81% |  |
| 263 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 90% |  |
| 264 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 24 | 91% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 265 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 266 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 14 | 2026-11-09 | 23 | 71% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 267 | [x] | Timberborn (STEAM) | 14 | 2026-11-09 | 23 | 88% |  |
| 268 | [x] | Alabaster Dawn Demo (STEAM) | 14 | 2026-11-27 | 22 | 64% |  |
| 269 | [x] | Scrap Mechanic (STEAM) | 14 | 2026-11-09 | 22 | 81% |  |
| 270 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 21 | 81% |  |
| 271 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 272 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 273 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 274 | [x] | sobosuba (STEAM) | 13 | 2026-11-09 | 35 | 84% |  |
| 275 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 82% |  |
| 276 | [x] | Strider (STEAM) | 13 | 2026-11-20 | 28 | 75% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 277 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 75% |  |
| 278 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 85% |  |
| 279 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-12-03 | 24 | 80% |  |
| 280 | [x] | Horny Villa (STEAM) | 13 | 2026-11-09 | 23 | 83% |  |
| 281 | [x] | Nex Machina (STEAM) | 13 | 2026-11-09 | 23 | 93% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 282 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 60% |  |
| 283 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 284 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 285 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 286 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 21 | 76% |  |
| 287 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 21 | 73% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 288 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 21 | 92% |  |
| 289 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 94% |  |
| 290 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 20 | 64% |  |
| 291 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 292 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 293 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 294 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 37 | 73% |  |
| 295 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 12 | 2026-11-11 | 33 | 79% |  |
| 296 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 33 | 62% |  |
| 297 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 30 | n/a |  |
| 298 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 30 | 83% |  |
| 299 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 67% |  |
| 300 | [x] | Styx: Master of Shadows (EPIC) | 12 | 2026-11-23 | 25 | 59% |  |
| 301 | [x] | Castle in the Clouds (STEAM) | 12 | 2026-11-09 | 25 | 68% |  |
| 302 | [x] | Revolution Idle (STEAM) | 12 | 2026-11-08 | 25 | n/a |  |
| 303 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 12 | 2026-11-09 | 25 | 88% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 304 | [x] | Cruelty Squad (STEAM) | 12 | 2026-11-09 | 24 | 86% |  |
| 305 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 306 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 307 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 308 | [x] | Sons Of The Forest (STEAM) | 12 | 2026-11-09 | 21 | 68% |  |
| 309 | [x] | Jazz Jackrabbit 2: The Secret Files (GOG) | 12 | 2026-11-05 | 20 | 100% |  |
| 310 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 311 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 312 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 313 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 314 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 11 | 2026-11-09 | 28 | 93% |  |
| 315 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-12-05 | 26 | 61% |  |
| 316 | [x] | Ready or Not (STEAM) | 11 | 2026-11-09 | 26 | 85% |  |
| 317 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 70% |  |
| 318 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 22 | 83% |  |
| 319 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 22 | 60% |  |
| 320 | [x] | Gloomwood (STEAM) | 11 | 2026-12-05 | 22 | 60% |  |
| 321 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 322 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 323 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 324 | [x] | F1 2015 (STEAM) | 10 | 2026-11-05 | 30 | 100% |  |
| 325 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 75% |  |
| 326 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 26 | 73% |  |
| 327 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 24% |  |
| 328 | [x] | SWORN (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 329 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | 40% | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 330 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 23 | 100% |  |
| 331 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 332 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 333 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 334 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 335 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 336 | [x] | Lust Goddess (STEAM) | 9 | 2026-11-09 | 24 | 52% |  |
| 337 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 338 | [x] | Intravenous 2 (STEAM) | 9 | 2026-11-09 | 22 | 91% |  |
| 339 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 21 | 71% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 340 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 341 | [x] | Far Far West (STEAM) | 9 | 2026-11-09 | 20 | 45% |  |
| 342 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 343 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 344 | [x] | WORLD OF FINAL FANTASY (STEAM) | 8 | 2026-11-09 | 24 | 87% |  |
| 345 | [x] | Blaster Master Zero (STEAM) | 8 | 2026-11-11 | 23 | 83% |  |
| 346 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 95% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 347 | [x] | GRANDIA HD Remaster (STEAM) | 8 | 2026-11-09 | 22 | 93% |  |
| 348 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 83% |  |
| 349 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 350 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 351 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 352 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 70% |  |
| 353 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 354 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 355 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 356 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 357 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 358 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 22 | n/a |  |
| 359 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 38% |  |
| 360 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 26 | 90% |  |
| 361 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 23 | 88% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 362 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 84% |  |
