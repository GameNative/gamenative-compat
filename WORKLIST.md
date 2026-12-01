# GameNative compatibility worklist

Generated: `2026-12-01T04:15:11.838Z` · Ratings since: `2026-09-02T04:15:11.838Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 112 |
| Probably does not work | 178 |
| Fix shipped, waiting for ratings | 17 |
| First launch fails | 272 |
| Mixed | 428 |
| Works | 1027 |
| Total | 2034 |

## Does not work (112)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 256 | 323 | 79% (since fix) | Does not open (91%) | 43% | today | 58% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 51 | 61 | 84% (14d) | Does not open (79%) | 33% | 1d ago | 68% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 47 | 54 | 87% (14d) | Does not open (86%) | 52% | 1d ago | 78% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 4 | [ ] | Mark of the Deep (EPIC) | 34 | 47 | 72% (14d) | Does not open (87%) | 42% | 1d ago | 83% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 5 | [ ] | Borderlands 2 (EPIC) | 27 | 32 | 84% (14d) | Does not open (81%) | 46% | 2d ago | 58% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 6 | [ ] | DREDGE (EPIC) | 24 | 30 | 80% (14d) | Does not open (81%) | 55% | today | 80% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] 2026-10-18 | Project Zomboid (STEAM) | 69 | 80 | 86% (since fix) | Does not open (66%) | 28% | today | 24% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 8 | [ ] | Hogwarts Legacy (EPIC) | 17 | 22 | 77% (14d) | Does not open (74%) | 45% | today | 93% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 9 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 16% | 4d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 10 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 34% | today | 55% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 11 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (59%) | 31% | today | 25% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 12 | [ ] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 14 | 20 | 70% (last 20) | Does not open (79%) | 47% | today | 79% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 13 | [ ] | Super Animal Royale (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 36% | today | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 14 | [ ] | Bloons TD 6 (EPIC) | 17 | 20 | 85% (last 20) | Does not open (80%) | 39% | today | 58% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 15 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (65%) | 40% | 1d ago | 73% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 16 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 39% | 5d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 17 | [ ] | Castlevania Anniversary Collection (EPIC) | 15 | 20 | 75% (last 20) | Does not open (74%) | 44% | 1d ago | 83% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 18 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 27% | 6d ago | n/a | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 19 | [ ] | Until Then (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 53% | today | 59% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 20 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 44% | 1d ago | 64% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 21 | [ ] | Sifu (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 42% | 2d ago | 88% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 22 | [ ] | Bad Cheese (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | 1d ago | 83% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 23 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 33% | 3d ago | 36% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 24 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (61%) | 54% | today | 90% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 25 | [ ] | VRChat (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 34% | 1d ago | 20% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 26 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | 12% | 1d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 27 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 10% | 1d ago | 12% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 28 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 7% | 3d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 29 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (last 20) | Does not open (65%) | 48% | 1d ago | 85% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 30 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 30 | 70% (since fix) | Does not open (78%) | 52% | 2d ago | 47% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 31 | [ ] | Call of Duty: Black Ops II (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 41% | 2d ago | 50% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 32 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 18 | 20 | 90% (last 20) | Does not open (90%) | 50% | 3d ago | 50% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 33 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (83%) | 43% | 2d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 34 | [ ] | Art of Rally (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 39% | 1d ago | 92% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 35 | [ ] | MapleStory (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 59% | today | 76% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 36 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 38% | 3d ago | 67% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 37 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (90%) | 10% | 17d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 38 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 8% | 3d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 39 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (77%) | 7% | today | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 40 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (65%) | 0% | 2d ago | n/a | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 41 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 25% | 12d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 42 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (81%) | 59% | 1d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 43 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 13% | 7d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 44 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 4% | 3d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 45 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 39% | 5d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 46 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 24% | 4d ago | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 47 | [ ] | Happy Wheels (STEAM) | 17 | 20 | 85% (last 20) | No graphics (52%) | 44% | 1d ago | 57% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 48 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (73%) | 18% | 9d ago | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 49 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 8% | 30d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 50 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 0% | 13d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 51 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | 55% | today | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 52 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 10d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 53 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 10% | 4d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 54 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (83%) | 8% | today | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 55 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (88%) | 58% | today | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 56 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | 2d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 57 | [ ] | Mafia: Definitive Edition (GOG) | 16 | 20 | 80% (last 20) | Does not open (91%) | 30% | 1d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 58 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 50% | 13d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 59 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (77%) | 9% | 4d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 60 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | 0% | 5d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 61 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 14% | 2d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 62 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 50% | 3d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 63 | [ ] | CODE VEIN (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 5% | 4d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 64 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 0% | 16d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 65 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 40% | 3d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 66 | [ ] | Rayman Legends (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 44% | 17d ago | n/a | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 67 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 8% | 2d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 68 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 47% | 10d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 69 | [ ] | Black Mesa (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 35% | 1d ago | 50% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 70 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (82%) | 40% | 2d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 71 | [ ] | Sonic Generations (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 58% | 4d ago | 64% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 72 | [ ] | Transformers: Fall of Cybertron (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 10% | 23d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 73 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 45% | 14d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 74 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (87%) | 20% | today | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 75 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 6% | 4d ago | 12% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 76 | [ ] | Rivals of Aether II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (53%) | 29% | 3d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 77 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (73%) | 57% | 8d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 78 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 33% | today | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 79 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 30% | 8d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 80 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 18% | 17d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 81 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 7% | 3d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 82 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 27% | 24d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 83 | [ ] | Spec Ops: The Line (STEAM) | 20 | 20 | 100% (last 20) | Does not open (58%) | 28% | 10d ago | n/a | [#61](https://github.com/GameNative/gamenative-compat/issues/61) |
| 84 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 52% | 2d ago | n/a | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 85 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 7% | today | n/a |  |
| 86 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 29% | 9d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 87 | [ ] | Assassin's Creed Brotherhood (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 53% | 8d ago | 73% | [#310](https://github.com/GameNative/gamenative-compat/issues/310) |
| 88 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 58% | 6d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 89 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | No graphics (59%) | 42% | today | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 90 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 0% | 9d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 91 | [ ] | Romestead (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 55% | today | 59% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 92 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 45% | 20d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 93 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 36% | 2d ago | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 94 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 29% | 4d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 95 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | Does not open (58%) | 37% | 4d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 96 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (55%) | 50% | 11d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 97 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 38% | 7d ago | 50% | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 98 | [ ] | Sheepy: A Short Adventure (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 35% | 1d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 99 | [ ] | Path of Exile 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 47% | 1d ago | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 100 | [ ] | Rune Factory 5 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 10% | 7d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 101 | [ ] | Mass Effect (2007) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 40% | today | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 102 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 15% | 10d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 103 | [ ] | Lost Planet: Extreme Condition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 36% | 16d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 104 | [ ] | Insaniquarium! Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 32% | today | 45% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 105 | [ ] | Far Cry 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 58% | 20d ago | n/a | [#215](https://github.com/GameNative/gamenative-compat/issues/215) |
| 106 | [ ] | Bodycam (STEAM) | 16 | 20 | 80% (last 20) | Does not open (58%) | 45% | 19d ago | n/a | [#554](https://github.com/GameNative/gamenative-compat/issues/554) |
| 107 | [ ] | TEKKEN 8 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 40% | 3d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 108 | [ ] | Barotrauma (STEAM) | 15 | 20 | 75% (last 20) | Does not open (95%) | 50% | 3d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 109 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 36% | today | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 110 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 33% | 7d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 111 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 55% | 3d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 112 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 29% | 7d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |

## Probably does not work (178)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Slay the Spire (STEAM) | 79 | 119 | 66% (14d) | Does not open (83%) | 52% | today | 78% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [ ] | Buckshot Roulette (STEAM) | 41 | 69 | 59% (14d) | Does not open (72%) | 54% | today | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 3 | [ ] | Horizon Chase Turbo (EPIC) | 30 | 47 | 64% (14d) | Does not open (79%) | 56% | today | 90% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 4 | [ ] | Counter-Strike 2 (STEAM) | 59 | 97 | 61% (since fix) | Does not open (67%) | 57% | 1d ago | 77% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 2d ago | n/a |  |
| 6 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 16 | 24 | 67% (14d) | Does not open (97%) | 47% | today | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 7 | [ ] | Absolute Drift (EPIC) | 15 | 29 | 52% (14d) | No graphics (61%) | 44% | today | 90% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 8 | [ ] | Metro 2033 Redux (STEAM) | 14 | 24 | 58% (14d) | Does not open (72%) | 46% | 3d ago | 47% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 9 | [ ] | Bully: Scholarship Edition (STEAM) | 14 | 25 | 56% (14d) | Does not open (71%) | 20% | today | 25% |  |
| 10 | [ ] | Owlboy (STEAM) | 14 | 27 | 52% (14d) | Does not open (79%) | 51% | 1d ago | 80% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 11 | [ ] | Saints Row 2 (STEAM) | 13 | 22 | 59% (14d) | Does not open (95%) | 32% | today | 39% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 12 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 12 | 20 | 60% (14d) | Does not open (77%) | 46% | today | 30% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 13 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 11 | 20 | 55% (14d) | Does not open (75%) | 46% | 2d ago | n/a |  |
| 14 | [ ] | Garry's Mod (STEAM) | 21 | 37 | 57% (since fix) | Does not open (80%) | 49% | today | 48% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 15 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | 27d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 16 | [ ] | BioShock Remastered (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 52% | 1d ago | 88% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 17 | [ ] | The Sims™ 4 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (91%) | 59% | 1d ago | 56% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 18 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 28d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 19 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 16 | 27 | 59% (since fix) | Does not open (85%) | 57% | 1d ago | 71% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 20 | [ ] | Catherine Classic (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (35%) | 53% | today | 90% |  |
| 21 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (80%) | n/a | 22d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 22 | [ ] | Cat Quest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (42%) | 46% | 2d ago | n/a |  |
| 23 | [ ] | Phasmophobia (STEAM) | 13 | 20 | 65% (last 20) | Does not open (66%) | 41% | today | 13% (drop) |  |
| 24 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 52% | 1d ago | n/a |  |
| 25 | [ ] | River City Girls (EPIC) | 12 | 20 | 60% (last 20) | Does not open (48%) | 50% | 2d ago | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 26 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 59% | 2d ago | 54% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 27 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (85%) | 45% | 2d ago | n/a | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 28 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 17 | 33 | 52% (since fix) | Does not open (82%) | 47% | 2d ago | 55% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 29 | [ ] | POSTAL 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 57% | today | 52% |  |
| 30 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | 47% | 4d ago | 77% |  |
| 31 | [ ] | Hi-Fi RUSH (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 43% | today | n/a | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 32 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 51% | 1d ago | 60% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 33 | [ ] | Darksiders Warmastered Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 49% | 1d ago | 95% |  |
| 34 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 51d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 35 | [ ] | Sonic Adventure™ 2  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 40% | today | 33% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 36 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 10d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 37 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 6d ago | n/a |  |
| 38 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 58% | today | 53% |  |
| 39 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 50% | 1d ago | 60% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 40 | [ ] | Gorilla Tag (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 16% | 3d ago | 13% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 41 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 17d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 42 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (88%) | n/a | 8d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 43 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | today | n/a |  |
| 44 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 35d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 33% | 4d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 4d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 47 | [ ] | Max Payne 3 (STEAM) | 8 | 13 | 62% (since fix) | Does not open (89%) | 52% | today | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 48 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (56%) | n/a | 34d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 49 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 20d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 50 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | n/a | today | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 51 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 51% | 5d ago | 46% |  |
| 52 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (51%) | 50% | 5d ago | 77% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 53 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (81%) | 46% | today | n/a |  |
| 54 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 10 | 20 | 50% (last 20) | Does not open (69%) | 56% | 1d ago | n/a |  |
| 55 | [ ] | Transistor (STEAM) | 6 | 12 | 50% (since fix) | Does not open (73%) | 42% | today | 36% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 56 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 24d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 57 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 51% | today | n/a |  |
| 58 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 30% | 3d ago | n/a |  |
| 59 | [ ] | Katana ZERO (GOG) | 13 | 20 | 65% (last 20) | Does not open (83%) | 58% | today | n/a |  |
| 60 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 43% | 3d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 61 | [ ] | Counter-Strike (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 35% | today | 40% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 62 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 32d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 63 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | n/a | 8d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 64 | [ ] | ARC Raiders (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | n/a | 14d ago | n/a | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 65 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (69%) | 40% | 2d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 66 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (75%) | n/a | 18d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 67 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 5d ago | n/a |  |
| 68 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 2d ago | n/a |  |
| 69 | [ ] | Fallout (GOG) | 12 | 20 | 60% (last 20) | Does not open (75%) | 21% | 1d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 70 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 38% | 2d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 71 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 56% | today | 64% |  |
| 72 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 47% | 2d ago | n/a |  |
| 73 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (69%) | n/a | 29d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 74 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 16d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 75 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | n/a | 5d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 76 | [ ] | BAJA: Edge of Control HD (STEAM) | 15 | 20 | 75% (last 20) | Does not open (100%) | n/a | 26d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 77 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 40% | 5d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 78 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 40d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 79 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 49d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 80 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 9d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 81 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (70%) | n/a | 3d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 82 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 29d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 83 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 20d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 84 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (72%) | n/a | 28d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 85 | [ ] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 52% | 4d ago | 83% |  |
| 86 | [ ] | Dead Space 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 28% | today | 24% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 87 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 51% | today | n/a |  |
| 88 | [ ] | STAR WARS Zero Company™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | n/a | 48d ago | n/a | [#107](https://github.com/GameNative/gamenative-compat/issues/107) |
| 89 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 2d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 90 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 59% | 1d ago | 60% |  |
| 91 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 49% | today | n/a |  |
| 92 | [ ] | Slow Roads (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (38%) | 30% | 2d ago | n/a |  |
| 93 | [ ] | STAR WARS™ Episode I Racer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | n/a | 17d ago | n/a | [#122](https://github.com/GameNative/gamenative-compat/issues/122) |
| 94 | [ ] | Isle of Reveries (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | n/a | 3d ago | n/a | [#254](https://github.com/GameNative/gamenative-compat/issues/254) |
| 95 | [ ] | Forza Horizon 6 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (58%) | n/a | 17d ago | n/a | [#138](https://github.com/GameNative/gamenative-compat/issues/138) |
| 96 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (76%) | n/a | 6d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 97 | [ ] | PRAGMATA (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | 2d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 98 | [ ] | BattleBit Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | n/a | 32d ago | n/a | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 99 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 5d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 100 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | Does not open (64%) | n/a | 44d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 101 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | today | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 102 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (53%) | n/a | today | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 103 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 37% | 14d ago | n/a | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 104 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (67%) | 51% | today | 67% |  |
| 105 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 20% | 2d ago | n/a |  |
| 106 | [ ] | Dragon's Dogma 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | n/a | 1d ago | n/a | [#177](https://github.com/GameNative/gamenative-compat/issues/177) |
| 107 | [ ] | Monster Hunter Rise: Sunbreak Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (50%) | n/a | 7d ago | n/a | [#318](https://github.com/GameNative/gamenative-compat/issues/318) |
| 108 | [ ] | Borderlands 2 RU (STEAM) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | 14d ago | n/a | [#217](https://github.com/GameNative/gamenative-compat/issues/217) |
| 109 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 34d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 110 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 6d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 111 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | Does not open (47%) | n/a | 34d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 112 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 41d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 113 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (33%) | n/a | 23d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 114 | [ ] | Magicka (STEAM) | 17 | 20 | 85% (last 20) | No graphics (61%) | n/a | 57d ago | n/a | [#191](https://github.com/GameNative/gamenative-compat/issues/191) |
| 115 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | n/a | 1d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 116 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | n/a | today | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 117 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 22d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 118 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | n/a | 15d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 119 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 3d ago | n/a |  |
| 120 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 36d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 121 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (68%) | n/a | 1d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 122 | [ ] | Resident Evil 3: Raccoon City Demo  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 24% | 3d ago | n/a |  |
| 123 | [ ] | Blood West (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 28% | 4d ago | n/a |  |
| 124 | [ ] | Wolfenstein 3D (STEAM) | 16 | 20 | 80% (last 20) | Does not open (56%) | n/a | 24d ago | n/a | [#200](https://github.com/GameNative/gamenative-compat/issues/200) |
| 125 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | 6d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 126 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 32% | 3d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 127 | [ ] | EVE Online (STEAM) | 16 | 20 | 80% (last 20) | No graphics (57%) | n/a | 3d ago | n/a | [#407](https://github.com/GameNative/gamenative-compat/issues/407) |
| 128 | [ ] | Gargoyles Remastered (AMAZON) | 15 | 20 | 75% (last 20) | Directx error (57%) | n/a | 1d ago | n/a |  |
| 129 | [ ] | SimCity 4 Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 21d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 130 | [ ] | DayZ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | n/a | 3d ago | n/a | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 131 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 43% | 3d ago | n/a |  |
| 132 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 33d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 133 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (71%) | n/a | 26d ago | n/a |  |
| 134 | [ ] | Fishing Planet (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 42% | 6d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 135 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 43% | 5d ago | n/a |  |
| 136 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 56% | 4d ago | n/a |  |
| 137 | [ ] | The Planet Crafter (STEAM) | 14 | 20 | 70% (last 20) | Graphics glitches (38%) | n/a | 4d ago | n/a | [#229](https://github.com/GameNative/gamenative-compat/issues/229) |
| 138 | [ ] | 3on3 FreeStyle: Rebound (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | n/a | 13d ago | n/a | [#410](https://github.com/GameNative/gamenative-compat/issues/410) |
| 139 | [ ] | PUBG: BATTLEGROUNDS (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | n/a | 11d ago | n/a |  |
| 140 | [ ] | Mortal Shell (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 24% | today | n/a |  |
| 141 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 32% | 2d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 142 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 18% | 5d ago | n/a |  |
| 143 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 30% | today | n/a |  |
| 144 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 25% | 1d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 145 | [ ] | Dying Light (EPIC) | 10 | 20 | 50% (last 20) | Does not open (77%) | 48% | 8d ago | 100% |  |
| 146 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (36%) | n/a | 12d ago | n/a |  |
| 147 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 9d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 148 | [ ] | Arcade Paradise (EPIC) | 13 | 20 | 65% (last 20) | Does not open (63%) | n/a | 17d ago | n/a |  |
| 149 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 55% | 6d ago | n/a |  |
| 150 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (100%) | n/a | 9d ago | n/a |  |
| 151 | [ ] | Sapphire Safari (GOG) | 13 | 20 | 65% (last 20) | Does not open (77%) | n/a | 11d ago | n/a | [#385](https://github.com/GameNative/gamenative-compat/issues/385) |
| 152 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (58%) | 48% | 7d ago | n/a |  |
| 153 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 47% | 31d ago | n/a |  |
| 154 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 31% | 1d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 155 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | n/a | today | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 156 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 12 | 20 | 60% (last 20) | Does not open (54%) | 50% | 4d ago | n/a |  |
| 157 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 1d ago | n/a |  |
| 158 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (56%) | n/a | 8d ago | n/a |  |
| 159 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 12d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 160 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 50% | 1d ago | n/a |  |
| 161 | [ ] | Human Resource Machine (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | n/a | 8d ago | n/a |  |
| 162 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 33% | 1d ago | 44% |  |
| 163 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (90%) | 52% | 6d ago | 25% (drop) |  |
| 164 | [ ] | Audiosurf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 10% | 1d ago | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 165 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 5d ago | n/a |  |
| 166 | [ ] | Wizardry: Proving Grounds of the Mad Overlord (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (64%) | n/a | 2d ago | n/a |  |
| 167 | [ ] | DAEMON X MACHINA (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 32% | 5d ago | n/a |  |
| 168 | [ ] | Turnip Boy Robs a Bank (EPIC) | 12 | 20 | 60% (last 20) | Does not open (80%) | 43% | 6d ago | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 169 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 33% | 2d ago | n/a |  |
| 170 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | n/a | 3d ago | n/a |  |
| 171 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | n/a | 3d ago | n/a |  |
| 172 | [ ] | Sandustry (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | n/a | 5d ago | n/a | [#113](https://github.com/GameNative/gamenative-compat/issues/113) |
| 173 | [ ] | Cities: Skylines (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | n/a | 19d ago | n/a | [#233](https://github.com/GameNative/gamenative-compat/issues/233) |
| 174 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 13d ago | n/a |  |
| 175 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 32% | 6d ago | n/a |  |
| 176 | [ ] | Allumeria (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | n/a | 9d ago | n/a | [#414](https://github.com/GameNative/gamenative-compat/issues/414) |
| 177 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 39% | 2d ago | n/a |  |
| 178 | [ ] | Trials Survivors (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 25d ago | n/a |  |

## Fix shipped, waiting for ratings (17)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Hogwarts Legacy (STEAM) | n/a | 9 | 4 | today | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 2 | Far Cry® 3 (STEAM) | n/a | 4 | 4 | 1d ago | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 3 | Peggle Deluxe (STEAM) | 2026-10-29 | 9 | 5 | 1d ago | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 4 | Trackmania (STEAM) | n/a | 5 | 0 | today | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 5 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 14d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | 2d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 6 | 5 | 1d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 8 | Scott Pilgrim vs The World (STEAM) | n/a | 7 | 6 | today | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 6 | 6 | 4d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | Watch_Dogs (STEAM) | n/a | 7 | 6 | 2d ago | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 11 | Grand Theft Auto III - The Definitive Edition (STEAM) | 2026-11-04 | 4 | 4 | 1d ago | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 12 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 4d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 2 | 1 | 3d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 3 | 3 | today | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 15 | Mirror's Edge™ Catalyst (STEAM) | 2026-11-04 | 2 | 2 | 8d ago | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 16 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 4 | 4 | 1d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 17 | Assassin's Creed Odyssey (STEAM) | n/a | 7 | 4 | today | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (272)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 83 | 97 | 86% (14d) | Does not open (60%) | 95% | today | 95% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 122 | 161 | 76% (since fix) | Does not open (88%) | 79% | today | 84% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 63 | 78 | 81% (14d) | Does not open (56%) | 85% | today | 88% |  |
| 4 | [ ] | Portal (STEAM) | 56 | 85 | 66% (14d) | Does not open (34%) | 90% | today | 96% |  |
| 5 | [ ] | Half-Life (STEAM) | 54 | 87 | 62% (14d) | Does not open (60%) | 69% | today | 67% |  |
| 6 | [ ] | Fallout 3 - Game of the Year Edition (STEAM) | 39 | 66 | 59% (14d) | Does not open (63%) | 66% | today | 70% |  |
| 7 | [ ] | MONSTER HUNTER RISE (STEAM) | 31 | 50 | 62% (14d) | Does not open (83%) | 62% | today | 63% |  |
| 8 | [ ] | ELDEN RING (STEAM) | 30 | 35 | 86% (14d) | Does not open (86%) | 65% | today | 70% |  |
| 9 | [ ] | Valheim (STEAM) | 57 | 108 | 53% (since fix) | No graphics (55%) | 83% | today | 83% |  |
| 10 | [ ] | ROB RUN (STEAM) | 28 | 41 | 68% (14d) | Does not open (84%) | 72% | today | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 11 | [ ] | Grand Theft Auto V (EPIC) | 25 | 25 | 100% (14d) | Does not open (87%) | 80% | today | 89% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 12 | [ ] | PEAK (STEAM) | 22 | 33 | 67% (14d) | Does not open (64%) | 82% | today | 85% |  |
| 13 | [ ] | Euro Truck Simulator 2 (STEAM) | 19 | 34 | 56% (14d) | Does not open (69%) | 65% | today | 70% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 14 | [ ] | Red Dead Redemption 2 (STEAM) | 36 | 52 | 69% (since fix) | Does not open (94%) | 87% | today | 88% |  |
| 15 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (40%) | 90% | today | 83% |  |
| 16 | [ ] | RimWorld (STEAM) | 17 | 29 | 59% (14d) | Does not open (48%) | 84% | today | 88% |  |
| 17 | [ ] | Noita (STEAM) | 15 | 25 | 60% (14d) | Does not open (56%) | 75% | today | 81% |  |
| 18 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 69% | today | 83% |  |
| 19 | [ ] | Tales of ARISE (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (67%) | 89% | today | 100% |  |
| 20 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 42 | 64% (since fix) | Does not open (77%) | 84% | today | 86% |  |
| 21 | [ ] | BeamNG.drive (STEAM) | 14 | 21 | 67% (14d) | Does not open (78%) | 61% | today | 68% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 22 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 14 | 22 | 64% (14d) | Controller issues (51%) | 60% | today | 56% |  |
| 23 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 93% | today | 93% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 24 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 96% | 3d ago | 90% |  |
| 25 | [ ] | Pathogenic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 63% | today | 50% |  |
| 26 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (92%) | 60% | 2d ago | n/a |  |
| 27 | [ ] | Diablo II: Resurrected – Infernal Edition (STEAM) | 38 | 71 | 54% (since fix) | Does not open (75%) | 69% | today | 91% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 28 | [ ] | One More Lawn (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 77% | today | 64% |  |
| 29 | [ ] | Dressmaker (STEAM) | 13 | 20 | 65% (14d) | Does not open (56%) | 69% | today | 70% |  |
| 30 | [ ] | Selaco (STEAM) | 13 | 22 | 59% (14d) | Does not open (89%) | 68% | today | 83% |  |
| 31 | [ ] | Grand Theft Auto: Vice City (STEAM) | 13 | 20 | 65% (14d) | Graphics glitches (36%) | 86% | today | 100% |  |
| 32 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (71%) | 75% | today | 75% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 33 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 15 | 20 | 75% (last 20) | No graphics (39%) | 69% | 2d ago | 58% |  |
| 34 | [ ] | Castlevania Advance Collection (STEAM) | 12 | 22 | 55% (14d) | Controller issues (96%) | 88% | today | 89% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 35 | [ ] | Quake (STEAM) | 12 | 20 | 60% (14d) | Does not open (58%) | 65% | today | 62% |  |
| 36 | [ ] | Assetto Corsa (STEAM) | 12 | 24 | 50% (14d) | Controller issues (45%) | 82% | today | 82% |  |
| 37 | [ ] | Resident Evil 4 (2005) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 74% | today | 94% |  |
| 38 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 89% | today | 93% |  |
| 39 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (49%) | 70% | today | 72% |  |
| 40 | [ ] | Moonstone Island (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (61%) | 80% | today | 71% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 41 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 85% | today | 83% |  |
| 42 | [ ] | CHRONO TRIGGER (STEAM) | 11 | 22 | 50% (14d) | Does not open (58%) | 94% | today | 98% |  |
| 43 | [ ] | Assassin's Creed (STEAM) | 11 | 20 | 55% (14d) | Controller issues (70%) | 83% | 1d ago | 94% |  |
| 44 | [ ] | Probably Stolen (STEAM) | 11 | 20 | 55% (14d) | Does not open (60%) | 84% | today | 89% |  |
| 45 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (45%) | 86% | today | 77% |  |
| 46 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 15 | 20 | 75% (last 20) | Does not open (77%) | 74% | today | 91% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 47 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (89%) | 98% | today | 100% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 48 | [ ] | Fallout: New Vegas PCR (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 71% | 1d ago | 94% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 49 | [ ] | Team Fortress 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 78% | 2d ago | 86% |  |
| 50 | [ ] | Library Of Ruina (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 88% | today | 83% |  |
| 51 | [ ] | Stardew Valley (GOG) | 13 | 20 | 65% (last 20) | Controller issues (62%) | 83% | 2d ago | n/a |  |
| 52 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (59%) | 90% | 4d ago | 80% |  |
| 53 | [ ] | Deadlock (STEAM) | 14 | 20 | 70% (last 20) | Does not open (51%) | 79% | today | 71% |  |
| 54 | [ ] | DOOM (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 91% | 1d ago | 93% |  |
| 55 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 67% | today | 57% |  |
| 56 | [ ] | Mortal Kombat X (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 94% | today | 100% |  |
| 57 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (54%) | 96% | 3d ago | 93% |  |
| 58 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 73% | 1d ago | 59% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 59 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 85% | today | n/a |  |
| 60 | [ ] | FINAL FANTASY (STEAM) | 15 | 20 | 75% (last 20) | Does not open (82%) | 78% | today | 88% |  |
| 61 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 76% | 6d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 62 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (65%) | 84% | today | 94% |  |
| 63 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 82% | today | 78% |  |
| 64 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 63% | 2d ago | 57% |  |
| 65 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 67% | 2d ago | n/a |  |
| 66 | [ ] | Devil May Cry 5 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (81%) | 82% | today | 75% |  |
| 67 | [ ] | Don't Starve Together (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 73% | 1d ago | 82% |  |
| 68 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (71%) | 95% | 1d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 69 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 80% | today | 100% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 70 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 84% | today | 84% |  |
| 71 | [ ] | Resident Evil 7 Biohazard (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 65% | today | 85% |  |
| 72 | [ ] | 80's OVERDRIVE (STEAM) | 10 | 20 | 50% (last 20) | No graphics (72%) | 81% | 3d ago | 86% |  |
| 73 | [ ] | 7 Days to Die (STEAM) | 10 | 20 | 50% (last 20) | Does not open (66%) | 84% | today | 90% |  |
| 74 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 81% | today | 82% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 75 | [ ] | Asterigos: Curse of the Stars (STEAM) | 15 | 20 | 75% (last 20) | Graphics glitches (73%) | 92% | today | n/a |  |
| 76 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 89% | 14d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 77 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 78% | 1d ago | 80% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 78 | [ ] | Chained Echoes (GOG) | 14 | 20 | 70% (last 20) | Does not open (60%) | 69% | 2d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 79 | [ ] | TBH: Task Bar Hero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 80% | today | 75% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 80 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 61% | 6d ago | n/a |  |
| 81 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 86% | 1d ago | 76% |  |
| 82 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 60% | today | 47% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 83 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (46%) | 86% | 3d ago | 100% |  |
| 84 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 67% | 2d ago | 62% |  |
| 85 | [ ] | Poppy Playtime (STEAM) | 13 | 20 | 65% (last 20) | Does not open (53%) | 62% | 4d ago | 71% |  |
| 86 | [ ] | Mini Motorways (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 68% | 1d ago | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 87 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 87% | 3d ago | 81% |  |
| 88 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 63% | 8d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 89 | [ ] | In Stars And Time (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (47%) | 85% | 1d ago | n/a |  |
| 90 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 78% | 1d ago | 83% |  |
| 91 | [ ] | Assassin's Creed II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 64% | 14d ago | 44% (drop) | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 92 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 84% | today | 80% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 93 | [ ] | Tails of Iron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 95% | 2d ago | 100% |  |
| 94 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 69% | 2d ago | 79% |  |
| 95 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (74%) | 73% | 13d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 96 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 62% | 1d ago | 73% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 97 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 72% | 3d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 98 | [ ] | Dota 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 77% | 6d ago | 90% |  |
| 99 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 76% | 5d ago | n/a |  |
| 100 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (92%) | 97% | today | 100% |  |
| 101 | [ ] | Stellar Blade™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (44%) | 86% | today | 97% |  |
| 102 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (47%) | 92% | 4d ago | n/a |  |
| 103 | [ ] | Titanfall® 2 (STEAM) | 9 | 16 | 56% (since fix) | Does not open (89%) | 70% | 2d ago | 92% |  |
| 104 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 70% | 1d ago | 85% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 105 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | 100% | 8d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 106 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (43%) | 81% | 7d ago | n/a |  |
| 107 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 70% | 1d ago | 63% |  |
| 108 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (74%) | 89% | 1d ago | 90% |  |
| 109 | [ ] | Dead by Daylight (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 72% | today | 50% (drop) | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 110 | [ ] | Ratatan (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 88% | 2d ago | n/a |  |
| 111 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 84% | today | 90% |  |
| 112 | [ ] | Max Payne (STEAM) | 13 | 20 | 65% (last 20) | No graphics (42%) | 76% | 2d ago | 60% |  |
| 113 | [ ] | Resident Evil Village (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 89% | 5d ago | 92% |  |
| 114 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 79% | 5d ago | 100% |  |
| 115 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | No graphics (50%) | 92% | today | n/a |  |
| 116 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 78% | 1d ago | n/a |  |
| 117 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 85% | 7d ago | 92% |  |
| 118 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 83% | 11d ago | n/a |  |
| 119 | [ ] | Elite Dangerous (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 67% | 10d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 120 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 91% | today | 100% |  |
| 121 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 63% | 4d ago | 77% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 122 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 84% | 17d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 123 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 72% | 3d ago | 80% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 124 | [ ] | CHRONO CROSS: THE RADICAL DREAMERS EDITION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (33%) | 96% | 1d ago | n/a |  |
| 125 | [ ] | Minecraft Dungeons (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 67% | 3d ago | 44% (drop) |  |
| 126 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 88% | 2d ago | 85% |  |
| 127 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 100% | 1d ago | 100% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 128 | [ ] | Watch_Dogs 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (97%) | 65% | 2d ago | n/a | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 129 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (72%) | 88% | 1d ago | n/a |  |
| 130 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 76% | 1d ago | 73% |  |
| 131 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 81% | today | 92% |  |
| 132 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 70% | today | n/a |  |
| 133 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 81% | today | n/a |  |
| 134 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 91% | today | n/a |  |
| 135 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 62% | 3d ago | 91% |  |
| 136 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 60% | today | 58% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 137 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (67%) | 62% | 1d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 138 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 88% | 6d ago | n/a |  |
| 139 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 74% | 4d ago | n/a |  |
| 140 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (62%) | 77% | today | 78% |  |
| 141 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 75% | 9d ago | 76% |  |
| 142 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 79% | 2d ago | n/a |  |
| 143 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (41%) | 87% | 5d ago | 100% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 144 | [ ] | OCTOPATH TRAVELER 0 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 95% | 3d ago | 96% |  |
| 145 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 97% | 3d ago | n/a |  |
| 146 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 85% | 18d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 147 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 92% | today | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 148 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (64%) | 75% | 2d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 149 | [ ] | Call of Juarez Gunslinger (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 69% | 20d ago | n/a | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 150 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 7d ago | n/a |  |
| 151 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 71% | 2d ago | n/a |  |
| 152 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 78% | 2d ago | 77% |  |
| 153 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 63% | 1d ago | n/a |  |
| 154 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (46%) | 63% | 1d ago | n/a |  |
| 155 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 5 | 10 | 50% (since fix) | Does not open (74%) | 65% | 6d ago | 60% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 156 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 62% | 2d ago | 73% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 157 | [ ] | Aggelos (STEAM) | 16 | 20 | 80% (last 20) | No graphics (70%) | 75% | 1d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 158 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 95% | 24d ago | n/a |  |
| 159 | [ ] | Metro: Last Light Complete Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 71% | 1d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 160 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 64% | today | n/a |  |
| 161 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 68% | 10d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 162 | [ ] | Tower and Sword of Succubus (STEAM) | 13 | 20 | 65% (last 20) | No graphics (88%) | 83% | 2d ago | n/a |  |
| 163 | [ ] | DRAPLINE (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 93% | 3d ago | n/a |  |
| 164 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 64% | 5d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 165 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 76% | today | 81% |  |
| 166 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (46%) | 97% | today | n/a |  |
| 167 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (57%) | 90% | 9d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 168 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 81% | 11d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 169 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (76%) | 71% | 2d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 170 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (91%) | 77% | 1d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 171 | [ ] | Necesse (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 72% | today | n/a | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 172 | [ ] | Escape from Duckov (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 94% | 1d ago | 89% |  |
| 173 | [ ] | Combolands: Roguelike Citybuilder (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 90% | 6d ago | n/a |  |
| 174 | [ ] | Dishonored - Definitive Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 81% | today | n/a |  |
| 175 | [ ] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 71% | 19d ago | n/a | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 176 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (75%) | 67% | 2d ago | n/a |  |
| 177 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 82% | 5d ago | n/a |  |
| 178 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 92% | 1d ago | 100% |  |
| 179 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 67% | 1d ago | n/a |  |
| 180 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 65% | 5d ago | n/a |  |
| 181 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 83% | 8d ago | n/a |  |
| 182 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 75% | 4d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 183 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 100% | 21d ago | n/a |  |
| 184 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 69% | today | 85% |  |
| 185 | [ ] | Warframe (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 81% | 2d ago | 88% |  |
| 186 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 11d ago | n/a |  |
| 187 | [ ] | METAL SLUG 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 62% | 7d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 188 | [ ] | Asphalt Legends  (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 65% | 10d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 189 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 62% | 2d ago | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 190 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 64% | 25d ago | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 191 | [ ] | Russian Fishing 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 61% | 5d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 192 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (62%) | 65% | 1d ago | n/a | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 193 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 85% | 4d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 194 | [ ] | DOOM 3: BFG Edition (GOG) | 15 | 20 | 75% (last 20) | No graphics (53%) | 100% | today | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 195 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 75% | 9d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 196 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 78% | 3d ago | n/a | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 197 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (62%) | 81% | 2d ago | n/a |  |
| 198 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (76%) | 95% | 6d ago | n/a |  |
| 199 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 84% | 2d ago | 60% |  |
| 200 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 11 | 20 | 55% (last 20) | No graphics (78%) | 93% | 1d ago | n/a |  |
| 201 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (69%) | 86% | 8d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 202 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 73% | 8d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 203 | [ ] | Subnautica 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 88% | 6d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 204 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 100% | 20d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 205 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 72% | 5d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 206 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | 4d ago | n/a |  |
| 207 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 67% | 4d ago | n/a |  |
| 208 | [ ] | Secrets of Grindea (STEAM) | 12 | 20 | 60% (last 20) | Does not open (62%) | 79% | today | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 209 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 90% | 1d ago | 79% |  |
| 210 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (55%) | 91% | 1d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 211 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | 69% | 1d ago | 85% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 212 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 88% | 5d ago | n/a |  |
| 213 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 5d ago | n/a |  |
| 214 | [ ] | Turbo Overkill (STEAM) | 12 | 20 | 60% (last 20) | No graphics (91%) | 100% | today | n/a |  |
| 215 | [ ] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 76% | today | 79% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 216 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 83% | 2d ago | n/a |  |
| 217 | [x] 2026-10-18 | Diablo® IV (STEAM) | 7 | 12 | 58% (since fix) | Does not open (61%) | 83% | 1d ago | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 218 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 100% | 8d ago | n/a |  |
| 219 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 76% | 7d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 220 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 67% | 2d ago | n/a |  |
| 221 | [ ] | SnowRunner (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 86% | 1d ago | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 222 | [ ] | Nex Machina (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 94% | 4d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 223 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 60% | 11d ago | n/a |  |
| 224 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 100% | 7d ago | n/a |  |
| 225 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | 100% | 5d ago | n/a |  |
| 226 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 82% | 19d ago | n/a |  |
| 227 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 92% | 13d ago | n/a |  |
| 228 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 91% | 4d ago | n/a | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 229 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (78%) | 69% | 5d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 230 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 61% | 2d ago | n/a |  |
| 231 | [ ] | Capcom Fighting Collection (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 85% | 4d ago | n/a | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 232 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 82% | 1d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 233 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 89% | 2d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 234 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 5d ago | n/a |  |
| 235 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 76% | 8d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 236 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 82% | 1d ago | n/a |  |
| 237 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 61% | 1d ago | n/a |  |
| 238 | [ ] | Divinum (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 77% | 1d ago | n/a |  |
| 239 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 79% | 8d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 240 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 79% | 2d ago | n/a |  |
| 241 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 93% | 23d ago | n/a |  |
| 242 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (54%) | 82% | today | n/a |  |
| 243 | [ ] | GOD EATER RESURRECTION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 86% | 4d ago | n/a |  |
| 244 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 80% | 3d ago | n/a |  |
| 245 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 90% | today | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 246 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (58%) | 100% | 1d ago | n/a |  |
| 247 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 83% | 2d ago | 80% |  |
| 248 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 71% | 10d ago | n/a |  |
| 249 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 74% | 5d ago | n/a |  |
| 250 | [ ] | Warhammer 40,000: Boltgun (GOG) | 12 | 20 | 60% (last 20) | Does not open (75%) | 92% | 18d ago | n/a |  |
| 251 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 73% | 4d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 252 | [ ] | Disgaea 4 Complete+ (STEAM) | 12 | 20 | 60% (last 20) | No graphics (43%) | 100% | 8d ago | n/a | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 253 | [ ] | Scrap Mechanic (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 80% | 1d ago | n/a |  |
| 254 | [ ] | Forgive Me Father (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 73% | 3d ago | n/a |  |
| 255 | [ ] | SILENT HILL 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 95% | 3d ago | n/a |  |
| 256 | [ ] | War of Dots (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 82% | 8d ago | n/a | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 257 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (77%) | 91% | today | n/a |  |
| 258 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | 91% | 9d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 259 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 73% | today | 79% |  |
| 260 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 74% | 1d ago | n/a |  |
| 261 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 75% | 11d ago | n/a |  |
| 262 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 82% | 15d ago | n/a |  |
| 263 | [ ] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 84% | 4d ago | n/a |  |
| 264 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 65% | 10d ago | n/a |  |
| 265 | [ ] | Another World: 20th Anniversary Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | 73% | 19d ago | n/a |  |
| 266 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 82% | 1d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 267 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | 3d ago | n/a |  |
| 268 | [ ] | Assetto Corsa Competizione (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 78% | 8d ago | n/a |  |
| 269 | [ ] | Goose Goose Duck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 72% | 1d ago | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 270 | [ ] | Portal: Revolution (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 100% | today | n/a |  |
| 271 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 81% | today | 83% |  |
| 272 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 83% | 10d ago | n/a |  |

## Recently recovered (352)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Grim Dawn (STEAM) | 390 | 2026-11-08 | 482 | 77% |  |
| 2 | [x] | Half-Life (STEAM) | 354 | 2026-11-09 | 611 | 69% |  |
| 3 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 268 | 2026-11-14 | 435 | 78% |  |
| 4 | [x] | MONSTER HUNTER RISE (STEAM) | 232 | 2026-11-17 | 518 | 62% |  |
| 5 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 222 | 2026-11-09 | 379 | 66% |  |
| 6 | [x] | Alan Wake (STEAM) | 204 | 2026-11-14 | 239 | 87% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 7 | [x] | BeamNG.drive (STEAM) | 170 | 2026-11-09 | 213 | 61% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 8 | [x] | Geometry Dash (STEAM) | 169 | 2026-11-11 | 471 | 69% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 9 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 164 | 2026-11-09 | 217 | 93% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 10 | [x] | DRAGON BALL FighterZ (STEAM) | 142 | 2026-11-01 | 193 | 84% | [#9](https://github.com/GameNative/gamenative-compat/issues/9) |
| 11 | [x] | Minecraft Dungeons II (STEAM) | 134 | 2026-11-09 | 154 | 60% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 12 | [x] | Team Fortress 2 (STEAM) | 131 | 2026-11-09 | 228 | 78% |  |
| 13 | [x] | Sid Meier's Civilization V (STEAM) | 130 | 2026-11-10 | 152 | 64% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 14 | [x] | Castlevania Advance Collection (STEAM) | 129 | 2026-11-09 | 208 | 88% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 15 | [x] | BioShock (STEAM) | 128 | 2026-11-09 | 268 | 69% |  |
| 16 | [x] | Spelunky 2 (STEAM) | 126 | 2026-11-01 | 196 | 93% | [#8](https://github.com/GameNative/gamenative-compat/issues/8) |
| 17 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 125 | 2026-11-29 | 184 | 69% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 18 | [x] | Call of Duty: Black Ops (STEAM) | 125 | 2026-11-13 | 151 | 25% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 19 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 80% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 20 | [x] | Euro Truck Simulator 2 (STEAM) | 115 | 2026-11-23 | 203 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 21 | [x] | Cave Story+ (STEAM) | 95 | 2026-11-09 | 103 | 78% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 22 | [x] | Mirror's Edge (STEAM) | 92 | 2026-11-09 | 160 | 69% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 23 | [x] | Assassin's Creed II (STEAM) | 90 | 2026-11-10 | 94 | 64% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 24 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 88 | 2026-11-09 | 131 | 86% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 25 | [x] | The Witcher: Enhanced Edition (STEAM) | 83 | 2026-11-09 | 108 | 71% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 26 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 80 | 2026-11-15 | 125 | 90% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 27 | [x] | Fallout: New Vegas PCR (STEAM) | 80 | 2026-11-20 | 110 | 71% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 28 | [x] | Moonstone Island (STEAM) | 79 | 2026-11-09 | 107 | 80% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 29 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 127 | 74% |  |
| 30 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 78 | 2026-11-23 | 100 | 74% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 31 | [x] | DOOM 3: BFG Edition (STEAM) | 77 | 2026-11-09 | 120 | 73% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 32 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 79 | 81% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 33 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 73 | 2026-11-09 | 116 | 70% |  |
| 34 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 72 | 2026-11-09 | 89 | 98% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 35 | [x] | Necesse (STEAM) | 71 | 2026-11-22 | 81 | 72% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 36 | [x] | Grand Theft Auto V (EPIC) | 71 | 2026-11-09 | 75 | 80% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 37 | [x] | Order of the Sinking Star (STEAM) | 70 | 2026-11-09 | 110 | 61% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 38 | [x] | Brawlhalla (STEAM) | 68 | 2026-11-09 | 132 | 67% |  |
| 39 | [x] | Stardew Valley (GOG) | 68 | 2026-11-11 | 116 | 83% |  |
| 40 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 82 | 83% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 41 | [x] | Psychonauts (STEAM) | 63 | 2026-11-09 | 129 | 91% |  |
| 42 | [x] | Spyro™ Reignited Trilogy (STEAM) | 61 | 2026-11-09 | 108 | 83% |  |
| 43 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 96 | 77% |  |
| 44 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 94 | 68% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 45 | [x] | GRID (STEAM) | 60 | 2026-11-21 | 77 | 48% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 46 | [x] | Detroit: Become Human (STEAM) | 60 | 2026-11-29 | 63 | 62% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 47 | [x] | Quake (STEAM) | 59 | 2026-11-09 | 184 | 65% |  |
| 48 | [x] | Ballionaire (STEAM) | 59 | 2026-11-09 | 110 | 85% |  |
| 49 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 59 | 2026-11-09 | 98 | 60% |  |
| 50 | [x] | Borderlands 3 (STEAM) | 59 | 2026-11-09 | 93 | 94% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 51 | [x] | Age of Empires II: Definitive Edition (STEAM) | 59 | 2026-11-10 | 81 | 67% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 52 | [x] | Need for Speed: Hot Pursuit (STEAM) | 57 | 2026-11-09 | 92 | 72% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 53 | [x] | Disgaea 5 Complete (STEAM) | 57 | 2026-11-09 | 65 | 89% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 54 | [x] | American Truck Simulator (STEAM) | 56 | 2026-11-09 | 95 | 64% |  |
| 55 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 56 | 2026-11-09 | 95 | 95% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 56 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 56 | 2026-11-29 | 76 | 65% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 57 | [x] | ROB RUN (STEAM) | 55 | 2026-11-17 | 75 | 72% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 58 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 55 | 2026-11-25 | 68 | 84% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 59 | [x] | Vital Shell (STEAM) | 54 | 2026-11-09 | 104 | 85% |  |
| 60 | [x] | Fable - The Lost Chapters (STEAM) | 54 | 2026-11-09 | 89 | 87% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 61 | [x] | Call of Duty: World at War (STEAM) | 53 | 2026-11-09 | 73 | 72% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 62 | [x] | FINAL FANTASY XIII (STEAM) | 52 | 2026-11-22 | 463 | 63% |  |
| 63 | [x] | MIO: Memories in Orbit (STEAM) | 49 | 2026-11-09 | 105 | 94% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 64 | [x] | Caravan SandWitch (EPIC) | 49 | 2026-11-09 | 100 | 67% |  |
| 65 | [x] | Poppy Playtime (STEAM) | 48 | 2026-11-09 | 86 | 62% |  |
| 66 | [x] | STEINS;GATE (STEAM) | 48 | 2026-11-09 | 80 | 80% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 67 | [x] | Firewatch (STEAM) | 46 | 2026-11-10 | 102 | 96% |  |
| 68 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 76 | 79% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 69 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 73 | 71% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 70 | [x] | Moonlighter (EPIC) | 46 | 2026-11-09 | 50 | 95% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 71 | [x] | Okami HD (STEAM) | 45 | 2026-11-09 | 85 | 96% |  |
| 72 | [x] | Oxygen Not Included (STEAM) | 45 | 2026-11-11 | 73 | 72% |  |
| 73 | [x] | HELLDIVERS™ (STEAM) | 45 | 2026-11-30 | 58 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 74 | [x] | Borderlands GOTY (STEAM) | 45 | 2026-12-01 | 55 | 64% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 75 | [x] | Sovereign Tower (STEAM) | 44 | 2026-11-09 | 97 | 84% |  |
| 76 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 44 | 2026-11-09 | 61 | 76% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 77 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 52 | 65% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 78 | [x] | Starbound (STEAM) | 43 | 2026-11-09 | 71 | 95% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 79 | [x] | TBH: Task Bar Hero (STEAM) | 43 | 2026-11-09 | 69 | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 80 | [x] | METAL SLUG 3 (STEAM) | 43 | 2026-11-24 | 55 | 62% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 81 | [x] | Metro 2033 (STEAM) | 42 | 2026-11-29 | 59 | 54% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 82 | [x] | Darksiders (STEAM) | 41 | 2026-11-09 | 54 | 76% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 83 | [x] | Sol Cesto (EPIC) | 40 | 2026-11-09 | 40 | 73% | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 84 | [x] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 39 | 2026-11-29 | 76 | 18% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 85 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 39 | 2026-11-17 | 66 | 78% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 86 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 39 | 2026-11-09 | 59 | 92% |  |
| 87 | [x] | Call of Juarez Gunslinger (STEAM) | 39 | 2026-11-09 | 51 | 69% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 88 | [x] | Gunfire Reborn (STEAM) | 39 | 2026-11-09 | 45 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 89 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 38 | 2026-11-09 | 76 | 77% |  |
| 90 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 38 | 2026-11-09 | 66 | 82% |  |
| 91 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 38 | 2026-11-09 | 44 | 100% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 92 | [x] | Overwatch® (STEAM) | 38 | 2026-11-10 | 43 | 86% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 93 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 36 | 2026-11-09 | 68 | 80% |  |
| 94 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 36 | 2026-11-09 | 65 | 86% |  |
| 95 | [x] | L.A. Noire (STEAM) | 36 | 2026-11-24 | 47 | 72% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 96 | [x] | Being a DIK (STEAM) | 35 | 2026-11-09 | 77 | 72% |  |
| 97 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 35 | 2026-11-09 | 63 | 61% |  |
| 98 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 35 | 2026-11-09 | 61 | 93% |  |
| 99 | [x] | Borderlands: The Pre-Sequel (STEAM) | 34 | 2026-11-09 | 75 | 71% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 100 | [x] | Digimon World: Next Order (STEAM) | 34 | 2026-11-09 | 70 | 91% |  |
| 101 | [x] | Russian Fishing 4 (STEAM) | 34 | 2026-12-01 | 40 | 61% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 102 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 34 | 2026-11-19 | 36 | 84% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 103 | [x] | Amnesia: The Dark Descent (STEAM) | 33 | 2026-11-09 | 69 | 90% |  |
| 104 | [x] | SurrounDead (STEAM) | 33 | 2026-11-09 | 61 | 89% |  |
| 105 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 33 | 2026-11-09 | 57 | 67% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 106 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 54 | 85% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 107 | [x] | COCOON (STEAM) | 32 | 2026-11-09 | 62 | 83% |  |
| 108 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 58 | 87% |  |
| 109 | [x] | Sonic Origins (STEAM) | 32 | 2026-11-09 | 57 | 77% |  |
| 110 | [x] | Age of Empires II (2013) (STEAM) | 32 | 2026-11-09 | 56 | 76% |  |
| 111 | [x] | Street Fighter™ 6 (STEAM) | 32 | 2026-11-09 | 52 | 75% |  |
| 112 | [x] | Aggelos (STEAM) | 32 | 2026-11-09 | 48 | 75% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 113 | [x] | Breathedge (STEAM) | 32 | 2026-11-23 | 46 | 75% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 114 | [x] | Darkest Dungeon® (EPIC) | 31 | 2026-11-09 | 71 | 89% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 115 | [x] | CrossCode (GOG) | 31 | 2026-11-09 | 38 | 71% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 116 | [x] | Dead by Daylight (STEAM) | 31 | 2026-11-09 | 36 | 72% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 117 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 31 | 2026-11-09 | 35 | 90% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 118 | [x] | Monster Hunter Wilds (STEAM) | 31 | 2026-11-09 | 32 | 85% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 119 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 75 | 78% |  |
| 120 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 68 | 82% |  |
| 121 | [x] | Yume Nikki (STEAM) | 30 | 2026-11-20 | 54 | 62% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 122 | [x] | Max Payne (STEAM) | 30 | 2026-11-09 | 50 | 76% |  |
| 123 | [x] | Gauntlet™  (STEAM) | 30 | 2026-11-11 | 48 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 124 | [x] | SnowRunner (STEAM) | 30 | 2026-11-09 | 41 | 86% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 125 | [x] | Tomb Raider: Anniversary (STEAM) | 29 | 2026-11-09 | 56 | 65% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 126 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 29 | 2026-11-09 | 52 | 81% |  |
| 127 | [x] | FINAL FANTASY VII (2013) (STEAM) | 29 | 2026-11-09 | 46 | 54% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 128 | [x] | Plague Inc: Evolved (STEAM) | 29 | 2026-11-16 | 46 | 68% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 129 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 29 | 2026-11-09 | 45 | 81% |  |
| 130 | [x] | Supermarket Together (STEAM) | 29 | 2026-11-18 | 37 | 70% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 131 | [x] | Metro: Last Light Complete Edition (STEAM) | 29 | 2026-11-10 | 36 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 132 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 53 | 84% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 133 | [x] | Prince of Persia: The Sands of Time (STEAM) | 28 | 2026-11-09 | 49 | 84% |  |
| 134 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 28 | 2026-11-09 | 47 | 67% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 135 | [x] | Need for Speed™ Rivals (STEAM) | 28 | 2026-11-10 | 46 | 69% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 136 | [x] | Resident Evil Revelations 2 (STEAM) | 27 | 2026-11-09 | 55 | 89% |  |
| 137 | [x] | Ace Attorney Investigations Collection (STEAM) | 27 | 2026-11-09 | 54 | 86% |  |
| 138 | [x] | Earthion (STEAM) | 27 | 2026-11-09 | 51 | 100% |  |
| 139 | [x] | Heavy Rain (STEAM) | 27 | 2026-11-09 | 48 | 91% |  |
| 140 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 27 | 2026-11-09 | 46 | 81% |  |
| 141 | [x] | Secrets of Grindea (STEAM) | 27 | 2026-11-09 | 46 | 79% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 142 | [x] | Yakuza: Like a Dragon (STEAM) | 27 | 2026-11-09 | 39 | 70% |  |
| 143 | [x] | Red Dead Redemption (STEAM) | 27 | 2026-11-09 | 30 | 49% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 144 | [x] | Sable (EPIC) | 26 | 2026-11-29 | 63 | 62% |  |
| 145 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 26 | 2026-11-09 | 48 | 76% |  |
| 146 | [x] | Zero Escape: The Nonary Games (STEAM) | 26 | 2026-11-09 | 42 | 71% |  |
| 147 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 36 | 88% |  |
| 148 | [x] | Elite Dangerous (STEAM) | 26 | 2026-11-29 | 26 | 67% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 149 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 49 | 74% |  |
| 150 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 91% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 151 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 25 | 2026-11-09 | 45 | 92% |  |
| 152 | [x] | Resident Evil Village (STEAM) | 25 | 2026-11-09 | 45 | 89% |  |
| 153 | [x] | Hero Siege (STEAM) | 25 | 2026-11-09 | 44 | 87% |  |
| 154 | [x] | Dead Rising 2 (STEAM) | 25 | 2026-11-09 | 42 | 78% |  |
| 155 | [x] | Palia (STEAM) | 25 | 2026-11-09 | 35 | 63% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 156 | [x] | Jade Empire: Special Edition (GOG) | 25 | 2026-11-09 | 32 | 91% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 157 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 24 | 2026-11-09 | 48 | 90% |  |
| 158 | [x] | My Summer Car (STEAM) | 24 | 2026-11-09 | 38 | 67% |  |
| 159 | [x] | Ratatan (STEAM) | 24 | 2026-11-09 | 36 | 88% |  |
| 160 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 33 | 75% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 161 | [x] | Cyberpunk 2077 (EPIC) | 24 | 2026-11-29 | 26 | 62% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 162 | [x] | Ultimate Custom Night (STEAM) | 23 | 2026-11-29 | 35 | 62% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 163 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 34 | 63% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 164 | [x] | Mortal Kombat 11 (STEAM) | 23 | 2026-11-27 | 34 | 61% |  |
| 165 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 57 | 87% |  |
| 166 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 45 | 69% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 167 | [x] | Hatred (STEAM) | 22 | 2026-11-09 | 41 | 94% |  |
| 168 | [x] | Titanfall® 2 (STEAM) | 22 | 2026-11-09 | 41 | 70% |  |
| 169 | [x] | Unturned (STEAM) | 22 | 2026-11-09 | 38 | 85% |  |
| 170 | [x] | Return to Monkey Island (STEAM) | 22 | 2026-11-09 | 34 | 67% |  |
| 171 | [x] | Capcom Arcade Stadium (STEAM) | 22 | 2026-11-09 | 32 | 72% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 172 | [x] | Hotline Miami (GOG) | 22 | 2026-11-18 | 30 | 76% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 173 | [x] | Skullgirls 2nd Encore (STEAM) | 21 | 2026-11-10 | 59 | 78% |  |
| 174 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 58 | 100% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 175 | [x] | Deponia (STEAM) | 21 | 2026-11-09 | 50 | 85% |  |
| 176 | [x] | Prince of Persia (GOG) | 21 | 2026-11-09 | 43 | 71% |  |
| 177 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 21 | 2026-11-09 | 40 | 95% |  |
| 178 | [x] | Gambonanza (STEAM) | 21 | 2026-11-09 | 37 | 91% |  |
| 179 | [x] | One-armed robber (STEAM) | 21 | 2026-11-09 | 37 | 71% |  |
| 180 | [x] | Opus Magnum (STEAM) | 21 | 2026-11-09 | 33 | 100% |  |
| 181 | [x] | Goose Goose Duck (STEAM) | 21 | 2026-11-18 | 31 | 72% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 182 | [x] | Changed (STEAM) | 21 | 2026-11-23 | 30 | 75% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 183 | [x] | Beyond: Two Souls (STEAM) | 21 | 2026-11-30 | 29 | 60% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 184 | [x] | Crab Game (STEAM) | 21 | 2026-11-09 | 25 | 65% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 185 | [x] | Frostpunk (STEAM) | 20 | 2026-11-09 | 47 | 87% |  |
| 186 | [x] | The Bazaar (STEAM) | 20 | 2026-11-09 | 44 | 79% |  |
| 187 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 20 | 2026-11-09 | 41 | 56% |  |
| 188 | [x] | Cat Mail Co. (STEAM) | 20 | 2026-11-09 | 39 | 92% |  |
| 189 | [x] | Worms W.M.D (STEAM) | 20 | 2026-11-09 | 38 | 96% |  |
| 190 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 20 | 2026-11-09 | 36 | 89% |  |
| 191 | [x] | Trailmakers (STEAM) | 20 | 2026-11-09 | 36 | 97% |  |
| 192 | [x] | Sorry We're Closed (EPIC) | 20 | 2026-11-29 | 35 | 62% |  |
| 193 | [x] | Control Ultimate Edition (GOG) | 20 | 2026-11-09 | 35 | 64% |  |
| 194 | [x] | Lucid Blocks (STEAM) | 20 | 2026-11-30 | 33 | 60% |  |
| 195 | [x] | Maneater (STEAM) | 20 | 2026-11-29 | 31 | 69% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 196 | [x] | Subnautica 2 (STEAM) | 20 | 2026-11-15 | 26 | 88% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 197 | [x] | Asphalt Legends  (STEAM) | 20 | 2026-11-29 | 24 | 65% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 198 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 199 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 71% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 200 | [x] | Battle Brothers (STEAM) | 19 | 2026-11-09 | 40 | 81% |  |
| 201 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 40 | 76% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 202 | [x] | Overcooked! 2 (EPIC) | 19 | 2026-12-01 | 38 | 60% |  |
| 203 | [x] | Tower and Sword of Succubus (STEAM) | 19 | 2026-11-09 | 37 | 83% |  |
| 204 | [x] | Guildrun Demo (STEAM) | 19 | 2026-11-09 | 34 | 82% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 205 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 92% |  |
| 206 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 2026-11-15 | 29 | 69% |  |
| 207 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 28 | 83% |  |
| 208 | [x] | Torchlight II (EPIC) | 19 | 2026-11-09 | 27 | 77% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 209 | [x] | Counter-Strike: Condition Zero (STEAM) | 18 | 2026-11-11 | 38 | 35% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 210 | [x] | Mirror's Edge™ (GOG) | 18 | 2026-11-13 | 36 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 211 | [x] | Capcom Fighting Collection 2 (STEAM) | 18 | 2026-11-09 | 35 | 94% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 212 | [x] | Pinball FX Classic (STEAM) | 18 | 2026-11-09 | 35 | 85% |  |
| 213 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 34 | 67% |  |
| 214 | [x] | Limbus Company (STEAM) | 18 | 2026-11-09 | 32 | 90% |  |
| 215 | [x] | GOD EATER RESURRECTION (STEAM) | 18 | 2026-11-09 | 31 | 86% |  |
| 216 | [x] | Tabletop Simulator (STEAM) | 18 | 2026-11-09 | 31 | 76% |  |
| 217 | [x] | CRUEL (STEAM) | 18 | 2026-11-09 | 28 | 90% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 218 | [x] | Dead Island (STEAM) | 18 | 2026-11-09 | 27 | 89% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 219 | [x] | Stick It to the Stickman (STEAM) | 18 | 2026-11-09 | 26 | 95% |  |
| 220 | [x] | Crusader Kings III (STEAM) | 18 | 2026-11-18 | 22 | 85% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 221 | [x] | Assassin's Creed IV Black Flag (STEAM) | 18 | 2026-11-29 | 21 | 62% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 222 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 223 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 224 | [x] | Flotsam (EPIC) | 17 | 2026-11-20 | 39 | 40% |  |
| 225 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 17 | 2026-11-26 | 31 | 74% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 226 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 31 | 65% |  |
| 227 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 228 | [x] | DOOM 3: BFG Edition (GOG) | 17 | 2026-12-01 | 24 | 100% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 229 | [x] | Dark Sector (STEAM) | 17 | 2026-11-21 | 23 | 100% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 230 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 231 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 64% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 232 | [x] | Backpack Battles (STEAM) | 16 | 2026-11-09 | 36 | 81% |  |
| 233 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 234 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 58% |  |
| 235 | [x] | Warhammer 40,000: Boltgun (GOG) | 16 | 2026-11-13 | 25 | 92% |  |
| 236 | [x] | Alabaster Dawn Demo (STEAM) | 16 | 2026-11-27 | 24 | 67% |  |
| 237 | [x] | Party Animals (STEAM) | 16 | 2026-11-09 | 24 | 75% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 238 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 239 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 40 | 78% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 240 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 15 | 2026-11-11 | 36 | 79% |  |
| 241 | [x] | Akane (STEAM) | 15 | 2026-11-29 | 33 | n/a |  |
| 242 | [x] | Strider (STEAM) | 15 | 2026-11-20 | 31 | 69% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 243 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 25 | 91% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 244 | [x] | Mafia II (Classic) (GOG) | 15 | 2026-11-24 | 25 | 79% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 245 | [x] | Timberborn (STEAM) | 15 | 2026-11-09 | 24 | 100% |  |
| 246 | [x] | Invisible, Inc. (STEAM) | 15 | 2026-11-09 | 23 | 100% |  |
| 247 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 248 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 69% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 249 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 250 | [x] | Treasure of Nadia (GOG) | 15 | 2026-11-02 | 21 | 100% | [#413](https://github.com/GameNative/gamenative-compat/issues/413) |
| 251 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 252 | [x] | sobosuba (STEAM) | 14 | 2026-11-09 | 36 | 88% |  |
| 253 | [x] | Far Cry® (GOG) | 14 | 2026-11-03 | 29 | 85% |  |
| 254 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 29 | 63% |  |
| 255 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 28 | 100% |  |
| 256 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 27 | 100% |  |
| 257 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 84% |  |
| 258 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 90% |  |
| 259 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 14 | 2026-11-09 | 24 | 73% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 260 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 261 | [x] | Nex Machina (STEAM) | 14 | 2026-11-09 | 23 | 94% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 262 | [x] | Scrap Mechanic (STEAM) | 14 | 2026-11-09 | 23 | 80% |  |
| 263 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 21 | 88% |  |
| 264 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 21 | 85% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 265 | [x] | Tales of Zestiria (STEAM) | 14 | 2026-11-09 | 21 | 82% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 266 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 267 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 268 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 269 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 29 | 81% |  |
| 270 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 13 | 2026-11-09 | 29 | 94% |  |
| 271 | [x] | Spooky's Jump Scare Mansion (STEAM) | 13 | 2026-11-25 | 29 | 70% |  |
| 272 | [x] | Revolution Idle (STEAM) | 13 | 2026-11-08 | 27 | 100% |  |
| 273 | [x] | Castle in the Clouds (STEAM) | 13 | 2026-11-09 | 26 | 71% |  |
| 274 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 92% |  |
| 275 | [x] | Far Far West (STEAM) | 13 | 2026-11-09 | 24 | 40% |  |
| 276 | [x] | Horny Villa (STEAM) | 13 | 2026-11-09 | 23 | 83% |  |
| 277 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 23 | 79% |  |
| 278 | [x] | Sons Of The Forest (STEAM) | 13 | 2026-11-09 | 23 | 74% |  |
| 279 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 13 | 2026-11-29 | 22 | 65% |  |
| 280 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 281 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 21 | 61% |  |
| 282 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 283 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 21 | 94% |  |
| 284 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 21 | 100% |  |
| 285 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 93% |  |
| 286 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 287 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 288 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 34 | n/a |  |
| 289 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 29 | 81% |  |
| 290 | [x] | This War of Mine (STEAM) | 12 | 2026-11-17 | 29 | 62% |  |
| 291 | [x] | Styx: Master of Shadows (EPIC) | 12 | 2026-11-23 | 27 | 56% |  |
| 292 | [x] | 12 is Better Than 6 (STEAM) | 12 | 2026-11-09 | 24 | 73% |  |
| 293 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 294 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 295 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 22 | 73% |  |
| 296 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 297 | [x] | FATE (STEAM) | 12 | 2026-11-01 | 21 | 91% |  |
| 298 | [x] | Jazz Jackrabbit 2: The Secret Files (GOG) | 12 | 2026-11-05 | 20 | 100% |  |
| 299 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 300 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 301 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 302 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-11-29 | 25 | 61% |  |
| 303 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 74% |  |
| 304 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 23 | 80% |  |
| 305 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 22 | 81% |  |
| 306 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 307 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 308 | [x] | Another World: 20th Anniversary Edition (GOG) | 11 | 2026-11-21 | 20 | 73% |  |
| 309 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 310 | [x] | F1 2015 (STEAM) | 10 | 2026-11-05 | 30 | 91% |  |
| 311 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 87% |  |
| 312 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 29% |  |
| 313 | [x] | Intravenous 2 (STEAM) | 10 | 2026-11-09 | 24 | 95% |  |
| 314 | [x] | SWORN (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 315 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 23 | 40% | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 316 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 23 | 95% |  |
| 317 | [x] | Ready or Not (STEAM) | 10 | 2026-11-09 | 22 | 81% |  |
| 318 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 10 | 2026-11-09 | 22 | 90% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 319 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-11-18 | 20 | 82% |  |
| 320 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 321 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 322 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 323 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 324 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 325 | [x] | Blaster Master Zero (STEAM) | 9 | 2026-11-11 | 25 | 88% |  |
| 326 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 23 | 66% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 327 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 328 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 9 | 2026-11-10 | 21 | n/a |  |
| 329 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 330 | [x] | Quake III Arena (STEAM) | 9 | 2026-11-03 | 20 | 27% |  |
| 331 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 332 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 333 | [x] | GRIP: Combat Racing (STEAM) | 8 | 2026-11-09 | 29 | 88% |  |
| 334 | [x] | WORLD OF FINAL FANTASY (STEAM) | 8 | 2026-11-09 | 24 | 87% |  |
| 335 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 94% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 336 | [x] | GRANDIA HD Remaster (STEAM) | 8 | 2026-11-09 | 22 | 93% |  |
| 337 | [x] | Aperture Desk Job (STEAM) | 8 | 2026-11-03 | 21 | n/a |  |
| 338 | [x] | BIT.TRIP Presents... Runner2: Future Legend of Rhythm Alien (STEAM) | 8 | 2026-11-01 | 21 | n/a |  |
| 339 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 69% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 340 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 341 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 342 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 77% |  |
| 343 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 344 | [x] | Lust Goddess (STEAM) | 7 | 2026-11-09 | 21 | 56% |  |
| 345 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 21 | 92% |  |
| 346 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 347 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 348 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 349 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 23 | 85% |  |
| 350 | [x] | Wizard of Legend (EPIC) | 6 | 2026-11-09 | 22 | 81% |  |
| 351 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 38% |  |
| 352 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 20 | 86% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
