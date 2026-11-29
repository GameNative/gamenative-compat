# GameNative compatibility worklist

Generated: `2026-11-29T04:15:11.967Z` · Ratings since: `2026-08-31T04:15:11.967Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 111 |
| Probably does not work | 178 |
| Fix shipped, waiting for ratings | 19 |
| First launch fails | 283 |
| Mixed | 432 |
| Works | 1039 |
| Total | 2062 |

## Does not work (111)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 243 | 297 | 82% (since fix) | Does not open (91%) | 42% | today | 56% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Rocket League® (EPIC) | 72 | 82 | 88% (14d) | Does not open (79%) | 30% | today | 64% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 47 | 53 | 89% (14d) | Does not open (86%) | 49% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 4 | [ ] | Mark of the Deep (EPIC) | 32 | 41 | 78% (14d) | Does not open (90%) | 37% | 2d ago | 89% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 5 | [ ] | Borderlands 2 (EPIC) | 29 | 34 | 85% (14d) | Does not open (82%) | 47% | today | 50% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 6 | [ ] | DREDGE (EPIC) | 27 | 33 | 82% (14d) | Does not open (80%) | 50% | today | 85% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [ ] | Horizon Chase Turbo (EPIC) | 27 | 38 | 71% (14d) | Does not open (78%) | 51% | today | 90% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 67 | 77 | 87% (since fix) | Does not open (66%) | 29% | 1d ago | 18% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Hogwarts Legacy (EPIC) | 19 | 23 | 83% (14d) | Does not open (73%) | 37% | today | n/a | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 10 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (14d) | Does not open (79%) | 13% | 2d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 11 | [ ] | Metro: Last Light Redux (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 35% | 1d ago | n/a | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 12 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 16 | 23 | 70% (14d) | Does not open (97%) | 41% | 3d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 13 | [ ] | Castlevania Anniversary Collection (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 42% | 1d ago | n/a | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 14 | [ ] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 15 | 20 | 75% (last 20) | Does not open (78%) | 43% | 2d ago | 81% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 15 | [ ] | Bloons TD 6 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (80%) | 38% | today | 67% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 16 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 44% | 3d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 17 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 27% | 4d ago | n/a | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 18 | [ ] | Dead Island 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (87%) | 42% | 1d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 19 | [ ] | Until Then (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 54% | 2d ago | n/a | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 20 | [ ] | Sifu (EPIC) | 14 | 20 | 70% (last 20) | Does not open (70%) | 42% | today | 90% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 21 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 17 | 20 | 85% (last 20) | No graphics (59%) | 46% | today | 83% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 22 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 49% | 3d ago | 73% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 23 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 30% | 1d ago | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 24 | [ ] | Bad Cheese (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 50% | 3d ago | 82% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 25 | [ ] | Vampire Survivors (EPIC) | 16 | 20 | 80% (last 20) | Does not open (65%) | 38% | today | n/a | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 26 | [ ] | VRChat (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 33% | today | 15% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 27 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 15 | 20 | 75% (last 20) | Does not open (62%) | 46% | today | n/a | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 28 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 17% | 1d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 29 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | 6% | 1d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 30 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (80%) | 0% | 20d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 31 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 21 | 30 | 70% (since fix) | Does not open (78%) | 47% | today | 45% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 32 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 8% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 33 | [ ] | Call of Duty: Black Ops II (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | 47% | today | n/a | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 34 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 18 | 20 | 90% (last 20) | Does not open (90%) | 51% | 1d ago | n/a | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 35 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (47%) | 27% | today | n/a | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 36 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (83%) | 46% | today | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 37 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 34% | 1d ago | 67% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 38 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (90%) | 10% | 15d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 39 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (76%) | 7% | 14d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 40 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | 8% | 1d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 41 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (65%) | 0% | today | n/a | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 42 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 25% | 10d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 43 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | 12% | 5d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 44 | [ ] | Happy Wheels (STEAM) | 18 | 20 | 90% (last 20) | No graphics (52%) | 38% | today | 40% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 45 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (94%) | 23% | 2d ago | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 46 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 9% | 1d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 47 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 43% | 3d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 48 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 38% | today | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 49 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (74%) | 15% | 7d ago | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 50 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 8% | 28d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 51 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 0% | 11d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 52 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (91%) | 21% | today | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 53 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 0% | 8d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 54 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 9% | 2d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 55 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 46% | 11d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 56 | [ ] | CPM 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 3% | today | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 57 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (85%) | 11% | 20d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 58 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (88%) | 54% | 5d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 59 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | No graphics (57%) | 47% | 1d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 60 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (75%) | 9% | 2d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 61 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | 0% | 3d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 62 | [ ] | Black Mesa (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 33% | today | 47% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 63 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 14% | today | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 64 | [ ] | CODE VEIN (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 5% | 2d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 65 | [ ] | Axiom Verge 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (55%) | 20% | 11d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 66 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 43% | 1d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 67 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 0% | 14d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 68 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (87%) | 10% | today | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 69 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (55%) | 46% | 8d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 70 | [ ] | Transformers: Fall of Cybertron (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 9% | 21d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 71 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 9% | 16d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 72 | [ ] | Rayman Legends (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 53% | 15d ago | n/a | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 73 | [ ] | Rivals of Aether II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 21% | 1d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 74 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 41% | today | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 75 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (73%) | 52% | 6d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 76 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 28% | 2d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 77 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 42% | 12d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 78 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 17% | 6d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 79 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 6% | 1d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 80 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 29% | 22d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 81 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 3% | 2d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 82 | [ ] | Spec Ops: The Line (STEAM) | 20 | 20 | 100% (last 20) | Does not open (58%) | 30% | 8d ago | n/a | [#61](https://github.com/GameNative/gamenative-compat/issues/61) |
| 83 | [ ] | Umamusume: Pretty Derby (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 54% | today | n/a | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 84 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (60%) | 21% | 7d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 85 | [ ] | Halo: Spartan Assault (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 58% | 4d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 86 | [ ] | My Singing Monsters (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 21% | today | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 87 | [ ] | Beyond: Two Souls (STEAM) | 15 | 20 | 75% (last 20) | Does not open (59%) | 58% | 17d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 88 | [ ] | DOOM 3 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 45% | 18d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 89 | [ ] | Assassin's Creed Brotherhood (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 53% | 6d ago | n/a | [#310](https://github.com/GameNative/gamenative-compat/issues/310) |
| 90 | [ ] | Mass Effect (2007) (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 35% | 8d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 91 | [ ] | Resident Evil (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | 37% | today | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 92 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 29% | 2d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 93 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (57%) | 47% | 9d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 94 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | Does not open (64%) | 9% | 42d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 95 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 35% | 5d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 96 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 0% | 7d ago | 0% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 97 | [ ] | Romestead (STEAM) | 15 | 20 | 75% (last 20) | Does not open (58%) | 53% | today | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 98 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | Does not open (58%) | 34% | 2d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 99 | [ ] | Path of Exile 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 45% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 100 | [ ] | Sheepy: A Short Adventure (STEAM) | 15 | 20 | 75% (last 20) | Does not open (53%) | 41% | today | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 101 | [ ] | Insaniquarium! Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 29% | 2d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 102 | [ ] | Lost Planet: Extreme Condition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 43% | 14d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 103 | [ ] | Far Cry 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 50% | 18d ago | n/a | [#215](https://github.com/GameNative/gamenative-compat/issues/215) |
| 104 | [ ] | OneShot (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 17% | 8d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 105 | [ ] | TEKKEN 8 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 40% | 1d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 106 | [ ] | Bodycam (STEAM) | 16 | 20 | 80% (last 20) | Does not open (58%) | 54% | 17d ago | n/a | [#554](https://github.com/GameNative/gamenative-compat/issues/554) |
| 107 | [ ] | Barotrauma (STEAM) | 15 | 20 | 75% (last 20) | Does not open (95%) | 45% | 1d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 108 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 36% | 5d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 109 | [ ] | LET IT DIE (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 27% | today | n/a |  |
| 110 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 32% | 5d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 111 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 48% | 1d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |

## Probably does not work (178)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Slay the Spire (STEAM) | 82 | 122 | 67% (14d) | Does not open (83%) | 47% | today | 77% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [ ] | Buckshot Roulette (STEAM) | 44 | 70 | 63% (14d) | Does not open (71%) | 52% | today | 82% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 3 | [ ] | Counter-Strike 2 (STEAM) | 59 | 93 | 63% (since fix) | Does not open (67%) | 56% | today | 72% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | today | n/a |  |
| 5 | [ ] | Absolute Drift (EPIC) | 17 | 29 | 59% (14d) | No graphics (61%) | 41% | today | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 6 | [ ] | Metro 2033 Redux (STEAM) | 16 | 26 | 62% (14d) | Does not open (73%) | 45% | 1d ago | 46% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [ ] | Saints Row 2 (STEAM) | 14 | 21 | 67% (14d) | Does not open (95%) | 28% | today | 38% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 8 | [ ] | Owlboy (STEAM) | 13 | 25 | 52% (14d) | Does not open (77%) | 51% | today | 75% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 9 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 12 | 24 | 50% (14d) | Does not open (73%) | 45% | today | n/a |  |
| 10 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (92%) | n/a | 25d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 11 | [ ] | Garry's Mod (STEAM) | 19 | 34 | 56% (since fix) | Does not open (80%) | 47% | today | 45% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 12 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 11 | 20 | 55% (last 20) | Does not open (77%) | 47% | today | 23% (drop) | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 13 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 26d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 16 | 26 | 62% (since fix) | Does not open (86%) | 57% | today | 91% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [ ] | Cat Quest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 42% | today | n/a |  |
| 16 | [ ] | River City Girls (EPIC) | 12 | 20 | 60% (last 20) | Does not open (48%) | 48% | today | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 17 | [ ] | OMORI (STEAM) | 11 | 20 | 55% (last 20) | Does not open (66%) | 59% | today | n/a | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 18 | [ ] | Catherine Classic (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (37%) | 45% | 2d ago | 80% |  |
| 19 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 12 | 19 | 63% (since fix) | Does not open (85%) | 44% | today | n/a | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 20 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 48% | 3d ago | n/a |  |
| 21 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 17 | 33 | 52% (since fix) | Does not open (82%) | 48% | today | 59% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 22 | [ ] | Phasmophobia (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 45% | 2d ago | 7% (drop) |  |
| 23 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | 47% | 2d ago | 82% |  |
| 24 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 59% | today | 50% |  |
| 25 | [ ] | Asterigos: Curse of the Stars (STEAM) | 16 | 20 | 80% (last 20) | Graphics glitches (73%) | n/a | 7d ago | n/a |  |
| 26 | [ ] | Sonic Adventure™ 2  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 45% | 3d ago | 43% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 27 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 50% | 1d ago | n/a | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 28 | [ ] | Art of Rally (EPIC) | 13 | 20 | 65% (last 20) | Does not open (79%) | 37% | today | n/a |  |
| 29 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 49d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 30 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (39%) | n/a | 8d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 31 | [ ] | Gorilla Tag (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 15% | 1d ago | 5% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 32 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 15d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 33 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 51% | today | 59% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 34 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (85%) | n/a | 6d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 35 | [ ] | Darksiders Warmastered Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 45% | 2d ago | 92% |  |
| 36 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 31% | 2d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 37 | [ ] | ENDER LILIES: Quietus of the Knights (EPIC) | 11 | 20 | 55% (last 20) | Does not open (69%) | 52% | 3d ago | n/a |  |
| 38 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 33d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 39 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (58%) | n/a | 32d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 40 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 2d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 41 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 18d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 42 | [ ] | Transistor (STEAM) | 6 | 11 | 55% (since fix) | Does not open (73%) | 35% | 2d ago | n/a | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 43 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 34% | 4d ago | 46% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 44 | [ ] | Hi-Fi RUSH (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 43% | today | n/a | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 45 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 47% | 3d ago | 73% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 46 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 55% | 3d ago | 50% |  |
| 47 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 22d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 48 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 32% | 1d ago | n/a |  |
| 49 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 41% | 1d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 50 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 30d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 51 | [ ] | Counter-Strike:Global Offensive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 53% | 6d ago | n/a |  |
| 52 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (71%) | n/a | today | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 53 | [ ] | ARC Raiders (STEAM) | 19 | 20 | 95% (last 20) | Does not open (97%) | n/a | 12d ago | n/a | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 54 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | today | n/a |  |
| 55 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | n/a | 6d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 56 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 3d ago | n/a |  |
| 57 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (61%) | 47% | today | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 58 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 51% | 3d ago | n/a |  |
| 59 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 43% | today | n/a |  |
| 60 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (69%) | n/a | 27d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 61 | [ ] | BAJA: Edge of Control HD (STEAM) | 15 | 20 | 75% (last 20) | Does not open (100%) | n/a | 24d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 62 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 41% | 3d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 63 | [ ] | Alien: Isolation (EPIC) | 10 | 20 | 50% (last 20) | Does not open (80%) | 43% | 1d ago | n/a |  |
| 64 | [ ] | The Darkness II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 38d ago | n/a | [#144](https://github.com/GameNative/gamenative-compat/issues/144) |
| 65 | [ ] | Fortune Mill (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 27d ago | n/a | [#68](https://github.com/GameNative/gamenative-compat/issues/68) |
| 66 | [ ] | Monster Hunter Stories 3: Twisted Reflection (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | 7d ago | n/a | [#153](https://github.com/GameNative/gamenative-compat/issues/153) |
| 67 | [ ] | DiRT Showdown (STEAM) | 20 | 20 | 100% (last 20) | Does not open (70%) | n/a | 1d ago | n/a | [#168](https://github.com/GameNative/gamenative-compat/issues/168) |
| 68 | [ ] | Far Cry® 3 Blood Dragon (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 26d ago | n/a | [#208](https://github.com/GameNative/gamenative-compat/issues/208) |
| 69 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 18d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 70 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 14d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 71 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | n/a | 3d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 72 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | n/a | 15d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 73 | [ ] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 48% | 2d ago | n/a |  |
| 74 | [ ] | No More Heroes (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 40% | 3d ago | n/a |  |
| 75 | [ ] | Fallout (GOG) | 12 | 20 | 60% (last 20) | Does not open (73%) | 18% | 4d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 76 | [ ] | Borderlands GOTY (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 53% | 3d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 77 | [ ] | STAR WARS Zero Company™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (63%) | n/a | 46d ago | n/a | [#107](https://github.com/GameNative/gamenative-compat/issues/107) |
| 78 | [ ] | Quantum Break (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | n/a | 47d ago | n/a | [#211](https://github.com/GameNative/gamenative-compat/issues/211) |
| 79 | [ ] | Northgard: Definitive Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | n/a | 3d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 80 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | today | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 81 | [ ] | Dead Space 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 31% | today | 27% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 82 | [ ] | Slow Roads (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (38%) | 29% | today | n/a |  |
| 83 | [ ] | STAR WARS™ Episode I Racer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | n/a | 15d ago | n/a | [#122](https://github.com/GameNative/gamenative-compat/issues/122) |
| 84 | [ ] | Isle of Reveries (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | n/a | 1d ago | n/a | [#254](https://github.com/GameNative/gamenative-compat/issues/254) |
| 85 | [ ] | PRAGMATA (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | today | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 86 | [ ] | Diablo + Hellfire (GOG) | 16 | 20 | 80% (last 20) | No graphics (59%) | n/a | 14d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 87 | [ ] | Hollow Knight: Silksong (GOG) | 11 | 20 | 55% (last 20) | Does not open (68%) | 48% | 1d ago | 50% |  |
| 88 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 25% | today | n/a |  |
| 89 | [ ] | Dragon's Dogma 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | n/a | 46d ago | n/a | [#177](https://github.com/GameNative/gamenative-compat/issues/177) |
| 90 | [ ] | Forza Horizon 6 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (58%) | n/a | 15d ago | n/a | [#138](https://github.com/GameNative/gamenative-compat/issues/138) |
| 91 | [ ] | Monster Hunter Rise: Sunbreak Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (50%) | n/a | 5d ago | n/a | [#318](https://github.com/GameNative/gamenative-compat/issues/318) |
| 92 | [ ] | Death Stranding (EPIC) | 18 | 20 | 90% (last 20) | Does not open (76%) | n/a | 4d ago | n/a | [#151](https://github.com/GameNative/gamenative-compat/issues/151) |
| 93 | [ ] | BattleBit Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | n/a | 30d ago | n/a | [#159](https://github.com/GameNative/gamenative-compat/issues/159) |
| 94 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 3d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 95 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 32d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 96 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (56%) | n/a | 4d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 97 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | n/a | 24d ago | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 98 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 36% | 12d ago | n/a | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 99 | [ ] | Grim Dawn (GOG) | 12 | 20 | 60% (last 20) | Does not open (68%) | n/a | 2d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 100 | [ ] | SONIC THE HEDGEHOG 4 Episode I (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | n/a | 15d ago | n/a | [#294](https://github.com/GameNative/gamenative-compat/issues/294) |
| 101 | [ ] | Borderlands 2 RU (STEAM) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | 12d ago | n/a | [#217](https://github.com/GameNative/gamenative-compat/issues/217) |
| 102 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | n/a | 11d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 103 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 20d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 104 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | Does not open (47%) | n/a | 32d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 105 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | n/a | 1d ago | n/a |  |
| 106 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (33%) | n/a | 21d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 107 | [ ] | Resident Evil 3: Raccoon City Demo  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 25% | 1d ago | n/a |  |
| 108 | [ ] | Beholder (EPIC) | 18 | 20 | 90% (last 20) | No graphics (60%) | n/a | 8d ago | n/a | [#184](https://github.com/GameNative/gamenative-compat/issues/184) |
| 109 | [ ] | BIT.TRIP RUNNER (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | n/a | 51d ago | n/a | [#160](https://github.com/GameNative/gamenative-compat/issues/160) |
| 110 | [ ] | Jotunnslayer: Hordes of Hel (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | n/a | 4d ago | n/a | [#382](https://github.com/GameNative/gamenative-compat/issues/382) |
| 111 | [ ] | Magicka (STEAM) | 17 | 20 | 85% (last 20) | No graphics (61%) | n/a | 55d ago | n/a | [#191](https://github.com/GameNative/gamenative-compat/issues/191) |
| 112 | [ ] | Rune Factory 5 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | n/a | 5d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 113 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (66%) | n/a | 4d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 114 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | n/a | 13d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 115 | [ ] | Smushi Come Home (GOG) | 14 | 20 | 70% (last 20) | Does not open (54%) | n/a | 34d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 116 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | n/a | 4d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 117 | [ ] | DNF Duel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 34% | 1d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 118 | [ ] | HELLDIVERS™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 58% | 1d ago | n/a | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 119 | [ ] | Blood West (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 22% | 2d ago | n/a |  |
| 120 | [ ] | Wolfenstein 3D (STEAM) | 16 | 20 | 80% (last 20) | Does not open (56%) | n/a | 22d ago | n/a | [#200](https://github.com/GameNative/gamenative-compat/issues/200) |
| 121 | [ ] | Gargoyles Remastered (AMAZON) | 16 | 20 | 80% (last 20) | Directx error (57%) | n/a | 24d ago | n/a |  |
| 122 | [ ] | EVE Online (STEAM) | 16 | 20 | 80% (last 20) | No graphics (57%) | n/a | 1d ago | n/a | [#407](https://github.com/GameNative/gamenative-compat/issues/407) |
| 123 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 50% | 1d ago | n/a |  |
| 124 | [ ] | SimCity 4 Deluxe (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | n/a | 19d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 125 | [ ] | DayZ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | n/a | 1d ago | n/a | [#462](https://github.com/GameNative/gamenative-compat/issues/462) |
| 126 | [ ] | Fishing Planet (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 41% | 4d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 127 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 57% | 9d ago | n/a |  |
| 128 | [ ] | Goat Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 52% | 3d ago | n/a |  |
| 129 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 46% | 2d ago | n/a |  |
| 130 | [ ] | SlashZero Demo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | n/a | 31d ago | n/a | [#408](https://github.com/GameNative/gamenative-compat/issues/408) |
| 131 | [ ] | DOOM 3: BFG Edition (GOG) | 14 | 20 | 70% (last 20) | No graphics (53%) | n/a | 19d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 132 | [ ] | 3on3 FreeStyle: Rebound (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | n/a | 11d ago | n/a | [#410](https://github.com/GameNative/gamenative-compat/issues/410) |
| 133 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | n/a | 3d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 134 | [ ] | Mortal Shell (EPIC) | 13 | 20 | 65% (last 20) | Does not open (46%) | 24% | 10d ago | n/a |  |
| 135 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 33% | today | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 136 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (71%) | n/a | 24d ago | n/a |  |
| 137 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 19% | today | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 138 | [ ] | Mafia: Definitive Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 33% | 1d ago | 45% |  |
| 139 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (36%) | n/a | 10d ago | n/a |  |
| 140 | [ ] | STAR WARS™ Episode I: Racer (GOG) | 10 | 20 | 50% (last 20) | Does not open (90%) | 40% | 7d ago | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 141 | [ ] | The Planet Crafter (STEAM) | 14 | 20 | 70% (last 20) | Graphics glitches (38%) | n/a | 2d ago | n/a | [#229](https://github.com/GameNative/gamenative-compat/issues/229) |
| 142 | [ ] | Carnal Instinct (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | n/a | 41d ago | n/a | [#440](https://github.com/GameNative/gamenative-compat/issues/440) |
| 143 | [ ] | PUBG: BATTLEGROUNDS (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 9d ago | n/a |  |
| 144 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 3d ago | n/a |  |
| 145 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 13 | 20 | 65% (last 20) | Does not open (61%) | 31% | 13d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 146 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 48% | 4d ago | n/a |  |
| 147 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (100%) | n/a | 7d ago | n/a |  |
| 148 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 40% | 29d ago | n/a |  |
| 149 | [ ] | Drop Duchy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 10% | 3d ago | n/a |  |
| 150 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 31% | today | n/a |  |
| 151 | [ ] | Dying Light (EPIC) | 10 | 20 | 50% (last 20) | Does not open (77%) | 47% | 6d ago | n/a |  |
| 152 | [ ] | Audiosurf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | n/a | 1d ago | n/a | [#463](https://github.com/GameNative/gamenative-compat/issues/463) |
| 153 | [ ] | Sapphire Safari (GOG) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 9d ago | n/a | [#385](https://github.com/GameNative/gamenative-compat/issues/385) |
| 154 | [ ] | Arcade Paradise (EPIC) | 13 | 20 | 65% (last 20) | Does not open (63%) | 30% | 15d ago | n/a |  |
| 155 | [ ] | Minit (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 156 | [ ] | Prince of Persia: The Forgotten Sands (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 58% | 18d ago | n/a |  |
| 157 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (58%) | 52% | 5d ago | n/a |  |
| 158 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 12 | 20 | 60% (last 20) | Does not open (54%) | 40% | 2d ago | n/a |  |
| 159 | [ ] | Chasm (GOG) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 14d ago | n/a |  |
| 160 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (56%) | n/a | 6d ago | n/a |  |
| 161 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 10d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 162 | [ ] | Human Resource Machine (EPIC) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 6d ago | n/a |  |
| 163 | [ ] | Rustler - Grand Theft Horse (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 47% | 1d ago | n/a |  |
| 164 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (90%) | 52% | 4d ago | n/a |  |
| 165 | [ ] | DAEMON X MACHINA (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 33% | 3d ago | n/a |  |
| 166 | [ ] | Shank 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 3d ago | n/a |  |
| 167 | [ ] | War of Dots (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | n/a | 6d ago | n/a | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 168 | [ ] | Wizardry: Proving Grounds of the Mad Overlord (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (64%) | n/a | today | n/a |  |
| 169 | [ ] | Audiosurf 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | n/a | 24d ago | n/a | [#405](https://github.com/GameNative/gamenative-compat/issues/405) |
| 170 | [ ] | Turnip Boy Robs a Bank (EPIC) | 12 | 20 | 60% (last 20) | Does not open (80%) | 38% | 4d ago | n/a | [#222](https://github.com/GameNative/gamenative-compat/issues/222) |
| 171 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 33% | today | n/a |  |
| 172 | [ ] | Sandustry (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 3d ago | n/a | [#113](https://github.com/GameNative/gamenative-compat/issues/113) |
| 173 | [ ] | Allumeria (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | n/a | 7d ago | n/a | [#414](https://github.com/GameNative/gamenative-compat/issues/414) |
| 174 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 11d ago | n/a |  |
| 175 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 32% | 4d ago | n/a |  |
| 176 | [ ] | Grim Fandango Remastered (GOG) | 10 | 20 | 50% (last 20) | No graphics (80%) | 55% | 12d ago | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 177 | [ ] | Trials Survivors (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | n/a | 23d ago | n/a |  |
| 178 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 26% | today | n/a |  |

## Fix shipped, waiting for ratings (19)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Hogwarts Legacy (STEAM) | n/a | 7 | 2 | today | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 2 | Far Cry® 3 (STEAM) | n/a | 3 | 3 | today | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 3 | Trackmania (STEAM) | n/a | 4 | 0 | today | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Red Dead Redemption (STEAM) | 2026-11-04 | 2 | 2 | 12d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 5 | Peggle Deluxe (STEAM) | 2026-10-29 | 8 | 4 | 1d ago | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 6 | Burnout™ Paradise Remastered (STEAM) | 2026-11-04 | 5 | 5 | 1d ago | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 7 | Max Payne 3 (STEAM) | 2026-11-04 | 8 | 6 | 1d ago | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 8 | South Park The Fractured But Whole (STEAM) | n/a | 4 | 4 | today | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 6 | 6 | 2d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | Scott Pilgrim vs The World (STEAM) | n/a | 3 | 2 | today | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 11 | Watch_Dogs 2 (STEAM) | n/a | 5 | 1 | today | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 12 | Watch_Dogs (STEAM) | n/a | 7 | 6 | today | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 2 | 1 | 1d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | Grand Theft Auto III - The Definitive Edition (STEAM) | 2026-11-04 | 3 | 3 | 2d ago | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 15 | Need for Speed™ (STEAM) | 2026-11-04 | 3 | 3 | 2d ago | [#192](https://github.com/GameNative/gamenative-compat/issues/192) |
| 16 | Mirror's Edge™ Catalyst (STEAM) | 2026-11-04 | 2 | 2 | 6d ago | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 17 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 2 | 2 | 7d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 18 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 3 | 3 | 3d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 19 | Assassin's Creed Odyssey (STEAM) | n/a | 2 | 1 | today | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (283)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Half-Life (STEAM) | 84 | 114 | 74% (14d) | Does not open (60%) | 69% | today | 69% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 79 | 90 | 88% (14d) | Does not open (61%) | 95% | today | 94% |  |
| 3 | [ ] | Grand Theft Auto V Legacy (STEAM) | 118 | 150 | 79% (since fix) | Does not open (87%) | 78% | today | 86% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 54 | 66 | 82% (14d) | Does not open (55%) | 86% | today | 91% |  |
| 5 | [ ] | Portal (STEAM) | 52 | 79 | 66% (14d) | Does not open (37%) | 89% | today | 95% |  |
| 6 | [ ] | Fallout 3 - Game of the Year Edition (STEAM) | 34 | 58 | 59% (14d) | Does not open (61%) | 66% | today | 76% |  |
| 7 | [ ] | Valheim (STEAM) | 55 | 102 | 54% (since fix) | No graphics (55%) | 83% | today | 85% |  |
| 8 | [ ] | ROB RUN (STEAM) | 30 | 43 | 70% (14d) | Does not open (88%) | 68% | today | 81% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 9 | [ ] | MONSTER HUNTER RISE (STEAM) | 29 | 50 | 58% (14d) | Does not open (82%) | 63% | today | 72% |  |
| 10 | [ ] | ELDEN RING (STEAM) | 28 | 34 | 82% (14d) | Does not open (87%) | 66% | today | 74% |  |
| 11 | [ ] | Selaco (STEAM) | 25 | 46 | 54% (14d) | Does not open (89%) | 67% | 1d ago | 81% |  |
| 12 | [ ] | PEAK (STEAM) | 23 | 35 | 66% (14d) | Does not open (64%) | 84% | today | 91% |  |
| 13 | [ ] | Euro Truck Simulator 2 (STEAM) | 21 | 37 | 57% (14d) | Does not open (70%) | 64% | today | 79% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 14 | [ ] | Grand Theft Auto V (EPIC) | 21 | 22 | 95% (14d) | Does not open (87%) | 78% | today | 93% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 15 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (40%) | 90% | 2d ago | 85% |  |
| 16 | [ ] | Baldur's Gate 3 (STEAM) | 18 | 35 | 51% (14d) | Does not open (70%) | 80% | today | 78% |  |
| 17 | [ ] | Red Dead Redemption 2 (STEAM) | 31 | 40 | 78% (since fix) | Does not open (95%) | 85% | today | 83% |  |
| 18 | [ ] | Noita (STEAM) | 16 | 27 | 59% (14d) | Does not open (57%) | 77% | today | 77% |  |
| 19 | [ ] | RimWorld (STEAM) | 16 | 27 | 59% (14d) | Does not open (51%) | 84% | today | 91% |  |
| 20 | [ ] | Grand Theft Auto: Vice City (STEAM) | 16 | 22 | 73% (14d) | Does not open (35%) | 83% | today | 100% |  |
| 21 | [ ] | Rune Factory 3 Special (STEAM) | 16 | 21 | 76% (14d) | Does not open (91%) | 100% | 1d ago | n/a |  |
| 22 | [ ] | Probably Stolen (STEAM) | 15 | 27 | 56% (14d) | Does not open (60%) | 82% | today | 86% |  |
| 23 | [ ] | Overcooked! 2 (EPIC) | 15 | 21 | 71% (14d) | Does not open (92%) | 60% | today | n/a |  |
| 24 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (71%) | 86% | today | 100% |  |
| 25 | [ ] | Pathogenic (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 66% | 1d ago | 54% |  |
| 26 | [ ] | Diablo II: Resurrected – Infernal Edition (STEAM) | 38 | 68 | 56% (since fix) | Does not open (75%) | 62% | today | 78% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 27 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 14 | 22 | 64% (14d) | Does not open (72%) | 86% | today | 90% |  |
| 28 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 15 | 20 | 75% (last 20) | No graphics (38%) | 71% | today | 62% |  |
| 29 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 69% | today | 83% |  |
| 30 | [ ] | BeamNG.drive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 62% | 4d ago | 76% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 31 | [ ] | Dressmaker (STEAM) | 13 | 20 | 65% (14d) | Does not open (54%) | 70% | today | 66% |  |
| 32 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (90%) | 90% | today | 95% |  |
| 33 | [ ] | Resident Evil 4 (2005) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 75% | 1d ago | 90% |  |
| 34 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 76% | today | 80% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 35 | [ ] | Castlevania Advance Collection (STEAM) | 12 | 21 | 57% (14d) | Controller issues (96%) | 88% | today | 90% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 36 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (53%) | 63% | today | 70% |  |
| 37 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 16 | 20 | 80% (last 20) | Does not open (77%) | 68% | 2d ago | n/a | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 38 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (45%) | 86% | today | 70% |  |
| 39 | [ ] | Fallout: New Vegas PCR (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 69% | today | 100% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 40 | [ ] | Assassin's Creed (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (71%) | 81% | today | 90% |  |
| 41 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 91% | 3d ago | n/a | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 42 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 18 | 33 | 55% (since fix) | Does not open (82%) | 83% | today | 83% |  |
| 43 | [ ] | Cry of Fear (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 72% | today | 75% |  |
| 44 | [ ] | Library Of Ruina (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 88% | today | n/a |  |
| 45 | [ ] | Deadlock (STEAM) | 15 | 20 | 75% (last 20) | Does not open (53%) | 77% | today | 50% (drop) |  |
| 46 | [ ] | Stardew Valley (GOG) | 13 | 20 | 65% (last 20) | Controller issues (60%) | 82% | today | n/a |  |
| 47 | [ ] | Moonstone Island (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (61%) | 83% | 1d ago | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 48 | [ ] | DOOM (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 90% | today | 100% |  |
| 49 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (59%) | 90% | 2d ago | 82% |  |
| 50 | [ ] | Quake (STEAM) | 12 | 20 | 60% (last 20) | Does not open (56%) | 65% | today | 60% |  |
| 51 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (54%) | 96% | 1d ago | 92% |  |
| 52 | [ ] | Welcome to Elderfield (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 69% | today | 60% |  |
| 53 | [ ] | Divinity: Original Sin 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 81% | today | 82% |  |
| 54 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (79%) | 74% | 4d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 55 | [ ] | Loftia (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 63% | today | 58% |  |
| 56 | [ ] | Coromon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 85% | today | 100% |  |
| 57 | [ ] | Shakedown: Hawaii (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 74% | today | 45% (drop) |  |
| 58 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 71% | today | n/a |  |
| 59 | [ ] | Cyberpunk 2077 (GOG) | 10 | 20 | 50% (last 20) | Does not open (63%) | 73% | today | 67% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 60 | [ ] | Devil May Cry 5 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 82% | today | 71% |  |
| 61 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 81% | today | 80% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 62 | [ ] | Resident Evil 7 Biohazard (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 64% | today | 88% |  |
| 63 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (70%) | 95% | 4d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 64 | [ ] | Mortal Kombat X (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 94% | 1d ago | 100% |  |
| 65 | [ ] | Aniimo (STEAM) | 17 | 20 | 85% (last 20) | Does not open (75%) | 77% | today | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 66 | [ ] | FINAL FANTASY (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 78% | today | 91% |  |
| 67 | [ ] | 80's OVERDRIVE (STEAM) | 10 | 20 | 50% (last 20) | No graphics (72%) | 84% | 1d ago | 83% |  |
| 68 | [ ] | Fallout: New Vegas (EPIC) | 17 | 20 | 85% (last 20) | Does not open (62%) | 75% | 2d ago | 91% |  |
| 69 | [ ] | Barony (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 79% | 1d ago | 93% |  |
| 70 | [ ] | MapleStory (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 60% | 10d ago | 77% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 71 | [ ] | Resident Evil 4 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 82% | today | 72% |  |
| 72 | [ ] | Disco Elysium - The Final Cut (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 87% | today | 70% |  |
| 73 | [ ] | The Sims™ 4 (STEAM) | 11 | 19 | 58% (since fix) | Does not open (86%) | 64% | today | 64% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 74 | [ ] | Don't Starve Together (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 73% | 3d ago | 95% |  |
| 75 | [ ] | TBH: Task Bar Hero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 82% | today | 85% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 76 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 93% | 12d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 77 | [ ] | Chained Echoes (GOG) | 14 | 20 | 70% (last 20) | Does not open (62%) | 64% | today | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 78 | [ ] | Batman™: Arkham Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 68% | 1d ago | 69% |  |
| 79 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 77% | 7d ago | 83% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 80 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 64% | 4d ago | n/a |  |
| 81 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (88%) | 96% | today | n/a | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 82 | [ ] | Mini Motorways (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 65% | 1d ago | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 83 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 68% | today | n/a |  |
| 84 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 62% | today | 54% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 85 | [ ] | Poppy Playtime (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 63% | 2d ago | n/a |  |
| 86 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (46%) | 85% | 1d ago | 100% |  |
| 87 | [ ] | Little Witch in the Woods (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 86% | 1d ago | n/a |  |
| 88 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 89% | 1d ago | 82% |  |
| 89 | [ ] | Castlevania Dominus Collection (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (92%) | 96% | 7d ago | 100% |  |
| 90 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 62% | 6d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 91 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 63% | today | n/a |  |
| 92 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 67% | today | 82% |  |
| 93 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (80%) | 61% | today | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 94 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 4d ago | n/a |  |
| 95 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 83% | 4d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 96 | [ ] | Tails of Iron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 95% | today | 100% |  |
| 97 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 79% | today | 76% |  |
| 98 | [ ] | PAC-MAN Championship Edition DX+ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (59%) | 67% | 2d ago | 70% |  |
| 99 | [ ] | Assassin's Creed II (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 67% | 12d ago | 50% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 100 | [ ] | L.A. Noire (STEAM) | 15 | 20 | 75% (last 20) | Does not open (96%) | 68% | 1d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 101 | [ ] | Dota 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 77% | 4d ago | n/a |  |
| 102 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 74% | 3d ago | n/a |  |
| 103 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (76%) | 71% | 11d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 104 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 60% | 1d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 105 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (47%) | 92% | 2d ago | n/a |  |
| 106 | [ ] | Titanfall® 2 (STEAM) | 9 | 16 | 56% (since fix) | Does not open (89%) | 70% | today | n/a |  |
| 107 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (43%) | 75% | 5d ago | n/a |  |
| 108 | [ ] | Guild Wars 2® (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 80% | today | 75% |  |
| 109 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 100% | 6d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 110 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 81% | today | n/a |  |
| 111 | [ ] | Ratatan (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 88% | today | n/a |  |
| 112 | [ ] | Oxygen Not Included (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 68% | 2d ago | n/a |  |
| 113 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 77% | 3d ago | n/a |  |
| 114 | [ ] | Max Payne (STEAM) | 13 | 20 | 65% (last 20) | No graphics (44%) | 76% | today | n/a |  |
| 115 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 81% | 5d ago | n/a |  |
| 116 | [ ] | Resident Evil Village (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 87% | 3d ago | n/a |  |
| 117 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 97% | 1d ago | n/a | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 118 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (83%) | 63% | 2d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 119 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 82% | 9d ago | n/a |  |
| 120 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (73%) | 88% | 1d ago | 80% |  |
| 121 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 61% | 2d ago | n/a | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 122 | [ ] | Elite Dangerous (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 64% | 8d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 123 | [ ] | Supermarket Together (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 71% | today | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 124 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 74% | 1d ago | n/a | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 125 | [ ] | Minecraft Dungeons (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 71% | 1d ago | n/a |  |
| 126 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 84% | today | n/a |  |
| 127 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 84% | 15d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 128 | [ ] | Ultimate Custom Night (STEAM) | 15 | 20 | 75% (last 20) | No graphics (67%) | 62% | today | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 129 | [ ] | Stellar Blade™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (39%) | 83% | today | 95% |  |
| 130 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | Does not open (93%) | 70% | 2d ago | n/a |  |
| 131 | [ ] | Dead by Daylight (STEAM) | 17 | 20 | 85% (last 20) | Does not open (70%) | 72% | 6d ago | n/a | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 132 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (61%) | 90% | 2d ago | n/a |  |
| 133 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 78% | 7d ago | 72% |  |
| 134 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 80% | today | n/a |  |
| 135 | [ ] | Sable (EPIC) | 10 | 20 | 50% (last 20) | No graphics (38%) | 61% | 1d ago | 90% |  |
| 136 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 5 | 10 | 50% (since fix) | Does not open (71%) | 64% | 4d ago | 58% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 137 | [ ] | Gunfire Reborn (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | 91% | 11d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 138 | [ ] | Hylics (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (72%) | 85% | today | n/a |  |
| 139 | [ ] | Sonic Generations (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 64% | 2d ago | 70% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 140 | [ ] | Gothic 1 Classic (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 74% | 5d ago | n/a |  |
| 141 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 69% | 3d ago | n/a |  |
| 142 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 88% | 4d ago | n/a |  |
| 143 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 77% | 7d ago | n/a |  |
| 144 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 71% | 2d ago | n/a |  |
| 145 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (41%) | 86% | 3d ago | n/a | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 146 | [ ] | OCTOPATH TRAVELER 0 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 91% | 1d ago | 93% |  |
| 147 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 97% | 1d ago | n/a |  |
| 148 | [ ] | Monster Hunter Wilds (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | 86% | 16d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 149 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 64% | today | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 150 | [ ] | Metro: Last Light Complete Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (48%) | 74% | 1d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 151 | [ ] | Call of Juarez Gunslinger (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 62% | 18d ago | n/a | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 152 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (42%) | 74% | 10d ago | n/a |  |
| 153 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 5d ago | n/a |  |
| 154 | [ ] | Katana ZERO (GOG) | 13 | 20 | 65% (last 20) | Does not open (83%) | 60% | 19d ago | n/a |  |
| 155 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 74% | 5d ago | 73% |  |
| 156 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (67%) | 69% | today | n/a |  |
| 157 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 83% | today | 90% |  |
| 158 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (53%) | 62% | today | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 159 | [ ] | Aggelos (STEAM) | 16 | 20 | 80% (last 20) | No graphics (74%) | 81% | 1d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 160 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 95% | 22d ago | n/a |  |
| 161 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (76%) | 62% | 4d ago | n/a |  |
| 162 | [ ] | Plague Inc: Evolved (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 69% | 8d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 163 | [ ] | Tower and Sword of Succubus (STEAM) | 13 | 20 | 65% (last 20) | No graphics (88%) | 75% | today | n/a |  |
| 164 | [ ] | DRAPLINE (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 100% | 1d ago | n/a |  |
| 165 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 78% | 5d ago | 75% |  |
| 166 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 100% | 3d ago | n/a |  |
| 167 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (57%) | 92% | 7d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 168 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | 77% | 9d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 169 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 60% | 1d ago | n/a |  |
| 170 | [ ] | Combolands: Roguelike Citybuilder (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 90% | 4d ago | n/a |  |
| 171 | [ ] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 19 | 20 | 95% (last 20) | Does not open (60%) | 75% | 17d ago | n/a | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 172 | [ ] | CrossCode (GOG) | 15 | 20 | 75% (last 20) | Does not open (79%) | 67% | today | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 173 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (75%) | 70% | today | n/a |  |
| 174 | [ ] | Necesse (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 70% | 7d ago | n/a | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 175 | [ ] | CLANNAD (STEAM) | 13 | 20 | 65% (last 20) | No graphics (47%) | 87% | 3d ago | n/a |  |
| 176 | [ ] | Command & Conquer™ Generals Zero Hour (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 67% | today | n/a |  |
| 177 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (64%) | 90% | 5d ago | n/a |  |
| 178 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 80% | 39d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 179 | [ ] | Metro Exodus (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 81% | 6d ago | n/a |  |
| 180 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 71% | 2d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 181 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 81% | today | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 182 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 12 | 20 | 60% (last 20) | No graphics (79%) | 96% | 1d ago | n/a |  |
| 183 | [ ] | My Summer Car (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 68% | 5d ago | n/a |  |
| 184 | [ ] | METAL SLUG 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 65% | 5d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 185 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 67% | 3d ago | n/a |  |
| 186 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (65%) | 94% | 1d ago | 86% |  |
| 187 | [ ] | Crab Game (STEAM) | 17 | 20 | 85% (last 20) | Does not open (57%) | 64% | 18d ago | n/a | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 188 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 65% | today | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 189 | [ ] | Russian Fishing 4 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 60% | 3d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 190 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 100% | 19d ago | n/a |  |
| 191 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 75% | 7d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 192 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (42%) | 70% | 1d ago | n/a | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 193 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (76%) | 95% | 4d ago | n/a |  |
| 194 | [ ] | Warframe (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 83% | today | 90% |  |
| 195 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 9d ago | n/a |  |
| 196 | [ ] | Limbus Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 94% | 2d ago | 90% |  |
| 197 | [ ] | The Precinct (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 85% | today | n/a |  |
| 198 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (70%) | 81% | 6d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 199 | [ ] | Asphalt Legends  (STEAM) | 17 | 20 | 85% (last 20) | Does not open (81%) | 62% | 8d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 200 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 69% | 23d ago | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 201 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 86% | 2d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 202 | [ ] | Tearscape (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (75%) | 70% | 6d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 203 | [ ] | Subnautica 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 88% | 4d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 204 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 70% | 3d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 205 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 63% | 2d ago | n/a |  |
| 206 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 66% | 4d ago | 80% |  |
| 207 | [ ] | Turbo Overkill (STEAM) | 13 | 20 | 65% (last 20) | No graphics (91%) | 100% | 7d ago | n/a |  |
| 208 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (61%) | 77% | today | n/a |  |
| 209 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 88% | today | n/a |  |
| 210 | [ ] | Maneater (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 66% | 4d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 211 | [ ] | Jade Empire: Special Edition (GOG) | 15 | 20 | 75% (last 20) | Graphics glitches (56%) | 80% | 3d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 212 | [ ] | Dark Sector (STEAM) | 15 | 20 | 75% (last 20) | Does not open (59%) | 100% | 18d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 213 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 90% | 2d ago | n/a |  |
| 214 | [ ] | BATTLETECH (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 96% | today | n/a |  |
| 215 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 94% | 3d ago | n/a |  |
| 216 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 65% | today | n/a |  |
| 217 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (87%) | 70% | 5d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 218 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 91% | 3d ago | n/a |  |
| 219 | [ ] | Super Battle Golf (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 92% | 1d ago | n/a |  |
| 220 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 86% | today | n/a |  |
| 221 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 96% | 11d ago | n/a |  |
| 222 | [ ] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 20 | 75% (last 20) | No graphics (71%) | 100% | 17d ago | n/a | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 223 | [ ] | Invisible, Inc. (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 100% | 6d ago | n/a |  |
| 224 | [ ] | Divinum (STEAM) | 13 | 20 | 65% (last 20) | Does not open (55%) | 69% | today | n/a |  |
| 225 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 91% | 2d ago | n/a | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 226 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 67% | today | n/a |  |
| 227 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 67% | today | n/a |  |
| 228 | [ ] | Capcom Fighting Collection (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 85% | 2d ago | n/a | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 229 | [ ] | Nex Machina (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 94% | 2d ago | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 230 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (74%) | 76% | 6d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 231 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 100% | 5d ago | n/a |  |
| 232 | [ ] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 75% | 1d ago | n/a | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 233 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | 92% | 3d ago | n/a |  |
| 234 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | 17d ago | n/a |  |
| 235 | [ ] | Yakuza 0 (GOG) | 13 | 20 | 65% (last 20) | Does not open (70%) | 69% | 3d ago | n/a | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 236 | [ ] | Scrap Mechanic (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 80% | 1d ago | n/a |  |
| 237 | [ ] | Dead Island (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 88% | today | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 238 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 3d ago | n/a |  |
| 239 | [ ] | Timberborn (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 100% | today | n/a |  |
| 240 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 93% | 21d ago | n/a |  |
| 241 | [ ] | SnowRunner (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 73% | 1d ago | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 242 | [ ] | GOD EATER RESURRECTION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 87% | 2d ago | n/a |  |
| 243 | [ ] | Secrets of Grindea (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 80% | 11d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 244 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 69% | 8d ago | n/a |  |
| 245 | [ ] | Drift Legends 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 77% | 4d ago | n/a |  |
| 246 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 76% | 3d ago | n/a |  |
| 247 | [x] 2026-10-18 | Diablo® IV (STEAM) | 6 | 10 | 60% (since fix) | Does not open (60%) | 85% | today | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 248 | [ ] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 94% | today | n/a |  |
| 249 | [ ] | Decktamer (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 64% | 6d ago | n/a |  |
| 250 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 83% | 6d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 251 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (42%) | 81% | 2d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 252 | [ ] | Mafia II (Classic) (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 83% | 6d ago | n/a | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 253 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 78% | today | n/a |  |
| 254 | [ ] | No Man's Sky (GOG) | 11 | 20 | 55% (last 20) | Does not open (36%) | 88% | 1d ago | n/a |  |
| 255 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | 91% | 7d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 256 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 81% | today | n/a |  |
| 257 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 69% | 9d ago | n/a |  |
| 258 | [ ] | Warhammer 40,000: Boltgun (GOG) | 12 | 20 | 60% (last 20) | Does not open (75%) | 79% | 16d ago | n/a |  |
| 259 | [ ] | Disgaea 4 Complete+ (STEAM) | 12 | 20 | 60% (last 20) | No graphics (43%) | 87% | 6d ago | n/a | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 260 | [ ] | Forgive Me Father (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 73% | 1d ago | n/a |  |
| 261 | [ ] | SILENT HILL 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 100% | 1d ago | n/a |  |
| 262 | [ ] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 85% | 2d ago | n/a |  |
| 263 | [ ] | Goose Goose Duck (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 82% | 1d ago | n/a | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 264 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (58%) | 60% | 1d ago | n/a |  |
| 265 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 73% | today | n/a |  |
| 266 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (91%) | 90% | 1d ago | n/a |  |
| 267 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (57%) | 79% | 2d ago | n/a |  |
| 268 | [ ] | CRUEL (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 89% | 14d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 269 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 61% | 2d ago | n/a |  |
| 270 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 82% | 13d ago | n/a |  |
| 271 | [ ] | Hitman: Contracts (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (82%) | 64% | 6d ago | n/a |  |
| 272 | [ ] | Portal: Revolution (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 100% | 4d ago | n/a |  |
| 273 | [ ] | Cities: Skylines (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 70% | 17d ago | n/a | [#233](https://github.com/GameNative/gamenative-compat/issues/233) |
| 274 | [ ] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 63% | 8d ago | n/a |  |
| 275 | [ ] | Another World: 20th Anniversary Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (40%) | 73% | 17d ago | n/a |  |
| 276 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (77%) | 82% | 13d ago | n/a |  |
| 277 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 82% | 14d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 278 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 87% | 1d ago | n/a |  |
| 279 | [ ] | Assetto Corsa Competizione (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 82% | 6d ago | n/a |  |
| 280 | [ ] | Cruelty Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 80% | 5d ago | n/a |  |
| 281 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 92% | 8d ago | n/a |  |
| 282 | [ ] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 88% | 8d ago | n/a | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 283 | [ ] | Command & Conquer™ Red Alert™ 3 (STEAM) | 10 | 20 | 50% (last 20) | No graphics (38%) | 87% | 7d ago | n/a | [#327](https://github.com/GameNative/gamenative-compat/issues/327) |

## Recently recovered (356)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Grim Dawn (STEAM) | 421 | 2026-11-08 | 512 | 74% |  |
| 2 | [x] | Half-Life (STEAM) | 363 | 2026-11-09 | 618 | 69% |  |
| 3 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 268 | 2026-11-14 | 433 | 78% |  |
| 4 | [x] | MONSTER HUNTER RISE (STEAM) | 226 | 2026-11-17 | 516 | 63% |  |
| 5 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 216 | 2026-11-09 | 376 | 66% |  |
| 6 | [x] | Alan Wake (STEAM) | 209 | 2026-11-14 | 244 | 88% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 7 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 179 | 2026-11-09 | 238 | 91% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 8 | [x] | BeamNG.drive (STEAM) | 168 | 2026-11-09 | 212 | 62% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 9 | [x] | Geometry Dash (STEAM) | 167 | 2026-11-11 | 466 | 68% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 10 | [x] | DRAGON BALL FighterZ (STEAM) | 148 | 2026-11-01 | 200 | 86% | [#9](https://github.com/GameNative/gamenative-compat/issues/9) |
| 11 | [x] | Minecraft Dungeons II (STEAM) | 134 | 2026-11-09 | 153 | 62% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 12 | [x] | Team Fortress 2 (STEAM) | 132 | 2026-11-09 | 230 | 79% |  |
| 13 | [x] | BioShock (STEAM) | 131 | 2026-11-09 | 274 | 69% |  |
| 14 | [x] | Spelunky 2 (STEAM) | 130 | 2026-11-01 | 195 | 93% | [#8](https://github.com/GameNative/gamenative-compat/issues/8) |
| 15 | [x] | Sid Meier's Civilization V (STEAM) | 130 | 2026-11-10 | 147 | 63% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 16 | [x] | Castlevania Advance Collection (STEAM) | 129 | 2026-11-09 | 208 | 88% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 17 | [x] | Call of Duty: Black Ops (STEAM) | 129 | 2026-11-13 | 156 | 24% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 18 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 125 | 2026-11-29 | 181 | 62% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 19 | [x] | Euro Truck Simulator 2 (STEAM) | 119 | 2026-11-23 | 209 | 64% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 20 | [x] | Aniimo (STEAM) | 118 | 2026-11-09 | 159 | 77% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 21 | [x] | Mirror's Edge (STEAM) | 100 | 2026-11-09 | 163 | 69% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 22 | [x] | Cave Story+ (STEAM) | 94 | 2026-11-09 | 102 | 77% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 23 | [x] | Assassin's Creed II (STEAM) | 92 | 2026-11-10 | 97 | 67% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 24 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 88 | 2026-11-09 | 130 | 88% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 25 | [x] | The Witcher: Enhanced Edition (STEAM) | 86 | 2026-11-09 | 110 | 70% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 26 | [x] | Fallout: New Vegas PCR (STEAM) | 85 | 2026-11-20 | 115 | 69% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 27 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 81 | 2026-11-15 | 126 | 89% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 28 | [x] | Moonstone Island (STEAM) | 80 | 2026-11-09 | 107 | 83% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 29 | [x] | FINAL FANTASY XIII-2 (STEAM) | 79 | 2026-11-09 | 82 | 77% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 30 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 78 | 2026-11-23 | 99 | 68% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 31 | [x] | DOOM 3: BFG Edition (STEAM) | 76 | 2026-11-09 | 120 | 75% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 32 | [x] | Necesse (STEAM) | 76 | 2026-11-22 | 86 | 70% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 33 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 75 | 2026-11-09 | 119 | 70% |  |
| 34 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 75 | 2026-11-09 | 118 | 70% |  |
| 35 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 71 | 2026-11-09 | 89 | 96% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 36 | [x] | Brawlhalla (STEAM) | 70 | 2026-11-09 | 134 | 70% |  |
| 37 | [x] | Stardew Valley (GOG) | 70 | 2026-11-11 | 120 | 82% |  |
| 38 | [x] | Order of the Sinking Star (STEAM) | 70 | 2026-11-09 | 109 | 63% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 39 | [x] | Grand Theft Auto V (EPIC) | 68 | 2026-11-09 | 72 | 78% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 40 | [x] | Diablo® IV (STEAM) | 65 | 2026-11-11 | 80 | 85% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 41 | [x] | Vital Shell (STEAM) | 64 | 2026-11-09 | 113 | 87% |  |
| 42 | [x] | Psychonauts (STEAM) | 63 | 2026-11-09 | 129 | 89% |  |
| 43 | [x] | Dota 2 (STEAM) | 63 | 2026-11-09 | 98 | 77% |  |
| 44 | [x] | The Sims™ 4 (STEAM) | 63 | 2026-11-09 | 89 | 64% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 45 | [x] | Spyro™ Reignited Trilogy (STEAM) | 61 | 2026-11-09 | 106 | 81% |  |
| 46 | [x] | Age of Empires II: Definitive Edition (STEAM) | 61 | 2026-11-10 | 82 | 68% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 47 | [x] | GRID (STEAM) | 61 | 2026-11-21 | 78 | 54% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 48 | [x] | Ballionaire (STEAM) | 60 | 2026-11-09 | 111 | 84% |  |
| 49 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 94 | 65% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 50 | [x] | Bully: Scholarship Edition (STEAM) | 59 | 2026-11-29 | 201 | 21% |  |
| 51 | [x] | Disgaea 5 Complete (STEAM) | 59 | 2026-11-09 | 67 | 93% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 52 | [x] | Detroit: Become Human (STEAM) | 59 | 2026-11-29 | 63 | 60% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 53 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 58 | 2026-11-09 | 97 | 93% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 54 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 58 | 2026-11-29 | 78 | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 55 | [x] | Need for Speed: Hot Pursuit (STEAM) | 57 | 2026-11-09 | 90 | 70% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 56 | [x] | MapleStory (STEAM) | 57 | 2026-11-29 | 59 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 57 | [x] | Quake (STEAM) | 56 | 2026-11-09 | 180 | 65% |  |
| 58 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 56 | 2026-11-09 | 95 | 63% |  |
| 59 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 56 | 2026-11-25 | 69 | 83% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 60 | [x] | American Truck Simulator (STEAM) | 55 | 2026-11-09 | 93 | 63% |  |
| 61 | [x] | Borderlands 3 (STEAM) | 55 | 2026-11-09 | 87 | 95% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 62 | [x] | Fable - The Lost Chapters (STEAM) | 54 | 2026-11-09 | 90 | 86% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 63 | [x] | FINAL FANTASY XIII (STEAM) | 53 | 2026-11-22 | 517 | 63% |  |
| 64 | [x] | Call of Duty: World at War (STEAM) | 53 | 2026-11-09 | 75 | 74% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 65 | [x] | Fallout (STEAM) | 51 | 2026-11-09 | 85 | 62% |  |
| 66 | [x] | Caravan SandWitch (EPIC) | 50 | 2026-11-09 | 104 | 65% |  |
| 67 | [x] | Poppy Playtime (STEAM) | 50 | 2026-11-09 | 91 | 63% |  |
| 68 | [x] | eFootball™ (STEAM) | 50 | 2026-11-09 | 79 | 63% |  |
| 69 | [x] | ROB RUN (STEAM) | 50 | 2026-11-17 | 69 | 68% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 70 | [x] | MIO: Memories in Orbit (STEAM) | 49 | 2026-11-09 | 107 | 94% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 71 | [x] | Firewatch (STEAM) | 49 | 2026-11-10 | 104 | 96% |  |
| 72 | [x] | STEINS;GATE (STEAM) | 48 | 2026-11-09 | 80 | 84% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 73 | [x] | Cyberpunk 2077 (GOG) | 48 | 2026-11-09 | 75 | 73% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 74 | [x] | A Plague Tale: Innocence (STEAM) | 48 | 2026-11-09 | 52 | 63% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 75 | [x] | Darksiders (STEAM) | 47 | 2026-11-09 | 60 | 76% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 76 | [x] | Okami HD (STEAM) | 46 | 2026-11-09 | 87 | 96% |  |
| 77 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 76 | 76% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 78 | [x] | TBH: Task Bar Hero (STEAM) | 46 | 2026-11-09 | 71 | 82% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 79 | [x] | Moonlighter (EPIC) | 46 | 2026-11-09 | 50 | 95% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 80 | [x] | Sovereign Tower (STEAM) | 45 | 2026-11-09 | 102 | 80% |  |
| 81 | [x] | Oxygen Not Included (STEAM) | 45 | 2026-11-11 | 74 | 68% |  |
| 82 | [x] | Starbound (STEAM) | 44 | 2026-11-09 | 73 | 95% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 83 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 44 | 2026-11-09 | 64 | 74% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 84 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 43 | 2026-11-17 | 70 | 70% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 85 | [x] | METAL SLUG 3 (STEAM) | 43 | 2026-11-24 | 55 | 65% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 86 | [x] | Sonic Generations (STEAM) | 43 | 2026-11-09 | 50 | 64% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 87 | [x] | Metro 2033 (STEAM) | 42 | 2026-11-29 | 57 | 46% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 88 | [x] | Sol Cesto (EPIC) | 42 | 2026-11-09 | 42 | 71% | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 89 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 40 | 2026-11-09 | 77 | 84% |  |
| 90 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 39 | 2026-11-09 | 59 | 92% |  |
| 91 | [x] | Call of Juarez Gunslinger (STEAM) | 39 | 2026-11-09 | 52 | 62% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 92 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 39 | 2026-11-09 | 45 | 100% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 93 | [x] | Gunfire Reborn (STEAM) | 39 | 2026-11-09 | 44 | 91% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 94 | [x] | Overwatch® (STEAM) | 39 | 2026-11-10 | 44 | 81% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 95 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 38 | 2026-11-09 | 70 | 81% |  |
| 96 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 38 | 2026-11-09 | 67 | 79% |  |
| 97 | [x] | Borderlands: The Pre-Sequel (STEAM) | 37 | 2026-11-09 | 76 | 69% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 98 | [x] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 37 | 2026-11-29 | 73 | 18% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 99 | [x] | Digimon World: Next Order (STEAM) | 37 | 2026-11-09 | 73 | 88% |  |
| 100 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 37 | 2026-11-09 | 66 | 96% |  |
| 101 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 36 | 2026-11-09 | 67 | 85% |  |
| 102 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 36 | 2026-11-09 | 64 | 59% |  |
| 103 | [x] | L.A. Noire (STEAM) | 36 | 2026-11-24 | 47 | 68% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 104 | [x] | Darkest Dungeon® (EPIC) | 35 | 2026-11-09 | 73 | 89% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 105 | [x] | Age of Empires II (2013) (STEAM) | 35 | 2026-11-09 | 60 | 74% |  |
| 106 | [x] | CrossCode (GOG) | 35 | 2026-11-09 | 42 | 67% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 107 | [x] | Russian Fishing 4 (STEAM) | 35 | 2026-11-09 | 41 | 60% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 108 | [x] | Being a DIK (STEAM) | 34 | 2026-11-09 | 77 | 71% |  |
| 109 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 34 | 2026-11-09 | 59 | 73% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 110 | [x] | Dead by Daylight (STEAM) | 34 | 2026-11-09 | 38 | 72% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 111 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 34 | 2026-11-19 | 36 | 84% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 112 | [x] | Amnesia: The Dark Descent (STEAM) | 33 | 2026-11-09 | 72 | 90% |  |
| 113 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 54 | 81% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 114 | [x] | Aggelos (STEAM) | 33 | 2026-11-09 | 49 | 81% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 115 | [x] | Hearts of Iron IV (STEAM) | 32 | 2026-11-09 | 70 | 83% |  |
| 116 | [x] | COCOON (STEAM) | 32 | 2026-11-09 | 61 | 82% |  |
| 117 | [x] | SurrounDead (STEAM) | 32 | 2026-11-09 | 61 | 88% |  |
| 118 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 60 | 82% |  |
| 119 | [x] | Sonic Origins (STEAM) | 32 | 2026-11-09 | 58 | 78% |  |
| 120 | [x] | Street Fighter™ 6 (STEAM) | 32 | 2026-11-09 | 52 | 78% |  |
| 121 | [x] | Monster Hunter Wilds (STEAM) | 32 | 2026-11-09 | 33 | 86% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 122 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 31 | 2026-11-09 | 74 | 79% |  |
| 123 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 56 | 74% |  |
| 124 | [x] | Max Payne (STEAM) | 31 | 2026-11-09 | 54 | 76% |  |
| 125 | [x] | Gauntlet™  (STEAM) | 31 | 2026-11-11 | 49 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 126 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 31 | 2026-11-09 | 37 | 92% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 127 | [x] | Red Dead Redemption (STEAM) | 31 | 2026-11-09 | 34 | 47% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 128 | [x] | Yume Nikki (STEAM) | 30 | 2026-11-20 | 57 | 57% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 129 | [x] | FINAL FANTASY VII (2013) (STEAM) | 30 | 2026-11-09 | 46 | 48% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 130 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 29 | 2026-11-09 | 59 | 90% |  |
| 131 | [x] | Tomb Raider: Anniversary (STEAM) | 29 | 2026-11-09 | 57 | 67% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 132 | [x] | Earthion (STEAM) | 29 | 2026-11-09 | 52 | 100% |  |
| 133 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 29 | 2026-11-09 | 52 | 75% |  |
| 134 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 29 | 2026-11-09 | 49 | 77% |  |
| 135 | [x] | Resident Evil Village (STEAM) | 29 | 2026-11-09 | 49 | 87% |  |
| 136 | [x] | Need for Speed™ Rivals (STEAM) | 29 | 2026-11-10 | 46 | 73% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 137 | [x] | Plague Inc: Evolved (STEAM) | 29 | 2026-11-16 | 46 | 69% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 138 | [x] | Breathedge (STEAM) | 29 | 2026-11-23 | 43 | 71% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 139 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 29 | 2026-11-09 | 43 | 81% |  |
| 140 | [x] | SnowRunner (STEAM) | 29 | 2026-11-09 | 40 | 73% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 141 | [x] | Supermarket Together (STEAM) | 29 | 2026-11-18 | 37 | 71% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 142 | [x] | Metro: Last Light Complete Edition (STEAM) | 29 | 2026-11-10 | 35 | 74% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 143 | [x] | Ace Attorney Investigations Collection (STEAM) | 28 | 2026-11-09 | 56 | 86% |  |
| 144 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 28 | 2026-11-09 | 52 | 84% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 145 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 28 | 2026-11-09 | 46 | 67% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 146 | [x] | Resident Evil Revelations 2 (STEAM) | 27 | 2026-11-09 | 55 | 87% |  |
| 147 | [x] | XCOM 2 (STEAM) | 27 | 2026-11-09 | 50 | 74% |  |
| 148 | [x] | Prince of Persia: The Sands of Time (STEAM) | 27 | 2026-11-09 | 49 | 77% |  |
| 149 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 27 | 2026-11-09 | 47 | 93% |  |
| 150 | [x] | Yakuza: Like a Dragon (STEAM) | 27 | 2026-11-09 | 42 | 69% |  |
| 151 | [x] | Elite Dangerous (STEAM) | 27 | 2026-11-29 | 27 | 64% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 152 | [x] | Sable (EPIC) | 26 | 2026-11-29 | 64 | 61% |  |
| 153 | [x] | Heavy Rain (STEAM) | 26 | 2026-11-09 | 46 | 90% |  |
| 154 | [x] | Hero Siege (STEAM) | 26 | 2026-11-09 | 45 | 88% |  |
| 155 | [x] | Zero Escape: The Nonary Games (STEAM) | 26 | 2026-11-09 | 42 | 69% |  |
| 156 | [x] | Digimon Survive (STEAM) | 26 | 2026-11-09 | 38 | 88% |  |
| 157 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 91% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 158 | [x] | Secrets of Grindea (STEAM) | 25 | 2026-11-09 | 44 | 80% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 159 | [x] | Dead Rising 2 (STEAM) | 25 | 2026-11-09 | 42 | 83% |  |
| 160 | [x] | Palia (STEAM) | 25 | 2026-11-09 | 36 | 62% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 161 | [x] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 25 | 2026-11-19 | 32 | 80% | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 162 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 24 | 2026-11-09 | 46 | 52% |  |
| 163 | [x] | My Summer Car (STEAM) | 24 | 2026-11-09 | 38 | 68% |  |
| 164 | [x] | Ratatan (STEAM) | 24 | 2026-11-09 | 38 | 88% |  |
| 165 | [x] | Gothic II: Gold Classic (STEAM) | 24 | 2026-11-09 | 36 | 71% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 166 | [x] | Mortal Kombat 11 (STEAM) | 24 | 2026-11-27 | 35 | 64% |  |
| 167 | [x] | Capcom Arcade Stadium (STEAM) | 24 | 2026-11-09 | 34 | 70% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 168 | [x] | Cyberpunk 2077 (EPIC) | 24 | 2026-11-29 | 26 | 62% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 169 | [x] | Chained Echoes (GOG) | 23 | 2026-11-19 | 48 | 64% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 170 | [x] | Hatred (STEAM) | 23 | 2026-11-09 | 43 | 97% |  |
| 171 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 40 | 81% |  |
| 172 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 23 | 2026-11-09 | 39 | 90% |  |
| 173 | [x] | Dishonored 2 (STEAM) | 23 | 2026-11-09 | 35 | 61% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 174 | [x] | Ultimate Custom Night (STEAM) | 23 | 2026-11-29 | 34 | 62% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 175 | [x] | Hotline Miami (GOG) | 23 | 2026-11-18 | 31 | 70% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 176 | [x] | Jade Empire: Special Edition (GOG) | 23 | 2026-11-09 | 29 | 80% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 177 | [x] | Skullgirls 2nd Encore (STEAM) | 22 | 2026-11-10 | 58 | 77% |  |
| 178 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 22 | 2026-11-09 | 56 | 84% |  |
| 179 | [x] | Frostpunk (STEAM) | 22 | 2026-11-09 | 49 | 88% |  |
| 180 | [x] | Titanfall® 2 (STEAM) | 22 | 2026-11-09 | 41 | 70% |  |
| 181 | [x] | Gambonanza (STEAM) | 22 | 2026-11-09 | 40 | 90% |  |
| 182 | [x] | One-armed robber (STEAM) | 22 | 2026-11-09 | 38 | 69% |  |
| 183 | [x] | Return to Monkey Island (STEAM) | 22 | 2026-11-09 | 34 | 70% |  |
| 184 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 32 | 64% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 185 | [x] | Asphalt Legends  (STEAM) | 22 | 2026-11-29 | 26 | 62% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 186 | [x] | Crab Game (STEAM) | 22 | 2026-11-09 | 25 | 64% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 187 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 21 | 2026-11-09 | 57 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 188 | [x] | Deponia (STEAM) | 21 | 2026-11-09 | 43 | 85% |  |
| 189 | [x] | Prince of Persia (GOG) | 21 | 2026-11-09 | 42 | 70% |  |
| 190 | [x] | Cat Mail Co. (STEAM) | 21 | 2026-11-09 | 40 | 92% |  |
| 191 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 21 | 2026-11-09 | 40 | 95% |  |
| 192 | [x] | Big Walk (STEAM) | 21 | 2026-11-29 | 38 | 63% |  |
| 193 | [x] | Worms W.M.D (STEAM) | 21 | 2026-11-09 | 38 | 96% |  |
| 194 | [x] | Sorry We're Closed (EPIC) | 21 | 2026-11-29 | 36 | 55% |  |
| 195 | [x] | Opus Magnum (STEAM) | 21 | 2026-11-09 | 33 | 100% |  |
| 196 | [x] | Goose Goose Duck (STEAM) | 21 | 2026-11-18 | 31 | 82% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 197 | [x] | The Bazaar (STEAM) | 20 | 2026-11-09 | 44 | 81% |  |
| 198 | [x] | Control Ultimate Edition (GOG) | 20 | 2026-11-09 | 34 | 62% |  |
| 199 | [x] | Limbus Company (STEAM) | 20 | 2026-11-09 | 33 | 94% |  |
| 200 | [x] | Maneater (STEAM) | 20 | 2026-11-29 | 30 | 66% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 201 | [x] | Subnautica 2 (STEAM) | 20 | 2026-11-15 | 26 | 88% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 202 | [x] | Assassin's Creed IV Black Flag (STEAM) | 20 | 2026-11-29 | 23 | 65% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 203 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 204 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 75% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 205 | [x] | Battle Brothers (STEAM) | 19 | 2026-11-09 | 39 | 82% |  |
| 206 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 38 | 75% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 207 | [x] | Tower and Sword of Succubus (STEAM) | 19 | 2026-11-09 | 37 | 75% |  |
| 208 | [x] | Trailmakers (STEAM) | 19 | 2026-11-09 | 35 | 100% |  |
| 209 | [x] | GOD EATER RESURRECTION (STEAM) | 19 | 2026-11-09 | 32 | 87% |  |
| 210 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 19 | 2026-11-09 | 30 | 81% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 211 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 28 | 81% |  |
| 212 | [x] | Torchlight II (EPIC) | 19 | 2026-11-09 | 27 | 81% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 213 | [x] | Crusader Kings III (STEAM) | 19 | 2026-11-18 | 23 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 214 | [x] | Watch Dogs 2 (EPIC) | 19 | 2026-11-29 | 21 | 61% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 215 | [x] | Counter-Strike: Condition Zero (STEAM) | 18 | 2026-11-11 | 38 | 32% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 216 | [x] | Mirror's Edge™ (GOG) | 18 | 2026-11-13 | 36 | 91% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 217 | [x] | Wizard of Legend (EPIC) | 18 | 2026-11-09 | 35 | 82% |  |
| 218 | [x] | Pinball FX Classic (STEAM) | 18 | 2026-11-09 | 35 | 86% |  |
| 219 | [x] | Capcom Fighting Collection 2 (STEAM) | 18 | 2026-11-09 | 34 | 90% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 220 | [x] | Guildrun Demo (STEAM) | 18 | 2026-11-09 | 33 | 82% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 221 | [x] | Tabletop Simulator (STEAM) | 18 | 2026-11-09 | 30 | 74% |  |
| 222 | [x] | CRUEL (STEAM) | 18 | 2026-11-09 | 28 | 89% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 223 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 18 | 2026-11-15 | 28 | 66% |  |
| 224 | [x] | Dead Island (STEAM) | 18 | 2026-11-09 | 27 | 88% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 225 | [x] | Stick It to the Stickman (STEAM) | 18 | 2026-11-09 | 26 | 95% |  |
| 226 | [x] | Dark Sector (STEAM) | 18 | 2026-11-21 | 24 | 100% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 227 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 228 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 229 | [x] | Crazy Taxi (STEAM) | 17 | 2026-11-10 | 42 | 79% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 230 | [x] | Mini Metro (STEAM) | 17 | 2026-11-16 | 32 | 63% |  |
| 231 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 17 | 2026-11-26 | 30 | 72% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 232 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-11-29 | 29 | 80% |  |
| 233 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 234 | [x] | Timberborn (STEAM) | 17 | 2026-11-09 | 25 | 100% |  |
| 235 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 70% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 236 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 69% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 237 | [x] | Flotsam (EPIC) | 16 | 2026-11-20 | 38 | 39% |  |
| 238 | [x] | Akane (STEAM) | 16 | 2026-11-29 | 34 | n/a |  |
| 239 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 240 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 56% |  |
| 241 | [x] | Mafia II (Classic) (GOG) | 16 | 2026-11-24 | 26 | 83% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 242 | [x] | Warhammer 40,000: Boltgun (GOG) | 16 | 2026-11-13 | 25 | 79% |  |
| 243 | [x] | AER Memories of Old (EPIC) | 16 | 2026-11-09 | 24 | 94% |  |
| 244 | [x] | Alabaster Dawn Demo (STEAM) | 16 | 2026-11-27 | 24 | 67% |  |
| 245 | [x] | Party Animals (STEAM) | 16 | 2026-11-09 | 24 | 75% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 246 | [x] | Yakuza 0 (GOG) | 16 | 2026-11-25 | 23 | 69% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 247 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 248 | [x] | sobosuba (STEAM) | 15 | 2026-11-09 | 37 | 83% |  |
| 249 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 15 | 2026-11-11 | 36 | 81% |  |
| 250 | [x] | Backpack Battles (STEAM) | 15 | 2026-11-09 | 35 | 91% |  |
| 251 | [x] | Strider (STEAM) | 15 | 2026-11-20 | 31 | 71% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 252 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 25 | 91% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 253 | [x] | Invisible, Inc. (STEAM) | 15 | 2026-11-09 | 23 | 100% |  |
| 254 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 255 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 256 | [x] | Treasure of Nadia (GOG) | 15 | 2026-11-02 | 21 | 100% | [#413](https://github.com/GameNative/gamenative-compat/issues/413) |
| 257 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 258 | [x] | Styx: Master of Shadows (EPIC) | 14 | 2026-11-23 | 38 | 56% |  |
| 259 | [x] | Far Cry® (GOG) | 14 | 2026-11-03 | 29 | 87% |  |
| 260 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-11-27 | 29 | 67% |  |
| 261 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 14 | 2026-11-09 | 29 | 93% |  |
| 262 | [x] | Formula Legends (STEAM) | 14 | 2026-11-11 | 28 | 100% |  |
| 263 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 28 | 91% |  |
| 264 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 88% |  |
| 265 | [x] | Far Far West (STEAM) | 14 | 2026-11-09 | 25 | 36% |  |
| 266 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 24 | 90% |  |
| 267 | [x] | Horny Villa (STEAM) | 14 | 2026-11-09 | 24 | 81% |  |
| 268 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 87% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 269 | [x] | Nex Machina (STEAM) | 14 | 2026-11-09 | 23 | 94% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 270 | [x] | Capcom Fighting Collection (STEAM) | 14 | 2026-11-09 | 21 | 85% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 271 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 272 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 273 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 274 | [x] | This War of Mine (STEAM) | 13 | 2026-11-17 | 30 | 58% |  |
| 275 | [x] | Spooky's Jump Scare Mansion (STEAM) | 13 | 2026-11-25 | 29 | 70% |  |
| 276 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 27 | 77% |  |
| 277 | [x] | Revolution Idle (STEAM) | 13 | 2026-11-08 | 27 | 100% |  |
| 278 | [x] | Castle in the Clouds (STEAM) | 13 | 2026-11-09 | 26 | 67% |  |
| 279 | [x] | MX Bikes (STEAM) | 13 | 2026-11-09 | 26 | 96% |  |
| 280 | [x] | Katana ZERO (GOG) | 13 | 2026-11-24 | 25 | 60% |  |
| 281 | [x] | Gloomwood (STEAM) | 13 | 2026-11-29 | 24 | 60% |  |
| 282 | [x] | Sons Of The Forest (STEAM) | 13 | 2026-11-09 | 24 | 73% |  |
| 283 | [x] | A Plague Tale: Innocence (GOG) | 13 | 2026-11-29 | 23 | 90% |  |
| 284 | [x] | Cities: Skylines (STEAM) | 13 | 2026-11-29 | 23 | 70% | [#233](https://github.com/GameNative/gamenative-compat/issues/233) |
| 285 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 23 | 78% |  |
| 286 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 13 | 2026-11-29 | 22 | 63% |  |
| 287 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 288 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-11-09 | 21 | 67% |  |
| 289 | [x] | Scrap Mechanic (STEAM) | 13 | 2026-11-09 | 21 | 80% |  |
| 290 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 291 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 21 | 94% |  |
| 292 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 93% |  |
| 293 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 294 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 295 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 20 | 83% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 296 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 20 | 100% |  |
| 297 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 34 | n/a |  |
| 298 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 12 | 2026-11-13 | 28 | 73% |  |
| 299 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 300 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 301 | [x] | 12 is Better Than 6 (STEAM) | 12 | 2026-11-09 | 23 | n/a |  |
| 302 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 22 | 73% |  |
| 303 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 304 | [x] | FATE (STEAM) | 12 | 2026-11-01 | 21 | 91% |  |
| 305 | [x] | Jazz Jackrabbit 2: The Secret Files (GOG) | 12 | 2026-11-05 | 20 | 100% |  |
| 306 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 307 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 85% |  |
| 308 | [x] | SWORN (STEAM) | 11 | 2026-11-09 | 26 | 100% |  |
| 309 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-11-29 | 24 | 61% |  |
| 310 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 76% |  |
| 311 | [x] | Antichamber (STEAM) | 11 | 2026-11-18 | 23 | 83% |  |
| 312 | [x] | Ready or Not (STEAM) | 11 | 2026-11-09 | 23 | 78% |  |
| 313 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 314 | [x] | Cruelty Squad (STEAM) | 11 | 2026-11-09 | 21 | 80% |  |
| 315 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 316 | [x] | Another World: 20th Anniversary Edition (GOG) | 11 | 2026-11-21 | 20 | 73% |  |
| 317 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 318 | [x] | F1 2015 (STEAM) | 10 | 2026-11-05 | 29 | 91% |  |
| 319 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 86% |  |
| 320 | [x] | Blaster Master Zero (STEAM) | 10 | 2026-11-11 | 26 | 88% |  |
| 321 | [x] | Intravenous 2 (STEAM) | 10 | 2026-11-09 | 25 | 95% |  |
| 322 | [x] | Overlord (STEAM) | 10 | 2026-11-08 | 25 | 33% |  |
| 323 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 10 | 2026-11-09 | 24 | 89% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 324 | [x] | SKALD: Against the Black Priory (STEAM) | 10 | 2026-11-09 | 23 | 93% |  |
| 325 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 10 | 2026-11-10 | 22 | 75% |  |
| 326 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 22 | 95% |  |
| 327 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 10 | 2026-11-09 | 21 | 89% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 328 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-11-18 | 20 | 82% |  |
| 329 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 330 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 331 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 332 | [x] | Pillars of Eternity (STEAM) | 10 | 2026-11-21 | 20 | 100% |  |
| 333 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 334 | [x] | Moonlight Peaks (STEAM) | 9 | 2026-11-09 | 23 | 69% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 335 | [x] | Batman™: Arkham Origins (GOG) | 9 | 2026-11-09 | 22 | 93% |  |
| 336 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 337 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 338 | [x] | Quake III Arena (STEAM) | 9 | 2026-11-03 | 20 | 27% |  |
| 339 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 340 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 341 | [x] | GRIP: Combat Racing (STEAM) | 8 | 2026-11-09 | 29 | 89% |  |
| 342 | [x] | GRANDIA HD Remaster (STEAM) | 8 | 2026-11-09 | 22 | 93% |  |
| 343 | [x] | Aperture Desk Job (STEAM) | 8 | 2026-11-03 | 21 | n/a |  |
| 344 | [x] | BIT.TRIP Presents... Runner2: Future Legend of Rhythm Alien (STEAM) | 8 | 2026-11-01 | 21 | n/a |  |
| 345 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 69% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 346 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 347 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 8 | 2026-11-09 | 20 | 77% |  |
| 348 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 349 | [x] | Lust Goddess (STEAM) | 7 | 2026-11-09 | 21 | 61% |  |
| 350 | [x] | WORLD OF FINAL FANTASY (STEAM) | 7 | 2026-11-09 | 21 | 88% |  |
| 351 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 352 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 91% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 353 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 354 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 23 | 85% |  |
| 355 | [x] | Rayman Origins (GOG) | 6 | 2026-11-09 | 20 | 40% |  |
| 356 | [x] | Life is Strange Remastered (STEAM) | 5 | 2026-11-09 | 20 | 85% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
