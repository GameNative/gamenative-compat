# GameNative compatibility worklist

Generated: `2026-12-03T04:15:11.859Z` · Ratings since: `2026-09-04T04:15:11.859Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 103 |
| Probably does not work | 177 |
| Fix shipped, waiting for ratings | 18 |
| First launch fails | 276 |
| Mixed | 410 |
| Works | 1033 |
| Total | 2017 |

## Does not work (103)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 273 | 346 | 79% (since fix) | Does not open (91%) | 44% | today | 59% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 47 | 56 | 84% (14d) | Does not open (79%) | 35% | 1d ago | 66% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Mark of the Deep (EPIC) | 34 | 47 | 72% (14d) | Does not open (87%) | 43% | 3d ago | 87% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 4 | [ ] | Borderlands 2 (EPIC) | 23 | 28 | 82% (14d) | Does not open (80%) | 47% | today | 61% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 5 | [ ] | DREDGE (EPIC) | 22 | 28 | 79% (14d) | Does not open (81%) | 53% | today | 81% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 6 | [x] 2026-10-18 | Project Zomboid (STEAM) | 73 | 85 | 86% (since fix) | Does not open (66%) | 27% | today | 26% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 7 | [ ] | Super Animal Royale (STEAM) | 20 | 20 | 100% (14d) | Does not open (82%) | 36% | today | 30% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 8 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 25 | 76% (14d) | Does not open (77%) | 46% | 1d ago | 29% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 9 | [ ] | Hogwarts Legacy (EPIC) | 17 | 21 | 81% (14d) | Does not open (74%) | 44% | 2d ago | 84% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 10 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 17 | 24 | 71% (14d) | Does not open (86%) | 54% | today | 78% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 11 | [ ] | Catherine Classic (STEAM) | 15 | 20 | 75% (14d) | Controller issues (33%) | 59% | today | 91% |  |
| 12 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (92%) | 36% | 1d ago | 50% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 13 | [ ] | Scott Pilgrim vs The World (STEAM) | 8 | 11 | 73% (since fix) | Does not open (73%) | 45% | today | 67% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 14 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 17% | 6d ago | 29% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 15 | [ ] | Until Then (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 51% | today | 58% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 16 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 42% | today | 64% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 17 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (62%) | 31% | 1d ago | 33% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 18 | [ ] | BioShock Remastered (EPIC) | 15 | 20 | 75% (last 20) | Does not open (66%) | 56% | today | 86% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 19 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (92%) | 58% | 4d ago | n/a |  |
| 20 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 39% | 7d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 21 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (66%) | 41% | 3d ago | 62% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 22 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 26% | 8d ago | 27% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 23 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (91%) | 43% | 1d ago | 32% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 24 | [ ] | Sifu (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 44% | today | 87% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 25 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 42% | 3d ago | 62% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 26 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 31% | 5d ago | 31% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 27 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 55% | today | 86% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 28 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 13% | 3d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 29 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 10% | 1d ago | 12% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 30 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 8% | 5d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 31 | [ ] | Art of Rally (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 45% | today | 94% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 32 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (last 20) | Does not open (65%) | 45% | 3d ago | 76% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 33 | [ ] | Call of Duty: Black Ops II (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 41% | today | 45% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 34 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 36% | today | 50% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 35 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 50% | 4d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 36 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 58% | 8d ago | 60% |  |
| 37 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (90%) | 10% | 19d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 38 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 14% | today | 17% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 39 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (77%) | 7% | 2d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 40 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 57% | 1d ago | 70% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 41 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (66%) | 0% | 1d ago | 0% | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 42 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 14d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 43 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (81%) | 57% | 3d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 44 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 59% | 3d ago | 62% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 45 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (80%) | 21% | 9d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 46 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 4% | 5d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 47 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 38% | today | 50% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 48 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 44% | 7d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 49 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (74%) | 18% | today | 18% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 50 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 27% | 1d ago | 45% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 51 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 24% | 6d ago | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 52 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 10% | today | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 53 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 0% | 32d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 54 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 0% | 15d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 55 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (78%) | 59% | 2d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 56 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 12d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 57 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 8% | 1d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 58 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | today | 0% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 59 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (82%) | 7% | 2d ago | 9% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 60 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 44% | 5d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 61 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 52% | 15d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 62 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (77%) | 8% | 6d ago | 0% | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 63 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | 0% | 7d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 64 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 0% | 18d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 65 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 9% | 4d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 66 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 41% | 5d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 67 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 47% | 12d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 68 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 35% | 4d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 69 | [ ] | Transformers: Fall of Cybertron (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 10% | 25d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 70 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 20% | 2d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 71 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 6d ago | 10% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 72 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 30% | 1d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 73 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (73%) | 56% | 10d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 74 | [ ] | Rivals of Aether II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 43% | today | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 75 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 28% | 2d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 76 | [ ] | Spec Ops: The Line (STEAM) | 20 | 20 | 100% (last 20) | Does not open (58%) | 32% | today | n/a | [#61](https://github.com/GameNative/gamenative-compat/issues/61) |
| 77 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 27% | 10d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 78 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 48% | 4d ago | 40% | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 79 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 8% | 2d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 80 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 18% | today | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 81 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 29% | 11d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 82 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 14% | 5d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 83 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 27% | 26d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 84 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 54% | 8d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 85 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | Does not open (60%) | 38% | 2d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 86 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 43% | 4d ago | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 87 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | 27% | 6d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 88 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 44% | 13d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 89 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 38% | 9d ago | 50% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 90 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 0% | 11d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 91 | [ ] | Sheepy: A Short Adventure (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 32% | 3d ago | 10% (drop) | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 92 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 36% | 22d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 93 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 42% | 1d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 94 | [ ] | Rune Factory 5 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 9% | today | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 95 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (69%) | 32% | 6d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 96 | [ ] | Insaniquarium! Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 30% | 1d ago | 42% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 97 | [ ] | Lost Planet: Extreme Condition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 40% | 18d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 98 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 17% | 12d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 99 | [ ] | Barotrauma (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 58% | 1d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 100 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 36% | 2d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 101 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 37% | 9d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 102 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 35% | 9d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 103 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 58% | 5d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |

## Probably does not work (177)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Slay the Spire (STEAM) | 69 | 112 | 62% (14d) | Does not open (82%) | 57% | today | 79% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [ ] | Buckshot Roulette (STEAM) | 35 | 64 | 55% (14d) | Does not open (73%) | 59% | today | 82% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 3 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 4d ago | n/a |  |
| 4 | [ ] | Counter-Strike 2 (STEAM) | 60 | 99 | 61% (since fix) | Does not open (67%) | 57% | today | 76% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [ ] | Bully: Scholarship Edition (STEAM) | 16 | 26 | 62% (14d) | Does not open (70%) | 23% | 1d ago | 28% |  |
| 6 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 16 | 24 | 67% (14d) | Does not open (97%) | 46% | 2d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 7 | [ ] | Absolute Drift (EPIC) | 15 | 30 | 50% (14d) | No graphics (61%) | 52% | today | 94% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 8 | [ ] | Saints Row 2 (STEAM) | 15 | 24 | 63% (14d) | Does not open (95%) | 34% | today | 44% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 9 | [ ] | Metro 2033 Redux (STEAM) | 14 | 23 | 61% (14d) | Does not open (74%) | 47% | today | 50% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 10 | [ ] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 13 | 20 | 65% (last 20) | Does not open (80%) | 55% | today | 79% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 11 | [ ] | The Sims™ 4 (STEAM) | 21 | 34 | 62% (since fix) | Does not open (90%) | 52% | today | 50% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 12 | [ ] | Garry's Mod (STEAM) | 22 | 39 | 56% (since fix) | Does not open (80%) | 53% | today | 55% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 13 | [ ] | Watch_Dogs (STEAM) | 7 | 13 | 54% (since fix) | Does not open (88%) | 39% | today | 45% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 14 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | n/a | today | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 15 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 11 | 20 | 55% (last 20) | Does not open (76%) | 51% | 4d ago | n/a |  |
| 16 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 49% | today | 89% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 17 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | 29d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 18 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 30d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 19 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 20 | 37 | 54% (since fix) | Does not open (80%) | 43% | today | 49% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 20 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 31 | 68% (since fix) | Does not open (76%) | 51% | today | 45% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 21 | [ ] | Cat Quest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (42%) | 45% | 4d ago | 90% |  |
| 22 | [ ] | Phasmophobia (STEAM) | 13 | 20 | 65% (last 20) | Does not open (66%) | 40% | 2d ago | 19% (drop) |  |
| 23 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 53% | 3d ago | 92% |  |
| 24 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 56% | 1d ago | 42% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 25 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (89%) | 40% | 4d ago | n/a | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 26 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 55% | today | 75% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 27 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 36% | today | 44% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 28 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | 48% | 1d ago | 82% |  |
| 29 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 47% | 1d ago | 50% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 30 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 53% | 3d ago | 59% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 31 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 53d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 32 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 12d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 33 | [ ] | Darksiders Warmastered Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 48% | 3d ago | 88% |  |
| 34 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 8d ago | n/a |  |
| 35 | [ ] | Sonic Adventure™ 2  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 38% | 1d ago | 29% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 36 | [ ] | Gorilla Tag (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 18% | today | 16% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 37 | [ ] | Poppy Playtime (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 59% | today | 60% |  |
| 38 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 19d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 39 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 2d ago | n/a |  |
| 40 | [ ] | Peggle Deluxe (STEAM) | 7 | 11 | 64% (since fix) | Does not open (90%) | 54% | 1d ago | 47% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 41 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (88%) | n/a | 10d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 42 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (77%) | 51% | 1d ago | 91% |  |
| 43 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 39% | today | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 44 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 54% | today | 67% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 45 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 37d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 46 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 6d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 47 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 51% | today | 47% |  |
| 48 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 26% | 1d ago | n/a |  |
| 49 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (56%) | n/a | 36d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 50 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 51% | 1d ago | 100% |  |
| 51 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | n/a | 2d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 52 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 46% | today | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 53 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 55% | 1d ago | 53% |  |
| 54 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (56%) | 53% | today | 75% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 55 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 22d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 56 | [ ] | Max Payne 3 (STEAM) | 8 | 13 | 62% (since fix) | Does not open (88%) | 56% | 2d ago | 85% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 57 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | n/a | 1d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 58 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 26d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 59 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 34d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 60 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 10d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 61 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (69%) | 40% | 4d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 62 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 50% | 1d ago | n/a |  |
| 63 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (75%) | n/a | 20d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 64 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 7d ago | n/a |  |
| 65 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 9% | today | 9% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 66 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 4d ago | n/a |  |
| 67 | [ ] | Fallout (GOG) | 12 | 20 | 60% (last 20) | Does not open (75%) | 23% | 3d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 68 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 32% | today | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 69 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 31d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 70 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 42d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 71 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 11d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 72 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (70%) | n/a | 5d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 73 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 22d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 74 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (72%) | n/a | 30d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 75 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | n/a | 16d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 76 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | n/a | 18d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 77 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | n/a | 7d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 78 | [ ] | Dead Space 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 27% | 1d ago | 23% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 79 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 37% | 7d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 80 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 59% | today | 67% |  |
| 81 | [ ] | STAR WARS Zero Company™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | n/a | 50d ago | n/a | [#107](https://github.com/GameNative/gamenative-compat/issues/107) |
| 82 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 31d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 83 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 51d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 84 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 4d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 85 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 37% | today | 46% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 86 | [ ] | Slow Roads (STEAM) | 10 | 20 | 50% (last 20) | Does not open (37%) | 17% | 1d ago | n/a |  |
| 87 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 53% | 2d ago | n/a |  |
| 88 | [ ] | Isle of Reveries (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | n/a | 5d ago | n/a | [#254](https://github.com/GameNative/gamenative-compat/issues/254) |
| 89 | [ ] | STAR WARS™ Episode I Racer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | n/a | 19d ago | n/a | [#122](https://github.com/GameNative/gamenative-compat/issues/122) |
| 90 | [ ] | PRAGMATA (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | n/a | 4d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 91 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 53% | 2d ago | 75% |  |
| 92 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 32% | today | n/a |  |
| 93 | [ ] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 10 | 20 | 50% (last 20) | Does not open (73%) | 53% | today | 74% |  |
| 94 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 39% | 1d ago | n/a |  |
| 95 | [ ] | Forza Horizon 6 (STEAM) | 19 | 20 | 95% (last 20) | No graphics (60%) | n/a | 19d ago | n/a | [#138](https://github.com/GameNative/gamenative-compat/issues/138) |
| 96 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 8d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 97 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (77%) | n/a | 7d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 98 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | n/a | 46d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 99 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 36d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 100 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 2d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 101 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 8d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 102 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 43d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 103 | [ ] | Romestead (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 57% | today | 61% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 104 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 1d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 105 | [ ] | Path of Exile 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 50% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 106 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 57% | 3d ago | n/a |  |
| 107 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (70%) | 57% | 2d ago | 78% |  |
| 108 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 28% | 4d ago | n/a |  |
| 109 | [ ] | Borderlands 2 RU (STEAM) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | 16d ago | n/a | [#217](https://github.com/GameNative/gamenative-compat/issues/217) |
| 110 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | n/a | 2d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 111 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 24d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 112 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | today | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 113 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 23d ago | n/a |  |
| 114 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 5d ago | n/a |  |
| 115 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (36%) | n/a | 25d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 116 | [ ] | Magicka (STEAM) | 17 | 20 | 85% (last 20) | No graphics (65%) | n/a | 59d ago | n/a | [#191](https://github.com/GameNative/gamenative-compat/issues/191) |
| 117 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | n/a | 3d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 118 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 38d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 119 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | n/a | 8d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 120 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 33% | 1d ago | n/a |  |
| 121 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 41% | 5d ago | 58% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 122 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 39% | today | 50% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 123 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (68%) | n/a | 3d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 124 | [ ] | Wolfenstein 3D (STEAM) | 16 | 20 | 80% (last 20) | Does not open (53%) | n/a | 26d ago | n/a | [#200](https://github.com/GameNative/gamenative-compat/issues/200) |
| 125 | [ ] | EVE Online (STEAM) | 16 | 20 | 80% (last 20) | No graphics (57%) | n/a | 5d ago | n/a | [#407](https://github.com/GameNative/gamenative-compat/issues/407) |
| 126 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | n/a | 22d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 127 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 45% | 1d ago | 36% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 128 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 53% | 5d ago | n/a |  |
| 129 | [ ] | Resident Evil 3: Raccoon City Demo  (STEAM) | 10 | 20 | 50% (last 20) | Does not open (93%) | 26% | 1d ago | n/a |  |
| 130 | [ ] | Gargoyles Remastered (AMAZON) | 15 | 20 | 75% (last 20) | Directx error (57%) | n/a | 3d ago | n/a |  |
| 131 | [ ] | SimCity 4 Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 23d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 132 | [ ] | Dorfromantik (GOG) | 15 | 20 | 75% (last 20) | Does not open (93%) | n/a | 1d ago | n/a | [#381](https://github.com/GameNative/gamenative-compat/issues/381) |
| 133 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 1d ago | n/a |  |
| 134 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 41% | 7d ago | n/a |  |
| 135 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 35d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 136 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 10d ago | n/a |  |
| 137 | [ ] | The Planet Crafter (STEAM) | 14 | 20 | 70% (last 20) | Graphics glitches (38%) | n/a | 6d ago | n/a | [#229](https://github.com/GameNative/gamenative-compat/issues/229) |
| 138 | [ ] | 3on3 FreeStyle: Rebound (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | n/a | 15d ago | n/a | [#410](https://github.com/GameNative/gamenative-compat/issues/410) |
| 139 | [ ] | PUBG: BATTLEGROUNDS (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | n/a | 13d ago | n/a |  |
| 140 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (71%) | n/a | 28d ago | n/a |  |
| 141 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 24% | 4d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 142 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 27% | 7d ago | n/a |  |
| 143 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 12 | 20 | 60% (last 20) | Does not open (54%) | 55% | 1d ago | n/a |  |
| 144 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 25% | 3d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 145 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 38% | 1d ago | 52% |  |
| 146 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (36%) | n/a | 14d ago | n/a |  |
| 147 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 11d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 148 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (100%) | n/a | 11d ago | n/a |  |
| 149 | [ ] | Sapphire Safari (GOG) | 13 | 20 | 65% (last 20) | Does not open (77%) | n/a | 13d ago | n/a | [#385](https://github.com/GameNative/gamenative-compat/issues/385) |
| 150 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (58%) | 53% | 9d ago | n/a |  |
| 151 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 41% | 3d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 152 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 47% | 33d ago | n/a |  |
| 153 | [ ] | Dying Light (EPIC) | 10 | 20 | 50% (last 20) | Does not open (77%) | 50% | 10d ago | 100% |  |
| 154 | [ ] | Arcade Paradise (EPIC) | 13 | 20 | 65% (last 20) | Does not open (63%) | n/a | 19d ago | n/a |  |
| 155 | [ ] | Audiosurf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 8% | 3d ago | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 156 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | n/a | today | n/a |  |
| 157 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 3d ago | n/a |  |
| 158 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (56%) | n/a | 10d ago | n/a |  |
| 159 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 14d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 160 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 57% | 3d ago | n/a |  |
| 161 | [ ] | Wizardry: Proving Grounds of the Mad Overlord (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (64%) | n/a | 4d ago | n/a |  |
| 162 | [ ] | Human Resource Machine (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | n/a | 10d ago | n/a |  |
| 163 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | n/a | 1d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 164 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | n/a | 1d ago | n/a |  |
| 165 | [ ] | DAEMON X MACHINA (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 32% | 7d ago | n/a |  |
| 166 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 52% | 8d ago | 31% (drop) |  |
| 167 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 45% | 4d ago | n/a |  |
| 168 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (55%) | 35% | 1d ago | n/a |  |
| 169 | [ ] | Turnip Boy Robs a Bank (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 46% | today | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 170 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 15d ago | n/a |  |
| 171 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 17d ago | n/a |  |
| 172 | [ ] | Another World: 20th Anniversary Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | n/a | 21d ago | n/a |  |
| 173 | [ ] | Cities: Skylines (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | n/a | 21d ago | n/a | [#233](https://github.com/GameNative/gamenative-compat/issues/233) |
| 174 | [ ] | Sandustry (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | n/a | 7d ago | n/a | [#113](https://github.com/GameNative/gamenative-compat/issues/113) |
| 175 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 39% | 8d ago | n/a |  |
| 176 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | n/a | 12d ago | n/a |  |
| 177 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 50% | 4d ago | n/a |  |

## Fix shipped, waiting for ratings (18)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 2 | 2 | 1d ago |  |
| 2 | VRChat (STEAM) | 2026-12-01 | 4 | 4 | 1d ago | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 3 | Far Cry® 3 (STEAM) | n/a | 5 | 5 | today | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 4 | Trackmania (STEAM) | n/a | 6 | 1 | today | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 16d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 4d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 3d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 7 | 7 | 1d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 1d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 16d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 11 | Rayman Legends (STEAM) | n/a | 1 | 1 | today | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 12 | Grand Theft Auto III - The Definitive Edition (STEAM) | 2026-11-04 | 4 | 4 | 3d ago | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 13 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 6d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 14 | XCOM: Enemy Unknown (STEAM) | n/a | 2 | 1 | 5d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 15 | BattleBit Remastered (STEAM) | 2026-12-01 | 0 | 0 | 34d ago | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 16 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 6 | 5 | 1d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 17 | DayZ (STEAM) | 2026-12-01 | 0 | 0 | 5d ago | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 18 | Assassin's Creed Odyssey (STEAM) | n/a | 7 | 4 | 2d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (276)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | ELDEN RING (STEAM) | 11 | 11 | 100% (since fix) | Does not open (85%) | 62% | today | 62% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 95 | 112 | 85% (14d) | Does not open (60%) | 95% | today | 94% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 64 | 81 | 79% (14d) | Does not open (55%) | 84% | today | 87% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 8 | 11 | 73% (since fix) | Does not open (50%) | 92% | today | 89% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 127 | 170 | 75% (since fix) | Does not open (87%) | 80% | today | 84% |  |
| 6 | [ ] | Portal (STEAM) | 55 | 90 | 61% (14d) | Graphics glitches (35%) | 90% | today | 93% |  |
| 7 | [ ] | Half-Life (STEAM) | 37 | 68 | 54% (14d) | Does not open (59%) | 67% | today | 65% |  |
| 8 | [ ] | Fallout 3 - Game of the Year Edition (STEAM) | 35 | 62 | 56% (14d) | Does not open (63%) | 66% | today | 71% |  |
| 9 | [ ] | MONSTER HUNTER RISE (STEAM) | 32 | 58 | 55% (14d) | Does not open (83%) | 63% | today | 65% |  |
| 10 | [ ] | Valheim (STEAM) | 58 | 110 | 53% (since fix) | No graphics (55%) | 82% | 1d ago | 83% |  |
| 11 | [ ] | ROB RUN (STEAM) | 25 | 37 | 68% (14d) | Does not open (84%) | 72% | 1d ago | 73% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 12 | [ ] | PEAK (STEAM) | 23 | 34 | 68% (14d) | Does not open (63%) | 78% | today | 84% |  |
| 13 | [ ] | Grand Theft Auto V (EPIC) | 22 | 23 | 96% (14d) | Does not open (87%) | 81% | 1d ago | 85% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 14 | [ ] | Euro Truck Simulator 2 (STEAM) | 21 | 35 | 60% (14d) | Does not open (67%) | 66% | 1d ago | 68% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 15 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 21 | 22 | 95% (14d) | Does not open (66%) | 94% | 1d ago | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 16 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 18 | 21 | 86% (14d) | Does not open (85%) | 70% | today | 84% |  |
| 17 | [ ] | Red Dead Redemption 2 (STEAM) | 37 | 60 | 62% (since fix) | Does not open (94%) | 89% | today | 87% |  |
| 18 | [ ] | Assassin's Creed (STEAM) | 17 | 28 | 61% (14d) | Controller issues (72%) | 83% | today | 91% |  |
| 19 | [ ] | RimWorld (STEAM) | 17 | 29 | 59% (14d) | Does not open (48%) | 83% | 1d ago | 89% |  |
| 20 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (14d) | Does not open (67%) | 73% | today | 53% (drop) |  |
| 21 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (40%) | 89% | today | 89% |  |
| 22 | [ ] | Palworld (STEAM) | 16 | 31 | 52% (14d) | Does not open (70%) | 85% | today | 85% |  |
| 23 | [ ] | Assetto Corsa (STEAM) | 15 | 27 | 56% (14d) | Controller issues (44%) | 82% | today | 82% |  |
| 24 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (14d) | Does not open (64%) | 69% | today | 62% |  |
| 25 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 24 | 58% (14d) | Controller issues (96%) | 90% | today | 92% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 26 | [ ] | BeamNG.drive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 64% | 1d ago | 66% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 27 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 43 | 63% (since fix) | Does not open (77%) | 84% | today | 89% |  |
| 28 | [ ] | Noita (STEAM) | 13 | 22 | 59% (14d) | Does not open (56%) | 75% | 1d ago | 86% |  |
| 29 | [ ] | Probably Stolen (STEAM) | 13 | 24 | 54% (14d) | Does not open (60%) | 84% | 1d ago | 88% |  |
| 30 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 13 | 21 | 62% (14d) | Does not open (61%) | 82% | today | 78% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 31 | [ ] | Tales of ARISE (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (67%) | 89% | 2d ago | 95% |  |
| 32 | [ ] | Dressmaker (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 71% | 2d ago | 74% |  |
| 33 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 5d ago | 100% |  |
| 34 | [ ] | Pathogenic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 60% | today | 55% |  |
| 35 | [ ] | Sid Meier's Civilization VI (STEAM) | 12 | 24 | 50% (14d) | Does not open (59%) | 82% | 1d ago | 93% |  |
| 36 | [ ] | WendyQuest (STEAM) | 12 | 21 | 57% (14d) | Does not open (79%) | 81% | today | 58% (drop) |  |
| 37 | [ ] | Grand Theft Auto: Vice City (STEAM) | 12 | 20 | 60% (14d) | Graphics glitches (35%) | 88% | today | 97% |  |
| 38 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (70%) | 74% | 2d ago | 78% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 39 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 89% | 1d ago | 94% |  |
| 40 | [ ] | Quake (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 66% | 2d ago | 67% |  |
| 41 | [ ] | Resident Evil 4 (2005) (STEAM) | 11 | 21 | 52% (14d) | Does not open (73%) | 75% | today | 92% |  |
| 42 | [ ] | Selaco (STEAM) | 11 | 20 | 55% (14d) | Does not open (89%) | 71% | today | 87% |  |
| 43 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 68% | 2d ago | 71% |  |
| 44 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (91%) | 98% | 1d ago | 100% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 45 | [ ] | Moonstone Island (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (64%) | 75% | 2d ago | 65% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 46 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (38%) | 70% | today | 67% |  |
| 47 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 12 | 20 | 60% (last 20) | Does not open (74%) | 87% | 2d ago | 86% |  |
| 48 | [ ] | Deep Rock Galactic (STEAM) | 10 | 20 | 50% (14d) | Does not open (77%) | 92% | 1d ago | 93% |  |
| 49 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (42%) | 87% | 2d ago | 82% |  |
| 50 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 73% | today | 74% |  |
| 51 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 15 | 20 | 75% (last 20) | Does not open (77%) | 78% | 2d ago | 92% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 52 | [ ] | Team Fortress 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 79% | 1d ago | 85% |  |
| 53 | [ ] | Mortal Kombat X (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 89% | today | 88% |  |
| 54 | [ ] | The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 76% | 1d ago | 75% |  |
| 55 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 61% | today | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 56 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 85% | today | 94% |  |
| 57 | [ ] | Stardew Valley (GOG) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 81% | today | 70% |  |
| 58 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 84% | 1d ago | 87% |  |
| 59 | [ ] | FINAL FANTASY (STEAM) | 16 | 20 | 80% (last 20) | Does not open (90%) | 76% | today | 83% |  |
| 60 | [ ] | Library Of Ruina (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 89% | 2d ago | 86% |  |
| 61 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (60%) | 89% | 6d ago | 81% |  |
| 62 | [ ] | Fallout: New Vegas PCR (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 75% | 1d ago | 95% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 63 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 16 | 30 | 53% (since fix) | Does not open (85%) | 62% | today | 76% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 64 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (54%) | 98% | 5d ago | 95% |  |
| 65 | [ ] | Devil May Cry 5 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 79% | today | 75% |  |
| 66 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 73% | 1d ago | 62% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 67 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 66% | 2d ago | 47% |  |
| 68 | [ ] | DOOM (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 90% | 3d ago | 94% |  |
| 69 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 77% | 8d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 70 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (43%) | 87% | today | 100% |  |
| 71 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 62% | 4d ago | 56% |  |
| 72 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 86% | 2d ago | 92% |  |
| 73 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (71%) | 91% | 3d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 74 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 80% | 2d ago | 78% |  |
| 75 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 67% | 4d ago | n/a |  |
| 76 | [ ] | Deadlock (STEAM) | 12 | 20 | 60% (last 20) | Does not open (49%) | 82% | today | 79% |  |
| 77 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 60% | today | 62% |  |
| 78 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 83% | 2d ago | 100% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 79 | [ ] | Guild Wars 2® (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 85% | today | 83% |  |
| 80 | [ ] | Resident Evil 7 Biohazard (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 64% | 2d ago | 79% |  |
| 81 | [ ] | Palia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 68% | today | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 82 | [ ] | Asterigos: Curse of the Stars (STEAM) | 15 | 20 | 75% (last 20) | Graphics glitches (73%) | 92% | 2d ago | n/a |  |
| 83 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 90% | 16d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 84 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 82% | 3d ago | 82% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 85 | [ ] | Stellar Blade™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | 88% | today | 98% |  |
| 86 | [ ] | Chained Echoes (GOG) | 14 | 20 | 70% (last 20) | Does not open (60%) | 67% | 4d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 87 | [ ] | TBH: Task Bar Hero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 78% | 2d ago | 78% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 88 | [ ] | PAC-MAN Championship Edition DX+ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 76% | today | 81% |  |
| 89 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 87% | 3d ago | 78% |  |
| 90 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 62% | 2d ago | 57% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 91 | [ ] | eFootball™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 63% | today | 56% |  |
| 92 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 65% | 4d ago | 60% |  |
| 93 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 87% | 5d ago | 85% |  |
| 94 | [ ] | Assassin's Creed II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 61% | 16d ago | 44% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 95 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (70%) | 82% | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 96 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 86% | 3d ago | n/a |  |
| 97 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 70% | today | 81% |  |
| 98 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 63% | today | 80% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 99 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 78% | 3d ago | 82% |  |
| 100 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 67% | 5d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 101 | [ ] | Dota 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 73% | 8d ago | 81% |  |
| 102 | [ ] | Gambonanza (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 92% | 1d ago | 100% |  |
| 103 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 83% | 7d ago | n/a |  |
| 104 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (94%) | 97% | 2d ago | 100% |  |
| 105 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 93% | 10d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 106 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 71% | today | 68% |  |
| 107 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 77% | today | 92% |  |
| 108 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 70% | 3d ago | 87% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 109 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (47%) | 93% | today | 93% |  |
| 110 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (43%) | 84% | 9d ago | n/a |  |
| 111 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 85% | today | 82% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 112 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (74%) | 85% | 3d ago | 82% |  |
| 113 | [ ] | Titanfall® 2 (STEAM) | 9 | 17 | 53% (since fix) | Does not open (89%) | 68% | today | 80% |  |
| 114 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 85% | 2d ago | 87% |  |
| 115 | [ ] | Dead by Daylight (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 70% | today | 50% (drop) | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 116 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 68% | today | 62% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 117 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | No graphics (50%) | 92% | 2d ago | n/a |  |
| 118 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 75% | 3d ago | n/a |  |
| 119 | [ ] | Max Payne (STEAM) | 13 | 20 | 65% (last 20) | No graphics (42%) | 73% | 4d ago | 58% |  |
| 120 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 82% | 9d ago | 81% |  |
| 121 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 83% | 13d ago | n/a |  |
| 122 | [ ] | Resident Evil Village (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 89% | 7d ago | 89% |  |
| 123 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 79% | today | n/a |  |
| 124 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 83% | today | 93% |  |
| 125 | [ ] | Tails of Iron (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 95% | 1d ago | 100% |  |
| 126 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 10 | 20 | 50% (last 20) | Does not open (69%) | 62% | 3d ago | n/a |  |
| 127 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (88%) | 62% | 1d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 128 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (53%) | 85% | today | 89% |  |
| 129 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 78% | today | 84% |  |
| 130 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 70% | 1d ago | 80% |  |
| 131 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 65% | 6d ago | 75% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 132 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 77% | 19d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 133 | [ ] | Call of Juarez Gunslinger (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 66% | today | 69% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 134 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 69% | 5d ago | 71% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 135 | [ ] | CHRONO CROSS: THE RADICAL DREAMERS EDITION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 96% | 3d ago | n/a |  |
| 136 | [ ] | Minecraft Dungeons (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 68% | 5d ago | 50% |  |
| 137 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 86% | 4d ago | 78% |  |
| 138 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 72% | today | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 139 | [ ] | Watch_Dogs 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (97%) | 67% | 4d ago | 86% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 140 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (72%) | 88% | 3d ago | n/a |  |
| 141 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 78% | today | 79% |  |
| 142 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 80% | 2d ago | 88% |  |
| 143 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 82% | 2d ago | n/a |  |
| 144 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 88% | 2d ago | 92% |  |
| 145 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 65% | 1d ago | 88% |  |
| 146 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 97% | 3d ago | 93% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 147 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | 92% | 2d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 148 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 91% | today | 92% |  |
| 149 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (65%) | 64% | 3d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 150 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 91% | 8d ago | n/a |  |
| 151 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 67% | today | n/a |  |
| 152 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 65% | 6d ago | n/a |  |
| 153 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 78% | 2d ago | 81% |  |
| 154 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 76% | 11d ago | 79% |  |
| 155 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (41%) | 85% | 7d ago | 88% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 156 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 97% | 1d ago | n/a |  |
| 157 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 92% | 20d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 158 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 9d ago | n/a |  |
| 159 | [ ] | Sonic Generations (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 62% | today | 78% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 160 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 70% | 4d ago | n/a |  |
| 161 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 83% | 4d ago | 80% |  |
| 162 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 97% | today | n/a |  |
| 163 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 68% | 3d ago | n/a |  |
| 164 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 91% | today | 91% |  |
| 165 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 67% | 4d ago | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 166 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 79% | 13d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 167 | [ ] | Aggelos (STEAM) | 16 | 20 | 80% (last 20) | No graphics (71%) | 85% | 3d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 168 | [ ] | Metro: Last Light Complete Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 71% | 3d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 169 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 65% | 2d ago | n/a |  |
| 170 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 69% | 12d ago | 64% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 171 | [ ] | Tower and Sword of Succubus (STEAM) | 13 | 20 | 65% (last 20) | No graphics (88%) | 82% | 4d ago | n/a |  |
| 172 | [ ] | DRAPLINE (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 100% | 5d ago | n/a |  |
| 173 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 62% | 7d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 174 | [ ] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 71% | 21d ago | n/a | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 175 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (75%) | 69% | 4d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 176 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 85% | 3d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 177 | [ ] | Escape from Duckov (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 94% | 1d ago | 92% |  |
| 178 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 70% | 1d ago | 78% |  |
| 179 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 80% | 2d ago | n/a |  |
| 180 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 65% | 1d ago | n/a |  |
| 181 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 86% | 10d ago | 91% |  |
| 182 | [ ] | Party Animals (STEAM) | 15 | 20 | 75% (last 20) | Does not open (55%) | 73% | 1d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 183 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (56%) | 90% | today | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 184 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (57%) | 85% | 1d ago | 80% |  |
| 185 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 81% | 7d ago | n/a |  |
| 186 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 95% | 3d ago | 100% |  |
| 187 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 62% | today | 65% |  |
| 188 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 61% | 7d ago | 50% |  |
| 189 | [ ] | Russian Fishing 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 65% | 7d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 190 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (59%) | 91% | today | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 191 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 77% | 6d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 192 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 67% | 1d ago | 72% |  |
| 193 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (52%) | 81% | 5d ago | 93% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 194 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 95% | today | n/a |  |
| 195 | [ ] | Warframe (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 83% | 4d ago | 90% |  |
| 196 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 13d ago | n/a |  |
| 197 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 76% | today | 88% |  |
| 198 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 65% | 1d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 199 | [ ] | Asphalt Legends  (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 61% | 12d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 200 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 73% | 27d ago | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 201 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (62%) | 67% | 3d ago | n/a | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 202 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 73% | today | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 203 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 81% | 6d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 204 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 75% | 10d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 205 | [ ] | Jade Empire: Special Edition (GOG) | 15 | 20 | 75% (last 20) | Graphics glitches (50%) | 90% | today | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 206 | [ ] | Subnautica 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (47%) | 94% | 8d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 207 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 76% | 7d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 208 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 80% | 6d ago | n/a |  |
| 209 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 83% | 4d ago | 64% |  |
| 210 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 11 | 20 | 55% (last 20) | No graphics (77%) | 97% | 3d ago | 92% |  |
| 211 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (63%) | 85% | 10d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 212 | [ ] | DOOM 3: BFG Edition (GOG) | 14 | 20 | 70% (last 20) | No graphics (53%) | 100% | 1d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 213 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 91% | 6d ago | n/a |  |
| 214 | [ ] | Secrets of Grindea (STEAM) | 12 | 20 | 60% (last 20) | Does not open (62%) | 77% | 2d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 215 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 64% | 1d ago | 81% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 216 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 82% | 7d ago | n/a |  |
| 217 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 82% | 9d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 218 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 7d ago | n/a |  |
| 219 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 86% | 1d ago | 100% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 220 | [ ] | Turbo Overkill (STEAM) | 12 | 20 | 60% (last 20) | No graphics (91%) | 100% | 2d ago | n/a |  |
| 221 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 61% | 13d ago | n/a |  |
| 222 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 85% | 4d ago | 83% |  |
| 223 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 91% | today | n/a |  |
| 224 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 60% | 6d ago | n/a |  |
| 225 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 84% | 15d ago | 55% (drop) |  |
| 226 | [x] 2026-10-18 | Diablo® IV (STEAM) | 7 | 13 | 54% (since fix) | Does not open (61%) | 85% | 1d ago | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 227 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (64%) | 67% | 4d ago | n/a |  |
| 228 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 90% | 6d ago | 90% | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 229 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 82% | 3d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 230 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 62% | 4d ago | n/a |  |
| 231 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 7d ago | n/a |  |
| 232 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 75% | 10d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 233 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 100% | 9d ago | n/a |  |
| 234 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | 100% | 7d ago | n/a |  |
| 235 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 87% | 21d ago | n/a |  |
| 236 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 64% | 7d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 237 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 63% | 8d ago | n/a |  |
| 238 | [ ] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 94% | 1d ago | n/a |  |
| 239 | [ ] | Divinum (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 77% | 3d ago | n/a |  |
| 240 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 89% | 4d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 241 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 93% | 25d ago | n/a |  |
| 242 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (50%) | 81% | 2d ago | n/a |  |
| 243 | [ ] | GOD EATER RESURRECTION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 85% | today | n/a |  |
| 244 | [ ] | Nex Machina (STEAM) | 11 | 20 | 55% (last 20) | No graphics (50%) | 93% | today | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 245 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 100% | 3d ago | n/a |  |
| 246 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 79% | 3d ago | n/a |  |
| 247 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (91%) | 72% | 12d ago | n/a |  |
| 248 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 75% | today | n/a |  |
| 249 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 60% | 3d ago | n/a |  |
| 250 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 72% | 7d ago | n/a |  |
| 251 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 71% | 10d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 252 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 81% | 3d ago | n/a |  |
| 253 | [ ] | Forgive Me Father (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 79% | 5d ago | n/a |  |
| 254 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 71% | 4d ago | n/a |  |
| 255 | [ ] | Warhammer 40,000: Boltgun (GOG) | 12 | 20 | 60% (last 20) | Does not open (60%) | 100% | 20d ago | n/a |  |
| 256 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 79% | 5d ago | n/a |  |
| 257 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 89% | 2d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 258 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 80% | today | n/a |  |
| 259 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 69% | 2d ago | 70% |  |
| 260 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 84% | 4d ago | 82% |  |
| 261 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (57%) | 75% | 1d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 262 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 73% | 13d ago | n/a |  |
| 263 | [ ] | SILENT HILL 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 96% | 5d ago | 92% |  |
| 264 | [ ] | War of Dots (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 82% | 10d ago | n/a | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 265 | [ ] | Capcom Fighting Collection (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 90% | today | 90% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 266 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 71% | 3d ago | 80% |  |
| 267 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 61% | 12d ago | n/a |  |
| 268 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 90% | today | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 269 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (77%) | 100% | today | n/a |  |
| 270 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 80% | 3d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 271 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 65% | 3d ago | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 272 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 89% | 5d ago | n/a |  |
| 273 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 81% | 2d ago | 87% |  |
| 274 | [ ] | Assetto Corsa Competizione (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 80% | 10d ago | 80% |  |
| 275 | [ ] | Portal: Revolution (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 100% | 2d ago | n/a |  |
| 276 | [ ] | Command & Conquer™ Red Alert™ 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 82% | today | n/a | [#327](https://github.com/GameNative/gamenative-compat/issues/327) |

## Recently recovered (352)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Grim Dawn (STEAM) | 371 | 2026-11-08 | 465 | 79% |  |
| 2 | [x] | Half-Life (STEAM) | 349 | 2026-11-09 | 604 | 67% |  |
| 3 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 268 | 2026-11-14 | 441 | 79% |  |
| 4 | [x] | MONSTER HUNTER RISE (STEAM) | 234 | 2026-11-17 | 525 | 63% |  |
| 5 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 212 | 2026-11-09 | 372 | 66% |  |
| 6 | [x] | Alan Wake (STEAM) | 199 | 2026-11-14 | 236 | 90% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 7 | [x] | Geometry Dash (STEAM) | 170 | 2026-11-11 | 472 | 69% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 8 | [x] | BeamNG.drive (STEAM) | 161 | 2026-11-09 | 205 | 64% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 9 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 147 | 2026-11-09 | 191 | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 10 | [x] | Minecraft Dungeons II (STEAM) | 134 | 2026-11-09 | 154 | 62% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 11 | [x] | Team Fortress 2 (STEAM) | 129 | 2026-11-09 | 222 | 79% |  |
| 12 | [x] | Castlevania Advance Collection (STEAM) | 129 | 2026-11-09 | 208 | 90% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 13 | [x] | Sid Meier's Civilization V (STEAM) | 125 | 2026-11-10 | 146 | 68% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 14 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 122 | 2026-11-29 | 187 | 71% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 15 | [x] | BioShock (STEAM) | 121 | 2026-11-09 | 261 | 71% |  |
| 16 | [x] | Hogwarts Legacy (STEAM) | 121 | 2026-12-03 | 186 | 31% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 17 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 83% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 18 | [x] | Call of Duty: Black Ops (STEAM) | 117 | 2026-11-13 | 143 | 23% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 19 | [x] | Euro Truck Simulator 2 (STEAM) | 109 | 2026-11-23 | 195 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 20 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 102 | 2026-12-03 | 137 | 62% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 21 | [x] | Cave Story+ (STEAM) | 92 | 2026-11-09 | 100 | 82% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 22 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 85 | 2026-11-09 | 130 | 85% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 23 | [x] | Mirror's Edge (STEAM) | 84 | 2026-11-09 | 155 | 67% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 24 | [x] | Assassin's Creed II (STEAM) | 83 | 2026-11-10 | 87 | 61% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 25 | [x] | Fallout: New Vegas PCR (STEAM) | 79 | 2026-11-20 | 109 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 26 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 127 | 74% |  |
| 27 | [x] | The Witcher: Enhanced Edition (STEAM) | 78 | 2026-11-09 | 103 | 69% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 28 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 78 | 2026-11-23 | 98 | 78% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 29 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 77 | 2026-11-15 | 121 | 90% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 30 | [x] | Moonstone Island (STEAM) | 76 | 2026-11-09 | 104 | 75% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 31 | [x] | Transistor (STEAM) | 76 | 2026-12-03 | 84 | 44% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 32 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 79 | 79% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 33 | [x] | Horizon Chase Turbo (EPIC) | 75 | 2026-12-03 | 223 | 61% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 34 | [x] | DOOM 3: BFG Edition (STEAM) | 75 | 2026-11-09 | 117 | 73% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 35 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 72 | 2026-11-09 | 116 | 71% |  |
| 36 | [x] | Order of the Sinking Star (STEAM) | 72 | 2026-11-09 | 112 | 56% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 37 | [x] | POSTAL 2 (STEAM) | 69 | 2026-12-03 | 125 | 60% |  |
| 38 | [x] | Grand Theft Auto V (EPIC) | 69 | 2026-11-09 | 74 | 81% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 39 | [x] | Necesse (STEAM) | 68 | 2026-11-22 | 79 | 71% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 40 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 83 | 85% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 41 | [x] | Brawlhalla (STEAM) | 64 | 2026-11-09 | 127 | 67% |  |
| 42 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 64 | 2026-11-09 | 80 | 98% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 43 | [x] | American Truck Simulator (STEAM) | 63 | 2026-11-09 | 103 | 69% |  |
| 44 | [x] | Spyro™ Reignited Trilogy (STEAM) | 61 | 2026-11-09 | 109 | 86% |  |
| 45 | [x] | Stardew Valley (GOG) | 61 | 2026-11-11 | 108 | 81% |  |
| 46 | [x] | Dota 2 (STEAM) | 60 | 2026-11-09 | 91 | 73% |  |
| 47 | [x] | GRID (STEAM) | 60 | 2026-11-21 | 77 | 45% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 48 | [x] | Psychonauts (STEAM) | 59 | 2026-11-09 | 124 | 93% |  |
| 49 | [x] | Borderlands 3 (STEAM) | 59 | 2026-11-09 | 94 | 92% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 50 | [x] | Mini Motorways (STEAM) | 59 | 2026-11-09 | 94 | 63% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 51 | [x] | Quake (STEAM) | 58 | 2026-11-09 | 176 | 66% |  |
| 52 | [x] | Age of Empires II: Definitive Edition (STEAM) | 58 | 2026-11-10 | 81 | 63% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 53 | [x] | ROB RUN (STEAM) | 56 | 2026-11-17 | 79 | 72% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 54 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 55 | 2026-11-09 | 92 | 57% |  |
| 55 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 55 | 2026-11-25 | 67 | 85% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 56 | [x] | Disgaea 5 Complete (STEAM) | 55 | 2026-11-09 | 63 | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 57 | [x] | Ballionaire (STEAM) | 54 | 2026-11-09 | 102 | 82% |  |
| 58 | [x] | Fable - The Lost Chapters (STEAM) | 54 | 2026-11-09 | 89 | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 59 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 54 | 2026-11-29 | 75 | 63% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 60 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 53 | 2026-11-09 | 93 | 95% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 61 | [x] | Need for Speed: Hot Pursuit (STEAM) | 52 | 2026-11-09 | 87 | 67% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 62 | [x] | Call of Duty: World at War (STEAM) | 52 | 2026-11-09 | 72 | 69% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 63 | [x] | Vital Shell (STEAM) | 51 | 2026-11-09 | 103 | 90% |  |
| 64 | [x] | eFootball™ (STEAM) | 51 | 2026-12-03 | 79 | 63% |  |
| 65 | [x] | FINAL FANTASY XIII (STEAM) | 50 | 2026-11-22 | 400 | 65% |  |
| 66 | [x] | MIO: Memories in Orbit (STEAM) | 50 | 2026-11-09 | 104 | 95% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 67 | [x] | Caravan SandWitch (EPIC) | 48 | 2026-11-09 | 99 | 66% |  |
| 68 | [x] | STEINS;GATE (STEAM) | 48 | 2026-11-09 | 81 | 80% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 69 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 77% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 70 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 72 | 75% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 71 | [x] | Moonlighter (EPIC) | 46 | 2026-11-09 | 50 | 91% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 72 | [x] | Firewatch (STEAM) | 44 | 2026-11-10 | 101 | 97% |  |
| 73 | [x] | Oxygen Not Included (STEAM) | 44 | 2026-11-11 | 70 | 70% |  |
| 74 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 52 | 67% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 75 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 43 | 2026-11-09 | 60 | 77% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 76 | [x] | HELLDIVERS™ (STEAM) | 43 | 2026-11-30 | 56 | 61% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 77 | [x] | METAL SLUG 3 (STEAM) | 43 | 2026-11-24 | 56 | 65% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 78 | [x] | Okami HD (STEAM) | 42 | 2026-11-09 | 79 | 96% |  |
| 79 | [x] | Sol Cesto (EPIC) | 42 | 2026-11-09 | 42 | 82% | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 80 | [x] | Borderlands GOTY (STEAM) | 41 | 2026-12-01 | 51 | 62% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 81 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 40 | 2026-11-09 | 69 | 87% |  |
| 82 | [x] | Starbound (STEAM) | 40 | 2026-11-09 | 68 | 94% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 83 | [x] | TBH: Task Bar Hero (STEAM) | 40 | 2026-11-09 | 66 | 78% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 84 | [x] | Sovereign Tower (STEAM) | 39 | 2026-11-09 | 88 | 79% |  |
| 85 | [x] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 39 | 2026-11-29 | 76 | 19% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 86 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 39 | 2026-11-09 | 60 | 93% |  |
| 87 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 38 | 2026-11-09 | 76 | 79% |  |
| 88 | [x] | Gunfire Reborn (STEAM) | 38 | 2026-11-09 | 44 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 89 | [x] | Owlboy (STEAM) | 37 | 2026-12-03 | 77 | 55% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 90 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 36 | 2026-11-17 | 61 | 81% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 91 | [x] | VALORANT (EPIC) | 36 | 2026-12-03 | 53 | 62% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 92 | [x] | Metro 2033 (STEAM) | 35 | 2026-11-29 | 52 | 55% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 93 | [x] | Darksiders (STEAM) | 35 | 2026-11-09 | 48 | 75% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 94 | [x] | Call of Juarez Gunslinger (STEAM) | 35 | 2026-11-09 | 47 | 66% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 95 | [x] | L.A. Noire (STEAM) | 35 | 2026-11-24 | 46 | 67% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 96 | [x] | Sonic Generations (STEAM) | 35 | 2026-12-03 | 43 | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 97 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 35 | 2026-11-09 | 41 | 93% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 98 | [x] | Borderlands: The Pre-Sequel (STEAM) | 34 | 2026-11-09 | 75 | 72% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 99 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 34 | 2026-11-09 | 66 | 82% |  |
| 100 | [x] | Sonic Lost World (STEAM) | 34 | 2026-11-09 | 56 | 88% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 101 | [x] | Russian Fishing 4 (STEAM) | 34 | 2026-12-01 | 40 | 65% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 102 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 34 | 2026-11-19 | 36 | 77% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 103 | [x] | Digimon World: Next Order (STEAM) | 33 | 2026-11-09 | 71 | 91% |  |
| 104 | [x] | Amnesia: The Dark Descent (STEAM) | 33 | 2026-11-09 | 70 | 89% |  |
| 105 | [x] | SurrounDead (STEAM) | 33 | 2026-11-09 | 61 | 85% |  |
| 106 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 33 | 2026-11-09 | 60 | 57% |  |
| 107 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 33 | 2026-11-09 | 58 | 97% |  |
| 108 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 33 | 2026-11-09 | 57 | 68% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 109 | [x] | Overwatch® (STEAM) | 33 | 2026-11-10 | 38 | 85% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 110 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 32 | 2026-12-03 | 69 | 61% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 111 | [x] | COCOON (STEAM) | 32 | 2026-11-09 | 61 | 83% |  |
| 112 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 59 | 88% |  |
| 113 | [x] | Age of Empires II (2013) (STEAM) | 32 | 2026-11-09 | 56 | 83% |  |
| 114 | [x] | Street Fighter™ 6 (STEAM) | 32 | 2026-11-09 | 50 | 76% |  |
| 115 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 32 | 2026-11-09 | 38 | 91% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 116 | [x] | Being a DIK (STEAM) | 31 | 2026-11-09 | 73 | 71% |  |
| 117 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 71 | 89% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 118 | [x] | Hearts of Iron IV (STEAM) | 31 | 2026-11-09 | 70 | 80% |  |
| 119 | [x] | Breathedge (STEAM) | 31 | 2026-11-23 | 45 | 73% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 120 | [x] | Dead by Daylight (STEAM) | 31 | 2026-11-09 | 37 | 70% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 121 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 30 | 2026-11-09 | 56 | 81% |  |
| 122 | [x] | Yume Nikki (STEAM) | 30 | 2026-11-20 | 55 | 62% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 123 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 30 | 2026-11-09 | 51 | 78% |  |
| 124 | [x] | Aggelos (STEAM) | 30 | 2026-11-09 | 46 | 85% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 125 | [x] | SnowRunner (STEAM) | 30 | 2026-11-09 | 41 | 86% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 126 | [x] | CrossCode (GOG) | 30 | 2026-11-09 | 37 | 69% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 127 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 29 | 2026-11-09 | 73 | 76% |  |
| 128 | [x] | Sonic Origins (STEAM) | 29 | 2026-11-09 | 54 | 78% |  |
| 129 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 29 | 2026-11-09 | 52 | 84% |  |
| 130 | [x] | Max Payne (STEAM) | 29 | 2026-11-09 | 49 | 73% |  |
| 131 | [x] | Plague Inc: Evolved (STEAM) | 29 | 2026-11-16 | 46 | 69% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 132 | [x] | Yakuza: Like a Dragon (STEAM) | 29 | 2026-11-09 | 40 | 70% |  |
| 133 | [x] | Metro: Last Light Complete Edition (STEAM) | 29 | 2026-11-10 | 36 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 134 | [x] | Supermarket Together (STEAM) | 29 | 2026-11-18 | 36 | 70% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 135 | [x] | Tomb Raider: Anniversary (STEAM) | 28 | 2026-11-09 | 56 | 64% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 136 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 54 | 80% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 137 | [x] | Prince of Persia: The Sands of Time (STEAM) | 28 | 2026-11-09 | 49 | 85% |  |
| 138 | [x] | Need for Speed™ Rivals (STEAM) | 28 | 2026-11-10 | 48 | 61% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 139 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 28 | 2026-11-09 | 47 | 69% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 140 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 63 | 65% |  |
| 141 | [x] | Resident Evil Revelations 2 (STEAM) | 27 | 2026-11-09 | 56 | 91% |  |
| 142 | [x] | Heavy Rain (STEAM) | 27 | 2026-11-09 | 48 | 88% |  |
| 143 | [x] | Secrets of Grindea (STEAM) | 27 | 2026-11-09 | 45 | 77% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 144 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 37 | 68% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 145 | [x] | Monster Hunter Wilds (STEAM) | 27 | 2026-11-09 | 28 | 92% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 146 | [x] | FINAL FANTASY VII (2013) (STEAM) | 26 | 2026-11-09 | 43 | 60% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 147 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 26 | 2026-11-09 | 42 | 80% |  |
| 148 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 36 | 91% |  |
| 149 | [x] | Red Dead Redemption (STEAM) | 26 | 2026-11-09 | 27 | 49% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 150 | [x] | Ace Attorney Investigations Collection (STEAM) | 25 | 2026-11-09 | 52 | 89% |  |
| 151 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 49 | 74% |  |
| 152 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 89% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 153 | [x] | Resident Evil Village (STEAM) | 25 | 2026-11-09 | 45 | 89% |  |
| 154 | [x] | Hero Siege (STEAM) | 25 | 2026-11-09 | 44 | 87% |  |
| 155 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 25 | 2026-11-09 | 44 | 85% |  |
| 156 | [x] | Dead Rising 2 (STEAM) | 25 | 2026-11-09 | 42 | 83% |  |
| 157 | [x] | Zero Escape: The Nonary Games (STEAM) | 25 | 2026-11-09 | 41 | 72% |  |
| 158 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 32 | 90% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 159 | [x] | Gauntlet™  (STEAM) | 24 | 2026-11-11 | 42 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 160 | [x] | Ratatan (STEAM) | 24 | 2026-11-09 | 36 | 85% |  |
| 161 | [x] | Return to Monkey Island (STEAM) | 24 | 2026-11-09 | 36 | 67% |  |
| 162 | [x] | Changed (STEAM) | 24 | 2026-11-23 | 33 | 72% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 163 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 33 | 77% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 164 | [x] | Cyberpunk 2077 (EPIC) | 24 | 2026-11-29 | 26 | 67% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 165 | [x] | Earthion (STEAM) | 23 | 2026-11-09 | 47 | 100% |  |
| 166 | [x] | Gambonanza (STEAM) | 23 | 2026-11-09 | 37 | 92% |  |
| 167 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 34 | 65% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 168 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 169 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 57 | 83% |  |
| 170 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 22 | 2026-11-09 | 46 | 93% |  |
| 171 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 43 | 67% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 172 | [x] | Titanfall® 2 (STEAM) | 22 | 2026-11-09 | 42 | 68% |  |
| 173 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 22 | 2026-11-09 | 39 | 83% |  |
| 174 | [x] | Unturned (STEAM) | 22 | 2026-11-09 | 37 | 82% |  |
| 175 | [x] | Ultimate Custom Night (STEAM) | 22 | 2026-11-29 | 34 | 64% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 176 | [x] | Hotline Miami (GOG) | 22 | 2026-11-18 | 30 | 82% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 177 | [x] | Capcom Arcade Stadium (STEAM) | 22 | 2026-11-09 | 29 | 76% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 178 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 58 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 179 | [x] | Deponia (STEAM) | 21 | 2026-11-09 | 51 | 86% |  |
| 180 | [x] | Battle Brothers (STEAM) | 21 | 2026-11-09 | 40 | 84% |  |
| 181 | [x] | Hatred (STEAM) | 21 | 2026-11-09 | 40 | 91% |  |
| 182 | [x] | One-armed robber (STEAM) | 21 | 2026-11-09 | 37 | 70% |  |
| 183 | [x] | Trailmakers (STEAM) | 21 | 2026-11-09 | 37 | 97% |  |
| 184 | [x] | Maneater (STEAM) | 21 | 2026-11-29 | 30 | 64% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 185 | [x] | Skullgirls 2nd Encore (STEAM) | 20 | 2026-11-10 | 58 | 77% |  |
| 186 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 46 | 87% |  |
| 187 | [x] | Prince of Persia (GOG) | 20 | 2026-11-09 | 42 | 73% |  |
| 188 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 20 | 2026-11-09 | 39 | 95% |  |
| 189 | [x] | Sorry We're Closed (EPIC) | 20 | 2026-11-29 | 35 | 65% |  |
| 190 | [x] | Control Ultimate Edition (GOG) | 20 | 2026-11-09 | 35 | 65% |  |
| 191 | [x] | Lucid Blocks (STEAM) | 20 | 2026-11-30 | 33 | 61% |  |
| 192 | [x] | Goose Goose Duck (STEAM) | 20 | 2026-11-18 | 30 | 65% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 193 | [x] | Asphalt Legends  (STEAM) | 20 | 2026-11-29 | 24 | 61% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 194 | [x] | Crab Game (STEAM) | 20 | 2026-11-09 | 24 | 67% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 195 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 196 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 71% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 197 | [x] | The Bazaar (STEAM) | 19 | 2026-11-09 | 43 | 76% |  |
| 198 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 41 | 79% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 199 | [x] | Cat Mail Co. (STEAM) | 19 | 2026-11-09 | 38 | 94% |  |
| 200 | [x] | Tower and Sword of Succubus (STEAM) | 19 | 2026-11-09 | 37 | 82% |  |
| 201 | [x] | Worms W.M.D (STEAM) | 19 | 2026-11-09 | 37 | 92% |  |
| 202 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 32 | 92% |  |
| 203 | [x] | GOD EATER RESURRECTION (STEAM) | 19 | 2026-11-09 | 32 | 85% |  |
| 204 | [x] | Tabletop Simulator (STEAM) | 19 | 2026-11-09 | 32 | 78% |  |
| 205 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 2026-11-15 | 29 | 67% |  |
| 206 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 91% |  |
| 207 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 27 | 86% |  |
| 208 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 19 | 2026-12-03 | 24 | 90% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 209 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 35% |  |
| 210 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 18 | 2026-11-09 | 34 | 89% |  |
| 211 | [x] | Limbus Company (STEAM) | 18 | 2026-11-09 | 33 | 90% |  |
| 212 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 32 | 80% |  |
| 213 | [x] | Guildrun Demo (STEAM) | 18 | 2026-11-09 | 32 | 80% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 214 | [x] | Dead Island (STEAM) | 18 | 2026-11-09 | 27 | 89% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 215 | [x] | Subnautica 2 (STEAM) | 18 | 2026-11-15 | 24 | 94% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 216 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 217 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 218 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 17 | 2026-12-03 | 45 | 62% |  |
| 219 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 38 | 38% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 220 | [x] | Mirror's Edge™ (GOG) | 17 | 2026-11-13 | 36 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 221 | [x] | Pinball FX Classic (STEAM) | 17 | 2026-11-09 | 34 | 87% |  |
| 222 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 77% |  |
| 223 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 17 | 2026-11-26 | 30 | 74% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 224 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 225 | [x] | CRUEL (STEAM) | 17 | 2026-11-09 | 27 | 89% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 226 | [x] | Torchlight II (EPIC) | 17 | 2026-11-09 | 25 | 85% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 227 | [x] | DOOM 3: BFG Edition (GOG) | 17 | 2026-12-01 | 25 | 100% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 228 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 25 | 73% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 229 | [x] | Assassin's Creed IV Black Flag (STEAM) | 17 | 2026-11-29 | 21 | 73% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 230 | [x] | Crusader Kings III (STEAM) | 17 | 2026-11-18 | 21 | 81% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 231 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 75% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 232 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 73% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 233 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 16 | 2026-11-09 | 37 | 55% |  |
| 234 | [x] | Backpack Battles (STEAM) | 16 | 2026-11-09 | 36 | 83% |  |
| 235 | [x] | Capcom Fighting Collection 2 (STEAM) | 16 | 2026-11-09 | 34 | 93% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 236 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 237 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 62% |  |
| 238 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 239 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 39 | 81% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 240 | [x] | Akane (STEAM) | 15 | 2026-11-29 | 32 | n/a |  |
| 241 | [x] | Far Cry® (GOG) | 15 | 2026-11-03 | 30 | 83% |  |
| 242 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 90% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 243 | [x] | Mafia II (Classic) (GOG) | 15 | 2026-11-24 | 25 | 71% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 244 | [x] | Alabaster Dawn Demo (STEAM) | 15 | 2026-11-27 | 23 | 67% |  |
| 245 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 246 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 247 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 248 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 249 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 30 | 65% |  |
| 250 | [x] | Strider (STEAM) | 14 | 2026-11-20 | 30 | 82% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 251 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 28 | 100% |  |
| 252 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 253 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 83% |  |
| 254 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 91% |  |
| 255 | [x] | Nex Machina (STEAM) | 14 | 2026-11-09 | 24 | 93% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 256 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 23 | 90% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 257 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 258 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 14 | 2026-11-09 | 23 | 75% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 259 | [x] | Scrap Mechanic (STEAM) | 14 | 2026-11-09 | 23 | 81% |  |
| 260 | [x] | Timberborn (STEAM) | 14 | 2026-11-09 | 23 | 100% |  |
| 261 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 21 | 82% |  |
| 262 | [x] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 14 | 2026-12-03 | 21 | 63% |  |
| 263 | [x] | Tales of Zestiria (STEAM) | 14 | 2026-11-09 | 21 | 82% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 264 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 265 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 266 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 267 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 37 | 62% |  |
| 268 | [x] | sobosuba (STEAM) | 13 | 2026-11-09 | 35 | 90% |  |
| 269 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 13 | 2026-11-11 | 34 | 78% |  |
| 270 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 13 | 2026-11-09 | 30 | 97% |  |
| 271 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 29 | 82% |  |
| 272 | [x] | Spooky's Jump Scare Mansion (STEAM) | 13 | 2026-11-25 | 29 | 70% |  |
| 273 | [x] | Revolution Idle (STEAM) | 13 | 2026-11-08 | 27 | n/a |  |
| 274 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 84% |  |
| 275 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 75% |  |
| 276 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-12-03 | 24 | 80% |  |
| 277 | [x] | Horny Villa (STEAM) | 13 | 2026-11-09 | 23 | 84% |  |
| 278 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 22 | 71% |  |
| 279 | [x] | Sons Of The Forest (STEAM) | 13 | 2026-11-09 | 22 | 71% |  |
| 280 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 281 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 282 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 283 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 21 | 100% |  |
| 284 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 93% |  |
| 285 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 20 | 62% |  |
| 286 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 287 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 288 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 94% |  |
| 289 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 36 | 70% |  |
| 290 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 30 | 85% |  |
| 291 | [x] | This War of Mine (STEAM) | 12 | 2026-11-17 | 29 | 65% |  |
| 292 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-03 | 28 | 60% |  |
| 293 | [x] | Styx: Master of Shadows (EPIC) | 12 | 2026-11-23 | 25 | 59% |  |
| 294 | [x] | Castle in the Clouds (STEAM) | 12 | 2026-11-09 | 25 | 68% |  |
| 295 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 296 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 297 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 22 | 79% |  |
| 298 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 299 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 12 | 2026-11-29 | 21 | 61% |  |
| 300 | [x] | Jazz Jackrabbit 2: The Secret Files (GOG) | 12 | 2026-11-05 | 20 | 100% |  |
| 301 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 302 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 303 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 304 | [x] | Ready or Not (STEAM) | 11 | 2026-11-09 | 26 | 82% |  |
| 305 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-11-29 | 25 | 60% |  |
| 306 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 72% |  |
| 307 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 11 | 2026-11-09 | 24 | 92% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 308 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 23 | 82% |  |
| 309 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 22 | 81% |  |
| 310 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 311 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 312 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 313 | [x] | F1 2015 (STEAM) | 10 | 2026-11-05 | 30 | 100% |  |
| 314 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 86% |  |
| 315 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 21% |  |
| 316 | [x] | Intravenous 2 (STEAM) | 10 | 2026-11-09 | 24 | 91% |  |
| 317 | [x] | SWORN (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 318 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | 40% | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 319 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 23 | 100% |  |
| 320 | [x] | Far Far West (STEAM) | 10 | 2026-11-09 | 21 | 40% |  |
| 321 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 322 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 323 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 324 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 325 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 326 | [x] | Blaster Master Zero (STEAM) | 9 | 2026-11-11 | 25 | 85% |  |
| 327 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 328 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 21 | 76% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 329 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 330 | [x] | Quake III Arena (STEAM) | 9 | 2026-11-03 | 20 | 27% |  |
| 331 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 332 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 333 | [x] | WORLD OF FINAL FANTASY (STEAM) | 8 | 2026-11-09 | 25 | 87% |  |
| 334 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 94% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 335 | [x] | GRANDIA HD Remaster (STEAM) | 8 | 2026-11-09 | 22 | 93% |  |
| 336 | [x] | Lust Goddess (STEAM) | 8 | 2026-11-09 | 22 | 50% |  |
| 337 | [x] | Aperture Desk Job (STEAM) | 8 | 2026-11-03 | 21 | n/a |  |
| 338 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 82% |  |
| 339 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 340 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 341 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 342 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 70% |  |
| 343 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 344 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 345 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 346 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 347 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 348 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 23 | 80% |  |
| 349 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 38% |  |
| 350 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 26 | 88% |  |
| 351 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 22 | 93% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 352 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 84% |  |
