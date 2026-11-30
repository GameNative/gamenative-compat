# GameNative compatibility worklist

Generated: `2026-11-30T04:15:11.826Z` · Ratings since: `2026-09-01T04:15:11.826Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 110 |
| Probably does not work | 177 |
| Fix shipped, waiting for ratings | 17 |
| First launch fails | 279 |
| Mixed | 425 |
| Works | 1040 |
| Total | 2048 |

## Does not work (110)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 254 | 312 | 81% (since fix) | Does not open (91%) | 43% | today | 57% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 69 | 79 | 87% (14d) | Does not open (79%) | 32% | today | 68% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 47 | 54 | 87% (14d) | Does not open (86%) | 49% | today | 80% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 4 | [ ] | Mark of the Deep (EPIC) | 34 | 47 | 72% (14d) | Does not open (87%) | 40% | today | 84% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 5 | [ ] | Borderlands 2 (EPIC) | 29 | 34 | 85% (14d) | Does not open (81%) | 47% | 1d ago | 50% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 6 | [ ] | DREDGE (EPIC) | 24 | 31 | 77% (14d) | Does not open (81%) | 54% | today | 84% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] 2026-10-18 | Project Zomboid (STEAM) | 67 | 77 | 87% (since fix) | Does not open (66%) | 27% | 2d ago | 19% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 8 | [ ] | Hogwarts Legacy (EPIC) | 18 | 22 | 82% (14d) | Does not open (74%) | 42% | 1d ago | 92% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 9 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 17% | 3d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 10 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 16 | 23 | 70% (14d) | Does not open (97%) | 44% | 4d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 11 | [ ] | Metro: Last Light Redux (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 34% | 2d ago | n/a | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 12 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (56%) | 29% | today | 20% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 13 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (14d) | Does not open (92%) | 58% | 1d ago | n/a |  |
| 14 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (65%) | 40% | today | 70% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 15 | [ ] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 15 | 20 | 75% (last 20) | Does not open (78%) | 45% | today | 85% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 16 | [ ] | Castlevania Anniversary Collection (EPIC) | 15 | 20 | 75% (last 20) | Does not open (74%) | 43% | today | 90% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 17 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 39% | 4d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 18 | [ ] | Bloons TD 6 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (80%) | 37% | 1d ago | 56% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 19 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 27% | 5d ago | n/a | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 20 | [ ] | Until Then (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 53% | 3d ago | 54% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 21 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 42% | today | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 22 | [ ] | Sifu (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 41% | 1d ago | 91% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 23 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 17 | 20 | 85% (last 20) | No graphics (59%) | 48% | 1d ago | 87% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 24 | [ ] | Bad Cheese (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | today | 83% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 25 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 29% | 2d ago | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 26 | [ ] | VRChat (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 35% | today | 22% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 27 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 11% | today | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 28 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 8% | today | 7% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 29 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | 7% | 2d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 30 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (last 20) | Does not open (62%) | 44% | today | 82% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 31 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 30 | 70% (since fix) | Does not open (78%) | 50% | 1d ago | 50% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 32 | [ ] | Call of Duty: Black Ops II (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 44% | 1d ago | 55% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 33 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 18 | 20 | 90% (last 20) | Does not open (90%) | 50% | 2d ago | n/a | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 34 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (83%) | 42% | 1d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 35 | [ ] | MapleStory (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 58% | today | 73% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 36 | [ ] | Art of Rally (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 39% | today | 100% |  |
| 37 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 36% | 2d ago | 71% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 38 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (90%) | 10% | 16d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 39 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (76%) | 7% | 15d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 40 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 8% | 2d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 41 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (65%) | 0% | 1d ago | n/a | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 42 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 23% | 11d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 43 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (81%) | 59% | today | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 44 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 36% | today | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 45 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | 12% | 6d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 46 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (94%) | 26% | 3d ago | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 47 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 5% | 2d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 48 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 39% | today | 50% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 49 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 42% | 4d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 50 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (73%) | 18% | 8d ago | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 51 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 0% | 12d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 52 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 8% | 29d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 53 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 9d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 54 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | 1d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 55 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 10% | 3d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 56 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (85%) | 12% | 21d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 57 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 47% | 12d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 58 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 14% | 1d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 59 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 56% | 6d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 60 | [ ] | Mafia: Definitive Edition (GOG) | 16 | 20 | 80% (last 20) | Does not open (91%) | 30% | today | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 61 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 50% | 2d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 62 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (77%) | 9% | 3d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 63 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | 0% | 4d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 64 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (84%) | 43% | 2d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 65 | [ ] | CODE VEIN (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 6% | 3d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 66 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 0% | 15d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 67 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 10% | 1d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 68 | [ ] | Black Mesa (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 33% | today | 47% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 69 | [ ] | Transformers: Fall of Cybertron (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 10% | 22d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 70 | [ ] | Rayman Legends (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 53% | 16d ago | n/a | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 71 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (55%) | 45% | 9d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 72 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (82%) | 41% | 1d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 73 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 45% | 13d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 74 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 6% | 2d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 75 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 5% | 3d ago | 11% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 76 | [ ] | Rivals of Aether II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 26% | 2d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 77 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (73%) | 52% | 7d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 78 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 33% | 3d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 79 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 50% | 1d ago | n/a | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 80 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 20% | 16d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 81 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (60%) | 23% | 8d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 82 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 31% | 23d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 83 | [ ] | Spec Ops: The Line (STEAM) | 20 | 20 | 100% (last 20) | Does not open (58%) | 29% | 9d ago | n/a | [#61](https://github.com/GameNative/gamenative-compat/issues/61) |
| 84 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 58% | 5d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 85 | [ ] | Assassin's Creed Brotherhood (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 53% | 7d ago | n/a | [#310](https://github.com/GameNative/gamenative-compat/issues/310) |
| 86 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 37% | 1d ago | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 87 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 33% | 6d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 88 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 0% | 8d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 89 | [ ] | Mass Effect (2007) (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 35% | today | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 90 | [ ] | My Singing Monsters (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 23% | 1d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 91 | [ ] | Sheepy: A Short Adventure (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 33% | today | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 92 | [ ] | Romestead (STEAM) | 15 | 20 | 75% (last 20) | Does not open (58%) | 52% | 1d ago | 54% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 93 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 45% | 19d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 94 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 32% | 3d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 95 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | Does not open (58%) | 36% | 3d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 96 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (55%) | 44% | 10d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 97 | [ ] | Russian Fishing 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 59% | 4d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 98 | [ ] | Insaniquarium! Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 30% | today | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 99 | [ ] | Path of Exile 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 48% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 100 | [ ] | Rune Factory 5 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 10% | 6d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 101 | [ ] | Lost Planet: Extreme Condition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 38% | 15d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 102 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 14% | 9d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 103 | [ ] | Far Cry 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 56% | 19d ago | n/a | [#215](https://github.com/GameNative/gamenative-compat/issues/215) |
| 104 | [ ] | Bodycam (STEAM) | 16 | 20 | 80% (last 20) | Does not open (58%) | 50% | 18d ago | n/a | [#554](https://github.com/GameNative/gamenative-compat/issues/554) |
| 105 | [ ] | TEKKEN 8 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 40% | 2d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 106 | [ ] | Barotrauma (STEAM) | 15 | 20 | 75% (last 20) | Does not open (95%) | 45% | 2d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 107 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 33% | 6d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 108 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 36% | 1d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 109 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 50% | 2d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 110 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 29% | 6d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |

## Probably does not work (177)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Slay the Spire (STEAM) | 79 | 120 | 66% (14d) | Does not open (83%) | 49% | today | 76% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [ ] | Buckshot Roulette (STEAM) | 44 | 71 | 62% (14d) | Does not open (72%) | 52% | today | 79% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 3 | [ ] | Horizon Chase Turbo (EPIC) | 27 | 41 | 66% (14d) | Does not open (78%) | 54% | today | 85% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 4 | [ ] | Counter-Strike 2 (STEAM) | 59 | 97 | 61% (since fix) | Does not open (68%) | 57% | today | 77% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 1d ago | n/a |  |
| 6 | [ ] | Absolute Drift (EPIC) | 16 | 28 | 57% (14d) | No graphics (61%) | 43% | today | 89% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 7 | [ ] | Metro 2033 Redux (STEAM) | 15 | 25 | 60% (14d) | Does not open (73%) | 44% | 2d ago | 45% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [ ] | Owlboy (STEAM) | 14 | 27 | 52% (14d) | Does not open (77%) | 51% | today | 79% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 9 | [ ] | Saints Row 2 (STEAM) | 13 | 21 | 62% (14d) | Does not open (95%) | 31% | today | 41% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 10 | [ ] | Bully: Scholarship Edition (STEAM) | 12 | 23 | 52% (14d) | Does not open (69%) | 21% | today | 27% |  |
| 11 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 12 | 20 | 60% (last 20) | Does not open (77%) | 47% | today | 29% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 12 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 11 | 22 | 50% (14d) | Does not open (73%) | 46% | 1d ago | n/a |  |
| 13 | [ ] | BioShock Remastered (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 49% | today | 83% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 14 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | 26d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 15 | [ ] | Garry's Mod (STEAM) | 19 | 34 | 56% (since fix) | Does not open (81%) | 47% | 1d ago | 44% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 16 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 27d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 17 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 16 | 27 | 59% (since fix) | Does not open (85%) | 56% | today | 73% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 18 | [ ] | Cat Quest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 43% | 1d ago | n/a |  |
| 19 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (80%) | n/a | 21d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 20 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 51% | today | n/a |  |
| 21 | [ ] | River City Girls (EPIC) | 12 | 20 | 60% (last 20) | Does not open (48%) | 51% | 1d ago | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 22 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 58% | 1d ago | 58% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 23 | [ ] | Catherine Classic (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (36%) | 46% | today | 83% |  |
| 24 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (85%) | 44% | 1d ago | n/a | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 25 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 17 | 33 | 52% (since fix) | Does not open (82%) | 49% | 1d ago | 59% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 26 | [ ] | Phasmophobia (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 44% | today | 15% (drop) |  |
| 27 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | 50% | 3d ago | 83% |  |
| 28 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 52% | today | 60% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 29 | [ ] | Sonic Adventure™ 2  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 41% | 4d ago | 35% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 30 | [ ] | POSTAL 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 57% | today | 47% |  |
| 31 | [ ] | Darksiders Warmastered Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 46% | today | 94% |  |
| 32 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 50d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 33 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 9d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 34 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 50% | today | 60% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 35 | [ ] | Gorilla Tag (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 15% | 2d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 36 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 16d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 37 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (85%) | n/a | 7d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 38 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 34% | 3d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 39 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 34d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 40 | [ ] | Max Payne 3 (STEAM) | 8 | 12 | 67% (since fix) | Does not open (89%) | 50% | today | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 41 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (56%) | n/a | 33d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 42 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 3d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 43 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 34% | today | 37% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 44 | [ ] | Hi-Fi RUSH (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 44% | today | n/a | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 45 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 19d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 46 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 49% | 4d ago | 75% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 47 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 52% | 4d ago | 45% |  |
| 48 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 10 | 20 | 50% (last 20) | Does not open (69%) | 56% | today | n/a |  |
| 49 | [ ] | Transistor (STEAM) | 6 | 11 | 55% (since fix) | Does not open (73%) | 39% | 3d ago | 30% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 50 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 23d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 51 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 31% | 2d ago | n/a |  |
| 52 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 31d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 53 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 38% | 2d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 54 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (81%) | 44% | today | n/a |  |
| 55 | [ ] | ARC Raiders (STEAM) | 19 | 20 | 95% (last 20) | Does not open (97%) | n/a | 13d ago | n/a | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 56 | [ ] | Axiom Verge 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (55%) | n/a | 12d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 57 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (71%) | 40% | 1d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 58 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | n/a | 7d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 59 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 1d ago | n/a |  |
| 60 | [ ] | Fallout (GOG) | 12 | 20 | 60% (last 20) | Does not open (75%) | 20% | today | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 61 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 40% | 1d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 62 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 50% | 4d ago | n/a |  |
| 63 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (75%) | n/a | 17d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 64 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 4d ago | n/a |  |
| 65 | [ ] | Counter-Strike:Global Offensive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 53% | today | n/a |  |
| 66 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 47% | 1d ago | n/a |  |
| 67 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (69%) | n/a | 28d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 68 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 8d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 69 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (70%) | n/a | 2d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 70 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 19d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 71 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 15d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 72 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | n/a | 4d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 73 | [ ] | BAJA: Edge of Control HD (STEAM) | 15 | 20 | 75% (last 20) | Does not open (100%) | n/a | 25d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 74 | [ ] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 50% | 3d ago | 80% |  |
| 75 | [ ] | No More Heroes (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 47% | 4d ago | n/a |  |
| 76 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 42% | 4d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 77 | [ ] | Hollow Knight: Silksong (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | 48% | today | 56% |  |
| 78 | [ ] | STAR WARS Zero Company™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (63%) | n/a | 47d ago | n/a | [#107](https://github.com/GameNative/gamenative-compat/issues/107) |
| 79 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 39d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 80 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 48d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 81 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 28d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 82 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (72%) | n/a | 27d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 83 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 7d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 84 | [ ] | Dead Space 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 30% | today | 26% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 85 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 56% | 4d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 86 | [ ] | STAR WARS™ Episode I Racer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | n/a | 16d ago | n/a | [#122](https://github.com/GameNative/gamenative-compat/issues/122) |
| 87 | [ ] | PRAGMATA (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | 1d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 88 | [ ] | Northgard: Definitive Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | n/a | 4d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 89 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 1d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 90 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | No graphics (59%) | n/a | 15d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 91 | [ ] | Slow Roads (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (38%) | 30% | 1d ago | n/a |  |
| 92 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 24% | 1d ago | n/a |  |
| 93 | [ ] | Dragon's Dogma 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | n/a | today | n/a | [#177](https://github.com/GameNative/gamenative-compat/issues/177) |
| 94 | [ ] | Isle of Reveries (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | n/a | 2d ago | n/a | [#254](https://github.com/GameNative/gamenative-compat/issues/254) |
| 95 | [ ] | Forza Horizon 6 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (58%) | n/a | 16d ago | n/a | [#138](https://github.com/GameNative/gamenative-compat/issues/138) |
| 96 | [ ] | Monster Hunter Rise: Sunbreak Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (50%) | n/a | 6d ago | n/a | [#318](https://github.com/GameNative/gamenative-compat/issues/318) |
| 97 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (76%) | n/a | 5d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 98 | [ ] | BattleBit Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | n/a | 31d ago | n/a | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 99 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 4d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 100 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | Does not open (64%) | n/a | 43d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 101 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 33d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 102 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (56%) | n/a | 5d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 103 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | n/a | 25d ago | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 104 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 34% | 13d ago | n/a | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 105 | [ ] | Borderlands 2 RU (STEAM) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | 13d ago | n/a | [#217](https://github.com/GameNative/gamenative-compat/issues/217) |
| 106 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | Does not open (47%) | n/a | 33d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 107 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 40d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 108 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | n/a | 2d ago | n/a |  |
| 109 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (33%) | n/a | 22d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 110 | [ ] | Magicka (STEAM) | 17 | 20 | 85% (last 20) | No graphics (61%) | n/a | 56d ago | n/a | [#191](https://github.com/GameNative/gamenative-compat/issues/191) |
| 111 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | n/a | today | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 112 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (71%) | n/a | 5d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 113 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 21d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 114 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | n/a | 14d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 115 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 35d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 116 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 36% | 2d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 117 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (68%) | n/a | today | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 118 | [ ] | Resident Evil 3: Raccoon City Demo  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 28% | 2d ago | n/a |  |
| 119 | [ ] | Blood West (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 24% | 3d ago | n/a |  |
| 120 | [ ] | Wolfenstein 3D (STEAM) | 16 | 20 | 80% (last 20) | Does not open (56%) | n/a | 23d ago | n/a | [#200](https://github.com/GameNative/gamenative-compat/issues/200) |
| 121 | [ ] | EVE Online (STEAM) | 16 | 20 | 80% (last 20) | No graphics (57%) | n/a | 2d ago | n/a | [#407](https://github.com/GameNative/gamenative-compat/issues/407) |
| 122 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | 5d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 123 | [ ] | SimCity 4 Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | n/a | 20d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 124 | [ ] | Gargoyles Remastered (AMAZON) | 15 | 20 | 75% (last 20) | Directx error (57%) | n/a | today | n/a |  |
| 125 | [ ] | DayZ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | n/a | 2d ago | n/a | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 126 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 40% | 2d ago | n/a |  |
| 127 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 53% | 3d ago | n/a |  |
| 128 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 32d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 129 | [ ] | DOOM 3: BFG Edition (GOG) | 14 | 20 | 70% (last 20) | No graphics (53%) | n/a | 20d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 130 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | n/a | 4d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 131 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 33% | 1d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 132 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (71%) | n/a | 25d ago | n/a |  |
| 133 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 59% | 1d ago | n/a |  |
| 134 | [ ] | Fishing Planet (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 38% | 5d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 135 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 48% | 4d ago | n/a |  |
| 136 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (36%) | n/a | 11d ago | n/a |  |
| 137 | [ ] | The Planet Crafter (STEAM) | 14 | 20 | 70% (last 20) | Graphics glitches (38%) | n/a | 3d ago | n/a | [#229](https://github.com/GameNative/gamenative-compat/issues/229) |
| 138 | [ ] | PUBG: BATTLEGROUNDS (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 10d ago | n/a |  |
| 139 | [ ] | 3on3 FreeStyle: Rebound (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | n/a | 12d ago | n/a | [#410](https://github.com/GameNative/gamenative-compat/issues/410) |
| 140 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 4d ago | n/a |  |
| 141 | [ ] | Mortal Shell (EPIC) | 13 | 20 | 65% (last 20) | Does not open (46%) | 25% | 11d ago | n/a |  |
| 142 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 55% | 5d ago | n/a |  |
| 143 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 10% | 4d ago | n/a |  |
| 144 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 32% | 1d ago | n/a |  |
| 145 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 21% | today | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 146 | [ ] | Dying Light (EPIC) | 10 | 20 | 50% (last 20) | Does not open (77%) | 47% | 7d ago | n/a |  |
| 147 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 8d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 148 | [ ] | Arcade Paradise (EPIC) | 13 | 20 | 65% (last 20) | Does not open (63%) | 30% | 16d ago | n/a |  |
| 149 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (100%) | n/a | 8d ago | n/a |  |
| 150 | [ ] | Sapphire Safari (GOG) | 13 | 20 | 65% (last 20) | Does not open (77%) | n/a | 10d ago | n/a | [#385](https://github.com/GameNative/gamenative-compat/issues/385) |
| 151 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (58%) | 46% | 6d ago | n/a |  |
| 152 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 45% | 30d ago | n/a |  |
| 153 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 35% | today | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 154 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 12 | 20 | 60% (last 20) | Does not open (54%) | 45% | 3d ago | n/a |  |
| 155 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | today | n/a |  |
| 156 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (56%) | n/a | 7d ago | n/a |  |
| 157 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 11d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 158 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 50% | today | n/a |  |
| 159 | [ ] | Human Resource Machine (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | n/a | 7d ago | n/a |  |
| 160 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 35% | today | 43% |  |
| 161 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (90%) | 52% | 5d ago | 25% (drop) |  |
| 162 | [ ] | DAEMON X MACHINA (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 33% | 4d ago | n/a |  |
| 163 | [ ] | shapez (STEAM) | 13 | 20 | 65% (last 20) | No graphics (70%) | n/a | today | n/a | [#332](https://github.com/GameNative/gamenative-compat/issues/332) |
| 164 | [ ] | Audiosurf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | n/a | today | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 165 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 4d ago | n/a |  |
| 166 | [ ] | Wizardry: Proving Grounds of the Mad Overlord (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (64%) | n/a | 1d ago | n/a |  |
| 167 | [ ] | Turnip Boy Robs a Bank (EPIC) | 12 | 20 | 60% (last 20) | Does not open (80%) | 40% | 5d ago | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 168 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 36% | 1d ago | n/a |  |
| 169 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | n/a | 2d ago | n/a |  |
| 170 | [ ] | Audiosurf 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | n/a | 25d ago | n/a | [#405](https://github.com/GameNative/gamenative-compat/issues/405) |
| 171 | [ ] | Sandustry (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | n/a | 4d ago | n/a | [#113](https://github.com/GameNative/gamenative-compat/issues/113) |
| 172 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 12d ago | n/a |  |
| 173 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 32% | 5d ago | n/a |  |
| 174 | [ ] | Grim Fandango Remastered (GOG) | 10 | 20 | 50% (last 20) | No graphics (80%) | 45% | today | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 175 | [ ] | Allumeria (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | n/a | 8d ago | n/a | [#414](https://github.com/GameNative/gamenative-compat/issues/414) |
| 176 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 37% | 1d ago | n/a |  |
| 177 | [ ] | Trials Survivors (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 24d ago | n/a |  |

## Fix shipped, waiting for ratings (17)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Hogwarts Legacy (STEAM) | n/a | 8 | 3 | today | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 2 | Far Cry® 3 (STEAM) | n/a | 4 | 4 | today | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 3 | Trackmania (STEAM) | n/a | 4 | 0 | 1d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Peggle Deluxe (STEAM) | 2026-10-29 | 9 | 5 | today | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 13d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | today | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 7 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 1d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 6 | 6 | 3d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | Scott Pilgrim vs The World (STEAM) | n/a | 3 | 2 | 1d ago | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 10 | Watch_Dogs (STEAM) | n/a | 7 | 6 | 1d ago | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 11 | Grand Theft Auto III - The Definitive Edition (STEAM) | 2026-11-04 | 4 | 4 | today | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 12 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 3d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 2 | 1 | 2d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | Mirror's Edge™ Catalyst (STEAM) | 2026-11-04 | 2 | 2 | 7d ago | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 15 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 2 | 2 | 8d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 16 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 4 | 4 | today | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 17 | Assassin's Creed Odyssey (STEAM) | n/a | 6 | 3 | today | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (279)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 80 | 94 | 85% (14d) | Does not open (61%) | 95% | today | 95% |  |
| 2 | [ ] | Half-Life (STEAM) | 80 | 107 | 75% (14d) | Does not open (60%) | 69% | today | 68% |  |
| 3 | [ ] | Grand Theft Auto V Legacy (STEAM) | 121 | 160 | 76% (since fix) | Does not open (87%) | 79% | today | 85% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 60 | 75 | 80% (14d) | Does not open (55%) | 85% | today | 88% |  |
| 5 | [ ] | Portal (STEAM) | 53 | 81 | 65% (14d) | Does not open (36%) | 89% | today | 95% |  |
| 6 | [ ] | Fallout 3 - Game of the Year Edition (STEAM) | 38 | 64 | 59% (14d) | Does not open (62%) | 66% | today | 76% |  |
| 7 | [ ] | Valheim (STEAM) | 56 | 106 | 53% (since fix) | No graphics (55%) | 83% | today | 84% |  |
| 8 | [ ] | MONSTER HUNTER RISE (STEAM) | 30 | 51 | 59% (14d) | Does not open (83%) | 62% | today | 69% |  |
| 9 | [ ] | ELDEN RING (STEAM) | 29 | 36 | 81% (14d) | Does not open (87%) | 65% | today | 72% |  |
| 10 | [ ] | ROB RUN (STEAM) | 27 | 40 | 68% (14d) | Does not open (88%) | 71% | today | 81% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 11 | [ ] | Selaco (STEAM) | 24 | 33 | 73% (14d) | Does not open (89%) | 68% | 2d ago | 82% |  |
| 12 | [ ] | PEAK (STEAM) | 22 | 33 | 67% (14d) | Does not open (63%) | 82% | today | 88% |  |
| 13 | [ ] | Grand Theft Auto V (EPIC) | 21 | 22 | 95% (14d) | Does not open (87%) | 78% | 1d ago | 89% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 14 | [ ] | Euro Truck Simulator 2 (STEAM) | 20 | 34 | 59% (14d) | Does not open (69%) | 65% | 1d ago | 78% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 15 | [ ] | Terraria (STEAM) | 19 | 38 | 50% (14d) | No graphics (48%) | 68% | today | 59% |  |
| 16 | [ ] | Baldur's Gate 3 (STEAM) | 19 | 37 | 51% (14d) | Does not open (69%) | 81% | today | 79% |  |
| 17 | [ ] | Red Dead Redemption 2 (STEAM) | 34 | 47 | 72% (since fix) | Does not open (95%) | 87% | today | 87% |  |
| 18 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (40%) | 91% | 3d ago | 80% |  |
| 19 | [ ] | RimWorld (STEAM) | 17 | 29 | 59% (14d) | Does not open (50%) | 83% | today | 85% |  |
| 20 | [ ] | Noita (STEAM) | 15 | 26 | 58% (14d) | Does not open (57%) | 77% | 1d ago | 79% |  |
| 21 | [ ] | Grand Theft Auto: Vice City (STEAM) | 15 | 21 | 71% (14d) | Does not open (35%) | 86% | today | 100% |  |
| 22 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 92% | today | 92% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 23 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 96% | 2d ago | n/a |  |
| 24 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 17 | 20 | 85% (last 20) | Does not open (84%) | 69% | today | 82% |  |
| 25 | [ ] | Diablo II: Resurrected – Infernal Edition (STEAM) | 38 | 68 | 56% (since fix) | Does not open (75%) | 64% | 1d ago | 81% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 26 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (70%) | 87% | 1d ago | 100% |  |
| 27 | [ ] | Resident Evil 4 (2005) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 76% | today | 93% |  |
| 28 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 15 | 20 | 75% (last 20) | No graphics (38%) | 71% | 1d ago | 65% |  |
| 29 | [ ] | Pathogenic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 65% | today | 53% |  |
| 30 | [ ] | Probably Stolen (STEAM) | 13 | 24 | 54% (14d) | Does not open (60%) | 84% | today | 87% |  |
| 31 | [ ] | Moonstone Island (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (60%) | 83% | today | 83% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 32 | [ ] | Dressmaker (STEAM) | 13 | 20 | 65% (last 20) | Does not open (55%) | 71% | today | 69% |  |
| 33 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (90%) | 89% | today | 94% |  |
| 34 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 76% | today | 79% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 35 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (52%) | 61% | today | 62% |  |
| 36 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 86% | today | 86% |  |
| 37 | [ ] | BeamNG.drive (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 62% | today | 70% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 38 | [ ] | Cry of Fear (STEAM) | 14 | 20 | 70% (last 20) | Does not open (49%) | 70% | today | 64% |  |
| 39 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 84% | today | 86% |  |
| 40 | [ ] | Assassin's Creed (STEAM) | 11 | 21 | 52% (14d) | Controller issues (70%) | 84% | today | 93% |  |
| 41 | [ ] | Castlevania Advance Collection (STEAM) | 11 | 21 | 52% (14d) | Controller issues (96%) | 88% | today | 88% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 42 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 16 | 20 | 80% (last 20) | Does not open (77%) | 71% | 3d ago | n/a | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 43 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (45%) | 87% | 1d ago | 75% |  |
| 44 | [ ] | Quake (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 67% | today | 67% |  |
| 45 | [ ] | Team Fortress 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 78% | 1d ago | 85% |  |
| 46 | [ ] | Fallout: New Vegas PCR (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 71% | today | 100% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 47 | [ ] | Deadlock (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 77% | today | 64% |  |
| 48 | [ ] | Stardew Valley (GOG) | 13 | 20 | 65% (last 20) | Controller issues (62%) | 84% | 1d ago | n/a |  |
| 49 | [ ] | Library Of Ruina (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 88% | 1d ago | 85% |  |
| 50 | [ ] | The Sims™ 4 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (88%) | 60% | today | 55% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 51 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (61%) | 90% | 3d ago | 77% |  |
| 52 | [ ] | DOOM (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 91% | today | 95% |  |
| 53 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 68% | today | 54% |  |
| 54 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (54%) | 96% | 2d ago | 93% |  |
| 55 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 74% | today | 58% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 56 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 75% | 5d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 57 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 64% | 1d ago | 58% |  |
| 58 | [ ] | Don't Starve Together (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 74% | today | 89% |  |
| 59 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 69% | 1d ago | n/a |  |
| 60 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (71%) | 95% | today | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 61 | [ ] | Mortal Kombat X (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 94% | today | 100% |  |
| 62 | [ ] | Aniimo (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 79% | today | 100% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 63 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 81% | 1d ago | 83% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 64 | [ ] | Resident Evil 7 Biohazard (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 63% | 1d ago | 85% |  |
| 65 | [ ] | Fallout: New Vegas (EPIC) | 17 | 20 | 85% (last 20) | Does not open (62%) | 77% | today | 93% |  |
| 66 | [ ] | FINAL FANTASY (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 79% | 1d ago | 94% |  |
| 67 | [ ] | Batman™: Arkham Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 68% | today | 67% |  |
| 68 | [ ] | 80's OVERDRIVE (STEAM) | 10 | 20 | 50% (last 20) | No graphics (72%) | 82% | 2d ago | 79% |  |
| 69 | [ ] | 7 Days to Die (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 84% | today | 93% |  |
| 70 | [ ] | Devil May Cry 5 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (81%) | 83% | today | 80% |  |
| 71 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 93% | 13d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 72 | [ ] | Chained Echoes (GOG) | 14 | 20 | 70% (last 20) | Does not open (60%) | 68% | 1d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 73 | [ ] | TBH: Task Bar Hero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 83% | 1d ago | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 74 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 75% | today | 79% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 75 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (88%) | 98% | 1d ago | n/a | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 76 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 86% | today | 77% |  |
| 77 | [ ] | Resident Evil 4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 80% | today | 79% |  |
| 78 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 60% | 5d ago | n/a |  |
| 79 | [ ] | Asterigos: Curse of the Stars (STEAM) | 15 | 20 | 75% (last 20) | Graphics glitches (73%) | 90% | today | n/a |  |
| 80 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 62% | 1d ago | 47% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 81 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (46%) | 86% | 2d ago | 100% |  |
| 82 | [ ] | Mini Motorways (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 68% | today | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 83 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 66% | 1d ago | 62% |  |
| 84 | [ ] | Poppy Playtime (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 62% | 3d ago | 75% |  |
| 85 | [ ] | Little Witch in the Woods (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 88% | 2d ago | n/a |  |
| 86 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 88% | 2d ago | 79% |  |
| 87 | [ ] | PAC-MAN Championship Edition DX+ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (59%) | 70% | today | 71% |  |
| 88 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 63% | 7d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 89 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 88% | today | n/a |  |
| 90 | [ ] | Castlevania Dominus Collection (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (92%) | 97% | 8d ago | 100% |  |
| 91 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 5d ago | n/a |  |
| 92 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 60% | 1d ago | 64% |  |
| 93 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 78% | today | 81% |  |
| 94 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 82% | today | 83% |  |
| 95 | [ ] | Assassin's Creed II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 69% | 13d ago | 47% (drop) | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 96 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (49%) | 84% | 5d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 97 | [ ] | Tails of Iron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 95% | 1d ago | 100% |  |
| 98 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 70% | 1d ago | 87% |  |
| 99 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 64% | today | 80% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 100 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 74% | 2d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 101 | [ ] | Dota 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 78% | 5d ago | n/a |  |
| 102 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 73% | 4d ago | n/a |  |
| 103 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (75%) | 73% | 12d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 104 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (47%) | 96% | 3d ago | n/a |  |
| 105 | [ ] | Titanfall® 2 (STEAM) | 9 | 16 | 56% (since fix) | Does not open (89%) | 71% | 1d ago | 91% |  |
| 106 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 100% | 7d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 107 | [ ] | Stellar Blade™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (42%) | 87% | today | 97% |  |
| 108 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (43%) | 78% | 6d ago | n/a |  |
| 109 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 68% | today | 67% |  |
| 110 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (64%) | 67% | today | 82% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 111 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (75%) | 90% | today | 89% |  |
| 112 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (56%) | 83% | today | n/a |  |
| 113 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 15 | 20 | 75% (last 20) | Does not open (62%) | 81% | 1d ago | 90% |  |
| 114 | [ ] | Ratatan (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 88% | 1d ago | n/a |  |
| 115 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 60% | 3d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 116 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 80% | today | n/a |  |
| 117 | [ ] | Max Payne (STEAM) | 13 | 20 | 65% (last 20) | No graphics (44%) | 76% | 1d ago | n/a |  |
| 118 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 82% | 6d ago | 80% |  |
| 119 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 82% | 10d ago | n/a |  |
| 120 | [ ] | Resident Evil Village (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 88% | 4d ago | 91% |  |
| 121 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 78% | 4d ago | n/a |  |
| 122 | [ ] | Elite Dangerous (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 64% | 9d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 123 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 64% | 3d ago | 75% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 124 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 73% | 2d ago | 91% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 125 | [ ] | CHRONO CROSS: THE RADICAL DREAMERS EDITION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 96% | today | n/a |  |
| 126 | [ ] | Minecraft Dungeons (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 71% | 2d ago | 55% |  |
| 127 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 87% | 1d ago | n/a |  |
| 128 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 100% | today | n/a | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 129 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 84% | 16d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 130 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (72%) | 88% | today | n/a |  |
| 131 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | No graphics (50%) | 92% | today | n/a |  |
| 132 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 60% | 2d ago | 91% |  |
| 133 | [ ] | Gunfire Reborn (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | 92% | 12d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 134 | [ ] | Dead by Daylight (STEAM) | 17 | 20 | 85% (last 20) | Does not open (70%) | 71% | 7d ago | n/a | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 135 | [ ] | Watch_Dogs 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (97%) | 64% | 1d ago | n/a | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 136 | [ ] | Sonic Generations (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 62% | 3d ago | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 137 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (67%) | 62% | today | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 138 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 74% | today | n/a |  |
| 139 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 71% | 4d ago | n/a |  |
| 140 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 90% | 3d ago | n/a |  |
| 141 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 88% | 5d ago | n/a |  |
| 142 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 77% | 8d ago | n/a |  |
| 143 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 75% | 3d ago | n/a |  |
| 144 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 77% | 8d ago | 75% |  |
| 145 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 79% | 1d ago | n/a |  |
| 146 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (41%) | 85% | 4d ago | 100% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 147 | [ ] | OCTOPATH TRAVELER 0 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 95% | 2d ago | 95% |  |
| 148 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 5 | 10 | 50% (since fix) | Does not open (71%) | 63% | 5d ago | 56% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 149 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 72% | 1d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 150 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 6d ago | n/a |  |
| 151 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 83% | 1d ago | 90% |  |
| 152 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 65% | today | n/a |  |
| 153 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (46%) | 62% | today | n/a |  |
| 154 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 2d ago | n/a |  |
| 155 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 79% | 17d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 156 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 95% | 23d ago | n/a |  |
| 157 | [ ] | Beyond: Two Souls (STEAM) | 15 | 20 | 75% (last 20) | Does not open (61%) | 60% | today | 50% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 158 | [ ] | Call of Juarez Gunslinger (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 66% | 19d ago | n/a | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 159 | [ ] | Katana ZERO (GOG) | 13 | 20 | 65% (last 20) | Does not open (83%) | 60% | 20d ago | n/a |  |
| 160 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 75% | 6d ago | 80% |  |
| 161 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 72% | 1d ago | n/a |  |
| 162 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (57%) | 91% | 8d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 163 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 61% | 1d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 164 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 81% | 10d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 165 | [ ] | Aggelos (STEAM) | 16 | 20 | 80% (last 20) | No graphics (72%) | 80% | today | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 166 | [ ] | Metro: Last Light Complete Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 71% | today | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 167 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 60% | 5d ago | n/a |  |
| 168 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 68% | 9d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 169 | [ ] | Tower and Sword of Succubus (STEAM) | 13 | 20 | 65% (last 20) | No graphics (88%) | 75% | 1d ago | n/a |  |
| 170 | [ ] | DRAPLINE (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 100% | 2d ago | n/a |  |
| 171 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 79% | 6d ago | 76% |  |
| 172 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 60% | today | 58% |  |
| 173 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 90% | today | n/a |  |
| 174 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 4d ago | n/a |  |
| 175 | [ ] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 75% | 18d ago | n/a | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 176 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (79%) | 67% | 1d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 177 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (75%) | 68% | 1d ago | n/a |  |
| 178 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (91%) | 79% | today | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 179 | [ ] | Necesse (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 68% | 8d ago | n/a | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 180 | [ ] | Escape from Duckov (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 94% | today | 89% |  |
| 181 | [ ] | Combolands: Roguelike Citybuilder (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 90% | 5d ago | n/a |  |
| 182 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 82% | 4d ago | n/a |  |
| 183 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 92% | today | 100% |  |
| 184 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 70% | today | n/a |  |
| 185 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 64% | 4d ago | n/a |  |
| 186 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 81% | 7d ago | n/a |  |
| 187 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 73% | 3d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 188 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 100% | 20d ago | n/a |  |
| 189 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 75% | 8d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 190 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 73% | 2d ago | n/a | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 191 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (76%) | 95% | 5d ago | n/a |  |
| 192 | [ ] | Warframe (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 82% | 1d ago | 91% |  |
| 193 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 10d ago | n/a |  |
| 194 | [ ] | METAL SLUG 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 62% | 6d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 195 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 86% | 1d ago | n/a |  |
| 196 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (69%) | 86% | 7d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 197 | [ ] | Asphalt Legends  (STEAM) | 17 | 20 | 85% (last 20) | Does not open (81%) | 65% | 9d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 198 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 65% | 1d ago | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 199 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 64% | 24d ago | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 200 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 69% | today | n/a | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 201 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 85% | 3d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 202 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 73% | 7d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 203 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 74% | 4d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 204 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 66% | 3d ago | n/a |  |
| 205 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (59%) | 78% | 1d ago | n/a |  |
| 206 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 85% | 1d ago | n/a |  |
| 207 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 11 | 20 | 55% (last 20) | No graphics (79%) | 96% | today | n/a |  |
| 208 | [ ] | Subnautica 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 88% | 5d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 209 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 100% | 19d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 210 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | 3d ago | n/a |  |
| 211 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 67% | 5d ago | 82% |  |
| 212 | [ ] | Turbo Overkill (STEAM) | 13 | 20 | 65% (last 20) | No graphics (91%) | 100% | 8d ago | n/a |  |
| 213 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 92% | today | 83% |  |
| 214 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (55%) | 90% | today | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 215 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | 71% | today | 100% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 216 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 88% | 4d ago | n/a |  |
| 217 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (87%) | 73% | 6d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 218 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 4d ago | n/a |  |
| 219 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 61% | 10d ago | n/a |  |
| 220 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 86% | 1d ago | n/a |  |
| 221 | [x] 2026-10-18 | Diablo® IV (STEAM) | 7 | 12 | 58% (since fix) | Does not open (61%) | 82% | today | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 222 | [ ] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 20 | 75% (last 20) | No graphics (71%) | 100% | 18d ago | n/a | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 223 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 100% | 7d ago | n/a |  |
| 224 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 71% | 1d ago | n/a |  |
| 225 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 83% | today | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 226 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 81% | today | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 227 | [ ] | Nex Machina (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 94% | 3d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 228 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 100% | 6d ago | n/a |  |
| 229 | [ ] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 77% | 2d ago | 70% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 230 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | 100% | 4d ago | n/a |  |
| 231 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 85% | 18d ago | n/a |  |
| 232 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 92% | 12d ago | n/a |  |
| 233 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 91% | 3d ago | n/a | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 234 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (70%) | 67% | 4d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 235 | [ ] | Capcom Fighting Collection (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 85% | 3d ago | n/a | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 236 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 68% | today | 80% |  |
| 237 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 89% | 1d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 238 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 4d ago | n/a |  |
| 239 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 77% | 7d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 240 | [ ] | GOD EATER RESURRECTION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 86% | 3d ago | n/a |  |
| 241 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (54%) | 100% | today | n/a |  |
| 242 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 82% | today | n/a |  |
| 243 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 61% | today | n/a |  |
| 244 | [ ] | Divinum (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 69% | today | n/a |  |
| 245 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 80% | 3d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 246 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 85% | 7d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 247 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 75% | 1d ago | n/a |  |
| 248 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 93% | 22d ago | n/a |  |
| 249 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 81% | 2d ago | n/a |  |
| 250 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | 91% | 8d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 251 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 85% | 1d ago | n/a |  |
| 252 | [ ] | Secrets of Grindea (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 79% | 12d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 253 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 69% | 9d ago | n/a |  |
| 254 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 69% | 10d ago | n/a |  |
| 255 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 74% | 4d ago | n/a |  |
| 256 | [ ] | Warhammer 40,000: Boltgun (GOG) | 12 | 20 | 60% (last 20) | Does not open (75%) | 86% | 17d ago | n/a |  |
| 257 | [ ] | Disgaea 4 Complete+ (STEAM) | 12 | 20 | 60% (last 20) | No graphics (43%) | 93% | 7d ago | n/a | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 258 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 80% | today | n/a |  |
| 259 | [ ] | Forgive Me Father (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 73% | 2d ago | n/a |  |
| 260 | [ ] | SILENT HILL 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 100% | 2d ago | n/a |  |
| 261 | [ ] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 84% | 3d ago | n/a |  |
| 262 | [ ] | War of Dots (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 73% | 7d ago | n/a | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 263 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (77%) | 85% | today | n/a |  |
| 264 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 74% | today | n/a |  |
| 265 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 90% | 2d ago | n/a |  |
| 266 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (57%) | 81% | 3d ago | n/a |  |
| 267 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 83% | 14d ago | n/a |  |
| 268 | [ ] | Portal: Revolution (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 100% | 5d ago | n/a |  |
| 269 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 65% | 9d ago | n/a |  |
| 270 | [ ] | Cities: Skylines (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 70% | 18d ago | n/a | [#233](https://github.com/GameNative/gamenative-compat/issues/233) |
| 271 | [ ] | Another World: 20th Anniversary Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | 73% | 18d ago | n/a |  |
| 272 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 83% | today | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 273 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 79% | today | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 274 | [ ] | CRUEL (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 90% | 15d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 275 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | 2d ago | n/a |  |
| 276 | [ ] | Assetto Corsa Competizione (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 82% | 7d ago | n/a |  |
| 277 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 80% | 6d ago | 80% |  |
| 278 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 92% | 9d ago | n/a |  |
| 279 | [ ] | Command & Conquer™ Red Alert™ 3 (STEAM) | 10 | 20 | 50% (last 20) | No graphics (38%) | 80% | 8d ago | n/a | [#327](https://github.com/GameNative/gamenative-compat/issues/327) |

## Recently recovered (355)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Grim Dawn (STEAM) | 392 | 2026-11-08 | 485 | 76% |  |
| 2 | [x] | Half-Life (STEAM) | 360 | 2026-11-09 | 613 | 69% |  |
| 3 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 268 | 2026-11-14 | 434 | 78% |  |
| 4 | [x] | MONSTER HUNTER RISE (STEAM) | 228 | 2026-11-17 | 519 | 62% |  |
| 5 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 222 | 2026-11-09 | 384 | 66% |  |
| 6 | [x] | Alan Wake (STEAM) | 206 | 2026-11-14 | 242 | 85% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 7 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 170 | 2026-11-09 | 227 | 92% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 8 | [x] | Geometry Dash (STEAM) | 168 | 2026-11-11 | 466 | 68% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 9 | [x] | BeamNG.drive (STEAM) | 168 | 2026-11-09 | 211 | 62% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 10 | [x] | DRAGON BALL FighterZ (STEAM) | 146 | 2026-11-01 | 197 | 85% | [#9](https://github.com/GameNative/gamenative-compat/issues/9) |
| 11 | [x] | Minecraft Dungeons II (STEAM) | 134 | 2026-11-09 | 153 | 62% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 12 | [x] | Team Fortress 2 (STEAM) | 131 | 2026-11-09 | 228 | 78% |  |
| 13 | [x] | Sid Meier's Civilization V (STEAM) | 130 | 2026-11-10 | 149 | 64% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 14 | [x] | Castlevania Advance Collection (STEAM) | 129 | 2026-11-09 | 209 | 88% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 15 | [x] | BioShock (STEAM) | 128 | 2026-11-09 | 268 | 70% |  |
| 16 | [x] | Call of Duty: Black Ops (STEAM) | 127 | 2026-11-13 | 153 | 24% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 17 | [x] | Spelunky 2 (STEAM) | 126 | 2026-11-01 | 193 | 92% | [#8](https://github.com/GameNative/gamenative-compat/issues/8) |
| 18 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 125 | 2026-11-29 | 181 | 64% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 19 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 161 | 79% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 20 | [x] | Euro Truck Simulator 2 (STEAM) | 118 | 2026-11-23 | 207 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 21 | [x] | Mirror's Edge (STEAM) | 97 | 2026-11-09 | 164 | 70% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 22 | [x] | Cave Story+ (STEAM) | 95 | 2026-11-09 | 103 | 75% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 23 | [x] | Assassin's Creed II (STEAM) | 92 | 2026-11-10 | 97 | 69% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 24 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 88 | 2026-11-09 | 131 | 88% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 25 | [x] | The Witcher: Enhanced Edition (STEAM) | 85 | 2026-11-09 | 110 | 70% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 26 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 80 | 2026-11-15 | 125 | 90% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 27 | [x] | Fallout: New Vegas PCR (STEAM) | 80 | 2026-11-20 | 110 | 71% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 28 | [x] | Moonstone Island (STEAM) | 80 | 2026-11-09 | 107 | 83% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 29 | [x] | DOOM 3: BFG Edition (STEAM) | 79 | 2026-11-09 | 123 | 74% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 30 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 78 | 2026-11-23 | 99 | 71% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 31 | [x] | FINAL FANTASY XIII-2 (STEAM) | 78 | 2026-11-09 | 81 | 81% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 32 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 77 | 2026-11-09 | 121 | 68% |  |
| 33 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 75 | 2026-11-09 | 119 | 68% |  |
| 34 | [x] | Necesse (STEAM) | 74 | 2026-11-22 | 84 | 68% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 35 | [x] | Order of the Sinking Star (STEAM) | 70 | 2026-11-09 | 109 | 61% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 36 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 70 | 2026-11-09 | 88 | 98% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 37 | [x] | Brawlhalla (STEAM) | 68 | 2026-11-09 | 133 | 69% |  |
| 38 | [x] | Stardew Valley (GOG) | 68 | 2026-11-11 | 116 | 84% |  |
| 39 | [x] | Grand Theft Auto V (EPIC) | 68 | 2026-11-09 | 72 | 78% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 40 | [x] | The Sims™ 4 (STEAM) | 67 | 2026-11-09 | 94 | 60% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 41 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 82 | 82% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 42 | [x] | Psychonauts (STEAM) | 63 | 2026-11-09 | 129 | 90% |  |
| 43 | [x] | Vital Shell (STEAM) | 61 | 2026-11-09 | 111 | 87% |  |
| 44 | [x] | Spyro™ Reignited Trilogy (STEAM) | 61 | 2026-11-09 | 108 | 82% |  |
| 45 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 96 | 78% |  |
| 46 | [x] | Age of Empires II: Definitive Edition (STEAM) | 61 | 2026-11-10 | 82 | 66% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 47 | [x] | Detroit: Become Human (STEAM) | 61 | 2026-11-29 | 65 | 64% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 48 | [x] | Ballionaire (STEAM) | 60 | 2026-11-09 | 110 | 85% |  |
| 49 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 95 | 68% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 50 | [x] | GRID (STEAM) | 60 | 2026-11-21 | 77 | 48% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 51 | [x] | Disgaea 5 Complete (STEAM) | 59 | 2026-11-09 | 67 | 93% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 52 | [x] | Quake (STEAM) | 58 | 2026-11-09 | 181 | 67% |  |
| 53 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 58 | 2026-11-29 | 78 | 63% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 54 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 57 | 2026-11-09 | 96 | 61% |  |
| 55 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 57 | 2026-11-09 | 96 | 95% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 56 | [x] | Need for Speed: Hot Pursuit (STEAM) | 57 | 2026-11-09 | 91 | 67% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 57 | [x] | Borderlands 3 (STEAM) | 55 | 2026-11-09 | 87 | 94% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 58 | [x] | American Truck Simulator (STEAM) | 54 | 2026-11-09 | 92 | 63% |  |
| 59 | [x] | Fable - The Lost Chapters (STEAM) | 54 | 2026-11-09 | 90 | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 60 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 54 | 2026-11-25 | 67 | 84% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 61 | [x] | Call of Duty: World at War (STEAM) | 53 | 2026-11-09 | 74 | 73% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 62 | [x] | FINAL FANTASY XIII (STEAM) | 52 | 2026-11-22 | 517 | 63% |  |
| 63 | [x] | Fallout (STEAM) | 51 | 2026-11-09 | 85 | 59% |  |
| 64 | [x] | Poppy Playtime (STEAM) | 50 | 2026-11-09 | 89 | 62% |  |
| 65 | [x] | eFootball™ (STEAM) | 50 | 2026-11-09 | 78 | 60% |  |
| 66 | [x] | ROB RUN (STEAM) | 50 | 2026-11-17 | 70 | 71% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 67 | [x] | MIO: Memories in Orbit (STEAM) | 49 | 2026-11-09 | 106 | 96% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 68 | [x] | Caravan SandWitch (EPIC) | 49 | 2026-11-09 | 102 | 64% |  |
| 69 | [x] | STEINS;GATE (STEAM) | 48 | 2026-11-09 | 80 | 83% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 70 | [x] | Firewatch (STEAM) | 47 | 2026-11-10 | 103 | 96% |  |
| 71 | [x] | Cyberpunk 2077 (GOG) | 47 | 2026-11-09 | 75 | 72% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 72 | [x] | Moonlighter (EPIC) | 47 | 2026-11-09 | 51 | 95% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 73 | [x] | Okami HD (STEAM) | 46 | 2026-11-09 | 87 | 96% |  |
| 74 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 76 | 74% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 75 | [x] | Sovereign Tower (STEAM) | 45 | 2026-11-09 | 101 | 82% |  |
| 76 | [x] | Oxygen Not Included (STEAM) | 45 | 2026-11-11 | 73 | 71% |  |
| 77 | [x] | A Plague Tale: Innocence (STEAM) | 45 | 2026-11-09 | 49 | 60% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 78 | [x] | Starbound (STEAM) | 44 | 2026-11-09 | 73 | 95% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 79 | [x] | TBH: Task Bar Hero (STEAM) | 44 | 2026-11-09 | 69 | 83% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 80 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 44 | 2026-11-09 | 62 | 75% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 81 | [x] | HELLDIVERS™ (STEAM) | 44 | 2026-11-30 | 57 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 82 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 52 | 64% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 83 | [x] | METAL SLUG 3 (STEAM) | 43 | 2026-11-24 | 55 | 62% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 84 | [x] | Metro 2033 (STEAM) | 42 | 2026-11-29 | 57 | 46% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 85 | [x] | Darksiders (STEAM) | 42 | 2026-11-09 | 55 | 77% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 86 | [x] | Sol Cesto (EPIC) | 41 | 2026-11-09 | 41 | 73% | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 87 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 39 | 2026-11-17 | 66 | 73% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 88 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 39 | 2026-11-09 | 59 | 96% |  |
| 89 | [x] | Call of Juarez Gunslinger (STEAM) | 39 | 2026-11-09 | 51 | 66% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 90 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 39 | 2026-11-09 | 45 | 100% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 91 | [x] | Gunfire Reborn (STEAM) | 39 | 2026-11-09 | 44 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 92 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 38 | 2026-11-09 | 75 | 82% |  |
| 93 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 38 | 2026-11-09 | 70 | 80% |  |
| 94 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 38 | 2026-11-09 | 66 | 81% |  |
| 95 | [x] | Overwatch® (STEAM) | 38 | 2026-11-10 | 43 | 86% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 96 | [x] | Borderlands: The Pre-Sequel (STEAM) | 37 | 2026-11-09 | 77 | 73% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 97 | [x] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 37 | 2026-11-29 | 73 | 19% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 98 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 37 | 2026-11-09 | 67 | 96% |  |
| 99 | [x] | Sonic Generations (STEAM) | 37 | 2026-11-09 | 44 | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 100 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 36 | 2026-11-09 | 67 | 86% |  |
| 101 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 36 | 2026-11-09 | 64 | 61% |  |
| 102 | [x] | L.A. Noire (STEAM) | 36 | 2026-11-24 | 47 | 74% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 103 | [x] | Being a DIK (STEAM) | 35 | 2026-11-09 | 78 | 67% |  |
| 104 | [x] | Darkest Dungeon® (EPIC) | 35 | 2026-11-09 | 74 | 91% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 105 | [x] | Age of Empires II (2013) (STEAM) | 35 | 2026-11-09 | 60 | 73% |  |
| 106 | [x] | CrossCode (GOG) | 35 | 2026-11-09 | 42 | 67% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 107 | [x] | Digimon World: Next Order (STEAM) | 34 | 2026-11-09 | 70 | 91% |  |
| 108 | [x] | SurrounDead (STEAM) | 34 | 2026-11-09 | 62 | 90% |  |
| 109 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 34 | 2026-11-09 | 58 | 70% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 110 | [x] | Aggelos (STEAM) | 34 | 2026-11-09 | 50 | 80% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 111 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 34 | 2026-11-19 | 36 | 84% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 112 | [x] | Amnesia: The Dark Descent (STEAM) | 33 | 2026-11-09 | 72 | 90% |  |
| 113 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 54 | 82% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 114 | [x] | Dead by Daylight (STEAM) | 33 | 2026-11-09 | 37 | 71% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 115 | [x] | COCOON (STEAM) | 32 | 2026-11-09 | 61 | 82% |  |
| 116 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 60 | 88% |  |
| 117 | [x] | Sonic Origins (STEAM) | 32 | 2026-11-09 | 57 | 79% |  |
| 118 | [x] | Street Fighter™ 6 (STEAM) | 32 | 2026-11-09 | 52 | 77% |  |
| 119 | [x] | Breathedge (STEAM) | 32 | 2026-11-23 | 46 | 78% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 120 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 31 | 2026-11-09 | 75 | 78% |  |
| 121 | [x] | Hearts of Iron IV (STEAM) | 31 | 2026-11-09 | 69 | 83% |  |
| 122 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 56 | 75% |  |
| 123 | [x] | Prince of Persia: The Sands of Time (STEAM) | 31 | 2026-11-09 | 53 | 83% |  |
| 124 | [x] | Max Payne (STEAM) | 31 | 2026-11-09 | 52 | 76% |  |
| 125 | [x] | Gauntlet™  (STEAM) | 31 | 2026-11-11 | 49 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 126 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 31 | 2026-11-09 | 36 | 91% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 127 | [x] | Monster Hunter Wilds (STEAM) | 31 | 2026-11-09 | 32 | 79% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 128 | [x] | Yume Nikki (STEAM) | 30 | 2026-11-20 | 57 | 60% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 129 | [x] | SnowRunner (STEAM) | 30 | 2026-11-09 | 41 | 81% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 130 | [x] | Supermarket Together (STEAM) | 30 | 2026-11-18 | 38 | 67% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 131 | [x] | Tomb Raider: Anniversary (STEAM) | 29 | 2026-11-09 | 57 | 62% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 132 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 29 | 2026-11-09 | 52 | 78% |  |
| 133 | [x] | Need for Speed™ Rivals (STEAM) | 29 | 2026-11-10 | 47 | 71% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 134 | [x] | FINAL FANTASY VII (2013) (STEAM) | 29 | 2026-11-09 | 46 | 48% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 135 | [x] | Plague Inc: Evolved (STEAM) | 29 | 2026-11-16 | 46 | 68% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 136 | [x] | Metro: Last Light Complete Edition (STEAM) | 29 | 2026-11-10 | 36 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 137 | [x] | Ace Attorney Investigations Collection (STEAM) | 28 | 2026-11-09 | 55 | 88% |  |
| 138 | [x] | Earthion (STEAM) | 28 | 2026-11-09 | 52 | 100% |  |
| 139 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 52 | 84% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 140 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 28 | 2026-11-09 | 47 | 78% |  |
| 141 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 28 | 2026-11-09 | 46 | 69% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 142 | [x] | Red Dead Redemption (STEAM) | 28 | 2026-11-09 | 31 | 49% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 143 | [x] | Resident Evil Revelations 2 (STEAM) | 27 | 2026-11-09 | 56 | 90% |  |
| 144 | [x] | Heavy Rain (STEAM) | 27 | 2026-11-09 | 47 | 90% |  |
| 145 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 27 | 2026-11-09 | 47 | 93% |  |
| 146 | [x] | Resident Evil Village (STEAM) | 27 | 2026-11-09 | 47 | 88% |  |
| 147 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 27 | 2026-11-09 | 41 | 81% |  |
| 148 | [x] | Yakuza: Like a Dragon (STEAM) | 27 | 2026-11-09 | 40 | 71% |  |
| 149 | [x] | Sable (EPIC) | 26 | 2026-11-29 | 64 | 60% |  |
| 150 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 26 | 2026-11-09 | 53 | 90% |  |
| 151 | [x] | XCOM 2 (STEAM) | 26 | 2026-11-09 | 49 | 68% |  |
| 152 | [x] | Zero Escape: The Nonary Games (STEAM) | 26 | 2026-11-09 | 42 | 69% |  |
| 153 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 37 | 88% |  |
| 154 | [x] | Elite Dangerous (STEAM) | 26 | 2026-11-29 | 26 | 64% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 155 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 91% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 156 | [x] | Hero Siege (STEAM) | 25 | 2026-11-09 | 44 | 88% |  |
| 157 | [x] | Secrets of Grindea (STEAM) | 25 | 2026-11-09 | 44 | 79% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 158 | [x] | Dead Rising 2 (STEAM) | 25 | 2026-11-09 | 42 | 83% |  |
| 159 | [x] | Palia (STEAM) | 25 | 2026-11-09 | 36 | 63% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 160 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 32 | 90% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 161 | [x] | My Summer Car (STEAM) | 24 | 2026-11-09 | 38 | 70% |  |
| 162 | [x] | Ratatan (STEAM) | 24 | 2026-11-09 | 36 | 88% |  |
| 163 | [x] | Mortal Kombat 11 (STEAM) | 24 | 2026-11-27 | 35 | 60% |  |
| 164 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 33 | 73% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 165 | [x] | Cyberpunk 2077 (EPIC) | 24 | 2026-11-29 | 26 | 61% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 166 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 23 | 2026-11-09 | 45 | 55% |  |
| 167 | [x] | Hatred (STEAM) | 23 | 2026-11-09 | 43 | 94% |  |
| 168 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 23 | 2026-11-09 | 39 | 90% |  |
| 169 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 39 | 82% |  |
| 170 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 35 | 64% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 171 | [x] | Ultimate Custom Night (STEAM) | 23 | 2026-11-29 | 35 | 62% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 172 | [x] | Capcom Arcade Stadium (STEAM) | 23 | 2026-11-09 | 33 | 74% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 173 | [x] | Hotline Miami (GOG) | 23 | 2026-11-18 | 31 | 73% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 174 | [x] | Skullgirls 2nd Encore (STEAM) | 22 | 2026-11-10 | 60 | 80% |  |
| 175 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 57 | 87% |  |
| 176 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 45 | 68% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 177 | [x] | Titanfall® 2 (STEAM) | 22 | 2026-11-09 | 41 | 71% |  |
| 178 | [x] | One-armed robber (STEAM) | 22 | 2026-11-09 | 38 | 72% |  |
| 179 | [x] | Return to Monkey Island (STEAM) | 22 | 2026-11-09 | 34 | 68% |  |
| 180 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 32 | 72% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 181 | [x] | Asphalt Legends  (STEAM) | 22 | 2026-11-29 | 26 | 65% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 182 | [x] | Crab Game (STEAM) | 22 | 2026-11-09 | 26 | 69% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 183 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 58 | 100% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 184 | [x] | Deponia (STEAM) | 21 | 2026-11-09 | 50 | 83% |  |
| 185 | [x] | Prince of Persia (GOG) | 21 | 2026-11-09 | 43 | 67% |  |
| 186 | [x] | Cat Mail Co. (STEAM) | 21 | 2026-11-09 | 40 | 92% |  |
| 187 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 21 | 2026-11-09 | 40 | 95% |  |
| 188 | [x] | Gambonanza (STEAM) | 21 | 2026-11-09 | 38 | 90% |  |
| 189 | [x] | Sorry We're Closed (EPIC) | 21 | 2026-11-29 | 36 | 56% |  |
| 190 | [x] | Opus Magnum (STEAM) | 21 | 2026-11-09 | 33 | 100% |  |
| 191 | [x] | Goose Goose Duck (STEAM) | 21 | 2026-11-18 | 31 | 79% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 192 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 47 | 88% |  |
| 193 | [x] | The Bazaar (STEAM) | 20 | 2026-11-09 | 44 | 81% |  |
| 194 | [x] | Worms W.M.D (STEAM) | 20 | 2026-11-09 | 37 | 96% |  |
| 195 | [x] | Control Ultimate Edition (GOG) | 20 | 2026-11-09 | 34 | 60% |  |
| 196 | [x] | Limbus Company (STEAM) | 20 | 2026-11-09 | 34 | 92% |  |
| 197 | [x] | Lucid Blocks (STEAM) | 20 | 2026-11-30 | 33 | 61% |  |
| 198 | [x] | Maneater (STEAM) | 20 | 2026-11-29 | 31 | 71% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 199 | [x] | Subnautica 2 (STEAM) | 20 | 2026-11-15 | 26 | 88% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 200 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 201 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 75% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 202 | [x] | Battle Brothers (STEAM) | 19 | 2026-11-09 | 40 | 82% |  |
| 203 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 38 | 77% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 204 | [x] | Tower and Sword of Succubus (STEAM) | 19 | 2026-11-09 | 37 | 75% |  |
| 205 | [x] | Big Walk (STEAM) | 19 | 2026-11-29 | 36 | 66% |  |
| 206 | [x] | Trailmakers (STEAM) | 19 | 2026-11-09 | 35 | 97% |  |
| 207 | [x] | Guildrun Demo (STEAM) | 19 | 2026-11-09 | 34 | 83% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 208 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 32 | 90% |  |
| 209 | [x] | GOD EATER RESURRECTION (STEAM) | 19 | 2026-11-09 | 32 | 86% |  |
| 210 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 28 | 81% |  |
| 211 | [x] | Torchlight II (EPIC) | 19 | 2026-11-09 | 27 | 79% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 212 | [x] | Beyond: Two Souls (STEAM) | 19 | 2026-11-30 | 27 | 60% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 213 | [x] | Crusader Kings III (STEAM) | 19 | 2026-11-18 | 23 | 85% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 214 | [x] | Assassin's Creed IV Black Flag (STEAM) | 19 | 2026-11-29 | 22 | 65% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 215 | [x] | Counter-Strike: Condition Zero (STEAM) | 18 | 2026-11-11 | 38 | 33% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 216 | [x] | Mirror's Edge™ (GOG) | 18 | 2026-11-13 | 36 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 217 | [x] | Capcom Fighting Collection 2 (STEAM) | 18 | 2026-11-09 | 36 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 218 | [x] | Pinball FX Classic (STEAM) | 18 | 2026-11-09 | 35 | 86% |  |
| 219 | [x] | Tabletop Simulator (STEAM) | 18 | 2026-11-09 | 31 | 74% |  |
| 220 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 18 | 2026-11-09 | 29 | 80% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 221 | [x] | CRUEL (STEAM) | 18 | 2026-11-09 | 28 | 90% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 222 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 18 | 2026-11-15 | 28 | 67% |  |
| 223 | [x] | Dead Island (STEAM) | 18 | 2026-11-09 | 27 | 89% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 224 | [x] | Stick It to the Stickman (STEAM) | 18 | 2026-11-09 | 26 | 95% |  |
| 225 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 226 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 227 | [x] | Crazy Taxi (STEAM) | 17 | 2026-11-10 | 42 | 79% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 228 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 17 | 2026-11-26 | 31 | 68% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 229 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 63% |  |
| 230 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-11-29 | 29 | 80% |  |
| 231 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 232 | [x] | Dark Sector (STEAM) | 17 | 2026-11-21 | 23 | 100% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 233 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 234 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 64% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 235 | [x] | Flotsam (EPIC) | 16 | 2026-11-20 | 38 | 40% |  |
| 236 | [x] | Backpack Battles (STEAM) | 16 | 2026-11-09 | 36 | 89% |  |
| 237 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 238 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 58% |  |
| 239 | [x] | Mafia II (Classic) (GOG) | 16 | 2026-11-24 | 26 | 85% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 240 | [x] | Warhammer 40,000: Boltgun (GOG) | 16 | 2026-11-13 | 25 | 86% |  |
| 241 | [x] | Timberborn (STEAM) | 16 | 2026-11-09 | 25 | 100% |  |
| 242 | [x] | Alabaster Dawn Demo (STEAM) | 16 | 2026-11-27 | 24 | 71% |  |
| 243 | [x] | Party Animals (STEAM) | 16 | 2026-11-09 | 24 | 75% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 244 | [x] | Yakuza 0 (GOG) | 16 | 2026-11-25 | 23 | 67% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 245 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 246 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 15 | 2026-11-11 | 36 | 79% |  |
| 247 | [x] | Akane (STEAM) | 15 | 2026-11-29 | 33 | n/a |  |
| 248 | [x] | Strider (STEAM) | 15 | 2026-11-20 | 31 | 64% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 249 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 25 | 91% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 250 | [x] | Invisible, Inc. (STEAM) | 15 | 2026-11-09 | 23 | 100% |  |
| 251 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 252 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 253 | [x] | Treasure of Nadia (GOG) | 15 | 2026-11-02 | 21 | 100% | [#413](https://github.com/GameNative/gamenative-compat/issues/413) |
| 254 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 255 | [x] | Styx: Master of Shadows (EPIC) | 14 | 2026-11-23 | 38 | 58% |  |
| 256 | [x] | sobosuba (STEAM) | 14 | 2026-11-09 | 36 | 89% |  |
| 257 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 30 | 65% |  |
| 258 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 14 | 2026-11-09 | 30 | 94% |  |
| 259 | [x] | Far Cry® (GOG) | 14 | 2026-11-03 | 29 | 85% |  |
| 260 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 28 | 100% |  |
| 261 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 262 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 85% |  |
| 263 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 90% |  |
| 264 | [x] | Horny Villa (STEAM) | 14 | 2026-11-09 | 24 | 85% |  |
| 265 | [x] | Sons Of The Forest (STEAM) | 14 | 2026-11-09 | 24 | 74% |  |
| 266 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 93% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 267 | [x] | Nex Machina (STEAM) | 14 | 2026-11-09 | 23 | 94% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 268 | [x] | Scrap Mechanic (STEAM) | 14 | 2026-11-09 | 23 | 80% |  |
| 269 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 21 | 88% |  |
| 270 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 21 | 85% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 271 | [x] | Tales of Zestiria (STEAM) | 14 | 2026-11-09 | 21 | 83% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 272 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 273 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 274 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 275 | [x] | This War of Mine (STEAM) | 13 | 2026-11-17 | 30 | 61% |  |
| 276 | [x] | Spooky's Jump Scare Mansion (STEAM) | 13 | 2026-11-25 | 29 | 70% |  |
| 277 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 27 | 77% |  |
| 278 | [x] | Revolution Idle (STEAM) | 13 | 2026-11-08 | 27 | 100% |  |
| 279 | [x] | Castle in the Clouds (STEAM) | 13 | 2026-11-09 | 26 | 67% |  |
| 280 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 92% |  |
| 281 | [x] | Katana ZERO (GOG) | 13 | 2026-11-24 | 25 | 60% |  |
| 282 | [x] | Far Far West (STEAM) | 13 | 2026-11-09 | 24 | 40% |  |
| 283 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-11-29 | 23 | 90% |  |
| 284 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 23 | 75% |  |
| 285 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 13 | 2026-11-29 | 22 | 65% |  |
| 286 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 287 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 288 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 21 | 94% |  |
| 289 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 93% |  |
| 290 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 291 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 292 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 20 | 100% |  |
| 293 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 34 | n/a |  |
| 294 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 29 | 76% |  |
| 295 | [x] | 12 is Better Than 6 (STEAM) | 12 | 2026-11-09 | 24 | n/a |  |
| 296 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 297 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 298 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 22 | 73% |  |
| 299 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 300 | [x] | Cities: Skylines (STEAM) | 12 | 2026-11-29 | 21 | 70% | [#233](https://github.com/GameNative/gamenative-compat/issues/233) |
| 301 | [x] | FATE (STEAM) | 12 | 2026-11-01 | 21 | 91% |  |
| 302 | [x] | Jazz Jackrabbit 2: The Secret Files (GOG) | 12 | 2026-11-05 | 20 | 100% |  |
| 303 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 304 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 305 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 73% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 306 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-11-29 | 25 | 61% |  |
| 307 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 74% |  |
| 308 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 23 | 79% |  |
| 309 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 310 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 21 | 80% |  |
| 311 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 312 | [x] | Another World: 20th Anniversary Edition (GOG) | 11 | 2026-11-21 | 20 | 73% |  |
| 313 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 314 | [x] | F1 2015 (STEAM) | 10 | 2026-11-05 | 30 | 91% |  |
| 315 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 86% |  |
| 316 | [x] | Blaster Master Zero (STEAM) | 10 | 2026-11-11 | 26 | 88% |  |
| 317 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 10 | 2026-11-09 | 25 | 88% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 318 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 29% |  |
| 319 | [x] | SWORN (STEAM) | 10 | 2026-11-09 | 25 | 100% |  |
| 320 | [x] | Intravenous 2 (STEAM) | 10 | 2026-11-09 | 24 | 96% |  |
| 321 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 23 | 95% |  |
| 322 | [x] | SKALD: Against the Black Priory (STEAM) | 10 | 2026-11-09 | 23 | 93% |  |
| 323 | [x] | Ready or Not (STEAM) | 10 | 2026-11-09 | 22 | 80% |  |
| 324 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 10 | 2026-11-09 | 21 | 90% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 325 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-11-18 | 20 | 83% |  |
| 326 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 327 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 328 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 329 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 330 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 331 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 23 | 66% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 332 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 333 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 9 | 2026-11-10 | 21 | 80% |  |
| 334 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 335 | [x] | Quake III Arena (STEAM) | 9 | 2026-11-03 | 20 | 27% |  |
| 336 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 337 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 338 | [x] | GRIP: Combat Racing (STEAM) | 8 | 2026-11-09 | 29 | 88% |  |
| 339 | [x] | WORLD OF FINAL FANTASY (STEAM) | 8 | 2026-11-09 | 24 | 88% |  |
| 340 | [x] | GRANDIA HD Remaster (STEAM) | 8 | 2026-11-09 | 22 | 93% |  |
| 341 | [x] | Aperture Desk Job (STEAM) | 8 | 2026-11-03 | 21 | n/a |  |
| 342 | [x] | BIT.TRIP Presents... Runner2: Future Legend of Rhythm Alien (STEAM) | 8 | 2026-11-01 | 21 | n/a |  |
| 343 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 69% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 344 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 345 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 346 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 78% |  |
| 347 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 348 | [x] | Lust Goddess (STEAM) | 7 | 2026-11-09 | 21 | 56% |  |
| 349 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 350 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 351 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 352 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 23 | 85% |  |
| 353 | [x] | Wizard of Legend (EPIC) | 6 | 2026-11-09 | 22 | 81% |  |
| 354 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 38% |  |
| 355 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 20 | 86% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
