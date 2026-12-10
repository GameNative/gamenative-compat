# GameNative compatibility worklist

Generated: `2026-12-10T04:15:12.098Z` · Ratings since: `2026-09-11T04:15:12.098Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 131 |
| Fix shipped, waiting for ratings | 14 |
| First launch fails | 258 |
| Mixed | 399 |
| Works | 1025 |
| Total | 1917 |

## Does not work (90)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 322 | 426 | 76% (since fix) | Does not open (89%) | 52% | today | 61% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 40 | 43 | 93% (since fix) | Does not open (86%) | 57% | today | 53% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | Rocket League® (EPIC) | 27 | 37 | 73% (14d) | Does not open (77%) | 46% | today | 52% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 4 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 22 | 27 | 81% (14d) | Does not open (78%) | 48% | today | n/a | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 5 | [x] 2026-10-18 | Project Zomboid (STEAM) | 85 | 98 | 87% (since fix) | Does not open (69%) | 32% | today | 46% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 6 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 20 | 27 | 74% (14d) | Does not open (61%) | 40% | 1d ago | 55% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 7 | [ ] | VRChat (STEAM) | 12 | 14 | 86% (since fix) | Does not open (82%) | 31% | today | 39% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 8 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (14d) | Does not open (82%) | 40% | 3d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 9 | [ ] | Order of the Sinking Star (STEAM) | 17 | 20 | 85% (14d) | Does not open (70%) | 57% | today | n/a | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 10 | [ ] | Borderlands 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (75%) | 42% | today | 40% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 11 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 58% | today | 45% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 12 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 37% | 2d ago | n/a | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 13 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (last 20) | Does not open (77%) | 49% | today | n/a | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 14 | [ ] | Phasmophobia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 38% | today | n/a | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 15 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 35% | 1d ago | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 16 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 20% | 3d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 17 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 39% | 2d ago | n/a | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 18 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (72%) | 56% | 1d ago | n/a | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 19 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 45% | 2d ago | n/a | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 20 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 40% | 14d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 21 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (65%) | 49% | today | n/a | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 22 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 59% | 1d ago | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 23 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 48% | today | 45% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 24 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 33% | today | n/a | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 25 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 13% | 4d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 26 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 50% | 10d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 27 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 12% | 2d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 28 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 33 | 70% (since fix) | Does not open (75%) | 50% | 1d ago | n/a | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 29 | [ ] | Stumble Guys (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 42% | today | n/a | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 30 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 7% | 8d ago | n/a | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 31 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (90%) | 56% | 3d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 32 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 46% | 1d ago | n/a | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 33 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 57% | 4d ago | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 34 | [ ] | Call of Duty: Black Ops II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 57% | 1d ago | n/a | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 35 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 5% | today | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 36 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 29% | 3d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 37 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 57% | 11d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 38 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 42% | today | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 39 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (72%) | 9% | 6d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 40 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 53% | 2d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 41 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (69%) | 0% | 8d ago | n/a | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 42 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 48% | 9d ago | n/a | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 43 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 26d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 44 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 8% | 4d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 45 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (90%) | 48% | 3d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 46 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 21d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 47 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 52% | 5d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 48 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 33% | 16d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 49 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 17% | today | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 50 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (66%) | 11% | today | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 51 | [ ] | Dead Space 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 26% | 4d ago | n/a | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 52 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 27% | today | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 53 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | 0% | 43d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 54 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 10% | 10d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 55 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 9% | 6d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 56 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (91%) | 30% | 8d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 57 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 0% | 1d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 58 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (97%) | 12% | 22d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 59 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 9% | 9d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 60 | [ ] | MECCHA CHAMELEON (STEAM) | 16 | 20 | 80% (last 20) | Does not open (70%) | 49% | 4d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 61 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 58% | 8d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 62 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (84%) | 7% | today | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 63 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 0% | 2d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 64 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 7% | 8d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 65 | [ ] | Happy Wheels (STEAM) | 15 | 20 | 75% (last 20) | No graphics (52%) | 41% | 2d ago | n/a | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 66 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (72%) | 19% | 2d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 67 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (73%) | 4% | 13d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 68 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 14d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 69 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | Does not open (54%) | 54% | 12d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 70 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 38% | 12d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 71 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (67%) | 11% | 4d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 72 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (83%) | 0% | 25d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 73 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 50% | 19d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 74 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 55% | 1d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 75 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 12% | 4d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 76 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 27% | 2d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 77 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 19% | 2d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 78 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 13d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 79 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 29% | 11d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 80 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 23% | 3d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 81 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 21% | 1d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 82 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 39% | 2d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 83 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 50% | 3d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 84 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 37% | 13d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 85 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 0% | 2d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 86 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 3% | today | n/a | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 87 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 40% | 16d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 88 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (62%) | 54% | 3d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 89 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 0% | 3d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 90 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 47% | 16d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |

## Probably does not work (131)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 24 | 25 | 96% (14d) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 2 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 11d ago | n/a |  |
| 3 | [ ] | Bully: Scholarship Edition (STEAM) | 19 | 32 | 59% (14d) | Does not open (70%) | 32% | 1d ago | 88% |  |
| 4 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 21% | 1d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 5 | [ ] | Garry's Mod (STEAM) | 28 | 46 | 61% (since fix) | Does not open (83%) | 57% | 1d ago | 64% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 6 | [ ] | The Sims™ 4 (STEAM) | 26 | 43 | 60% (since fix) | Does not open (83%) | 56% | 1d ago | 86% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 7 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 56% | today | n/a |  |
| 8 | [ ] | Mark of the Deep (EPIC) | 11 | 20 | 55% (last 20) | Does not open (87%) | 48% | 1d ago | n/a | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 9 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 27 | 50 | 54% (since fix) | Does not open (75%) | 45% | today | 75% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 10 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 3d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 11 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 27 | 67% (since fix) | Does not open (90%) | 57% | today | n/a | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 12 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 3d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 13 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (72%) | 59% | today | 33% (drop) | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 14 | [ ] | Watch_Dogs (STEAM) | 8 | 16 | 50% (since fix) | Does not open (83%) | 46% | today | 80% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 15 | [ ] | eFootball™ (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 55% | 1d ago | 58% |  |
| 16 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 37d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 17 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 10 | 20 | 50% (last 20) | Does not open (77%) | 51% | 3d ago | n/a |  |
| 18 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 57% | 10d ago | n/a |  |
| 19 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 46% | 11d ago | n/a |  |
| 20 | [ ] | Loftia (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 58% | 2d ago | n/a |  |
| 21 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (45%) | 52% | today | n/a |  |
| 22 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 55% | 1d ago | n/a |  |
| 23 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 34% | 7d ago | 23% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 24 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 49% | today | n/a | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 25 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 16% | 6d ago | n/a | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 26 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 55% | 1d ago | n/a |  |
| 27 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (40%) | n/a | 19d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 28 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 60d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 29 | [ ] | Max Payne 3 (STEAM) | 11 | 18 | 61% (since fix) | Does not open (88%) | 43% | today | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 30 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (66%) | n/a | 6d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 31 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 37% | 2d ago | n/a | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 32 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 26d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 33 | [ ] | Hi-Fi RUSH (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 50% | 1d ago | n/a | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 34 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 17d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 35 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 9d ago | n/a |  |
| 36 | [ ] | Path of Exile 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 57% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 37 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 44d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 38 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 54% | today | n/a | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 39 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 13d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 40 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 46% | 8d ago | n/a |  |
| 41 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 59% | today | n/a |  |
| 42 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 33d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 43 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 6d ago | n/a |  |
| 44 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 4d ago | n/a |  |
| 45 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 41d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 46 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | n/a | today | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 47 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 29d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 48 | [ ] | Deliver At All Costs (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 57% | 1d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 49 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 27d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 50 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | n/a | 38d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 51 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | 11d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 52 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 5% | 4d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 53 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | n/a | today | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 54 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 23d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 55 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | n/a | 14d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 56 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | n/a | 17d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 57 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | n/a | 5d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 58 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 14d ago | n/a |  |
| 59 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 11d ago | n/a |  |
| 60 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (50%) | 56% | 1d ago | n/a |  |
| 61 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 8d ago | n/a |  |
| 62 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 32% | 6d ago | n/a |  |
| 63 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (92%) | n/a | 4d ago | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 64 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | n/a | 3d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 65 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 11d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 66 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 1d ago | n/a |  |
| 67 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | n/a | 8d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 68 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 42% | 5d ago | n/a | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 69 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 17% | 3d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 70 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 35% | 14d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 71 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (52%) | 57% | 7d ago | n/a |  |
| 72 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 5d ago | n/a |  |
| 73 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 14d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 74 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | n/a | 5d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 75 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | n/a | 5d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 76 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | n/a | 3d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 77 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 54% | 3d ago | n/a |  |
| 78 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 43d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 79 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 2d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 80 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 15d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 81 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 50d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 82 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 44% | today | n/a |  |
| 83 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 3d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 84 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 85 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 54% | 7d ago | n/a |  |
| 86 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 5d ago | n/a |  |
| 87 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 3d ago | n/a |  |
| 88 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 31% | 8d ago | n/a |  |
| 89 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 31d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 90 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 7d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 91 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | n/a | 9d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 92 | [ ] | Graveyard Keeper 2 (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 93 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 12d ago | n/a |  |
| 94 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 40% | 2d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 95 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 32d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 96 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 54% | 10d ago | n/a |  |
| 97 | [ ] | Metro Last Light Redux (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 19% | 2d ago | n/a |  |
| 98 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 54% | today | n/a |  |
| 99 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 43% | 8d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 100 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 15d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 101 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | today | n/a |  |
| 102 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (65%) | n/a | 4d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 103 | [ ] | SimCity 4 Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 5d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 104 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 31% | 2d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 105 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 3d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 106 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 50% | 1d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 107 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 108 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 57% | 3d ago | n/a |  |
| 109 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 47% | 2d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 110 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 50% | 11d ago | n/a |  |
| 111 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 35d ago | n/a |  |
| 112 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 32% | 2d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 113 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | 3d ago | n/a |  |
| 114 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 16d ago | n/a |  |
| 115 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 8d ago | n/a |  |
| 116 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 50% | today | n/a | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 117 | [ ] | Asphalt Legends  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 56% | 1d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 118 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (30%) | 53% | today | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 119 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 53% | 40d ago | n/a |  |
| 120 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 3d ago | n/a |  |
| 121 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | 10d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 122 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 5d ago | n/a |  |
| 123 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 6d ago | n/a |  |
| 124 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 53% | 5d ago | n/a |  |
| 125 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 126 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 127 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | n/a | today | n/a |  |
| 128 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 42% | 1d ago | n/a |  |
| 129 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 56% | 2d ago | n/a |  |
| 130 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 22d ago | n/a |  |
| 131 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | n/a | 5d ago | n/a |  |

## Fix shipped, waiting for ratings (14)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 5 | 3 | today |  |
| 2 | Trackmania (STEAM) | n/a | 7 | 1 | 6d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 3 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 6d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Red Dead Redemption (STEAM) | 2026-11-04 | 3 | 3 | 1d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 5 | South Park The Fractured But Whole (STEAM) | n/a | 6 | 6 | today | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 6 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 2d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 7 | Rayman Legends (STEAM) | n/a | 6 | 6 | today | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 8 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 8d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 9 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 23d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 10 | XCOM: Enemy Unknown (STEAM) | n/a | 4 | 2 | 1d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 11 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | today | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 12 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | today | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 13 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 6d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 14 | Goose Goose Duck (STEAM) | 2026-12-01 | 1 | 1 | 4d ago | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |

## Works, but the first launch usually fails (258)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 73 | 97 | 75% (14d) | Does not open (60%) | 96% | today | 98% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 148 | 201 | 74% (since fix) | Does not open (87%) | 85% | today | 88% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 53 | 69 | 77% (14d) | Does not open (55%) | 84% | today | 77% |  |
| 4 | [ ] | MONSTER HUNTER RISE (STEAM) | 52 | 86 | 60% (14d) | Does not open (81%) | 62% | today | 69% |  |
| 5 | [ ] | Slay the Spire (STEAM) | 46 | 87 | 53% (14d) | Does not open (82%) | 69% | today | 84% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 6 | [ ] | Halo: The Master Chief Collection (STEAM) | 26 | 49 | 53% (since fix) | Does not open (47%) | 88% | today | 70% |  |
| 7 | [ ] | Absolum (STEAM) | 39 | 77 | 51% (14d) | Does not open (81%) | 81% | today | 88% |  |
| 8 | [ ] | RimWorld (STEAM) | 35 | 41 | 85% (14d) | Does not open (61%) | 60% | today | 17% (drop) |  |
| 9 | [ ] | Grand Theft Auto V (EPIC) | 32 | 36 | 89% (14d) | Does not open (88%) | 82% | today | 76% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 10 | [ ] | Valheim (STEAM) | 75 | 137 | 55% (since fix) | Does not open (48%) | 79% | today | 63% |  |
| 11 | [ ] | Assassin's Creed (STEAM) | 21 | 34 | 62% (14d) | Controller issues (70%) | 80% | today | 89% |  |
| 12 | [ ] | ROB RUN (STEAM) | 20 | 34 | 59% (14d) | Does not open (80%) | 77% | 1d ago | 83% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 13 | [ ] | Counter-Strike 2 (STEAM) | 64 | 105 | 61% (since fix) | Does not open (67%) | 62% | 3d ago | 67% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 14 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 24 | 71% (14d) | Does not open (59%) | 87% | 1d ago | n/a |  |
| 15 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 18 | 20 | 90% (last 20) | Does not open (87%) | 78% | today | 84% |  |
| 16 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (36%) | 71% | 3d ago | n/a |  |
| 17 | [ ] | Castlevania Advance Collection (STEAM) | 15 | 22 | 68% (14d) | Controller issues (97%) | 92% | today | n/a | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 18 | [ ] | Lethal Company (STEAM) | 15 | 21 | 71% (14d) | Does not open (58%) | 85% | today | n/a |  |
| 19 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 96% | 1d ago | n/a | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 20 | [ ] | Devil May Cry 5 (STEAM) | 14 | 25 | 56% (14d) | Does not open (82%) | 69% | today | 63% |  |
| 21 | [ ] | Assetto Corsa (STEAM) | 14 | 27 | 52% (14d) | Controller issues (46%) | 81% | today | 75% |  |
| 22 | [ ] | DREDGE (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 64% | today | 36% (drop) | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 23 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (49%) | 86% | today | 88% |  |
| 24 | [ ] | PEAK (STEAM) | 12 | 24 | 50% (14d) | Does not open (66%) | 78% | today | 95% |  |
| 25 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 21 | 57% (14d) | Does not open (68%) | 76% | 1d ago | n/a | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 26 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 69% | 7d ago | n/a |  |
| 27 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (32%) | 73% | today | 79% |  |
| 28 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 66% | today | 30% (drop) |  |
| 29 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (91%) | 88% | today | n/a |  |
| 30 | [ ] | WendyQuest (STEAM) | 11 | 22 | 50% (14d) | Does not open (80%) | 75% | today | n/a |  |
| 31 | [ ] | Overcooked! 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (93%) | 78% | 2d ago | n/a |  |
| 32 | [ ] | Dead Space (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 69% | today | 62% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 33 | [ ] | The Forest (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 79% | 1d ago | 81% |  |
| 34 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 47 | 57% (since fix) | Does not open (74%) | 86% | today | 100% |  |
| 35 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (97%) | 69% | 2d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 36 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 88% | today | 69% |  |
| 37 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (40%) | 72% | today | 71% |  |
| 38 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 71% | today | 88% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 39 | [ ] | BeamNG.drive (STEAM) | 10 | 20 | 50% (14d) | Does not open (78%) | 66% | today | 58% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 40 | [ ] | Euro Truck Simulator 2 (STEAM) | 10 | 20 | 50% (14d) | Does not open (67%) | 65% | 1d ago | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 41 | [ ] | FINAL FANTASY (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 81% | 1d ago | 92% |  |
| 42 | [ ] | Until Then (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 60% | today | 90% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 43 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 87% | today | 92% |  |
| 44 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (63%) | 91% | 4d ago | n/a |  |
| 45 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 72% | 2d ago | 85% |  |
| 46 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 70% | today | n/a |  |
| 47 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (61%) | 80% | 1d ago | n/a | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 48 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (42%) | 80% | today | n/a |  |
| 49 | [ ] | Dead by Daylight (STEAM) | 5 | 10 | 50% (since fix) | Does not open (67%) | 60% | today | 56% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 50 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 12d ago | n/a |  |
| 51 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (61%) | 71% | 1d ago | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 52 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 73% | 1d ago | n/a | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 53 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 86% | today | 93% |  |
| 54 | [ ] | Fallout: New Vegas (EPIC) | 20 | 20 | 100% (last 20) | Does not open (59%) | 84% | today | n/a |  |
| 55 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 65% | 1d ago | n/a |  |
| 56 | [ ] | Team Fortress 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (66%) | 77% | today | 68% |  |
| 57 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (62%) | 88% | 1d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 58 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 94% | 1d ago | n/a | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 59 | [ ] | Hello Kitty Island Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (91%) | 75% | 1d ago | 33% (drop) |  |
| 60 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 61% | 5d ago | n/a | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 61 | [ ] | Alien: Isolation (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 71% | 1d ago | n/a |  |
| 62 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 77% | 4d ago | n/a |  |
| 63 | [ ] | Far Cry® 3 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 61% | 3d ago | 54% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 64 | [ ] | Castlevania Anniversary Collection (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 63% | today | n/a | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 65 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (52%) | 100% | 1d ago | n/a |  |
| 66 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 65% | 7d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 67 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 70% | 1d ago | n/a | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 68 | [ ] | Resident Evil 4 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 78% | today | 69% |  |
| 69 | [ ] | L.A. Noire (STEAM) | 12 | 18 | 67% (since fix) | Does not open (96%) | 62% | 1d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 70 | [ ] | Borderlands 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (46%) | 89% | today | n/a | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 71 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (65%) | 87% | 4d ago | n/a |  |
| 72 | [ ] | SurrounDead (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (76%) | 80% | today | n/a |  |
| 73 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 76% | 3d ago | n/a |  |
| 74 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 81% | 2d ago | n/a |  |
| 75 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (78%) | 87% | 15d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 76 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (44%) | 86% | 7d ago | n/a |  |
| 77 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 84% | 9d ago | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 78 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (66%) | 69% | 2d ago | n/a | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 79 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 93% | 2d ago | n/a |  |
| 80 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 73% | 3d ago | n/a |  |
| 81 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 66% | 5d ago | n/a |  |
| 82 | [ ] | Art of Rally (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 60% | 1d ago | n/a | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 83 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 89% | today | n/a |  |
| 84 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 85% | today | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 85 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (70%) | 65% | 2d ago | n/a |  |
| 86 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 69% | 2d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 87 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 79% | 2d ago | n/a | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 88 | [ ] | Rocket League (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 83% | today | 64% |  |
| 89 | [ ] | Hollow Knight: Silksong (GOG) | 10 | 20 | 50% (last 20) | Does not open (68%) | 70% | today | 70% |  |
| 90 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 87% | 1d ago | n/a | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 91 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 60% | 4d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 92 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (52%) | 75% | 3d ago | n/a | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 93 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 71% | 1d ago | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 94 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 70% | 3d ago | n/a |  |
| 95 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 80% | 1d ago | n/a |  |
| 96 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 63% | 7d ago | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 97 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (57%) | 76% | 2d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 98 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 76% | 2d ago | n/a |  |
| 99 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 82% | 1d ago | n/a |  |
| 100 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 4d ago | n/a |  |
| 101 | [ ] | Chained Echoes (GOG) | 12 | 20 | 60% (last 20) | Does not open (60%) | 68% | 2d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 102 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | 85% | today | 64% |  |
| 103 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 71% | 2d ago | n/a |  |
| 104 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 75% | 3d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 105 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 70% | 15d ago | n/a |  |
| 106 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 74% | 4d ago | n/a |  |
| 107 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | No graphics (50%) | 90% | 3d ago | n/a |  |
| 108 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 87% | 1d ago | n/a |  |
| 109 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (64%) | 62% | 2d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 110 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 67% | 4d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 111 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 11 | 20 | 55% (last 20) | Does not open (43%) | 91% | 1d ago | n/a |  |
| 112 | [ ] | Escape from Duckov (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (73%) | 95% | today | 100% |  |
| 113 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 94% | 2d ago | n/a |  |
| 114 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 67% | 14d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 115 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 81% | 14d ago | n/a |  |
| 116 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 66% | 1d ago | n/a |  |
| 117 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 71% | 9d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 118 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (61%) | 70% | 6d ago | n/a |  |
| 119 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | 1d ago | n/a |  |
| 120 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (41%) | 72% | 4d ago | n/a | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 121 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (85%) | 68% | today | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 122 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 62% | 2d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 123 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 64% | today | n/a |  |
| 124 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 83% | 6d ago | n/a |  |
| 125 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 75% | 4d ago | n/a |  |
| 126 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 83% | 5d ago | n/a |  |
| 127 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (47%) | 97% | today | n/a |  |
| 128 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 76% | today | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 129 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 89% | 7d ago | n/a |  |
| 130 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 82% | today | n/a |  |
| 131 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 88% | 20d ago | n/a |  |
| 132 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 80% | 5d ago | n/a |  |
| 133 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 4d ago | n/a |  |
| 134 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 74% | 26d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 135 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 100% | today | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 136 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 80% | 3d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 137 | [ ] | Sonic Origins (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 77% | 4d ago | n/a |  |
| 138 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (83%) | 97% | 3d ago | n/a |  |
| 139 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 78% | 1d ago | n/a |  |
| 140 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 68% | 4d ago | n/a |  |
| 141 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (40%) | 82% | 2d ago | n/a | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 142 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (38%) | 89% | today | n/a |  |
| 143 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 89% | today | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 144 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 79% | today | n/a |  |
| 145 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 89% | 7d ago | n/a |  |
| 146 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (82%) | 62% | 5d ago | n/a |  |
| 147 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (36%) | 74% | 7d ago | n/a |  |
| 148 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 88% | 2d ago | n/a |  |
| 149 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 69% | 6d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 150 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (63%) | 82% | 4d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 151 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 65% | 1d ago | n/a | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 152 | [ ] | Dead Rising 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 72% | 2d ago | n/a |  |
| 153 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 73% | 4d ago | n/a |  |
| 154 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 93% | 9d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 155 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 69% | 2d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 156 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (57%) | 79% | 10d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 157 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 16d ago | n/a |  |
| 158 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (76%) | 75% | 7d ago | n/a |  |
| 159 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 61% | 13d ago | n/a |  |
| 160 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 92% | 4d ago | n/a |  |
| 161 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 89% | 9d ago | n/a |  |
| 162 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 76% | today | n/a |  |
| 163 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 88% | 11d ago | n/a |  |
| 164 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 79% | 5d ago | n/a |  |
| 165 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 88% | 4d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 166 | [ ] | Opus Magnum (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 100% | 4d ago | n/a |  |
| 167 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 62% | 2d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 168 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 85% | 1d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 169 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 66% | 5d ago | n/a |  |
| 170 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 71% | 1d ago | n/a |  |
| 171 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 90% | 1d ago | n/a |  |
| 172 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (78%) | 60% | 2d ago | n/a | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 173 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 78% | 4d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 174 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 83% | 1d ago | n/a |  |
| 175 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 60% | 2d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 176 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | 3d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 177 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 71% | 10d ago | n/a |  |
| 178 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 74% | 1d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 179 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 75% | today | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 180 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (57%) | 93% | 7d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 181 | [ ] | CrossCode (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 70% | 3d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 182 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 70% | 13d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 183 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (60%) | 76% | 8d ago | n/a |  |
| 184 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 65% | 2d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 185 | [ ] | Isekai: Waifu Overlord (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 89% | today | n/a |  |
| 186 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 83% | 1d ago | n/a |  |
| 187 | [ ] | Metro Exodus (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 83% | 1d ago | n/a |  |
| 188 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 64% | 3d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 189 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 83% | 2d ago | n/a |  |
| 190 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 68% | 5d ago | n/a |  |
| 191 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 94% | today | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 192 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 5d ago | n/a |  |
| 193 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 73% | 1d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 194 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 88% | 1d ago | n/a |  |
| 195 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 66% | today | n/a |  |
| 196 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 80% | 7d ago | 92% |  |
| 197 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | 3d ago | n/a |  |
| 198 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 91% | 2d ago | n/a |  |
| 199 | [ ] | Crusader Kings III (STEAM) | 15 | 20 | 75% (last 20) | No graphics (62%) | 86% | today | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 200 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 70% | 2d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 201 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 63% | 6d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 202 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 83% | 2d ago | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 203 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 74% | 11d ago | n/a |  |
| 204 | [ ] | Warframe (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 82% | 2d ago | n/a |  |
| 205 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 79% | 14d ago | n/a |  |
| 206 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Does not open (46%) | 62% | 5d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 207 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 14d ago | n/a |  |
| 208 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 87% | 2d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 209 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 67% | 3d ago | n/a |  |
| 210 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 92% | 4d ago | n/a |  |
| 211 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 60% | 2d ago | n/a | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 212 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (79%) | 93% | 3d ago | n/a |  |
| 213 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 95% | 3d ago | n/a |  |
| 214 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 82% | 1d ago | n/a |  |
| 215 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (63%) | 63% | 17d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 216 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (50%) | 92% | 6d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 217 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (44%) | 62% | 1d ago | n/a |  |
| 218 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 64% | 6d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 219 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 93% | 13d ago | n/a | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 220 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 13 | 20 | 65% (last 20) | Does not open (38%) | 69% | today | n/a |  |
| 221 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (89%) | 75% | today | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 222 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 92% | 5d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 223 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 82% | today | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 224 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 62% | 3d ago | n/a |  |
| 225 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (54%) | 72% | today | n/a | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 226 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 82% | 1d ago | n/a |  |
| 227 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (71%) | 67% | 13d ago | n/a |  |
| 228 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 82% | 1d ago | n/a |  |
| 229 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 68% | 4d ago | n/a |  |
| 230 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 14d ago | n/a |  |
| 231 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 94% | 32d ago | n/a |  |
| 232 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 75% | today | n/a |  |
| 233 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 63% | 17d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 234 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (56%) | 85% | 9d ago | n/a |  |
| 235 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 91% | 3d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 236 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 88% | today | n/a |  |
| 237 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 70% | 2d ago | n/a |  |
| 238 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (78%) | 79% | 10d ago | n/a |  |
| 239 | [ ] | Magicraft (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 86% | today | n/a |  |
| 240 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 68% | 1d ago | n/a |  |
| 241 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 77% | 1d ago | n/a |  |
| 242 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 92% | 9d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 243 | [ ] | Sonic Frontiers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 88% | 1d ago | n/a |  |
| 244 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 71% | 2d ago | n/a |  |
| 245 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 80% | 5d ago | n/a |  |
| 246 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 82% | 4d ago | n/a |  |
| 247 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 70% | 20d ago | n/a |  |
| 248 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 74% | today | n/a |  |
| 249 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 82% | 7d ago | n/a |  |
| 250 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 80% | 6d ago | n/a |  |
| 251 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (33%) | 85% | 7d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 252 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (73%) | 73% | 1d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 253 | [ ] | Crystar (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (44%) | 70% | 1d ago | n/a |  |
| 254 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 70% | 2d ago | n/a |  |
| 255 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (70%) | 90% | 7d ago | n/a |  |
| 256 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 92% | 6d ago | n/a | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 257 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 69% | 10d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 258 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 87% | 12d ago | n/a |  |

## Recently recovered (182)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 990 | 2026-12-04 | 1280 | 69% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 284 | 2026-11-14 | 469 | 82% |  |
| 3 | [x] | MONSTER HUNTER RISE (STEAM) | 243 | 2026-11-17 | 519 | 62% |  |
| 4 | [x] | Welcome to Elderfield (STEAM) | 238 | 2026-12-08 | 301 | 50% |  |
| 5 | [x] | Counter-Strike 2 (STEAM) | 186 | 2026-12-10 | 267 | 62% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 6 | [x] | Geometry Dash (STEAM) | 169 | 2026-11-11 | 463 | 73% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 7 | [x] | Alan Wake (STEAM) | 167 | 2026-11-14 | 209 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 8 | [x] | Buckshot Roulette (STEAM) | 165 | 2026-12-04 | 376 | 71% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 9 | [x] | DREDGE (EPIC) | 164 | 2026-12-06 | 209 | 64% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 10 | [x] | Metro 2033 Redux (STEAM) | 136 | 2026-12-09 | 268 | 54% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 11 | [x] | Hogwarts Legacy (STEAM) | 120 | 2026-12-03 | 178 | 39% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 114 | 2026-11-29 | 190 | 77% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Sid Meier's Civilization V (STEAM) | 114 | 2026-11-10 | 142 | 73% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 14 | [x] | Euro Truck Simulator 2 (STEAM) | 102 | 2026-11-23 | 187 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 15 | [x] | Saints Row 2 (STEAM) | 100 | 2026-12-08 | 122 | 37% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 16 | [x] | OMORI (STEAM) | 96 | 2026-12-07 | 134 | 51% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 17 | [x] | Far Cry® 3 (STEAM) | 90 | 2026-12-04 | 103 | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 18 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 89 | 2026-12-09 | 124 | 61% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 19 | [x] | Catherine Classic (STEAM) | 88 | 2026-12-04 | 154 | 71% |  |
| 20 | [x] | Pathogenic (STEAM) | 84 | 2026-12-07 | 203 | 66% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 21 | [x] | Call of Duty: Black Ops (STEAM) | 84 | 2026-11-13 | 108 | 27% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 22 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 73 | 2026-11-23 | 91 | 73% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 23 | [x] | Horizon Chase Turbo (EPIC) | 71 | 2026-12-03 | 213 | 69% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 24 | [x] | Fallout: New Vegas PCR (STEAM) | 67 | 2026-11-20 | 99 | 78% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 25 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 85 | 54% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 26 | [x] | Transistor (STEAM) | 66 | 2026-12-03 | 75 | 50% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 27 | [x] | ROB RUN (STEAM) | 65 | 2026-11-17 | 96 | 77% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 28 | [x] | Assassin's Creed II (STEAM) | 64 | 2026-11-10 | 67 | 51% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 29 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 60 | 2026-11-15 | 104 | 79% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 30 | [x] | Stardew Valley (GOG) | 60 | 2026-11-11 | 103 | 76% |  |
| 31 | [x] | MapleStory (STEAM) | 60 | 2026-12-08 | 65 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 32 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 59 | 2026-12-06 | 130 | 71% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 33 | [x] | Until Then (STEAM) | 58 | 2026-12-10 | 88 | 60% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 34 | [x] | Necesse (STEAM) | 58 | 2026-11-22 | 68 | 70% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 35 | [x] | GRID (STEAM) | 53 | 2026-11-21 | 71 | 46% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 36 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 52 | 2026-12-09 | 63 | 71% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 37 | [x] | A Plague Tale: Innocence (EPIC) | 51 | 2026-12-05 | 86 | 69% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 38 | [x] | Age of Empires II: Definitive Edition (STEAM) | 51 | 2026-11-10 | 73 | 65% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 39 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 391 | 75% |  |
| 40 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 47 | 2026-12-08 | 77 | 68% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 41 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 47 | 2026-11-29 | 68 | 60% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 42 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 84% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 43 | [x] | Absolute Drift (EPIC) | 45 | 2026-12-05 | 197 | 70% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 44 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 45 | 2026-11-25 | 59 | 89% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 45 | [x] | Bloodstained: Ritual of the Night (EPIC) | 44 | 2026-12-08 | 93 | 69% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 46 | [x] | Watch_Dogs 2 (STEAM) | 44 | 2026-11-30 | 56 | 75% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 47 | [x] | Poppy Playtime (STEAM) | 43 | 2026-12-08 | 81 | 66% |  |
| 48 | [x] | Castlevania Anniversary Collection (EPIC) | 42 | 2026-12-07 | 101 | 63% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 49 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 42 | 2026-12-06 | 58 | 69% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 50 | [x] | Hollow Knight: Silksong (GOG) | 39 | 2026-12-04 | 68 | 70% |  |
| 51 | [x] | HELLDIVERS™ (STEAM) | 38 | 2026-11-30 | 51 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 52 | [x] | A Plague Tale: Innocence (STEAM) | 37 | 2026-12-05 | 41 | 71% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 53 | [x] | Alex Kidd in Miracle World DX (EPIC) | 36 | 2026-12-06 | 46 | 68% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 54 | [x] | Firewatch (STEAM) | 35 | 2026-11-10 | 95 | 94% |  |
| 55 | [x] | L.A. Noire (STEAM) | 35 | 2026-11-24 | 47 | 62% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 56 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 34 | 2026-12-03 | 72 | 80% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 57 | [x] | Oxygen Not Included (STEAM) | 34 | 2026-11-11 | 59 | 73% |  |
| 58 | [x] | Rivals of Aether II (STEAM) | 34 | 2026-12-09 | 51 | 60% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 59 | [x] | Sonic Generations (STEAM) | 34 | 2026-12-03 | 43 | 65% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 60 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 44 | 73% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 61 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 55 | 62% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 62 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 97 | 66% |  |
| 63 | [x] | METAL SLUG 3 (STEAM) | 31 | 2026-11-24 | 44 | 74% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 64 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 73 | 72% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 65 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 30 | 2026-11-17 | 48 | 72% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 66 | [x] | Overwatch® (STEAM) | 29 | 2026-11-10 | 34 | 63% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 67 | [x] | Art of Rally (EPIC) | 28 | 2026-12-10 | 71 | 60% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 68 | [x] | Alien: Isolation (EPIC) | 28 | 2026-12-06 | 63 | 71% |  |
| 69 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 56 | 89% |  |
| 70 | [x] | Supermarket Together (STEAM) | 28 | 2026-11-18 | 35 | 76% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 71 | [x] | River City Girls (EPIC) | 27 | 2026-12-08 | 54 | 63% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 72 | [x] | Breathedge (STEAM) | 27 | 2026-11-23 | 45 | 86% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 73 | [x] | Metro 2033 (STEAM) | 27 | 2026-11-29 | 43 | 71% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 74 | [x] | Metro: Last Light Complete Edition (STEAM) | 26 | 2026-11-10 | 34 | 62% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 75 | [x] | Need for Speed™ Rivals (STEAM) | 25 | 2026-11-10 | 48 | 62% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 76 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 25 | 2026-11-19 | 27 | 74% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 77 | [x] | Opus Magnum (STEAM) | 24 | 2026-12-05 | 36 | 100% |  |
| 78 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 24 | 2026-12-10 | 30 | 67% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 79 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 23 | 2026-12-05 | 56 | 66% |  |
| 80 | [x] | Plague Inc: Evolved (STEAM) | 23 | 2026-12-09 | 38 | 65% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 81 | [x] | Romestead (STEAM) | 23 | 2026-12-08 | 35 | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 82 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 23 | 2026-11-15 | 33 | 65% |  |
| 83 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 84 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 79 | 73% |  |
| 85 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 43 | 68% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 86 | [x] | Gauntlet™  (STEAM) | 22 | 2026-11-11 | 40 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 87 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 62% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 88 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 75% |  |
| 89 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 33 | 76% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 90 | [x] | Mass Effect (2007) (STEAM) | 21 | 2026-12-05 | 28 | 69% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 91 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 65% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 92 | [x] | Flotsam (EPIC) | 20 | 2026-11-20 | 43 | 43% |  |
| 93 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 38 | 78% |  |
| 94 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 95 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 19 | 2026-11-15 | 36 | 74% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 96 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 97 | [x] | No More Heroes (STEAM) | 19 | 2026-12-07 | 32 | 66% |  |
| 98 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 30 | 79% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 99 | [x] | Hotline Miami (GOG) | 19 | 2026-11-18 | 28 | 75% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 100 | [x] | Cyberpunk 2077 (EPIC) | 19 | 2026-11-29 | 22 | 62% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 101 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 59% |  |
| 102 | [x] | Dying Light (EPIC) | 18 | 2026-12-06 | 44 | 60% |  |
| 103 | [x] | Goat Simulator (STEAM) | 18 | 2026-12-09 | 40 | 43% |  |
| 104 | [x] | Football Manager 2024 (EPIC) | 18 | 2026-12-10 | 31 | 40% |  |
| 105 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 56% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 106 | [x] | Maneater (STEAM) | 18 | 2026-11-29 | 24 | 70% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 107 | [x] | Russian Fishing 4 (STEAM) | 18 | 2026-12-01 | 24 | 63% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 108 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 109 | [x] | Saints Row IV Re-Elected (EPIC) | 17 | 2026-12-08 | 56 | 70% |  |
| 110 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 33 | 67% |  |
| 111 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 30 | 83% |  |
| 112 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 113 | [x] | Subnautica 2 (STEAM) | 17 | 2026-11-15 | 26 | 92% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 114 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-09 | 23 | 70% |  |
| 115 | [x] | Skullgirls 2nd Encore (STEAM) | 16 | 2026-11-10 | 54 | 72% |  |
| 116 | [x] | Counter-Strike: Condition Zero (STEAM) | 16 | 2026-11-11 | 38 | 56% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 117 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 118 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 16 | 2026-12-09 | 28 | 68% |  |
| 119 | [x] | DOOM 3: BFG Edition (GOG) | 16 | 2026-12-01 | 23 | 92% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 120 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 23 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 121 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 122 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 123 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 37 | 57% |  |
| 124 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 33% |  |
| 125 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 15 | 2026-12-04 | 27 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 126 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 127 | [x] | Hood Warfare 2 (STEAM) | 15 | 2026-12-10 | 22 | 61% |  |
| 128 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 129 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-12-09 | 28 | 56% |  |
| 130 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 25 | 83% |  |
| 131 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 132 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 25 | 100% |  |
| 133 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 134 | [x] | [REDACTED] (EPIC) | 14 | 2026-12-10 | 22 | 62% |  |
| 135 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 136 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 20 | 62% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 137 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 138 | [x] | Crazy Taxi (STEAM) | 13 | 2026-11-10 | 39 | 90% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 139 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 83% |  |
| 140 | [x] | Mini Metro (STEAM) | 13 | 2026-11-16 | 27 | 69% |  |
| 141 | [x] | Formula Legends (STEAM) | 13 | 2026-11-11 | 26 | 100% |  |
| 142 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 143 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 144 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 145 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 21 | 62% |  |
| 146 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 147 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 148 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 38 | 75% |  |
| 149 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 34 | 72% |  |
| 150 | [x] | Mirror's Edge™ (GOG) | 12 | 2026-11-13 | 33 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 151 | [x] | Strider (STEAM) | 12 | 2026-11-20 | 28 | 86% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 152 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 26 | n/a |  |
| 153 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 70% |  |
| 154 | [x] | Goose Goose Duck (STEAM) | 12 | 2026-11-18 | 22 | 50% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 155 | [x] | Sid Meier's Civilization VI (EPIC) | 12 | 2026-12-07 | 20 | 64% |  |
| 156 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 157 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 158 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 159 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 75% |  |
| 160 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 161 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-07 | 27 | 67% |  |
| 162 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 11 | 2026-11-26 | 25 | 69% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 163 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 23 | 77% |  |
| 164 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 21 | 70% |  |
| 165 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 80% |  |
| 166 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 167 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 168 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 10 | 2026-11-11 | 30 | 89% |  |
| 169 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 26 | 78% |  |
| 170 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 22 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 171 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | 91% |  |
| 172 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 173 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 9 | 2026-11-13 | 33 | 83% |  |
| 174 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 175 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 97% |  |
| 176 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 177 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 56% |  |
| 178 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 77% |  |
| 179 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 180 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 181 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 182 | [x] | Blaster Master Zero (STEAM) | 6 | 2026-11-11 | 23 | 88% |  |
