# GameNative compatibility worklist

Generated: `2026-12-04T04:15:11.883Z` · Ratings since: `2026-09-05T04:15:11.883Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 171 |
| Fix shipped, waiting for ratings | 18 |
| First launch fails | 279 |
| Mixed | 400 |
| Works | 1036 |
| Total | 1997 |

## Does not work (93)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 279 | 361 | 77% (since fix) | Does not open (90%) | 46% | today | 59% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 40 | 49 | 82% (14d) | Does not open (79%) | 37% | today | 65% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Borderlands 2 (EPIC) | 23 | 28 | 82% (14d) | Does not open (80%) | 44% | 1d ago | 52% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 4 | [ ] | DREDGE (EPIC) | 22 | 28 | 79% (14d) | Does not open (81%) | 56% | 1d ago | 83% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 5 | [x] 2026-10-18 | Project Zomboid (STEAM) | 76 | 88 | 86% (since fix) | Does not open (67%) | 26% | today | 24% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 6 | [ ] | Super Animal Royale (STEAM) | 21 | 21 | 100% (14d) | Does not open (81%) | 38% | today | 36% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 7 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 25 | 76% (14d) | Does not open (78%) | 44% | today | 28% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 8 | [ ] | Hogwarts Legacy (EPIC) | 17 | 22 | 77% (14d) | Does not open (74%) | 44% | today | 80% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 9 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (92%) | 37% | 2d ago | 50% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 10 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 16% | 7d ago | 24% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 11 | [ ] | Until Then (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 50% | 1d ago | 58% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 12 | [ ] | Scott Pilgrim vs The World (STEAM) | 8 | 11 | 73% (since fix) | Does not open (71%) | 46% | 1d ago | 62% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 13 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 30% | 2d ago | 29% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 14 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 45% | 1d ago | 64% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 15 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 35% | 8d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 16 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (66%) | 58% | today | 88% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 17 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (66%) | 43% | 4d ago | 65% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 18 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 30% | today | 31% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 19 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (91%) | 46% | 2d ago | 40% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 20 | [ ] | Saints Row 2 (GOG) | 17 | 20 | 85% (last 20) | Does not open (90%) | 30% | today | 26% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 21 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 42% | 4d ago | 62% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 22 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 54% | 1d ago | 86% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 23 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 13% | 4d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 24 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 7% | 6d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 25 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 9% | 2d ago | 12% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 26 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 47% | 4d ago | 79% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 27 | [ ] | Call of Duty: Black Ops II (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 42% | 1d ago | 45% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 28 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 50% | 5d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 29 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 37% | today | 54% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 30 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 59% | 9d ago | 67% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 31 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 12% | 20d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 32 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 15% | 1d ago | 17% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 33 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (77%) | 7% | today | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 34 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (64%) | 0% | 2d ago | 0% | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 35 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 15d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 36 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (81%) | 57% | 4d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 37 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (83%) | 18% | 10d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 38 | [ ] | Stumble Guys (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 50% | today | 50% |  |
| 39 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 5% | today | 0% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 40 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 40% | today | 52% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 41 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (73%) | 17% | today | 17% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 42 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 44% | 8d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 43 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 10% | today | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 44 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 29% | 2d ago | 45% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 45 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | today | 0% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 46 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 26% | 7d ago | 45% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 47 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (95%) | 6% | 16d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 48 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 21% | today | 17% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 49 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 0% | 33d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 50 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (78%) | 59% | 3d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 51 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 13d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 52 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 8% | 2d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 53 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (81%) | 7% | 3d ago | 7% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 54 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 52% | 16d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 55 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (77%) | 9% | 7d ago | 0% | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 56 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 8d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 57 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 47% | 6d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 58 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 40% | 6d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 59 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 53% | today | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 60 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 0% | 19d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 61 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 9% | 5d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 62 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 50% | 13d ago | 73% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 63 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 21% | 3d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 64 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 35% | 5d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 65 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 59% | 11d ago | 82% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 66 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 28% | 3d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 67 | [ ] | Spec Ops: The Line (STEAM) | 20 | 20 | 100% (last 20) | Does not open (53%) | 32% | 1d ago | n/a | [#61](https://github.com/GameNative/gamenative-compat/issues/61) |
| 68 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 20% | 11d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 69 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 18% | 1d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 70 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 14% | 6d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 71 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 27% | 27d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 72 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 7d ago | 10% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 73 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 30% | 2d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 74 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 46% | 5d ago | 40% | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 75 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 7% | 3d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 76 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 29% | 12d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 77 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 45% | 5d ago | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 78 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 54% | 9d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 79 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 0% | 12d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 80 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | Does not open (63%) | 42% | 3d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 81 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 40% | 23d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 82 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | 34% | 7d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 83 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 47% | 14d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 84 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (69%) | 29% | 7d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 85 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (62%) | 38% | 10d ago | 50% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 86 | [ ] | Sheepy: A Short Adventure (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 33% | 4d ago | 9% (drop) | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 87 | [ ] | Rune Factory 5 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 9% | 1d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 88 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 8% | today | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 89 | [ ] | Insaniquarium! Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 32% | 2d ago | 42% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 90 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 36% | 3d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 91 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 37% | 10d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 92 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 56% | 6d ago | 91% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 93 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 36% | 10d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |

## Probably does not work (171)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Mark of the Deep (EPIC) | 25 | 39 | 64% (14d) | Does not open (87%) | 44% | today | 86% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 2 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 5d ago | n/a |  |
| 3 | [ ] | Counter-Strike 2 (STEAM) | 61 | 100 | 61% (since fix) | Does not open (67%) | 58% | today | 75% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [ ] | Absolute Drift (EPIC) | 16 | 30 | 53% (14d) | No graphics (58%) | 52% | today | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 5 | [ ] | Saints Row 2 (STEAM) | 16 | 25 | 64% (14d) | Does not open (95%) | 32% | today | 42% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 6 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 16 | 24 | 67% (14d) | Does not open (97%) | 48% | 3d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 7 | [ ] | Metro 2033 Redux (STEAM) | 15 | 25 | 60% (14d) | Does not open (74%) | 49% | today | 51% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [ ] | Pathogenic (STEAM) | 15 | 22 | 68% (14d) | Does not open (87%) | 58% | today | 50% |  |
| 9 | [ ] | Bully: Scholarship Edition (STEAM) | 15 | 26 | 58% (14d) | Does not open (70%) | 24% | today | 29% |  |
| 10 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 15 | 23 | 65% (14d) | Does not open (86%) | 55% | today | 81% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 11 | [ ] | The Sims™ 4 (STEAM) | 22 | 35 | 63% (since fix) | Does not open (90%) | 50% | today | 49% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 12 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 11 | 21 | 52% (14d) | Does not open (100%) | 19% | today | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 13 | [ ] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 12 | 20 | 60% (last 20) | Does not open (80%) | 57% | today | 82% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 14 | [ ] | Garry's Mod (STEAM) | 23 | 40 | 58% (since fix) | Does not open (81%) | 54% | today | 54% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 15 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (82%) | n/a | 1d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 16 | [ ] | Watch_Dogs (STEAM) | 7 | 14 | 50% (since fix) | Does not open (87%) | 40% | today | 48% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 17 | [ ] | Sifu (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 46% | today | 81% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 18 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 11 | 20 | 55% (last 20) | Does not open (76%) | 53% | 5d ago | 40% |  |
| 19 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | 30d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 20 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 53% | 1d ago | 91% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 21 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 20 | 38 | 53% (since fix) | Does not open (80%) | 43% | today | 48% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 22 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 31d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 23 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 31 | 68% (since fix) | Does not open (76%) | 49% | 1d ago | 43% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 24 | [ ] | Cat Quest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (43%) | 46% | 5d ago | 91% |  |
| 25 | [ ] | Phasmophobia (STEAM) | 13 | 20 | 65% (last 20) | Does not open (66%) | 39% | 3d ago | 20% |  |
| 26 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 55% | 4d ago | 87% |  |
| 27 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 54% | 2d ago | 41% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 28 | [ ] | Art of Rally (EPIC) | 13 | 20 | 65% (last 20) | Does not open (80%) | 48% | today | 95% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 29 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (89%) | 41% | 5d ago | 36% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 30 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 54% | 1d ago | 75% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 31 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 35% | 1d ago | 43% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 32 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | 51% | today | 79% |  |
| 33 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 51% | today | 89% |  |
| 34 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 45% | 2d ago | 46% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 35 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 19% | today | 15% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 36 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 54d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 37 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 53% | 4d ago | 55% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 38 | [ ] | eFootball™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 58% | 1d ago | 50% |  |
| 39 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 13d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 40 | [ ] | Sonic Adventure™ 2  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 37% | today | 30% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 41 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 9d ago | n/a |  |
| 42 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 20d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 43 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (88%) | n/a | 11d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 44 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 3d ago | n/a |  |
| 45 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (77%) | 52% | today | 93% |  |
| 46 | [ ] | Peggle Deluxe (STEAM) | 7 | 11 | 64% (since fix) | Does not open (89%) | 57% | 2d ago | 50% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 47 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 38d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 48 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 41% | 1d ago | 70% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 49 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 58% | 1d ago | 69% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 50 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (55%) | n/a | 37d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 51 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 7d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 52 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 31% | 2d ago | n/a |  |
| 53 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | today | n/a |  |
| 54 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 55% | 1d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 55 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 56% | 2d ago | 100% |  |
| 56 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | n/a | 3d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 57 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 57% | 2d ago | 53% |  |
| 58 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (61%) | 55% | 1d ago | 78% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 59 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 23d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 60 | [ ] | Max Payne 3 (STEAM) | 8 | 13 | 62% (since fix) | Does not open (88%) | 53% | 3d ago | 80% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 61 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 27d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 62 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 35d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 63 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 11d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 64 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (69%) | 40% | 5d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 65 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 12% | today | n/a |  |
| 66 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 21d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 67 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 8d ago | n/a |  |
| 68 | [ ] | Transformers: Fall of Cybertron (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | n/a | 26d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 69 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 5d ago | n/a |  |
| 70 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 32% | 1d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 71 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 55% | 2d ago | n/a |  |
| 72 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 32d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 73 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 23d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 74 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | n/a | 17d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 75 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | n/a | 19d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 76 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | n/a | 8d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 77 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 8% | 1d ago | 8% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 78 | [ ] | Dead Space 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 25% | 2d ago | 22% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 79 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 57% | 1d ago | 62% |  |
| 80 | [ ] | STAR WARS Zero Company™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (65%) | n/a | today | n/a | [#107](https://github.com/GameNative/gamenative-compat/issues/107) |
| 81 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 43d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 82 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 12d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 83 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 32d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 84 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 6d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 85 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (72%) | n/a | 31d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 86 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 52d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 87 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (91%) | n/a | today | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 88 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 35% | 1d ago | 39% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 89 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 37% | 8d ago | 20% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 90 | [ ] | Path of Exile 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 56% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 91 | [ ] | STAR WARS™ Episode I Racer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | n/a | 20d ago | n/a | [#122](https://github.com/GameNative/gamenative-compat/issues/122) |
| 92 | [ ] | PRAGMATA (STEAM) | 18 | 20 | 90% (last 20) | Does not open (83%) | n/a | today | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 93 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 5d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 94 | [ ] | Rivals of Aether II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 45% | today | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 95 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 48% | 3d ago | n/a |  |
| 96 | [ ] | Isle of Reveries (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | n/a | 6d ago | n/a | [#254](https://github.com/GameNative/gamenative-compat/issues/254) |
| 97 | [ ] | Forza Horizon 6 (STEAM) | 19 | 20 | 95% (last 20) | No graphics (71%) | n/a | 20d ago | n/a | [#138](https://github.com/GameNative/gamenative-compat/issues/138) |
| 98 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 9d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 99 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (77%) | n/a | 8d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 100 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (59%) | n/a | 47d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 101 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 37d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 102 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 3d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 103 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 9d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 104 | [ ] | Romestead (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 57% | today | 61% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 105 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 2d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 106 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 54% | 3d ago | 77% |  |
| 107 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 37% | 1d ago | n/a |  |
| 108 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 55% | 4d ago | n/a |  |
| 109 | [ ] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 10 | 20 | 50% (last 20) | Does not open (73%) | 53% | 1d ago | 74% |  |
| 110 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 28% | 5d ago | n/a |  |
| 111 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 39% | 2d ago | n/a |  |
| 112 | [ ] | Borderlands 2 RU (STEAM) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | 17d ago | n/a | [#217](https://github.com/GameNative/gamenative-compat/issues/217) |
| 113 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | n/a | 3d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 114 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 1d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 115 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 44d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 116 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 24d ago | n/a |  |
| 117 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (38%) | n/a | 26d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 118 | [ ] | Magicka (STEAM) | 17 | 20 | 85% (last 20) | No graphics (65%) | n/a | 60d ago | n/a | [#191](https://github.com/GameNative/gamenative-compat/issues/191) |
| 119 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | n/a | 4d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 120 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 25d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 121 | [ ] | Lost Planet: Extreme Condition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 19d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 122 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 6d ago | n/a |  |
| 123 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 39d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 124 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 36% | 2d ago | n/a |  |
| 125 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 42% | 6d ago | 62% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 126 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 41% | 1d ago | 50% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 127 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (68%) | n/a | 4d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 128 | [ ] | Wolfenstein 3D (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | n/a | 27d ago | n/a | [#200](https://github.com/GameNative/gamenative-compat/issues/200) |
| 129 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | n/a | 9d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 130 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 38% | 2d ago | 31% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 131 | [ ] | Gargoyles Remastered (AMAZON) | 15 | 20 | 75% (last 20) | Directx error (57%) | n/a | 4d ago | n/a |  |
| 132 | [ ] | SimCity 4 Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 24d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 133 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 53% | 6d ago | n/a |  |
| 134 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (55%) | 36% | today | 90% |  |
| 135 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 2d ago | n/a |  |
| 136 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 36d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 137 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 11d ago | n/a |  |
| 138 | [ ] | 3on3 FreeStyle: Rebound (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | n/a | 16d ago | n/a | [#410](https://github.com/GameNative/gamenative-compat/issues/410) |
| 139 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 58% | today | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 140 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (71%) | n/a | 29d ago | n/a |  |
| 141 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 28% | 5d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 142 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 23% | 4d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 143 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 38% | 2d ago | 50% |  |
| 144 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 38% | 8d ago | n/a |  |
| 145 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | today | n/a |  |
| 146 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (100%) | n/a | 12d ago | n/a |  |
| 147 | [ ] | Sapphire Safari (GOG) | 13 | 20 | 65% (last 20) | Does not open (77%) | n/a | 14d ago | n/a | [#385](https://github.com/GameNative/gamenative-compat/issues/385) |
| 148 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (58%) | 59% | 10d ago | n/a |  |
| 149 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 44% | today | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 150 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 50% | 34d ago | n/a |  |
| 151 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 27% | 8d ago | n/a |  |
| 152 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 12 | 20 | 60% (last 20) | Does not open (54%) | 50% | 2d ago | n/a |  |
| 153 | [ ] | Dying Light (EPIC) | 10 | 20 | 50% (last 20) | Does not open (77%) | 50% | 11d ago | 92% |  |
| 154 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 56% | 4d ago | n/a |  |
| 155 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 12d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 156 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | n/a | 1d ago | n/a |  |
| 157 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 4d ago | n/a |  |
| 158 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (56%) | n/a | 11d ago | n/a |  |
| 159 | [ ] | Audiosurf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (42%) | 8% | 4d ago | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 160 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | n/a | 15d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 161 | [ ] | Wizardry: Proving Grounds of the Mad Overlord (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (64%) | n/a | 5d ago | n/a |  |
| 162 | [ ] | Human Resource Machine (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | n/a | 11d ago | n/a |  |
| 163 | [ ] | DAEMON X MACHINA (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 28% | 8d ago | n/a |  |
| 164 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 48% | 9d ago | 29% |  |
| 165 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 46% | today | 75% |  |
| 166 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | 5d ago | n/a |  |
| 167 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | n/a | 2d ago | n/a |  |
| 168 | [ ] | Turnip Boy Robs a Bank (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 46% | 1d ago | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 169 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 16d ago | n/a |  |
| 170 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 18d ago | n/a |  |
| 171 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | n/a | 13d ago | n/a |  |

## Fix shipped, waiting for ratings (18)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 2 | 2 | 2d ago |  |
| 2 | VRChat (STEAM) | 2026-12-01 | 4 | 4 | 2d ago | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 3 | Trackmania (STEAM) | n/a | 7 | 1 | today | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 17d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 4d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 7 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 5d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 7 | 7 | 2d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 2d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | Rayman Legends (STEAM) | n/a | 1 | 1 | 1d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 11 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 17d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 12 | Grand Theft Auto III - The Definitive Edition (STEAM) | 2026-11-04 | 4 | 4 | 4d ago | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 13 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 7d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 14 | XCOM: Enemy Unknown (STEAM) | n/a | 3 | 2 | today | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 15 | BattleBit Remastered (STEAM) | 2026-12-01 | 0 | 0 | 35d ago | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 16 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 7 | 6 | today | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 17 | DayZ (STEAM) | 2026-12-01 | 0 | 0 | 6d ago | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 18 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | today | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (279)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 97 | 115 | 84% (14d) | Does not open (60%) | 95% | today | 94% |  |
| 2 | [ ] | ELDEN RING (STEAM) | 13 | 13 | 100% (since fix) | Does not open (85%) | 60% | today | 60% |  |
| 3 | [ ] | Slay the Spire (STEAM) | 66 | 109 | 61% (14d) | Does not open (82%) | 60% | today | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 61 | 79 | 77% (14d) | Does not open (55%) | 83% | today | 87% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 127 | 174 | 73% (since fix) | Does not open (87%) | 80% | today | 84% |  |
| 6 | [ ] | Portal (STEAM) | 53 | 88 | 60% (14d) | Graphics glitches (35%) | 91% | today | 93% |  |
| 7 | [ ] | Halo: The Master Chief Collection (STEAM) | 10 | 14 | 71% (since fix) | Does not open (49%) | 92% | today | 89% |  |
| 8 | [ ] | MONSTER HUNTER RISE (STEAM) | 38 | 64 | 59% (14d) | Does not open (84%) | 63% | today | 64% |  |
| 9 | [ ] | Half-Life (STEAM) | 35 | 66 | 53% (14d) | Does not open (58%) | 67% | today | 66% |  |
| 10 | [ ] | Fallout 3 - Game of the Year Edition (STEAM) | 34 | 62 | 55% (14d) | Does not open (62%) | 66% | today | 69% |  |
| 11 | [ ] | Buckshot Roulette (STEAM) | 32 | 61 | 52% (14d) | Does not open (73%) | 62% | today | 85% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 12 | [ ] | Valheim (STEAM) | 60 | 114 | 53% (since fix) | No graphics (54%) | 81% | today | 81% |  |
| 13 | [ ] | Grand Theft Auto V (EPIC) | 28 | 29 | 97% (14d) | Does not open (87%) | 80% | today | 86% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 14 | [ ] | ROB RUN (STEAM) | 26 | 39 | 67% (14d) | Does not open (84%) | 72% | today | 73% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 15 | [ ] | PEAK (STEAM) | 23 | 35 | 66% (14d) | Does not open (64%) | 79% | today | 86% |  |
| 16 | [ ] | Euro Truck Simulator 2 (STEAM) | 19 | 35 | 54% (14d) | Does not open (65%) | 67% | today | 69% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 17 | [ ] | RimWorld (STEAM) | 19 | 30 | 63% (14d) | Does not open (50%) | 83% | today | 84% |  |
| 18 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 19 | 23 | 83% (14d) | Does not open (86%) | 71% | today | 87% |  |
| 19 | [ ] | Red Dead Redemption 2 (STEAM) | 37 | 71 | 52% (since fix) | Does not open (95%) | 87% | today | 85% |  |
| 20 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 94% | today | 96% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 21 | [ ] | Palworld (STEAM) | 17 | 31 | 55% (14d) | Does not open (71%) | 84% | today | 85% |  |
| 22 | [ ] | Catherine Classic (STEAM) | 17 | 22 | 77% (14d) | Controller issues (33%) | 60% | today | 86% |  |
| 23 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 75% | 1d ago | 56% |  |
| 24 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (42%) | 90% | today | 88% |  |
| 25 | [ ] | Assassin's Creed (STEAM) | 15 | 25 | 60% (14d) | Controller issues (71%) | 81% | today | 85% |  |
| 26 | [ ] | Castlevania Advance Collection (STEAM) | 15 | 25 | 60% (14d) | Controller issues (96%) | 90% | today | 93% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 27 | [ ] | Assetto Corsa (STEAM) | 15 | 27 | 56% (14d) | Controller issues (45%) | 83% | 1d ago | 83% |  |
| 28 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 69% | 1d ago | 67% |  |
| 29 | [ ] | Noita (STEAM) | 14 | 24 | 58% (14d) | Does not open (56%) | 75% | today | 83% |  |
| 30 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 45 | 60% (since fix) | Does not open (77%) | 85% | today | 90% |  |
| 31 | [ ] | Probably Stolen (STEAM) | 13 | 25 | 52% (14d) | Does not open (61%) | 83% | today | 86% |  |
| 32 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 13 | 21 | 62% (14d) | Does not open (61%) | 83% | 1d ago | 78% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 33 | [ ] | WendyQuest (STEAM) | 13 | 22 | 59% (14d) | Does not open (79%) | 80% | today | 57% (drop) |  |
| 34 | [ ] | BeamNG.drive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 64% | 2d ago | 69% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 35 | [ ] | Tales of ARISE (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (67%) | 88% | 3d ago | 92% |  |
| 36 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 6d ago | 100% |  |
| 37 | [ ] | Grand Theft Auto: Vice City (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (35%) | 88% | 1d ago | 98% |  |
| 38 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (92%) | 65% | 5d ago | n/a |  |
| 39 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 11 | 21 | 52% (14d) | Does not open (74%) | 88% | today | 88% |  |
| 40 | [ ] | Cassette Beasts (STEAM) | 11 | 22 | 50% (14d) | Does not open (62%) | 94% | today | 91% |  |
| 41 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 89% | 2d ago | 95% |  |
| 42 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (70%) | 71% | 3d ago | 74% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 43 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (63%) | 65% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 44 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (74%) | 66% | today | 80% |  |
| 45 | [ ] | Dressmaker (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 71% | today | 76% |  |
| 46 | [ ] | Selaco (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 75% | 1d ago | 88% |  |
| 47 | [ ] | Quake (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 65% | 3d ago | 66% |  |
| 48 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 74% | today | 77% |  |
| 49 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 68% | 3d ago | 71% |  |
| 50 | [ ] | The Forest (STEAM) | 10 | 20 | 50% (14d) | Does not open (67%) | 75% | today | 77% |  |
| 51 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (91%) | 98% | today | 100% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 52 | [ ] | Deep Rock Galactic (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 93% | 2d ago | 94% |  |
| 53 | [ ] | Moonstone Island (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (63%) | 77% | 3d ago | 67% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 54 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (41%) | 71% | 1d ago | 66% |  |
| 55 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (42%) | 85% | 3d ago | 74% |  |
| 56 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 15 | 20 | 75% (last 20) | Does not open (78%) | 78% | 3d ago | 93% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 57 | [ ] | DARK SOULS™: Prepare To Die Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 90% | today | 94% |  |
| 58 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 85% | 1d ago | 95% |  |
| 59 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 84% | 2d ago | 88% |  |
| 60 | [ ] | FINAL FANTASY (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 77% | 1d ago | 78% |  |
| 61 | [ ] | Fate/stay night REMASTERED (STEAM) | 14 | 20 | 70% (last 20) | No graphics (54%) | 98% | today | 95% |  |
| 62 | [ ] | Stardew Valley (GOG) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 81% | 1d ago | 75% |  |
| 63 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 17 | 32 | 53% (since fix) | Does not open (85%) | 60% | today | 74% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 64 | [ ] | Team Fortress 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 79% | today | 84% |  |
| 65 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (60%) | 88% | 7d ago | 83% |  |
| 66 | [ ] | Fallout: New Vegas PCR (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 75% | 2d ago | 96% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 67 | [ ] | Library Of Ruina (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 91% | 3d ago | 88% |  |
| 68 | [ ] | Devil May Cry 5 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 77% | today | 72% |  |
| 69 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 62% | 3d ago | 45% |  |
| 70 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 77% | 9d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 71 | [ ] | DOOM (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 90% | 4d ago | 94% |  |
| 72 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 82% | today | 80% |  |
| 73 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (43%) | 88% | 1d ago | 100% |  |
| 74 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (71%) | 91% | 4d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 75 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 82% | 3d ago | 79% |  |
| 76 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 62% | 5d ago | 62% |  |
| 77 | [ ] | Far Cry® 3 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 60% | 1d ago | 56% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 78 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 83% | 3d ago | 100% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 79 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 67% | 5d ago | n/a |  |
| 80 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 61% | 1d ago | 62% |  |
| 81 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (49%) | 83% | today | 82% |  |
| 82 | [ ] | DOOM 3: BFG Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 73% | today | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 83 | [ ] | Mortal Kombat X (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 90% | today | 89% |  |
| 84 | [ ] | Guild Wars 2® (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 85% | 1d ago | 83% |  |
| 85 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 64% | today | 56% |  |
| 86 | [ ] | Palia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 68% | 1d ago | 70% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 87 | [ ] | Asterigos: Curse of the Stars (STEAM) | 15 | 20 | 75% (last 20) | Graphics glitches (73%) | 92% | 3d ago | n/a |  |
| 88 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 88% | 17d ago | 75% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 89 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 81% | 4d ago | 82% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 90 | [ ] | Stellar Blade™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | 88% | 1d ago | 98% |  |
| 91 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 60% | 3d ago | 59% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 92 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 60% | 2d ago | 71% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 93 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 86% | 4d ago | 79% |  |
| 94 | [ ] | TBH: Task Bar Hero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 81% | 3d ago | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 95 | [ ] | Chained Echoes (GOG) | 13 | 20 | 65% (last 20) | Does not open (60%) | 63% | today | 73% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 96 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 68% | today | 77% |  |
| 97 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (67%) | 80% | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 98 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 63% | today | 75% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 99 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 88% | 6d ago | 88% |  |
| 100 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 72% | today | 88% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 101 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 86% | 4d ago | n/a |  |
| 102 | [ ] | Poppy Playtime (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 61% | 1d ago | 60% |  |
| 103 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 61% | 4d ago | 65% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 104 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 67% | 6d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 105 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 79% | 4d ago | 83% |  |
| 106 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (96%) | 78% | today | 93% |  |
| 107 | [ ] | Gambonanza (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 91% | 2d ago | 100% |  |
| 108 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 83% | 8d ago | n/a |  |
| 109 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (94%) | 97% | 3d ago | 100% |  |
| 110 | [ ] | Dota 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 72% | today | 82% |  |
| 111 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 71% | today | 68% |  |
| 112 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 92% | 11d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 113 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 77% | today | 64% |  |
| 114 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (47%) | 93% | today | 94% |  |
| 115 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 78% | today | 77% |  |
| 116 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 82% | today | n/a |  |
| 117 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (74%) | 86% | 4d ago | 79% |  |
| 118 | [ ] | Tails of Iron (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 93% | today | 96% |  |
| 119 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (43%) | 85% | today | 100% |  |
| 120 | [ ] | Max Payne (STEAM) | 13 | 20 | 65% (last 20) | No graphics (42%) | 76% | 5d ago | 58% |  |
| 121 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 88% | 3d ago | 88% |  |
| 122 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 10 | 20 | 50% (last 20) | Does not open (69%) | 64% | 4d ago | n/a |  |
| 123 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 60% | 2d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 124 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 69% | 1d ago | 67% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 125 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (87%) | 62% | today | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 126 | [ ] | Dead by Daylight (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 72% | today | 54% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 127 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | No graphics (50%) | 91% | 3d ago | n/a |  |
| 128 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 86% | 1d ago | 89% |  |
| 129 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 80% | 1d ago | 81% |  |
| 130 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 83% | 14d ago | n/a |  |
| 131 | [ ] | Resident Evil Village (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 90% | today | 88% |  |
| 132 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 80% | 1d ago | n/a |  |
| 133 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 83% | 1d ago | 94% |  |
| 134 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (62%) | 77% | 20d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 135 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 72% | today | 69% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 136 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 68% | 2d ago | 73% |  |
| 137 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 67% | 7d ago | 75% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 138 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (49%) | 85% | today | 82% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 139 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (72%) | 88% | 4d ago | n/a |  |
| 140 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 81% | 3d ago | 88% |  |
| 141 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 70% | 6d ago | 74% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 142 | [ ] | Minecraft Dungeons (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 67% | today | 55% |  |
| 143 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 84% | 5d ago | 78% |  |
| 144 | [ ] | State of Decay: Year-One (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 86% | today | 79% |  |
| 145 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 97% | 4d ago | 93% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 146 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 92% | today | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 147 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 92% | 1d ago | 92% |  |
| 148 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 67% | today | 70% |  |
| 149 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 71% | 4d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 150 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 77% | 1d ago | 75% |  |
| 151 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 95% | today | 100% |  |
| 152 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 68% | 1d ago | n/a |  |
| 153 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 69% | 7d ago | n/a |  |
| 154 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 86% | 3d ago | 87% |  |
| 155 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 66% | 2d ago | 88% |  |
| 156 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | 92% | 3d ago | 100% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 157 | [ ] | Watch_Dogs 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 67% | today | 87% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 158 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 10d ago | n/a |  |
| 159 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 78% | 3d ago | 79% |  |
| 160 | [ ] | Call of Juarez Gunslinger (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 66% | today | 61% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 161 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (86%) | 92% | today | n/a |  |
| 162 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 79% | 5d ago | 78% |  |
| 163 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (41%) | 85% | today | 88% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 164 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 2d ago | n/a |  |
| 165 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 71% | 5d ago | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 166 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (50%) | 69% | today | n/a |  |
| 167 | [ ] | Aggelos (STEAM) | 16 | 20 | 80% (last 20) | No graphics (71%) | 86% | 4d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 168 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 67% | today | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 169 | [ ] | Sonic Generations (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 62% | 1d ago | 79% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 170 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (68%) | 73% | today | 82% |  |
| 171 | [ ] | Street Fighter™ 6 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 74% | today | 79% |  |
| 172 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 97% | 1d ago | n/a |  |
| 173 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (45%) | 72% | 4d ago | n/a |  |
| 174 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 96% | 1d ago | 92% |  |
| 175 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 78% | 14d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 176 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (74%) | 77% | 5d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 177 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 84% | 4d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 178 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 67% | 13d ago | 64% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 179 | [ ] | Tower and Sword of Succubus (STEAM) | 13 | 20 | 65% (last 20) | No graphics (88%) | 82% | 5d ago | n/a |  |
| 180 | [ ] | DRAPLINE (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 100% | 6d ago | n/a |  |
| 181 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 67% | 8d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 182 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 70% | 2d ago | 78% |  |
| 183 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 77% | 3d ago | n/a |  |
| 184 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 67% | 2d ago | n/a |  |
| 185 | [ ] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 67% | 22d ago | n/a | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 186 | [ ] | Party Animals (STEAM) | 15 | 20 | 75% (last 20) | Does not open (55%) | 71% | 2d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 187 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (59%) | 82% | 1d ago | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 188 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 74% | 8d ago | n/a |  |
| 189 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (68%) | 63% | today | 81% |  |
| 190 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (59%) | 92% | 1d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 191 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 86% | 11d ago | 92% |  |
| 192 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 73% | 7d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 193 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 67% | 2d ago | 68% |  |
| 194 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (57%) | 85% | 2d ago | 67% |  |
| 195 | [ ] | Warframe (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 82% | 5d ago | 88% |  |
| 196 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | today | n/a |  |
| 197 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 61% | 1d ago | 62% |  |
| 198 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 74% | 1d ago | 83% |  |
| 199 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (65%) | 93% | today | 92% |  |
| 200 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 75% | 28d ago | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 201 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 67% | 4d ago | n/a | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 202 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 73% | 1d ago | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 203 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 81% | 7d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 204 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 73% | 11d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 205 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (50%) | 91% | today | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 206 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 73% | 8d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 207 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (52%) | 82% | 6d ago | 93% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 208 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 95% | 1d ago | n/a |  |
| 209 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 82% | 5d ago | 64% |  |
| 210 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 11 | 20 | 55% (last 20) | No graphics (74%) | 94% | 4d ago | 88% |  |
| 211 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (80%) | 91% | today | n/a |  |
| 212 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 71% | 2d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 213 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (63%) | 77% | 11d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 214 | [ ] | Asphalt Legends  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (91%) | 61% | today | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 215 | [ ] | Subnautica 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (47%) | 94% | 9d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 216 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 91% | 23d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 217 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 65% | today | 60% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 218 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 91% | 7d ago | n/a |  |
| 219 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 79% | 7d ago | n/a |  |
| 220 | [ ] | Secrets of Grindea (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 80% | 3d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 221 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 60% | today | 64% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 222 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 66% | 2d ago | 76% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 223 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 83% | 8d ago | n/a |  |
| 224 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 83% | 10d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 225 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 8d ago | n/a |  |
| 226 | [ ] | Turbo Overkill (STEAM) | 12 | 20 | 60% (last 20) | No graphics (91%) | 100% | 3d ago | n/a |  |
| 227 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 85% | 5d ago | 83% |  |
| 228 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 60% | 7d ago | n/a |  |
| 229 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (53%) | 100% | today | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 230 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (64%) | 60% | 5d ago | n/a |  |
| 231 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 75% | today | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 232 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 67% | 5d ago | n/a |  |
| 233 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 89% | 7d ago | 90% | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 234 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 86% | 2d ago | 100% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 235 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 67% | 14d ago | n/a |  |
| 236 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 100% | 10d ago | n/a |  |
| 237 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 78% | 16d ago | 57% (drop) |  |
| 238 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | 100% | 8d ago | n/a |  |
| 239 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 87% | 22d ago | n/a |  |
| 240 | [x] 2026-10-18 | Diablo® IV (STEAM) | 7 | 14 | 50% (since fix) | Does not open (61%) | 82% | today | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 241 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 67% | 8d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 242 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 60% | 9d ago | n/a |  |
| 243 | [ ] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 82% | 2d ago | n/a |  |
| 244 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 85% | 5d ago | 91% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 245 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 8d ago | n/a |  |
| 246 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 94% | 26d ago | n/a |  |
| 247 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (50%) | 80% | 3d ago | n/a |  |
| 248 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 70% | 11d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 249 | [ ] | GOD EATER RESURRECTION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 83% | 1d ago | n/a |  |
| 250 | [ ] | Nex Machina (STEAM) | 11 | 20 | 55% (last 20) | No graphics (56%) | 93% | 1d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 251 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 88% | 4d ago | 80% |  |
| 252 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 79% | 4d ago | n/a |  |
| 253 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 71% | 11d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 254 | [ ] | Forgive Me Father (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 79% | 6d ago | n/a |  |
| 255 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 81% | 4d ago | n/a |  |
| 256 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 60% | 4d ago | n/a |  |
| 257 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 73% | 5d ago | n/a |  |
| 258 | [ ] | Warhammer 40,000: Boltgun (GOG) | 12 | 20 | 60% (last 20) | Does not open (60%) | 100% | 21d ago | n/a |  |
| 259 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 80% | today | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 260 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 69% | 6d ago | n/a |  |
| 261 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 89% | 3d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 262 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 84% | 5d ago | 75% |  |
| 263 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (57%) | 75% | 2d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 264 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 72% | 13d ago | n/a |  |
| 265 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 73% | 14d ago | n/a |  |
| 266 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 77% | 1d ago | n/a |  |
| 267 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 68% | 8d ago | n/a |  |
| 268 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 83% | today | n/a |  |
| 269 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 80% | 1d ago | n/a |  |
| 270 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 67% | 3d ago | 67% |  |
| 271 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 68% | 4d ago | 73% |  |
| 272 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 61% | 13d ago | n/a |  |
| 273 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 83% | 1d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 274 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (77%) | 100% | 1d ago | n/a |  |
| 275 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 68% | 4d ago | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 276 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 82% | 4d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 277 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 90% | today | 91% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 278 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 89% | 6d ago | n/a |  |
| 279 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | 3d ago | 88% |  |

## Recently recovered (360)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 1109 | 2026-12-04 | 1413 | 60% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Grim Dawn (STEAM) | 363 | 2026-11-08 | 460 | 80% |  |
| 3 | [x] | Half-Life (STEAM) | 342 | 2026-11-09 | 596 | 67% |  |
| 4 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 270 | 2026-11-14 | 444 | 80% |  |
| 5 | [x] | MONSTER HUNTER RISE (STEAM) | 240 | 2026-11-17 | 524 | 63% |  |
| 6 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 212 | 2026-11-09 | 371 | 66% |  |
| 7 | [x] | Alan Wake (STEAM) | 197 | 2026-11-14 | 235 | 93% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 8 | [x] | Buckshot Roulette (STEAM) | 173 | 2026-12-04 | 387 | 62% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 9 | [x] | Geometry Dash (STEAM) | 170 | 2026-11-11 | 473 | 70% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 10 | [x] | BeamNG.drive (STEAM) | 155 | 2026-11-09 | 199 | 64% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 11 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 147 | 2026-11-09 | 191 | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 12 | [x] | Minecraft Dungeons II (STEAM) | 134 | 2026-11-09 | 154 | 60% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 13 | [x] | Team Fortress 2 (STEAM) | 129 | 2026-11-09 | 222 | 79% |  |
| 14 | [x] | Castlevania Advance Collection (STEAM) | 129 | 2026-11-09 | 206 | 90% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 15 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 122 | 2026-11-29 | 187 | 73% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 16 | [x] | BioShock (STEAM) | 120 | 2026-11-09 | 259 | 71% |  |
| 17 | [x] | Hogwarts Legacy (STEAM) | 120 | 2026-12-03 | 185 | 32% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 18 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 83% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 19 | [x] | Sid Meier's Civilization V (STEAM) | 119 | 2026-11-10 | 140 | 66% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 20 | [x] | Call of Duty: Black Ops (STEAM) | 115 | 2026-11-13 | 141 | 22% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 21 | [x] | Euro Truck Simulator 2 (STEAM) | 106 | 2026-11-23 | 195 | 67% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 22 | [x] | Far Cry® 3 (STEAM) | 103 | 2026-12-04 | 114 | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 23 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 102 | 2026-12-03 | 138 | 60% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 24 | [x] | Catherine Classic (STEAM) | 95 | 2026-12-04 | 165 | 60% |  |
| 25 | [x] | Cave Story+ (STEAM) | 91 | 2026-11-09 | 98 | 81% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 26 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 85 | 2026-11-09 | 128 | 84% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 27 | [x] | Mirror's Edge (STEAM) | 84 | 2026-11-09 | 157 | 67% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 28 | [x] | Fallout: New Vegas PCR (STEAM) | 79 | 2026-11-20 | 109 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 29 | [x] | Assassin's Creed II (STEAM) | 79 | 2026-11-10 | 82 | 58% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 30 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 127 | 72% |  |
| 31 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 77 | 2026-11-23 | 97 | 78% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 32 | [x] | Transistor (STEAM) | 76 | 2026-12-03 | 84 | 39% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 33 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 79 | 78% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 34 | [x] | Horizon Chase Turbo (EPIC) | 75 | 2026-12-03 | 224 | 62% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 35 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 75 | 2026-11-15 | 119 | 89% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 36 | [x] | Moonstone Island (STEAM) | 74 | 2026-11-09 | 102 | 77% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 37 | [x] | The Witcher: Enhanced Edition (STEAM) | 74 | 2026-11-09 | 99 | 71% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 38 | [x] | Grand Theft Auto V (EPIC) | 74 | 2026-11-09 | 79 | 80% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 39 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 72 | 2026-11-09 | 117 | 71% |  |
| 40 | [x] | Order of the Sinking Star (STEAM) | 72 | 2026-11-09 | 112 | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 41 | [x] | DOOM 3: BFG Edition (STEAM) | 71 | 2026-11-09 | 114 | 73% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 42 | [x] | POSTAL 2 (STEAM) | 67 | 2026-12-03 | 123 | 61% |  |
| 43 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 84 | 82% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 44 | [x] | Necesse (STEAM) | 66 | 2026-11-22 | 77 | 66% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 45 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 63 | 2026-11-09 | 80 | 98% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 46 | [x] | American Truck Simulator (STEAM) | 62 | 2026-11-09 | 101 | 69% |  |
| 47 | [x] | Stardew Valley (GOG) | 61 | 2026-11-11 | 106 | 81% |  |
| 48 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 93 | 72% |  |
| 49 | [x] | Brawlhalla (STEAM) | 60 | 2026-11-09 | 122 | 68% |  |
| 50 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 95 | 63% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 51 | [x] | Borderlands 3 (STEAM) | 59 | 2026-11-09 | 94 | 92% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 52 | [x] | GRID (STEAM) | 59 | 2026-11-21 | 76 | 50% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 53 | [x] | Quake (STEAM) | 58 | 2026-11-09 | 173 | 65% |  |
| 54 | [x] | Spyro™ Reignited Trilogy (STEAM) | 58 | 2026-11-09 | 105 | 87% |  |
| 55 | [x] | Age of Empires II: Definitive Edition (STEAM) | 58 | 2026-11-10 | 80 | 64% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 56 | [x] | MapleStory (STEAM) | 58 | 2026-12-04 | 63 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 57 | [x] | ROB RUN (STEAM) | 57 | 2026-11-17 | 82 | 72% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 58 | [x] | Detroit: Become Human (STEAM) | 57 | 2026-12-04 | 59 | 61% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 59 | [x] | Psychonauts (STEAM) | 56 | 2026-11-09 | 123 | 94% |  |
| 60 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 55 | 2026-11-09 | 92 | 58% |  |
| 61 | [x] | Disgaea 5 Complete (STEAM) | 54 | 2026-11-09 | 62 | 88% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 62 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 53 | 2026-11-09 | 94 | 95% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 63 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 53 | 2026-11-25 | 68 | 85% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 64 | [x] | Need for Speed: Hot Pursuit (STEAM) | 52 | 2026-11-09 | 88 | 68% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 65 | [x] | Call of Duty: World at War (STEAM) | 52 | 2026-11-09 | 71 | 70% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 66 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 51 | 2026-11-29 | 72 | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 67 | [x] | MIO: Memories in Orbit (STEAM) | 50 | 2026-11-09 | 103 | 95% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 68 | [x] | FINAL FANTASY XIII (STEAM) | 49 | 2026-11-22 | 398 | 64% |  |
| 69 | [x] | Vital Shell (STEAM) | 48 | 2026-11-09 | 100 | 87% |  |
| 70 | [x] | Caravan SandWitch (EPIC) | 48 | 2026-11-09 | 99 | 68% |  |
| 71 | [x] | Ballionaire (STEAM) | 48 | 2026-11-09 | 98 | 83% |  |
| 72 | [x] | STEINS;GATE (STEAM) | 47 | 2026-11-09 | 80 | 81% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 73 | [x] | Poppy Playtime (STEAM) | 46 | 2026-12-04 | 83 | 61% |  |
| 74 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 77% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 75 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 73 | 78% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 76 | [x] | Moonlighter (EPIC) | 46 | 2026-11-09 | 50 | 91% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 77 | [x] | Fable - The Lost Chapters (STEAM) | 44 | 2026-11-09 | 79 | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 78 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 53 | 67% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 79 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 43 | 2026-11-09 | 60 | 77% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 80 | [x] | Firewatch (STEAM) | 42 | 2026-11-10 | 98 | 97% |  |
| 81 | [x] | Oxygen Not Included (STEAM) | 42 | 2026-11-11 | 68 | 72% |  |
| 82 | [x] | METAL SLUG 3 (STEAM) | 42 | 2026-11-24 | 55 | 71% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 83 | [x] | Sol Cesto (EPIC) | 42 | 2026-11-09 | 42 | 80% | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 84 | [x] | HELLDIVERS™ (STEAM) | 41 | 2026-11-30 | 54 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 85 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 40 | 2026-11-09 | 69 | 88% |  |
| 86 | [x] | TBH: Task Bar Hero (STEAM) | 40 | 2026-11-09 | 66 | 81% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 87 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 40 | 2026-11-09 | 61 | 93% |  |
| 88 | [x] | Sovereign Tower (STEAM) | 39 | 2026-11-09 | 88 | 79% |  |
| 89 | [x] | Starbound (STEAM) | 39 | 2026-11-09 | 66 | 94% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 90 | [x] | Borderlands GOTY (STEAM) | 39 | 2026-12-01 | 49 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 91 | [x] | Hollow Knight: Silksong (GOG) | 38 | 2026-12-04 | 70 | 63% |  |
| 92 | [x] | Gunfire Reborn (STEAM) | 37 | 2026-11-09 | 43 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 93 | [x] | Owlboy (STEAM) | 36 | 2026-12-03 | 76 | 56% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 94 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 36 | 2026-11-09 | 73 | 79% |  |
| 95 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 36 | 2026-11-17 | 60 | 82% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 96 | [x] | Okami HD (STEAM) | 35 | 2026-11-09 | 68 | 93% |  |
| 97 | [x] | VALORANT (EPIC) | 35 | 2026-12-03 | 52 | 62% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 98 | [x] | Metro 2033 (STEAM) | 35 | 2026-11-29 | 51 | 55% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 99 | [x] | L.A. Noire (STEAM) | 35 | 2026-11-24 | 46 | 67% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 100 | [x] | Sonic Generations (STEAM) | 35 | 2026-12-03 | 43 | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 101 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 35 | 2026-11-09 | 41 | 92% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 102 | [x] | Sonic Lost World (STEAM) | 34 | 2026-11-09 | 57 | 91% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 103 | [x] | Darksiders (STEAM) | 34 | 2026-11-09 | 47 | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 104 | [x] | Russian Fishing 4 (STEAM) | 34 | 2026-12-01 | 42 | 65% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 105 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 33 | 2026-12-03 | 70 | 65% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 106 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 33 | 2026-11-09 | 68 | 85% |  |
| 107 | [x] | SurrounDead (STEAM) | 33 | 2026-11-09 | 61 | 86% |  |
| 108 | [x] | Yume Nikki (STEAM) | 33 | 2026-11-20 | 58 | 65% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 109 | [x] | Overwatch® (STEAM) | 33 | 2026-11-10 | 38 | 77% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 110 | [x] | Borderlands: The Pre-Sequel (STEAM) | 32 | 2026-11-09 | 73 | 75% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 111 | [x] | Digimon World: Next Order (STEAM) | 32 | 2026-11-09 | 70 | 91% |  |
| 112 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 58 | 83% |  |
| 113 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 32 | 2026-11-09 | 56 | 68% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 114 | [x] | Street Fighter™ 6 (STEAM) | 32 | 2026-11-09 | 51 | 74% |  |
| 115 | [x] | Dead by Daylight (STEAM) | 32 | 2026-11-09 | 39 | 72% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 116 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 32 | 2026-11-09 | 38 | 92% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 117 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 32 | 2026-11-19 | 34 | 77% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 118 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 72 | 90% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 119 | [x] | Being a DIK (STEAM) | 31 | 2026-11-09 | 72 | 68% |  |
| 120 | [x] | Amnesia: The Dark Descent (STEAM) | 31 | 2026-11-09 | 68 | 88% |  |
| 121 | [x] | COCOON (STEAM) | 31 | 2026-11-09 | 58 | 81% |  |
| 122 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 31 | 2026-11-09 | 58 | 60% |  |
| 123 | [x] | Age of Empires II (2013) (STEAM) | 31 | 2026-11-09 | 55 | 83% |  |
| 124 | [x] | Breathedge (STEAM) | 31 | 2026-11-23 | 47 | 76% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 125 | [x] | Call of Juarez Gunslinger (STEAM) | 31 | 2026-11-09 | 46 | 66% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 126 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 74 | 75% |  |
| 127 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 68 | 79% |  |
| 128 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 30 | 2026-11-09 | 56 | 80% |  |
| 129 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 30 | 2026-11-09 | 50 | 80% |  |
| 130 | [x] | SnowRunner (STEAM) | 30 | 2026-11-09 | 41 | 86% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 131 | [x] | Supermarket Together (STEAM) | 30 | 2026-11-18 | 37 | 72% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 132 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 29 | 2026-11-09 | 53 | 94% |  |
| 133 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 29 | 2026-11-09 | 52 | 85% |  |
| 134 | [x] | Plague Inc: Evolved (STEAM) | 29 | 2026-11-16 | 46 | 67% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 135 | [x] | Aggelos (STEAM) | 29 | 2026-11-09 | 45 | 86% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 136 | [x] | Max Payne (STEAM) | 29 | 2026-11-09 | 45 | 76% |  |
| 137 | [x] | CrossCode (GOG) | 29 | 2026-11-09 | 36 | 77% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 138 | [x] | Monster Hunter Wilds (STEAM) | 29 | 2026-11-09 | 30 | 92% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 139 | [x] | Tomb Raider: Anniversary (STEAM) | 28 | 2026-11-09 | 56 | 67% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 140 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 54 | 80% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 141 | [x] | Sonic Origins (STEAM) | 28 | 2026-11-09 | 51 | 78% |  |
| 142 | [x] | Prince of Persia: The Sands of Time (STEAM) | 28 | 2026-11-09 | 49 | 88% |  |
| 143 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 28 | 2026-11-09 | 47 | 74% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 144 | [x] | Yakuza: Like a Dragon (STEAM) | 28 | 2026-11-09 | 39 | 68% |  |
| 145 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 62 | 66% |  |
| 146 | [x] | Heavy Rain (STEAM) | 27 | 2026-11-09 | 48 | 86% |  |
| 147 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 37 | 68% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 148 | [x] | Need for Speed™ Rivals (STEAM) | 26 | 2026-11-10 | 46 | 61% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 149 | [x] | Resident Evil Village (STEAM) | 26 | 2026-11-09 | 46 | 90% |  |
| 150 | [x] | FINAL FANTASY VII (2013) (STEAM) | 26 | 2026-11-09 | 43 | 56% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 151 | [x] | Secrets of Grindea (STEAM) | 26 | 2026-11-09 | 43 | 80% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 152 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 37 | 92% |  |
| 153 | [x] | Metro: Last Light Complete Edition (STEAM) | 26 | 2026-11-10 | 34 | 67% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 154 | [x] | Elite Dangerous (STEAM) | 26 | 2026-12-04 | 27 | 60% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 155 | [x] | Red Dead Redemption (STEAM) | 26 | 2026-11-09 | 27 | 50% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 156 | [x] | Resident Evil Revelations 2 (STEAM) | 25 | 2026-11-09 | 54 | 91% |  |
| 157 | [x] | Ace Attorney Investigations Collection (STEAM) | 25 | 2026-11-09 | 50 | 89% |  |
| 158 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 50 | 90% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 159 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 49 | 76% |  |
| 160 | [x] | Hero Siege (STEAM) | 25 | 2026-11-09 | 44 | 84% |  |
| 161 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 25 | 2026-11-09 | 43 | 85% |  |
| 162 | [x] | Dead Rising 2 (STEAM) | 25 | 2026-11-09 | 42 | 79% |  |
| 163 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 33 | 91% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 164 | [x] | Gauntlet™  (STEAM) | 24 | 2026-11-11 | 42 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 165 | [x] | Return to Monkey Island (STEAM) | 24 | 2026-11-09 | 36 | 68% |  |
| 166 | [x] | Changed (STEAM) | 24 | 2026-11-23 | 34 | 72% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 167 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 33 | 73% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 168 | [x] | Cyberpunk 2077 (EPIC) | 24 | 2026-11-29 | 26 | 71% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 169 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 23 | 2026-11-09 | 39 | 81% |  |
| 170 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 38 | 78% |  |
| 171 | [x] | Gambonanza (STEAM) | 23 | 2026-11-09 | 37 | 91% |  |
| 172 | [x] | Ratatan (STEAM) | 23 | 2026-11-09 | 35 | 86% |  |
| 173 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 34 | 67% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 174 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 69% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 175 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 57 | 82% |  |
| 176 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 22 | 2026-11-09 | 47 | 92% |  |
| 177 | [x] | Earthion (STEAM) | 22 | 2026-11-09 | 45 | 100% |  |
| 178 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 44 | 63% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 179 | [x] | Titanfall® 2 (STEAM) | 22 | 2026-11-09 | 44 | 68% |  |
| 180 | [x] | One-armed robber (STEAM) | 22 | 2026-11-09 | 38 | 73% |  |
| 181 | [x] | Zero Escape: The Nonary Games (STEAM) | 22 | 2026-11-09 | 38 | 72% |  |
| 182 | [x] | Hotline Miami (GOG) | 22 | 2026-11-18 | 30 | 83% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 183 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 58 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 184 | [x] | Hatred (STEAM) | 21 | 2026-11-09 | 40 | 85% |  |
| 185 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 21 | 2026-11-09 | 38 | 82% |  |
| 186 | [x] | Control Ultimate Edition (GOG) | 21 | 2026-11-09 | 37 | 67% |  |
| 187 | [x] | Trailmakers (STEAM) | 21 | 2026-11-09 | 37 | 97% |  |
| 188 | [x] | Ultimate Custom Night (STEAM) | 21 | 2026-11-29 | 33 | 71% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 189 | [x] | Maneater (STEAM) | 21 | 2026-11-29 | 30 | 66% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 190 | [x] | Capcom Arcade Stadium (STEAM) | 21 | 2026-11-09 | 28 | 73% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 191 | [x] | Skullgirls 2nd Encore (STEAM) | 20 | 2026-11-10 | 56 | 76% |  |
| 192 | [x] | Deponia (STEAM) | 20 | 2026-11-09 | 50 | 85% |  |
| 193 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 46 | 84% |  |
| 194 | [x] | Prince of Persia (GOG) | 20 | 2026-11-09 | 42 | 67% |  |
| 195 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 20 | 2026-11-09 | 39 | 95% |  |
| 196 | [x] | Sorry We're Closed (EPIC) | 20 | 2026-11-29 | 35 | 65% |  |
| 197 | [x] | Lucid Blocks (STEAM) | 20 | 2026-11-30 | 33 | 67% |  |
| 198 | [x] | Goose Goose Duck (STEAM) | 20 | 2026-11-18 | 30 | 68% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 199 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 20 | 2026-12-04 | 30 | 80% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 200 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 201 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 67% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 202 | [x] | The Bazaar (STEAM) | 19 | 2026-11-09 | 43 | 72% |  |
| 203 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 41 | 80% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 204 | [x] | Worms W.M.D (STEAM) | 19 | 2026-11-09 | 39 | 93% |  |
| 205 | [x] | Cat Mail Co. (STEAM) | 19 | 2026-11-09 | 37 | 97% |  |
| 206 | [x] | Tower and Sword of Succubus (STEAM) | 19 | 2026-11-09 | 37 | 82% |  |
| 207 | [x] | GOD EATER RESURRECTION (STEAM) | 19 | 2026-11-09 | 32 | 83% |  |
| 208 | [x] | Tabletop Simulator (STEAM) | 19 | 2026-11-09 | 32 | 77% |  |
| 209 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 31 | 92% |  |
| 210 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 2026-11-15 | 29 | 67% |  |
| 211 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 92% |  |
| 212 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 27 | 86% |  |
| 213 | [x] | Crab Game (STEAM) | 19 | 2026-11-09 | 23 | 67% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 214 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 35% |  |
| 215 | [x] | Battle Brothers (STEAM) | 18 | 2026-11-09 | 36 | 85% |  |
| 216 | [x] | Overcooked! 2 (EPIC) | 18 | 2026-12-04 | 35 | 65% |  |
| 217 | [x] | Limbus Company (STEAM) | 18 | 2026-11-09 | 33 | 88% |  |
| 218 | [x] | Dead Island (STEAM) | 18 | 2026-11-09 | 27 | 85% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 219 | [x] | Subnautica 2 (STEAM) | 18 | 2026-11-15 | 24 | 94% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 220 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 23 | 82% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 221 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 222 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 223 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 17 | 2026-12-03 | 45 | 64% |  |
| 224 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 38 | 41% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 225 | [x] | Mirror's Edge™ (GOG) | 17 | 2026-11-13 | 37 | 86% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 226 | [x] | Backpack Battles (STEAM) | 17 | 2026-11-09 | 36 | 82% |  |
| 227 | [x] | Pinball FX Classic (STEAM) | 17 | 2026-11-09 | 36 | 88% |  |
| 228 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 17 | 2026-12-04 | 35 | 22% |  |
| 229 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 79% |  |
| 230 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 17 | 2026-11-26 | 30 | 70% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 231 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 30 | 79% |  |
| 232 | [x] | Guildrun Demo (STEAM) | 17 | 2026-11-09 | 29 | 82% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 233 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 234 | [x] | CRUEL (STEAM) | 17 | 2026-11-09 | 27 | 89% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 235 | [x] | DOOM 3: BFG Edition (GOG) | 17 | 2026-12-01 | 26 | 100% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 236 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 25 | 71% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 237 | [x] | Asphalt Legends  (STEAM) | 17 | 2026-11-29 | 21 | 61% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 238 | [x] | Assassin's Creed IV Black Flag (STEAM) | 17 | 2026-11-29 | 21 | 73% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 239 | [x] | Crusader Kings III (STEAM) | 17 | 2026-11-18 | 21 | 81% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 240 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 241 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 75% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 242 | [x] | Capcom Fighting Collection 2 (STEAM) | 16 | 2026-11-09 | 33 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 243 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 16 | 2026-11-09 | 32 | 89% |  |
| 244 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 245 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 62% |  |
| 246 | [x] | Torchlight II (EPIC) | 16 | 2026-11-09 | 23 | 84% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 247 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 22 | 91% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 248 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 249 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 38 | 81% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 250 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 15 | 2026-11-09 | 37 | 56% |  |
| 251 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 83% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 252 | [x] | Mafia II (Classic) (GOG) | 15 | 2026-11-24 | 25 | 71% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 253 | [x] | Alabaster Dawn Demo (STEAM) | 15 | 2026-11-27 | 23 | 60% |  |
| 254 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 255 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 67% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 256 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 257 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 258 | [x] | Strider (STEAM) | 14 | 2026-11-20 | 30 | 82% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 259 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 29 | 67% |  |
| 260 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 28 | 100% |  |
| 261 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 262 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 82% |  |
| 263 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 91% |  |
| 264 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 24 | 90% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 265 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 266 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 14 | 2026-11-09 | 23 | 75% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 267 | [x] | Timberborn (STEAM) | 14 | 2026-11-09 | 23 | 88% |  |
| 268 | [x] | Scrap Mechanic (STEAM) | 14 | 2026-11-09 | 22 | 81% |  |
| 269 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 21 | 83% |  |
| 270 | [x] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 14 | 2026-12-03 | 21 | 60% |  |
| 271 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 272 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 273 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 274 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 35 | 61% |  |
| 275 | [x] | sobosuba (STEAM) | 13 | 2026-11-09 | 35 | 90% |  |
| 276 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 13 | 2026-11-11 | 34 | 79% |  |
| 277 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 82% |  |
| 278 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 13 | 2026-11-09 | 30 | 94% |  |
| 279 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 78% |  |
| 280 | [x] | Revolution Idle (STEAM) | 13 | 2026-11-08 | 26 | n/a |  |
| 281 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 77% |  |
| 282 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-12-03 | 24 | 80% |  |
| 283 | [x] | Horny Villa (STEAM) | 13 | 2026-11-09 | 23 | 84% |  |
| 284 | [x] | Nex Machina (STEAM) | 13 | 2026-11-09 | 23 | 93% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 285 | [x] | Sons Of The Forest (STEAM) | 13 | 2026-11-09 | 22 | 68% |  |
| 286 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 60% |  |
| 287 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 288 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 289 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 290 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 21 | 73% |  |
| 291 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 21 | 75% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 292 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 21 | 100% |  |
| 293 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 94% |  |
| 294 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 20 | 67% |  |
| 295 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 296 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 297 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 82% |  |
| 298 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 37 | 73% |  |
| 299 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 30 | n/a |  |
| 300 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 30 | 83% |  |
| 301 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-03 | 28 | 60% |  |
| 302 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 67% |  |
| 303 | [x] | Styx: Master of Shadows (EPIC) | 12 | 2026-11-23 | 25 | 59% |  |
| 304 | [x] | Castle in the Clouds (STEAM) | 12 | 2026-11-09 | 25 | 68% |  |
| 305 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 12 | 2026-11-09 | 25 | 88% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 306 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 307 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 308 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 22 | 79% |  |
| 309 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 310 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 12 | 2026-11-29 | 21 | 61% |  |
| 311 | [x] | Jazz Jackrabbit 2: The Secret Files (GOG) | 12 | 2026-11-05 | 20 | 100% |  |
| 312 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 313 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 314 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 315 | [x] | Ready or Not (STEAM) | 11 | 2026-11-09 | 26 | 84% |  |
| 316 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 68% |  |
| 317 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 22 | 83% |  |
| 318 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 22 | 79% |  |
| 319 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 320 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 321 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 322 | [x] | F1 2015 (STEAM) | 10 | 2026-11-05 | 30 | n/a |  |
| 323 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 87% |  |
| 324 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 27 | 69% |  |
| 325 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 22% |  |
| 326 | [x] | SWORN (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 327 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | 40% | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 328 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 23 | 100% |  |
| 329 | [x] | Far Far West (STEAM) | 10 | 2026-11-09 | 21 | 50% |  |
| 330 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 331 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 332 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 333 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 334 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 335 | [x] | Blaster Master Zero (STEAM) | 9 | 2026-11-11 | 25 | 83% |  |
| 336 | [x] | Intravenous 2 (STEAM) | 9 | 2026-11-09 | 23 | 91% |  |
| 337 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 338 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 21 | 74% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 339 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 340 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 341 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 342 | [x] | WORLD OF FINAL FANTASY (STEAM) | 8 | 2026-11-09 | 25 | 88% |  |
| 343 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 94% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 344 | [x] | GRANDIA HD Remaster (STEAM) | 8 | 2026-11-09 | 22 | 93% |  |
| 345 | [x] | Lust Goddess (STEAM) | 8 | 2026-11-09 | 22 | 55% |  |
| 346 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 83% |  |
| 347 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 348 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 349 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 350 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 70% |  |
| 351 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 352 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 353 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 354 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 355 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 356 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 22 | n/a |  |
| 357 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 38% |  |
| 358 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 26 | 89% |  |
| 359 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 22 | 88% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 360 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 84% |  |
