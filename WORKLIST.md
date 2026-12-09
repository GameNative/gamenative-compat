# GameNative compatibility worklist

Generated: `2026-12-09T04:15:11.970Z` · Ratings since: `2026-09-10T04:15:11.970Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 89 |
| Probably does not work | 132 |
| Fix shipped, waiting for ratings | 13 |
| First launch fails | 270 |
| Mixed | 404 |
| Works | 1024 |
| Total | 1932 |

## Does not work (89)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 317 | 420 | 75% (since fix) | Does not open (90%) | 51% | today | 55% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 36 | 39 | 92% (since fix) | Does not open (86%) | 57% | today | 48% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | Rocket League® (EPIC) | 26 | 36 | 72% (14d) | Does not open (77%) | 45% | today | 62% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 4 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 21 | 26 | 81% (14d) | Does not open (79%) | 46% | today | n/a | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 5 | [x] 2026-10-18 | Project Zomboid (STEAM) | 80 | 93 | 86% (since fix) | Does not open (67%) | 29% | 1d ago | 40% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 6 | [ ] | VRChat (STEAM) | 11 | 13 | 85% (since fix) | Does not open (82%) | 30% | today | 38% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 7 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 20 | 27 | 74% (14d) | Does not open (61%) | 36% | today | 47% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 8 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (14d) | Does not open (82%) | 42% | 2d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 9 | [ ] | Borderlands 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (78%) | 43% | 2d ago | n/a | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 10 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 41% | 1d ago | n/a | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 11 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (last 20) | Does not open (77%) | 49% | today | n/a | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 12 | [ ] | Phasmophobia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 39% | today | n/a | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 13 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 38% | today | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 14 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 21% | 2d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 15 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (72%) | 56% | today | n/a | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 16 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 38% | 1d ago | n/a | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 17 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 20 | 95% (last 20) | Does not open (90%) | 44% | 1d ago | n/a | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 18 | [ ] | Driver: Parallel Lines (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | 40% | 13d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 19 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 46% | 4d ago | n/a | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 20 | [ ] | Vampire Survivors (EPIC) | 15 | 20 | 75% (last 20) | Does not open (65%) | 46% | today | n/a | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 21 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 33% | 3d ago | n/a | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 22 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 12% | 3d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 23 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 10% | 2d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 24 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 53% | 9d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 25 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 11% | 1d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 26 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 33 | 70% (since fix) | Does not open (75%) | 49% | today | n/a | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 27 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 8% | 7d ago | n/a | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 28 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 45% | today | n/a | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 29 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 58% | 3d ago | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 30 | [ ] | Call of Duty: Black Ops II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 54% | today | n/a | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 31 | [ ] | Stumble Guys (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | 40% | today | n/a | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 32 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 27% | 2d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 33 | [ ] | Fall Guys (EPIC) | 20 | 20 | 100% (last 20) | Does not open (69%) | 0% | 7d ago | n/a | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 34 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (75%) | 9% | 5d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 35 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 53% | 1d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 36 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 7% | 25d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 37 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 8% | 3d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 38 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 50% | 8d ago | n/a | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 39 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 5% | today | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 40 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 27% | 20d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 41 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 54% | 4d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 42 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (90%) | 54% | 2d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 43 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 29% | 15d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 44 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (63%) | 12% | 3d ago | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 45 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (59%) | 0% | 42d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 46 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 31% | today | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 47 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (92%) | 30% | 7d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 48 | [ ] | Dead Space 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (66%) | 26% | 3d ago | n/a | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 49 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 58% | 13d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 50 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 10% | 9d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 51 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 9% | 5d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 52 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 0% | today | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 53 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (97%) | 14% | 21d ago | n/a | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 54 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 9% | 8d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 55 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 0% | 1d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 56 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 8% | 7d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 57 | [ ] | MECCHA CHAMELEON (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 52% | 3d ago | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 58 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (71%) | 19% | 1d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 59 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 17 | 20 | 85% (last 20) | Does not open (84%) | 7% | 3d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 60 | [ ] | Happy Wheels (STEAM) | 15 | 20 | 75% (last 20) | No graphics (52%) | 45% | 1d ago | n/a | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 61 | [ ] | Prince of Persia The Lost Crown (STEAM) | 9 | 10 | 90% (since fix) | Does not open (97%) | 23% | 12d ago | n/a | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 62 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (73%) | 4% | 12d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 63 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | 0% | 13d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 64 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | Does not open (54%) | 54% | 11d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 65 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (85%) | 0% | 24d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 66 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (89%) | 38% | 11d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 67 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (60%) | 6% | 3d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 68 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 50% | 18d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 69 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 21% | 1d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 70 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 50% | today | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 71 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 15% | today | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 72 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 12% | 3d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 73 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 27% | 1d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 74 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 12d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 75 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 35% | 10d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 76 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 23% | 2d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 77 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (60%) | 20% | 2d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 78 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 50% | 2d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 79 | [ ] | Umamusume: Pretty Derby (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 46% | today | n/a | [#178](https://github.com/GameNative/gamenative-compat/issues/178) |
| 80 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 39% | 1d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 81 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | 0% | 1d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 82 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 3% | 17d ago | n/a | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 83 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 50% | 2d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 84 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 35% | 12d ago | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 85 | [ ] | Shin Megami Tensei III Nocturne HD Remaster (STEAM) | 17 | 20 | 85% (last 20) | No graphics (73%) | 32% | 12d ago | n/a | [#108](https://github.com/GameNative/gamenative-compat/issues/108) |
| 86 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 39% | 15d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 87 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (62%) | 54% | 2d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 88 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 0% | 2d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 89 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 47% | 15d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |

## Probably does not work (132)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 24 | 25 | 96% (14d) | Does not open (100%) | n/a | today | n/a |  |
| 2 | [ ] | Bully: Scholarship Edition (STEAM) | 20 | 33 | 61% (14d) | Does not open (70%) | 29% | today | n/a |  |
| 3 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 10d ago | n/a |  |
| 4 | [ ] | Counter-Strike 2 (STEAM) | 64 | 105 | 61% (since fix) | Does not open (66%) | 59% | 2d ago | n/a | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 21% | today | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 6 | [ ] | The Sims™ 4 (STEAM) | 26 | 43 | 60% (since fix) | Does not open (83%) | 54% | today | 82% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 7 | [ ] | Garry's Mod (STEAM) | 28 | 46 | 61% (since fix) | Does not open (83%) | 55% | today | n/a | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 8 | [ ] | Until Then (STEAM) | 13 | 20 | 65% (last 20) | Does not open (90%) | 59% | today | n/a | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 9 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 57% | today | n/a |  |
| 10 | [ ] | Mark of the Deep (EPIC) | 11 | 20 | 55% (last 20) | Does not open (87%) | 48% | today | n/a | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 11 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 26 | 48 | 54% (since fix) | Does not open (76%) | 44% | today | n/a | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 12 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 2d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 13 | [ ] | eFootball™ (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 53% | today | n/a |  |
| 14 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 36d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 15 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 58% | 1d ago | 45% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 16 | [ ] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | 47% | 2d ago | n/a |  |
| 17 | [ ] | Watch_Dogs (STEAM) | 7 | 14 | 50% (since fix) | Does not open (86%) | 43% | 5d ago | n/a | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 18 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 54% | 9d ago | n/a |  |
| 19 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 13 | 22 | 59% (since fix) | Does not open (90%) | 50% | 1d ago | n/a | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 20 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 54% | 10d ago | n/a |  |
| 21 | [ ] | Art of Rally (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 57% | today | n/a | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 22 | [ ] | Loftia (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 58% | 1d ago | n/a |  |
| 23 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 55% | today | n/a |  |
| 24 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (45%) | 50% | 1d ago | n/a |  |
| 25 | [ ] | Counter-Strike (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 38% | 6d ago | n/a | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 26 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 51% | 1d ago | n/a | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 27 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 54% | today | n/a |  |
| 28 | [ ] | Gorilla Tag (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 17% | 5d ago | n/a | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 29 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 59d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 30 | [ ] | Max Payne 3 (STEAM) | 11 | 17 | 65% (since fix) | Does not open (88%) | 43% | 1d ago | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 31 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (40%) | n/a | 18d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 32 | [ ] | Sol Cesto (EPIC) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 5d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 33 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 36% | 1d ago | n/a | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 34 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 25d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 35 | [ ] | Hi-Fi RUSH (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 50% | today | n/a | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 36 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 16d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 37 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 8d ago | n/a |  |
| 38 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 43d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 39 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 12d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 40 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (64%) | 40% | 6d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 41 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 5d ago | n/a |  |
| 42 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 41% | 7d ago | n/a |  |
| 43 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 49% | 6d ago | n/a | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 44 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 40d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 45 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 32d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 46 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 28d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 47 | [ ] | Deliver At All Costs (EPIC) | 13 | 20 | 65% (last 20) | Does not open (65%) | 50% | today | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 48 | [ ] | Path of Exile 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 54% | today | n/a | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 49 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | n/a | 16d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 50 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (84%) | n/a | 10d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 51 | [ ] | Dark Messiah of Might & Magic Single Player (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | n/a | 37d ago | n/a | [#121](https://github.com/GameNative/gamenative-compat/issues/121) |
| 52 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 26d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 53 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 13d ago | n/a |  |
| 54 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 5% | 3d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 55 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 56% | 12d ago | n/a |  |
| 56 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 10d ago | n/a |  |
| 57 | [ ] | Slow Roads (STEAM) | 11 | 20 | 55% (last 20) | Does not open (37%) | 32% | 5d ago | n/a |  |
| 58 | [ ] | Tom Clancy's Splinter Cell: Conviction (STEAM) | 20 | 20 | 100% (last 20) | Does not open (95%) | n/a | 28d ago | n/a | [#227](https://github.com/GameNative/gamenative-compat/issues/227) |
| 59 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | n/a | 24d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 60 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 22d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 61 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | n/a | 13d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 62 | [ ] | Fallout Classic (GOG) | 19 | 20 | 95% (last 20) | Does not open (92%) | n/a | 3d ago | n/a | [#392](https://github.com/GameNative/gamenative-compat/issues/392) |
| 63 | [ ] | Hitman: Blood Money (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | n/a | 16d ago | n/a | [#128](https://github.com/GameNative/gamenative-compat/issues/128) |
| 64 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | n/a | 4d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 65 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | n/a | 7d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 66 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (50%) | 57% | today | n/a |  |
| 67 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 4d ago | n/a |  |
| 68 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 10d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 69 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | today | n/a |  |
| 70 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 41% | 4d ago | n/a | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 71 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 17% | 2d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 72 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 33% | 13d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 73 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (52%) | 59% | 6d ago | n/a |  |
| 74 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 49% | 2d ago | n/a |  |
| 75 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 13d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 76 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | n/a | 4d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 77 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | n/a | 4d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 78 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 1d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 79 | [ ] | Bright Memory (STEAM) | 17 | 20 | 85% (last 20) | No graphics (88%) | n/a | 42d ago | n/a | [#380](https://github.com/GameNative/gamenative-compat/issues/380) |
| 80 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 14d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 81 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 6d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 82 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 49d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 83 | [ ] | Songs of Conquest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 4d ago | n/a |  |
| 84 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 2d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 85 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 46% | 6d ago | n/a |  |
| 86 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 4d ago | n/a |  |
| 87 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 58% | 9d ago | n/a |  |
| 88 | [ ] | Metro Last Light Redux (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 23% | 1d ago | n/a |  |
| 89 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 2d ago | n/a |  |
| 90 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 32% | 7d ago | n/a |  |
| 91 | [ ] | Singularity™ (GOG) | 16 | 20 | 80% (last 20) | Does not open (100%) | n/a | 30d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 92 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 8d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 93 | [ ] | Graveyard Keeper 2 (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 94 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 11d ago | n/a |  |
| 95 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 40% | 1d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 96 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 31d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 97 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 39% | 7d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 98 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 14d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 99 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 2d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 100 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 101 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | n/a | 3d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 102 | [ ] | SimCity 4 Deluxe (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 4d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 103 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 32% | 1d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 104 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (44%) | 59% | today | n/a |  |
| 105 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 46% | today | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 106 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 7d ago | n/a |  |
| 107 | [ ] | Barotrauma (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 47% | 1d ago | n/a | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 108 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 50% | 10d ago | n/a |  |
| 109 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 34d ago | n/a |  |
| 110 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (58%) | 30% | 1d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 111 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 2d ago | n/a |  |
| 112 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 54% | 2d ago | n/a |  |
| 113 | [ ] | Mafia: Definitive Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 42% | 1d ago | n/a |  |
| 114 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 15d ago | n/a |  |
| 115 | [ ] | Sonic and SEGA All Stars Racing (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 52% | today | n/a | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 116 | [ ] | Asphalt Legends  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 56% | today | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 117 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (36%) | 56% | 5d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 118 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 56% | 39d ago | n/a |  |
| 119 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 45% | 9d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 120 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 40% | 2d ago | n/a |  |
| 121 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 4d ago | n/a |  |
| 122 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 5d ago | n/a |  |
| 123 | [ ] | Crying Suns (EPIC) | 12 | 20 | 60% (last 20) | No graphics (50%) | n/a | 16d ago | n/a |  |
| 124 | [ ] | Sacred Gold (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 50% | 20d ago | n/a | [#334](https://github.com/GameNative/gamenative-compat/issues/334) |
| 125 | [ ] | BioShock Infinite: Complete Edition (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 42% | today | n/a |  |
| 126 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 127 | [ ] | Football Manager 2024 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (94%) | 43% | 14d ago | n/a |  |
| 128 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 54% | 5d ago | n/a |  |
| 129 | [ ] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | n/a | 3d ago | n/a |  |
| 130 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 58% | 1d ago | n/a |  |
| 131 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (80%) | n/a | 21d ago | n/a |  |
| 132 | [ ] | Dungeon Siege (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | n/a | 4d ago | n/a |  |

## Fix shipped, waiting for ratings (13)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 4 | 3 | today |  |
| 2 | Trackmania (STEAM) | n/a | 7 | 1 | 5d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 3 | Assassin's Creed II (STEAM) | n/a | 1 | 1 | 5d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Red Dead Redemption (STEAM) | 2026-11-04 | 3 | 3 | today | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 5 | South Park The Fractured But Whole (STEAM) | n/a | 5 | 5 | today | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 6 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 1d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 7 | Rayman Legends (STEAM) | n/a | 4 | 4 | 3d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 8 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 22d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 7d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | XCOM: Enemy Unknown (STEAM) | n/a | 4 | 2 | today | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 11 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 7 | 6 | 5d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 12 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 5d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 13 | Goose Goose Duck (STEAM) | 2026-12-01 | 1 | 1 | 3d ago | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |

## Works, but the first launch usually fails (270)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 73 | 97 | 75% (14d) | Does not open (60%) | 95% | today | 96% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 147 | 200 | 74% (since fix) | Does not open (87%) | 84% | today | 81% |  |
| 3 | [ ] | MONSTER HUNTER RISE (STEAM) | 54 | 86 | 63% (14d) | Does not open (81%) | 62% | today | 65% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 53 | 70 | 76% (14d) | Does not open (54%) | 85% | today | 80% |  |
| 5 | [ ] | Slay the Spire (STEAM) | 50 | 91 | 55% (14d) | Does not open (82%) | 68% | today | 85% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 6 | [ ] | Halo: The Master Chief Collection (STEAM) | 25 | 46 | 54% (since fix) | Does not open (47%) | 89% | today | 69% |  |
| 7 | [ ] | Grand Theft Auto V (EPIC) | 34 | 37 | 92% (14d) | Does not open (88%) | 82% | today | 69% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 8 | [ ] | RimWorld (STEAM) | 31 | 40 | 78% (14d) | Does not open (58%) | 64% | today | 27% (drop) |  |
| 9 | [ ] | Valheim (STEAM) | 75 | 135 | 56% (since fix) | No graphics (50%) | 79% | today | 52% (drop) |  |
| 10 | [ ] | ROB RUN (STEAM) | 22 | 36 | 61% (14d) | Does not open (80%) | 76% | today | 88% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 11 | [ ] | Assassin's Creed (STEAM) | 19 | 31 | 61% (14d) | Controller issues (71%) | 78% | today | 90% |  |
| 12 | [ ] | DREDGE (EPIC) | 18 | 24 | 75% (14d) | Does not open (83%) | 63% | today | n/a | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 13 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 18 | 20 | 90% (last 20) | Does not open (87%) | 77% | today | 91% |  |
| 14 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 25 | 68% (14d) | Does not open (59%) | 88% | today | n/a |  |
| 15 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (36%) | 69% | 2d ago | n/a |  |
| 16 | [ ] | Castlevania Advance Collection (STEAM) | 16 | 22 | 73% (14d) | Controller issues (96%) | 93% | 1d ago | n/a | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 17 | [ ] | Lethal Company (STEAM) | 16 | 23 | 70% (14d) | Does not open (58%) | 87% | today | n/a |  |
| 18 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 96% | today | n/a | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 19 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 15 | 24 | 63% (14d) | Does not open (97%) | 67% | 1d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 20 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (48%) | 87% | today | 91% |  |
| 21 | [ ] | Probably Stolen (STEAM) | 14 | 26 | 54% (14d) | Does not open (60%) | 81% | today | 80% |  |
| 22 | [ ] | Devil May Cry 5 (STEAM) | 14 | 25 | 56% (14d) | Does not open (82%) | 69% | today | 67% |  |
| 23 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 66% | 6d ago | n/a |  |
| 24 | [ ] | PEAK (STEAM) | 12 | 23 | 52% (14d) | Does not open (66%) | 78% | today | 100% |  |
| 25 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 12 | 21 | 57% (14d) | Does not open (67%) | 78% | today | n/a | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 26 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 20 | 20 | 100% (last 20) | Does not open (91%) | 88% | today | n/a |  |
| 27 | [ ] | The Forest (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 78% | today | 80% |  |
| 28 | [ ] | Overcooked! 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (93%) | 76% | 1d ago | n/a |  |
| 29 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 27 | 45 | 60% (since fix) | Does not open (75%) | 87% | 5d ago | n/a |  |
| 30 | [ ] | WendyQuest (STEAM) | 11 | 22 | 50% (14d) | Does not open (79%) | 76% | 1d ago | n/a |  |
| 31 | [ ] | American Truck Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (62%) | 68% | 6d ago | n/a |  |
| 32 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 68% | 1d ago | n/a | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 33 | [ ] | FINAL FANTASY (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 80% | today | n/a |  |
| 34 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (34%) | 73% | 1d ago | n/a |  |
| 35 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (63%) | 89% | 3d ago | n/a |  |
| 36 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 69% | 1d ago | n/a |  |
| 37 | [ ] | Pathogenic (STEAM) | 10 | 20 | 50% (14d) | Does not open (88%) | 66% | today | 90% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 38 | [ ] | Euro Truck Simulator 2 (STEAM) | 10 | 20 | 50% (14d) | Does not open (67%) | 67% | today | 83% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 39 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (42%) | 71% | today | 60% |  |
| 40 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 69% | 1d ago | n/a |  |
| 41 | [ ] | BeamNG.drive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 67% | today | n/a | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 42 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (61%) | 79% | today | n/a | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 43 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 65% | today | 90% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 44 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (61%) | 75% | today | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 45 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 100% | 11d ago | n/a |  |
| 46 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 60% | today | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 47 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 14 | 20 | 70% (last 20) | Does not open (79%) | 77% | today | n/a | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 48 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 65% | today | n/a |  |
| 49 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 87% | 2d ago | 90% |  |
| 50 | [ ] | Fallout: New Vegas (EPIC) | 20 | 20 | 100% (last 20) | Does not open (60%) | 83% | today | n/a |  |
| 51 | [ ] | Alabaster Dawn (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (41%) | 80% | today | n/a |  |
| 52 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (62%) | 86% | today | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 53 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 95% | today | n/a | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 54 | [ ] | Hello Kitty Island Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (91%) | 76% | today | n/a |  |
| 55 | [ ] | Alien: Isolation (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 69% | today | n/a |  |
| 56 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 77% | 3d ago | n/a |  |
| 57 | [ ] | Grand Theft Auto: Vice City (STEAM) | 10 | 20 | 50% (last 20) | Does not open (35%) | 89% | 2d ago | n/a |  |
| 58 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 19 | 34 | 56% (since fix) | Does not open (83%) | 60% | 4d ago | n/a | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 59 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (54%) | 89% | today | n/a |  |
| 60 | [ ] | Far Cry® 3 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 62% | 2d ago | n/a | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 61 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (52%) | 98% | today | n/a |  |
| 62 | [ ] | Castlevania Anniversary Collection (EPIC) | 10 | 20 | 50% (last 20) | Does not open (72%) | 64% | 2d ago | n/a | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 63 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 69% | today | n/a | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 64 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 66% | 6d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 65 | [ ] | L.A. Noire (STEAM) | 12 | 18 | 67% (since fix) | Does not open (96%) | 62% | today | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 66 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (88%) | 60% | 2d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 67 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (64%) | 87% | 3d ago | n/a |  |
| 68 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 80% | today | 82% |  |
| 69 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 78% | 2d ago | n/a |  |
| 70 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 82% | 1d ago | n/a |  |
| 71 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 14 | 26 | 54% (since fix) | Controller issues (78%) | 83% | 14d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 72 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (44%) | 84% | 6d ago | n/a |  |
| 73 | [ ] | SurrounDead (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 82% | 1d ago | n/a |  |
| 74 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 82% | 8d ago | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 75 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (66%) | 67% | 1d ago | n/a | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 76 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 92% | 1d ago | n/a |  |
| 77 | [ ] | Fallout: New Vegas PCR (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 78% | today | n/a | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 78 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 80% | 5d ago | n/a |  |
| 79 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 67% | 4d ago | n/a |  |
| 80 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 66% | 2d ago | n/a |  |
| 81 | [ ] | Hollow Knight: Silksong (GOG) | 11 | 20 | 55% (last 20) | Does not open (70%) | 70% | 1d ago | n/a |  |
| 82 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (70%) | 62% | 1d ago | n/a |  |
| 83 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 62% | 10d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 84 | [ ] | In Stars And Time (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (47%) | 75% | 1d ago | n/a |  |
| 85 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 85% | 22d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 86 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 68% | 1d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 87 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 76% | 1d ago | n/a | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 88 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 65% | today | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 89 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 90% | 2d ago | n/a |  |
| 90 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 60% | 3d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 91 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (56%) | 75% | 2d ago | n/a | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 92 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 79% | today | n/a |  |
| 93 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 67% | 2d ago | n/a |  |
| 94 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (48%) | 64% | 6d ago | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 95 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 76% | 1d ago | n/a |  |
| 96 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 86% | today | n/a | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 97 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (57%) | 73% | 1d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 98 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 71% | 1d ago | n/a |  |
| 99 | [ ] | Unturned (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 81% | today | n/a |  |
| 100 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 3d ago | n/a |  |
| 101 | [ ] | Chained Echoes (GOG) | 12 | 20 | 60% (last 20) | Does not open (60%) | 68% | 1d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 102 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 70% | 14d ago | n/a |  |
| 103 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 73% | 3d ago | n/a |  |
| 104 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | No graphics (50%) | 92% | 2d ago | n/a |  |
| 105 | [ ] | Disco Elysium - The Final Cut (EPIC) | 10 | 20 | 50% (last 20) | Does not open (78%) | 80% | today | n/a |  |
| 106 | [ ] | PlateUp! (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 87% | today | n/a |  |
| 107 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (60%) | 61% | 1d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 108 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 75% | 2d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 109 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 11 | 20 | 55% (last 20) | Does not open (43%) | 91% | today | n/a |  |
| 110 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 71% | 3d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 111 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (46%) | 94% | 1d ago | n/a |  |
| 112 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 79% | 13d ago | n/a |  |
| 113 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 64% | today | n/a |  |
| 114 | [ ] | Tails of Iron (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 93% | 2d ago | n/a |  |
| 115 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (61%) | 74% | 5d ago | n/a |  |
| 116 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 94% | today | n/a |  |
| 117 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 64% | 7d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 118 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 67% | 8d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 119 | [ ] | Changed (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 76% | 3d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 120 | [ ] | Dead by Daylight (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 61% | 3d ago | 50% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 121 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (85%) | 76% | 6d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 122 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 90% | 3d ago | n/a |  |
| 123 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 76% | 3d ago | n/a |  |
| 124 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 84% | 4d ago | n/a |  |
| 125 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (41%) | 71% | 3d ago | n/a | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 126 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 62% | 1d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 127 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 82% | 5d ago | n/a |  |
| 128 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 80% | 4d ago | n/a |  |
| 129 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 3d ago | n/a |  |
| 130 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 76% | 25d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 131 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 89% | 6d ago | n/a |  |
| 132 | [ ] | Sonic Origins (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 77% | 3d ago | n/a |  |
| 133 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (84%) | 97% | 2d ago | n/a |  |
| 134 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 93% | 19d ago | n/a |  |
| 135 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 73% | 1d ago | n/a |  |
| 136 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 61% | 2d ago | n/a |  |
| 137 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 95% | 1d ago | n/a |  |
| 138 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (53%) | 100% | today | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 139 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 80% | 2d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 140 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 69% | 5d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 141 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 85% | 3d ago | n/a |  |
| 142 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (42%) | 78% | today | n/a |  |
| 143 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 70% | 3d ago | n/a |  |
| 144 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 67% | 3d ago | n/a |  |
| 145 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (40%) | 80% | 1d ago | n/a | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 146 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 89% | 5d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 147 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (40%) | 89% | 1d ago | n/a |  |
| 148 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 92% | 8d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 149 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 89% | 6d ago | n/a |  |
| 150 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (83%) | 67% | 4d ago | n/a |  |
| 151 | [ ] | Jade Empire: Special Edition (GOG) | 14 | 20 | 70% (last 20) | Graphics glitches (59%) | 83% | 3d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 152 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (36%) | 74% | 6d ago | n/a |  |
| 153 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (57%) | 79% | 9d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 154 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 84% | 1d ago | n/a |  |
| 155 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 66% | today | n/a | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 156 | [ ] | Dead Rising 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 71% | 1d ago | n/a |  |
| 157 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 70% | 7d ago | n/a |  |
| 158 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 85% | 10d ago | n/a |  |
| 159 | [ ] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 97% | 9d ago | n/a | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 160 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 76% | 1d ago | n/a |  |
| 161 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 69% | 3d ago | n/a |  |
| 162 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 72% | 1d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 163 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 61% | 1d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 164 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 85% | today | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 165 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 15d ago | n/a |  |
| 166 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (76%) | 76% | 6d ago | n/a |  |
| 167 | [ ] | One-armed robber (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (70%) | 67% | 4d ago | n/a |  |
| 168 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 92% | 3d ago | n/a |  |
| 169 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 88% | 8d ago | n/a |  |
| 170 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 90% | today | n/a |  |
| 171 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 76% | 4d ago | n/a |  |
| 172 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (76%) | 62% | 1d ago | n/a | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 173 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 88% | 3d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 174 | [ ] | Opus Magnum (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 100% | 3d ago | n/a |  |
| 175 | [ ] | Isekai: Waifu Overlord (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 88% | 3d ago | n/a |  |
| 176 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (40%) | 97% | 2d ago | n/a |  |
| 177 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 70% | today | n/a |  |
| 178 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 71% | 9d ago | n/a |  |
| 179 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 78% | 3d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 180 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 81% | today | n/a |  |
| 181 | [ ] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (59%) | 62% | 6d ago | n/a | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 182 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 60% | 1d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 183 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | 2d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 184 | [ ] | No More Heroes (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 61% | 8d ago | n/a |  |
| 185 | [ ] | Call of Juarez Gunslinger (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 68% | today | n/a | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 186 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 83% | today | n/a |  |
| 187 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 70% | today | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 188 | [ ] | CarX Street (STEAM) | 17 | 20 | 85% (last 20) | Does not open (73%) | 73% | today | n/a | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 189 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (57%) | 93% | 6d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 190 | [ ] | CrossCode (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 73% | 2d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 191 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 67% | 12d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 192 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (57%) | 82% | 7d ago | n/a |  |
| 193 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 61% | 1d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 194 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 3d ago | n/a |  |
| 195 | [ ] | TurretGirls (STEAM) | 12 | 20 | 60% (last 20) | No graphics (77%) | 100% | 4d ago | n/a |  |
| 196 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 71% | today | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 197 | [ ] | Crab Game (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 64% | 9d ago | n/a | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 198 | [ ] | Assassin's Creed IV Black Flag (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 87% | 6d ago | n/a | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 199 | [ ] | Crusader Kings III (STEAM) | 16 | 20 | 80% (last 20) | No graphics (62%) | 86% | 12d ago | n/a | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 200 | [ ] | Metro Exodus (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 83% | today | n/a |  |
| 201 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 70% | 2d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 202 | [ ] | Look Outside (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | 75% | 1d ago | n/a |  |
| 203 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 70% | 1d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 204 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 62% | 4d ago | n/a |  |
| 205 | [ ] | Warframe (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 84% | 1d ago | n/a |  |
| 206 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 88% | today | n/a |  |
| 207 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 78% | 6d ago | n/a |  |
| 208 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 83% | 2d ago | n/a |  |
| 209 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 89% | 1d ago | n/a |  |
| 210 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (76%) | 63% | 5d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 211 | [ ] | Dark Sector (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 93% | today | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 212 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 83% | 1d ago | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 213 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 76% | 10d ago | n/a |  |
| 214 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 63% | 2d ago | n/a |  |
| 215 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 93% | 3d ago | n/a |  |
| 216 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 85% | today | n/a |  |
| 217 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (63%) | 62% | 16d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 218 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (50%) | 62% | 4d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 219 | [ ] | AER Memories of Old (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 79% | 13d ago | n/a |  |
| 220 | [ ] | Hotline Miami (GOG) | 13 | 20 | 65% (last 20) | Does not open (90%) | 74% | today | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 221 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 13d ago | n/a |  |
| 222 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 86% | 1d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 223 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 62% | 2d ago | n/a |  |
| 224 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 64% | 1d ago | n/a | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 225 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (79%) | 93% | 2d ago | n/a |  |
| 226 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 95% | 2d ago | n/a |  |
| 227 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (50%) | 92% | 5d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 228 | [ ] | Tales of Zestiria (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 70% | 5d ago | n/a | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 229 | [ ] | FINAL FANTASY XIV Online (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 92% | 12d ago | n/a | [#270](https://github.com/GameNative/gamenative-compat/issues/270) |
| 230 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 92% | 4d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 231 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 77% | today | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 232 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 62% | 2d ago | n/a |  |
| 233 | [ ] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (52%) | 72% | today | n/a | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 234 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 81% | today | n/a |  |
| 235 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (71%) | 67% | 12d ago | n/a |  |
| 236 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 83% | today | n/a |  |
| 237 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 68% | 3d ago | n/a |  |
| 238 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 13d ago | n/a |  |
| 239 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 94% | 31d ago | n/a |  |
| 240 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 67% | 16d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 241 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (53%) | 86% | 8d ago | n/a |  |
| 242 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 91% | 2d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 243 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 79% | 9d ago | n/a |  |
| 244 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 70% | 1d ago | n/a |  |
| 245 | [ ] | Sonic Frontiers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 85% | today | n/a |  |
| 246 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 66% | today | n/a |  |
| 247 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 60% | 4d ago | n/a |  |
| 248 | [ ] | 12 is Better Than 6 (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 82% | 6d ago | n/a |  |
| 249 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 77% | today | n/a |  |
| 250 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 79% | 10d ago | n/a |  |
| 251 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 80% | 5d ago | n/a |  |
| 252 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 92% | 8d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 253 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 71% | 1d ago | n/a |  |
| 254 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 88% | 10d ago | n/a |  |
| 255 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | 80% | 4d ago | n/a |  |
| 256 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 77% | 3d ago | n/a |  |
| 257 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 82% | 19d ago | n/a |  |
| 258 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 76% | 13d ago | n/a |  |
| 259 | [ ] | Nex Machina (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 94% | today | n/a | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 260 | [ ] | Danganronpa Another Episode: Ultra Despair Girls (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 85% | 4d ago | n/a |  |
| 261 | [ ] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 10 | 20 | 50% (last 20) | Does not open (94%) | 100% | 2d ago | n/a | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 262 | [ ] | No Man's Sky (GOG) | 10 | 20 | 50% (last 20) | Does not open (36%) | 92% | today | n/a |  |
| 263 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (40%) | 84% | 6d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 264 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 73% | 1d ago | n/a |  |
| 265 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (73%) | 73% | today | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 266 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 88% | 11d ago | n/a |  |
| 267 | [ ] | Crystar (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (44%) | 71% | today | n/a |  |
| 268 | [ ] | Dragon Age™: Origins - Ultimate Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (70%) | 91% | 6d ago | n/a |  |
| 269 | [ ] | Guildrun Demo (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 69% | 9d ago | n/a | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 270 | [ ] | Capcom Fighting Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 92% | 5d ago | n/a | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |

## Recently recovered (394)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 1021 | 2026-12-04 | 1308 | 68% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Half-Life (STEAM) | 332 | 2026-11-09 | 581 | 67% |  |
| 3 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 277 | 2026-11-14 | 461 | 81% |  |
| 4 | [x] | MONSTER HUNTER RISE (STEAM) | 249 | 2026-11-17 | 532 | 62% |  |
| 5 | [x] | Welcome to Elderfield (STEAM) | 248 | 2026-12-08 | 312 | 52% |  |
| 6 | [x] | Fallout 3 - Game of the Year Edition (STEAM) | 194 | 2026-11-09 | 342 | 68% |  |
| 7 | [x] | Geometry Dash (STEAM) | 168 | 2026-11-11 | 465 | 73% | [#425](https://github.com/GameNative/gamenative-compat/issues/425) |
| 8 | [x] | Alan Wake (STEAM) | 168 | 2026-11-14 | 209 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | Buckshot Roulette (STEAM) | 164 | 2026-12-04 | 378 | 66% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 10 | [x] | DREDGE (EPIC) | 164 | 2026-12-06 | 208 | 63% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 11 | [x] | BeamNG.drive (STEAM) | 150 | 2026-11-09 | 193 | 67% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 12 | [x] | Metro 2033 Redux (STEAM) | 137 | 2026-12-09 | 269 | 55% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 13 | [x] | Castlevania Advance Collection (STEAM) | 128 | 2026-11-09 | 200 | 93% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 14 | [x] | Team Fortress 2 (STEAM) | 123 | 2026-11-09 | 212 | 77% |  |
| 15 | [x] | Aniimo (STEAM) | 119 | 2026-11-09 | 162 | 82% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 16 | [x] | Sid Meier's Civilization V (STEAM) | 118 | 2026-11-10 | 143 | 69% | [#11](https://github.com/GameNative/gamenative-compat/issues/11) |
| 17 | [x] | Hogwarts Legacy (STEAM) | 117 | 2026-12-03 | 174 | 39% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 18 | [x] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 117 | 2026-11-09 | 154 | 96% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 19 | [x] | BioShock (STEAM) | 116 | 2026-11-09 | 249 | 68% |  |
| 20 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 115 | 2026-11-29 | 191 | 77% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 21 | [x] | Euro Truck Simulator 2 (STEAM) | 102 | 2026-11-23 | 188 | 67% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 22 | [x] | Saints Row 2 (STEAM) | 100 | 2026-12-08 | 122 | 37% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 23 | [x] | OMORI (STEAM) | 98 | 2026-12-07 | 137 | 51% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 24 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 91 | 2026-12-09 | 126 | 60% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 25 | [x] | Far Cry® 3 (STEAM) | 90 | 2026-12-04 | 103 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 26 | [x] | Catherine Classic (STEAM) | 89 | 2026-12-04 | 155 | 69% |  |
| 27 | [x] | Pathogenic (STEAM) | 85 | 2026-12-07 | 204 | 66% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 28 | [x] | Call of Duty: Black Ops (STEAM) | 85 | 2026-11-13 | 110 | 26% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 29 | [x] | BioShock Remastered (EPIC) | 84 | 2026-12-07 | 130 | 60% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 30 | [x] | Peggle Deluxe (STEAM) | 82 | 2026-12-08 | 110 | 60% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 31 | [x] | Grand Theft Auto V (EPIC) | 82 | 2026-11-09 | 89 | 82% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 32 | [x] | Antivirus Survivors 2003 Professional (STEAM) | 78 | 2026-11-09 | 131 | 69% |  |
| 33 | [x] | FINAL FANTASY XIII-2 (STEAM) | 76 | 2026-11-09 | 80 | 78% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 34 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 75 | 2026-11-23 | 93 | 77% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 35 | [x] | Cave Story+ (STEAM) | 74 | 2026-11-09 | 81 | 86% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 36 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 73 | 2026-11-15 | 117 | 81% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 37 | [x] | Order of the Sinking Star (STEAM) | 73 | 2026-11-09 | 114 | 56% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 38 | [x] | Horizon Chase Turbo (EPIC) | 72 | 2026-12-03 | 213 | 69% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 39 | [x] | Mirror's Edge (STEAM) | 71 | 2026-11-09 | 143 | 65% | [#491](https://github.com/GameNative/gamenative-compat/issues/491) |
| 40 | [x] | DOOM 3: BFG Edition (STEAM) | 70 | 2026-11-09 | 113 | 69% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 41 | [x] | The Witcher: Enhanced Edition (STEAM) | 70 | 2026-11-09 | 94 | 86% | [#21](https://github.com/GameNative/gamenative-compat/issues/21) |
| 42 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 69 | 2026-11-09 | 112 | 79% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 43 | [x] | Fallout: New Vegas PCR (STEAM) | 67 | 2026-11-20 | 98 | 78% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 44 | [x] | Transistor (STEAM) | 67 | 2026-12-03 | 76 | 50% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 45 | [x] | Diablo® IV (STEAM) | 66 | 2026-11-11 | 86 | 57% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 46 | [x] | ROB RUN (STEAM) | 65 | 2026-11-17 | 96 | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 47 | [x] | Assassin's Creed II (STEAM) | 65 | 2026-11-10 | 68 | 55% | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 48 | [x] | Dota 2 (STEAM) | 61 | 2026-11-09 | 93 | 73% |  |
| 49 | [x] | FINAL FANTASY VIII - REMASTERED (STEAM) | 60 | 2026-11-09 | 110 | 73% |  |
| 50 | [x] | Stardew Valley (GOG) | 60 | 2026-11-11 | 104 | 78% |  |
| 51 | [x] | American Truck Simulator (STEAM) | 60 | 2026-11-09 | 96 | 68% |  |
| 52 | [x] | Mini Motorways (STEAM) | 60 | 2026-11-09 | 87 | 65% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 53 | [x] | MapleStory (STEAM) | 60 | 2026-12-08 | 65 | 60% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 54 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 59 | 2026-12-06 | 130 | 70% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 55 | [x] | METAL GEAR SOLID - Master Collection Version (STEAM) | 59 | 2026-11-09 | 78 | 95% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 56 | [x] | Necesse (STEAM) | 58 | 2026-11-22 | 68 | 67% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 57 | [x] | Spyro™ Reignited Trilogy (STEAM) | 57 | 2026-11-09 | 103 | 85% |  |
| 58 | [x] | Quake (STEAM) | 56 | 2026-11-09 | 157 | 69% |  |
| 59 | [x] | Moonstone Island (STEAM) | 56 | 2026-11-09 | 83 | 75% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 60 | [x] | Moonlighter (EPIC) | 55 | 2026-11-09 | 58 | 86% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 61 | [x] | GRID (STEAM) | 54 | 2026-11-21 | 72 | 40% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 62 | [x] | Mega Man Zero/ZX Legacy Collection (STEAM) | 52 | 2026-11-09 | 95 | 91% | [#52](https://github.com/GameNative/gamenative-compat/issues/52) |
| 63 | [x] | Age of Empires II: Definitive Edition (STEAM) | 52 | 2026-11-10 | 74 | 62% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 64 | [x] | A Plague Tale: Innocence (EPIC) | 51 | 2026-12-05 | 86 | 72% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 65 | [x] | Need for Speed: Hot Pursuit (STEAM) | 51 | 2026-11-09 | 85 | 71% | [#54](https://github.com/GameNative/gamenative-compat/issues/54) |
| 66 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 50 | 2026-12-09 | 61 | 65% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 67 | [x] | Disgaea 5 Complete (STEAM) | 50 | 2026-11-09 | 57 | 85% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 68 | [x] | Brawlhalla (STEAM) | 49 | 2026-11-09 | 107 | 61% |  |
| 69 | [x] | MIO: Memories in Orbit (STEAM) | 49 | 2026-11-09 | 93 | 94% | [#504](https://github.com/GameNative/gamenative-compat/issues/504) |
| 70 | [x] | Last Epoch (STEAM) | 49 | 2026-12-09 | 76 | 61% |  |
| 71 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 397 | 73% |  |
| 72 | [x] | Ballionaire (STEAM) | 48 | 2026-11-09 | 97 | 83% |  |
| 73 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 48 | 2026-11-29 | 69 | 62% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 74 | [x] | Call of Duty: World at War (STEAM) | 48 | 2026-11-09 | 64 | 71% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 75 | [x] | Absolute Drift (EPIC) | 46 | 2026-12-05 | 197 | 67% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 76 | [x] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 46 | 2026-11-09 | 84 | 57% |  |
| 77 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 84% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 78 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 46 | 2026-12-08 | 76 | 65% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 79 | [x] | Cyberpunk 2077 (GOG) | 46 | 2026-11-09 | 72 | 72% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 80 | [x] | Watch_Dogs 2 (STEAM) | 46 | 2026-11-30 | 58 | 74% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 81 | [x] | Psychonauts (STEAM) | 45 | 2026-11-09 | 111 | 92% |  |
| 82 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 45 | 2026-11-25 | 58 | 89% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 83 | [x] | Bloodstained: Ritual of the Night (EPIC) | 44 | 2026-12-08 | 93 | 67% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 84 | [x] | Caravan SandWitch (EPIC) | 44 | 2026-11-09 | 91 | 69% |  |
| 85 | [x] | Poppy Playtime (STEAM) | 43 | 2026-12-08 | 82 | 64% |  |
| 86 | [x] | Fable - The Lost Chapters (STEAM) | 43 | 2026-11-09 | 76 | 80% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 87 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 42 | 2026-12-06 | 59 | 67% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 88 | [x] | STORY OF SEASONS: Grand Bazaar (STEAM) | 42 | 2026-11-09 | 58 | 83% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 89 | [x] | Hollow Knight: Silksong (GOG) | 41 | 2026-12-04 | 72 | 70% |  |
| 90 | [x] | Castlevania Anniversary Collection (EPIC) | 40 | 2026-12-07 | 99 | 64% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 91 | [x] | HELLDIVERS™ (STEAM) | 38 | 2026-11-30 | 51 | 64% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 92 | [x] | STEINS;GATE (STEAM) | 37 | 2026-11-09 | 75 | 81% | [#502](https://github.com/GameNative/gamenative-compat/issues/502) |
| 93 | [x] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 37 | 2026-11-09 | 64 | 84% |  |
| 94 | [x] | A Plague Tale: Innocence (STEAM) | 37 | 2026-12-05 | 41 | 67% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 95 | [x] | Sovereign Tower (STEAM) | 36 | 2026-11-09 | 80 | 80% |  |
| 96 | [x] | Dungeons & Degenerate Gamblers (STEAM) | 36 | 2026-11-09 | 74 | 77% |  |
| 97 | [x] | Street Fighter™ 6 (STEAM) | 36 | 2026-11-09 | 54 | 73% |  |
| 98 | [x] | Alex Kidd in Miracle World DX (EPIC) | 36 | 2026-12-06 | 46 | 76% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 99 | [x] | Sonic Generations (STEAM) | 36 | 2026-12-03 | 45 | 66% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 100 | [x] | Firewatch (STEAM) | 35 | 2026-11-10 | 95 | 95% |  |
| 101 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 35 | 2026-12-03 | 73 | 79% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 102 | [x] | Starbound (STEAM) | 35 | 2026-11-09 | 66 | 92% | [#420](https://github.com/GameNative/gamenative-compat/issues/420) |
| 103 | [x] | SurrounDead (STEAM) | 35 | 2026-11-09 | 64 | 82% |  |
| 104 | [x] | Oxygen Not Included (STEAM) | 35 | 2026-11-11 | 60 | 72% |  |
| 105 | [x] | L.A. Noire (STEAM) | 35 | 2026-11-24 | 47 | 62% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 106 | [x] | Rivals of Aether II (STEAM) | 34 | 2026-12-09 | 51 | 60% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 107 | [x] | Dead by Daylight (STEAM) | 34 | 2026-11-09 | 41 | 61% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 108 | [x] | TBH: Task Bar Hero (STEAM) | 33 | 2026-11-09 | 58 | 75% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 109 | [x] | Sonic Lost World (STEAM) | 33 | 2026-11-09 | 52 | 89% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 110 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 44 | 71% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 111 | [x] | Vital Shell (STEAM) | 32 | 2026-11-09 | 82 | 82% |  |
| 112 | [x] | Darkest Dungeon® (EPIC) | 32 | 2026-11-09 | 71 | 86% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 113 | [x] | POSTAL 2 (GOG) | 32 | 2026-11-09 | 56 | 85% |  |
| 114 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 55 | 63% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 115 | [x] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 32 | 2026-11-09 | 52 | 94% |  |
| 116 | [x] | MY HERO ULTRA RUMBLE (STEAM) | 32 | 2026-11-09 | 38 | 71% | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 117 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 99 | 67% |  |
| 118 | [x] | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics (STEAM) | 31 | 2026-11-09 | 66 | 82% |  |
| 119 | [x] | Okami HD (STEAM) | 31 | 2026-11-09 | 63 | 98% |  |
| 120 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 31 | 2026-11-17 | 53 | 72% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 121 | [x] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 31 | 2026-11-09 | 52 | 85% |  |
| 122 | [x] | The Witcher 3: Wild Hunt — Remastered (GOG) | 31 | 2026-11-09 | 51 | 72% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 123 | [x] | METAL SLUG 3 (STEAM) | 31 | 2026-11-24 | 44 | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 124 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 73 | 71% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 125 | [x] | Street Fighter 30th Anniversary Collection (STEAM) | 30 | 2026-11-09 | 73 | 78% |  |
| 126 | [x] | Hearts of Iron IV (STEAM) | 30 | 2026-11-09 | 66 | 79% |  |
| 127 | [x] | COCOON (STEAM) | 30 | 2026-11-09 | 57 | 91% |  |
| 128 | [x] | The Secret of Monkey Island: Special Edition (STEAM) | 30 | 2026-11-09 | 56 | 62% |  |
| 129 | [x] | Borderlands: The Pre-Sequel (STEAM) | 29 | 2026-11-09 | 65 | 76% | [#69](https://github.com/GameNative/gamenative-compat/issues/69) |
| 130 | [x] | Digimon World: Next Order (STEAM) | 29 | 2026-11-09 | 64 | 94% |  |
| 131 | [x] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 29 | 2026-11-09 | 55 | 76% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 132 | [x] | Age of Empires II (2013) (STEAM) | 29 | 2026-11-09 | 47 | 79% |  |
| 133 | [x] | Metro 2033 (STEAM) | 29 | 2026-11-29 | 45 | 69% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 134 | [x] | Darksiders (STEAM) | 29 | 2026-11-09 | 42 | 67% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 135 | [x] | Gunfire Reborn (STEAM) | 29 | 2026-11-09 | 34 | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 136 | [x] | Overwatch® (STEAM) | 29 | 2026-11-10 | 34 | 62% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 137 | [x] | Being a DIK (STEAM) | 28 | 2026-11-09 | 69 | 73% |  |
| 138 | [x] | Alien: Isolation (EPIC) | 28 | 2026-12-06 | 64 | 69% |  |
| 139 | [x] | The Witcher 2: Assassins of Kings Enhanced Edition (GOG) | 28 | 2026-11-09 | 50 | 53% | [#156](https://github.com/GameNative/gamenative-compat/issues/156) |
| 140 | [x] | Breathedge (STEAM) | 28 | 2026-11-23 | 46 | 85% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 141 | [x] | Supermarket Together (STEAM) | 28 | 2026-11-18 | 35 | 73% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 142 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 56 | 89% |  |
| 143 | [x] | River City Girls (EPIC) | 27 | 2026-12-08 | 54 | 64% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 144 | [x] | Prince of Persia: The Sands of Time (STEAM) | 27 | 2026-11-09 | 48 | 84% |  |
| 145 | [x] | Heroes of Might and Magic: Olden Era (STEAM) | 27 | 2026-11-09 | 46 | 83% |  |
| 146 | [x] | Max Payne (STEAM) | 27 | 2026-11-09 | 41 | 70% |  |
| 147 | [x] | Palia (STEAM) | 27 | 2026-11-09 | 38 | 68% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 148 | [x] | Yakuza: Like a Dragon (STEAM) | 27 | 2026-11-09 | 36 | 67% |  |
| 149 | [x] | Sonic Origins (STEAM) | 26 | 2026-11-09 | 44 | 77% |  |
| 150 | [x] | Aggelos (STEAM) | 26 | 2026-11-09 | 43 | 88% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 151 | [x] | Gambonanza (STEAM) | 26 | 2026-11-09 | 41 | 92% |  |
| 152 | [x] | Dead Rising 2 (STEAM) | 26 | 2026-11-09 | 40 | 71% |  |
| 153 | [x] | Dishonored 2 (STEAM) | 26 | 2026-11-09 | 37 | 76% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 154 | [x] | Metro: Last Light Complete Edition (STEAM) | 26 | 2026-11-10 | 34 | 61% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 155 | [x] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 26 | 2026-11-09 | 30 | 93% | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 156 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 26 | 2026-11-19 | 28 | 76% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 157 | [x] | Red Dead Redemption (STEAM) | 26 | 2026-11-09 | 26 | 39% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 158 | [x] | Borderlands 3 (STEAM) | 25 | 2026-11-09 | 60 | 92% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 159 | [x] | ASTLIBRA ～生きた証～ Revision (STEAM) | 25 | 2026-11-09 | 49 | 93% |  |
| 160 | [x] | Lobotomy Corporation (STEAM) | 25 | 2026-11-09 | 48 | 83% | [#351](https://github.com/GameNative/gamenative-compat/issues/351) |
| 161 | [x] | Need for Speed™ Rivals (STEAM) | 25 | 2026-11-10 | 48 | 64% | [#185](https://github.com/GameNative/gamenative-compat/issues/185) |
| 162 | [x] | XCOM 2 (STEAM) | 25 | 2026-11-09 | 48 | 86% |  |
| 163 | [x] | Max Payne 2: The Fall of Max Payne (STEAM) | 25 | 2026-11-09 | 47 | 78% |  |
| 164 | [x] | Heavy Rain (STEAM) | 25 | 2026-11-09 | 46 | 88% |  |
| 165 | [x] | Secrets of Grindea (STEAM) | 25 | 2026-11-09 | 43 | 86% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 166 | [x] | CrossCode (GOG) | 25 | 2026-11-09 | 32 | 73% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 167 | [x] | Resident Evil Revelations 2 (STEAM) | 24 | 2026-11-09 | 50 | 96% |  |
| 168 | [x] | Resident Evil Village (STEAM) | 24 | 2026-11-09 | 44 | 90% |  |
| 169 | [x] | Opus Magnum (STEAM) | 24 | 2026-12-05 | 36 | 100% |  |
| 170 | [x] | Digimon Survive (STEAM) | 24 | 2026-11-09 | 35 | 97% |  |
| 171 | [x] | Monster Hunter Wilds (STEAM) | 24 | 2026-11-09 | 26 | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 172 | [x] | Elite Dangerous (STEAM) | 24 | 2026-12-06 | 25 | 64% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 173 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 23 | 2026-12-09 | 60 | 62% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 174 | [x] | Tomb Raider: Anniversary (STEAM) | 23 | 2026-11-09 | 52 | 84% | [#110](https://github.com/GameNative/gamenative-compat/issues/110) |
| 175 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 23 | 2026-11-09 | 40 | 82% |  |
| 176 | [x] | Unturned (STEAM) | 23 | 2026-11-09 | 39 | 81% |  |
| 177 | [x] | Call of Juarez Gunslinger (STEAM) | 23 | 2026-11-09 | 38 | 68% | [#42](https://github.com/GameNative/gamenative-compat/issues/42) |
| 178 | [x] | Plague Inc: Evolved (STEAM) | 23 | 2026-12-09 | 38 | 61% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 179 | [x] | One-armed robber (STEAM) | 23 | 2026-11-09 | 36 | 67% |  |
| 180 | [x] | Ratatan (STEAM) | 23 | 2026-11-09 | 35 | 89% |  |
| 181 | [x] | Romestead (STEAM) | 23 | 2026-12-08 | 35 | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 182 | [x] | SnowRunner (STEAM) | 23 | 2026-11-09 | 34 | 83% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 183 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 23 | 2026-11-15 | 33 | 62% |  |
| 184 | [x] | Beyond: Two Souls (STEAM) | 23 | 2026-11-30 | 32 | 75% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 185 | [x] | Return to Monkey Island (STEAM) | 23 | 2026-11-09 | 32 | 76% |  |
| 186 | [x] | Jade Empire: Special Edition (GOG) | 23 | 2026-11-09 | 31 | 83% | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 187 | [x] | Russian Fishing 4 (STEAM) | 23 | 2026-12-01 | 29 | 63% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 188 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 80 | 66% |  |
| 189 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 22 | 2026-12-05 | 55 | 66% |  |
| 190 | [x] | Goat Simulator (STEAM) | 22 | 2026-12-09 | 46 | 38% |  |
| 191 | [x] | Chained Echoes (GOG) | 22 | 2026-11-19 | 45 | 68% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 192 | [x] | Gauntlet™  (STEAM) | 22 | 2026-11-11 | 40 | n/a | [#157](https://github.com/GameNative/gamenative-compat/issues/157) |
| 193 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 62% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 194 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 71% |  |
| 195 | [x] | FINAL FANTASY VII (2013) (STEAM) | 22 | 2026-11-09 | 39 | 57% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 196 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 32 | 76% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 197 | [x] | Capcom Arcade Stadium (STEAM) | 22 | 2026-11-09 | 30 | 80% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 198 | [x] | Combolands: Roguelike Citybuilder (STEAM) | 21 | 2026-11-09 | 48 | 92% |  |
| 199 | [x] | Ace Attorney Investigations Collection (STEAM) | 21 | 2026-11-09 | 44 | 88% |  |
| 200 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 21 | 2026-11-15 | 39 | 76% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 201 | [x] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 21 | 2026-11-09 | 38 | 86% |  |
| 202 | [x] | Control Ultimate Edition (GOG) | 21 | 2026-11-09 | 37 | 67% |  |
| 203 | [x] | Trailmakers (STEAM) | 21 | 2026-11-09 | 37 | 97% |  |
| 204 | [x] | Zero Escape: The Nonary Games (STEAM) | 21 | 2026-11-09 | 34 | 77% |  |
| 205 | [x] | Mass Effect (2007) (STEAM) | 21 | 2026-12-05 | 28 | 69% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 206 | [x] | Dead Island Riptide Definitive Edition (STEAM) | 20 | 2026-11-09 | 54 | 80% |  |
| 207 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 66% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 208 | [x] | Titanfall® 2 (STEAM) | 20 | 2026-11-09 | 47 | 70% |  |
| 209 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 76% |  |
| 210 | [x] | Limbus Company (STEAM) | 20 | 2026-11-09 | 35 | 89% |  |
| 211 | [x] | Hotline Miami (GOG) | 20 | 2026-11-18 | 28 | 74% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 212 | [x] | Cyberpunk 2077 (EPIC) | 20 | 2026-11-29 | 23 | 61% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 213 | [x] | METAL GEAR & METAL GEAR 2: Solid Snake (STEAM) | 20 | 2026-11-09 | 22 | 95% | [#179](https://github.com/GameNative/gamenative-compat/issues/179) |
| 214 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 215 | [x] | Legacy of Kain™ Soul Reaver 1&2 Remastered (STEAM) | 19 | 2026-11-09 | 51 | 97% | [#519](https://github.com/GameNative/gamenative-compat/issues/519) |
| 216 | [x] | Frostpunk (STEAM) | 19 | 2026-11-09 | 43 | 92% |  |
| 217 | [x] | Hero Siege (STEAM) | 19 | 2026-11-09 | 40 | 79% |  |
| 218 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 219 | [x] | No More Heroes (STEAM) | 19 | 2026-12-07 | 31 | 61% |  |
| 220 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 19 | 2026-12-04 | 30 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 221 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 30 | 79% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 222 | [x] | Stick It to the Stickman (STEAM) | 19 | 2026-11-09 | 28 | 89% |  |
| 223 | [x] | Metro Exodus (STEAM) | 19 | 2026-11-09 | 27 | 83% |  |
| 224 | [x] | Maneater (STEAM) | 19 | 2026-11-29 | 25 | 70% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 225 | [x] | Amnesia: The Dark Descent (STEAM) | 18 | 2026-11-09 | 55 | 84% |  |
| 226 | [x] | Dying Light (EPIC) | 18 | 2026-12-06 | 46 | 57% |  |
| 227 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 56% |  |
| 228 | [x] | Flotsam (EPIC) | 18 | 2026-11-20 | 41 | 41% |  |
| 229 | [x] | Earthion (STEAM) | 18 | 2026-11-09 | 40 | 100% |  |
| 230 | [x] | Worms W.M.D (STEAM) | 18 | 2026-11-09 | 40 | 96% |  |
| 231 | [x] | Cat Mail Co. (STEAM) | 18 | 2026-11-09 | 34 | 100% |  |
| 232 | [x] | Hatred (STEAM) | 18 | 2026-11-09 | 34 | 83% |  |
| 233 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 31 | 81% |  |
| 234 | [x] | Tabletop Simulator (STEAM) | 18 | 2026-11-09 | 31 | 74% |  |
| 235 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 23 | 62% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 236 | [x] | Crab Game (STEAM) | 18 | 2026-11-09 | 22 | 64% | [#197](https://github.com/GameNative/gamenative-compat/issues/197) |
| 237 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 238 | [x] | Jade Empire: Special Edition (STEAM) | 18 | 2026-11-09 | 20 | 71% | [#251](https://github.com/GameNative/gamenative-compat/issues/251) |
| 239 | [x] | Saints Row IV Re-Elected (EPIC) | 17 | 2026-12-08 | 56 | 67% |  |
| 240 | [x] | Deponia (STEAM) | 17 | 2026-11-09 | 46 | 86% |  |
| 241 | [x] | Counter-Strike: Condition Zero (STEAM) | 17 | 2026-11-11 | 39 | 56% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 242 | [x] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 2026-11-09 | 36 | 92% |  |
| 243 | [x] | Backpack Battles (STEAM) | 17 | 2026-11-09 | 34 | 82% |  |
| 244 | [x] | Monster Boy And The Cursed Kingdom (STEAM) | 17 | 2026-11-09 | 34 | n/a |  |
| 245 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 33 | 63% |  |
| 246 | [x] | GOD EATER RESURRECTION (STEAM) | 17 | 2026-11-09 | 30 | 92% |  |
| 247 | [x] | Brothers - A Tale of Two Sons (EPIC) | 17 | 2026-12-09 | 28 | 62% |  |
| 248 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 249 | [x] | Party Animals (STEAM) | 17 | 2026-11-09 | 26 | 70% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 250 | [x] | Subnautica 2 (STEAM) | 17 | 2026-11-15 | 26 | 92% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 251 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-09 | 23 | 70% |  |
| 252 | [x] | Tearscape (STEAM) | 17 | 2026-11-09 | 21 | 73% | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 253 | [x] | CarX Street (STEAM) | 17 | 2026-11-09 | 20 | 73% | [#255](https://github.com/GameNative/gamenative-compat/issues/255) |
| 254 | [x] | Skullgirls 2nd Encore (STEAM) | 16 | 2026-11-10 | 54 | 75% |  |
| 255 | [x] | The Bazaar (STEAM) | 16 | 2026-11-09 | 38 | 81% |  |
| 256 | [x] | Battle Brothers (STEAM) | 16 | 2026-11-09 | 33 | 90% |  |
| 257 | [x] | Race The Sun (STEAM) | 16 | 2026-11-11 | 31 | 36% |  |
| 258 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 16 | 2026-12-09 | 28 | 62% |  |
| 259 | [x] | EARTH DEFENSE FORCE 4.1  The Shadow of New Despair (STEAM) | 16 | 2026-11-09 | 28 | 60% |  |
| 260 | [x] | DRAPLINE (STEAM) | 16 | 2026-12-06 | 27 | 100% |  |
| 261 | [x] | CRUEL (STEAM) | 16 | 2026-11-09 | 26 | 92% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 262 | [x] | Dead Island (STEAM) | 16 | 2026-11-09 | 26 | 91% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 263 | [x] | Torchlight II (EPIC) | 16 | 2026-11-09 | 25 | 85% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 264 | [x] | DOOM 3: BFG Edition (GOG) | 16 | 2026-12-01 | 23 | 92% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 265 | [x] | Dark Sector (STEAM) | 16 | 2026-12-04 | 22 | 93% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 266 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 267 | [x] | Blood Bowl 2 (STEAM) | 16 | 2026-11-09 | 20 | 100% | [#258](https://github.com/GameNative/gamenative-compat/issues/258) |
| 268 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 20 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 269 | [x] | Crazy Taxi (STEAM) | 15 | 2026-11-10 | 42 | 90% | [#234](https://github.com/GameNative/gamenative-compat/issues/234) |
| 270 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 37 | 52% |  |
| 271 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 34 | 27% |  |
| 272 | [x] | Deus Ex™ GOTY Edition (GOG) | 15 | 2026-11-09 | 26 | 84% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 273 | [x] | Need for Speed™ Unbound (STEAM) | 15 | 2026-11-09 | 23 | 58% | [#285](https://github.com/GameNative/gamenative-compat/issues/285) |
| 274 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 275 | [x] | The Elder Scrolls II: Daggerfall (STEAM) | 15 | 2026-11-09 | 22 | 78% | [#355](https://github.com/GameNative/gamenative-compat/issues/355) |
| 276 | [x] | Super Monkey Ball Banana Mania (STEAM) | 15 | 2026-12-07 | 21 | 62% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 277 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 278 | [x] | Capcom Fighting Collection 2 (STEAM) | 14 | 2026-11-09 | 33 | 97% | [#149](https://github.com/GameNative/gamenative-compat/issues/149) |
| 279 | [x] | MX Bikes (STEAM) | 14 | 2026-11-09 | 30 | 71% |  |
| 280 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-12-09 | 28 | 56% |  |
| 281 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 25 | 75% |  |
| 282 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 283 | [x] | Car Mechanic Simulator 2018 (STEAM) | 14 | 2026-11-09 | 25 | 76% |  |
| 284 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 25 | 100% |  |
| 285 | [x] | Guildrun Demo (STEAM) | 14 | 2026-11-09 | 24 | 69% | [#511](https://github.com/GameNative/gamenative-compat/issues/511) |
| 286 | [x] | Disgaea 4 Complete+ (STEAM) | 14 | 2026-11-09 | 23 | 100% | [#421](https://github.com/GameNative/gamenative-compat/issues/421) |
| 287 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 288 | [x] | Gothic II: Gold Classic (STEAM) | 14 | 2026-11-09 | 21 | 67% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 289 | [x] | AER Memories of Old (EPIC) | 14 | 2026-11-09 | 20 | 79% |  |
| 290 | [x] | Fall Guys (STEAM) | 14 | 2026-11-09 | 20 | 100% | [#370](https://github.com/GameNative/gamenative-compat/issues/370) |
| 291 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 292 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 293 | [x] | Mirror's Edge™ (GOG) | 13 | 2026-11-13 | 34 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 294 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 82% |  |
| 295 | [x] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 13 | 2026-11-09 | 29 | 65% |  |
| 296 | [x] | Mega Man Battle Network Legacy Collection Vol. 2 (STEAM) | 13 | 2026-11-09 | 28 | 93% |  |
| 297 | [x] | Formula Legends (STEAM) | 13 | 2026-11-11 | 26 | 100% |  |
| 298 | [x] | Katana ZERO (GOG) | 13 | 2026-12-08 | 25 | 70% |  |
| 299 | [x] | 12 is Better Than 6 (STEAM) | 13 | 2026-11-09 | 25 | 82% |  |
| 300 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 301 | [x] | Capcom Fighting Collection (STEAM) | 13 | 2026-11-09 | 23 | 92% | [#97](https://github.com/GameNative/gamenative-compat/issues/97) |
| 302 | [x] | Moonlight Peaks (STEAM) | 13 | 2026-11-09 | 22 | 77% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 303 | [x] | Sons Of The Forest (STEAM) | 13 | 2026-11-09 | 22 | 71% |  |
| 304 | [x] | Timberborn (STEAM) | 13 | 2026-11-09 | 22 | 79% |  |
| 305 | [x] | Turbo Overkill (STEAM) | 13 | 2026-11-09 | 22 | 93% |  |
| 306 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 307 | [x] | GRIP (GOG) | 13 | 2026-11-09 | 21 | 100% |  |
| 308 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 309 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 13 | 2026-12-01 | 21 | 62% |  |
| 310 | [x] | Shift At Midnight (STEAM) | 13 | 2026-11-09 | 21 | 90% |  |
| 311 | [x] | Tales of Zestiria (STEAM) | 13 | 2026-11-09 | 21 | 70% | [#194](https://github.com/GameNative/gamenative-compat/issues/194) |
| 312 | [x] | [WoG] War of Genesis: Idle Loot (STEAM) | 13 | 2026-11-09 | 21 | 94% |  |
| 313 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 314 | [x] | Monster Hunter Stories 2: Wings of Ruin (STEAM) | 13 | 2026-11-09 | 20 | 85% |  |
| 315 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 316 | [x] | CS2D (STEAM) | 12 | 2026-11-29 | 38 | 73% |  |
| 317 | [x] | sobosuba (STEAM) | 12 | 2026-11-09 | 35 | 75% |  |
| 318 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 12 | 2026-12-03 | 34 | 67% |  |
| 319 | [x] | Pinball FX Classic (STEAM) | 12 | 2026-11-09 | 30 | 94% |  |
| 320 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 27 | n/a |  |
| 321 | [x] | Strider (STEAM) | 12 | 2026-11-20 | 27 | 79% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 322 | [x] | Mini Metro (STEAM) | 12 | 2026-11-16 | 26 | 79% |  |
| 323 | [x] | Spooky's Jump Scare Mansion (STEAM) | 12 | 2026-11-25 | 26 | 70% |  |
| 324 | [x] | Nex Machina (STEAM) | 12 | 2026-11-09 | 24 | 94% | [#323](https://github.com/GameNative/gamenative-compat/issues/323) |
| 325 | [x] | NiGHTS into Dreams... (STEAM) | 12 | 2026-11-09 | 24 | 64% |  |
| 326 | [x] | Alan Wake's American Nightmare (EPIC) | 12 | 2026-11-09 | 23 | n/a |  |
| 327 | [x] | Goose Goose Duck (STEAM) | 12 | 2026-11-18 | 22 | 55% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 328 | [x] | ONE PIECE: PIRATE WARRIORS 4 (STEAM) | 12 | 2026-11-09 | 22 | 88% | [#277](https://github.com/GameNative/gamenative-compat/issues/277) |
| 329 | [x] | Human Resource Machine (EPIC) | 12 | 2026-12-07 | 21 | 80% |  |
| 330 | [x] | Scrap Mechanic (STEAM) | 12 | 2026-11-09 | 21 | 90% |  |
| 331 | [x] | Sid Meier's Civilization VI (EPIC) | 12 | 2026-12-07 | 20 | 64% |  |
| 332 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 333 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 334 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 12 | 2026-11-16 | 20 | 84% |  |
| 335 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 79% |  |
| 336 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 337 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 11 | 2026-11-13 | 33 | 83% |  |
| 338 | [x] | Prince of Persia (GOG) | 11 | 2026-11-09 | 32 | 73% |  |
| 339 | [x] | Resident Evil 7 Teaser: Beginning Hour (STEAM) | 11 | 2026-11-09 | 28 | 88% |  |
| 340 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-07 | 27 | 67% |  |
| 341 | [x] | Eastern Exorcist (EPIC) | 11 | 2026-12-05 | 26 | 60% |  |
| 342 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 11 | 2026-11-26 | 25 | 64% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 343 | [x] | The Legend of Heroes: Trails of Cold Steel (STEAM) | 11 | 2026-11-09 | 25 | 89% | [#373](https://github.com/GameNative/gamenative-compat/issues/373) |
| 344 | [x] | HITMAN World of Assassination (STEAM) | 11 | 2026-11-09 | 24 | 76% |  |
| 345 | [x] | Delver (STEAM) | 11 | 2026-12-05 | 23 | 77% |  |
| 346 | [x] | Lost Castle 2 (STEAM) | 11 | 2026-11-09 | 22 | 94% |  |
| 347 | [x] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 11 | 2026-11-09 | 22 | 73% | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 348 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 21 | 70% |  |
| 349 | [x] | Horny Villa (STEAM) | 11 | 2026-11-09 | 21 | 88% |  |
| 350 | [x] | The Lord of the Rings: War in the North™ - Legacy Edition (STEAM) | 11 | 2026-11-09 | 21 | 94% |  |
| 351 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 352 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 353 | [x] | Baldur's Gate: Enhanced Edition (STEAM) | 10 | 2026-11-11 | 30 | 87% |  |
| 354 | [x] | GRANDIA II HD Remaster (STEAM) | 10 | 2026-11-09 | 28 | 73% |  |
| 355 | [x] | This War of Mine (STEAM) | 10 | 2026-11-17 | 26 | 76% |  |
| 356 | [x] | Intravenous (STEAM) | 10 | 2026-11-09 | 24 | 100% |  |
| 357 | [x] | Cruelty Squad (STEAM) | 10 | 2026-11-09 | 23 | 84% |  |
| 358 | [x] | Grim Fandango Remastered (GOG) | 10 | 2026-12-01 | 22 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 359 | [x] | Antichamber (STEAM) | 10 | 2026-11-18 | 21 | n/a |  |
| 360 | [x] | Beatblock (STEAM) | 10 | 2026-11-09 | 20 | 91% |  |
| 361 | [x] | DiRT 4 (STEAM) | 10 | 2026-11-09 | 20 | 100% |  |
| 362 | [x] | Haydee (STEAM) | 10 | 2026-11-09 | 20 | 83% |  |
| 363 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 364 | [x] | SWORN (STEAM) | 9 | 2026-11-09 | 24 | 100% |  |
| 365 | [x] | Intravenous 2 (STEAM) | 9 | 2026-11-09 | 23 | 91% |  |
| 366 | [x] | Evoland (STEAM) | 9 | 2026-11-11 | 22 | n/a |  |
| 367 | [x] | Lust Goddess (STEAM) | 9 | 2026-11-09 | 22 | 54% |  |
| 368 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 369 | [x] | Castle in the Clouds (STEAM) | 9 | 2026-11-09 | 20 | 83% |  |
| 370 | [x] | Far Far West (STEAM) | 9 | 2026-11-09 | 20 | 57% |  |
| 371 | [x] | UNDEFEATED (STEAM) | 9 | 2026-11-09 | 20 | 70% |  |
| 372 | [x] | Ultrapool (STEAM) | 9 | 2026-11-09 | 20 | n/a |  |
| 373 | [x] | Ready or Not (STEAM) | 8 | 2026-11-09 | 24 | 82% |  |
| 374 | [x] | RollerCoaster Tycoon® 3: Complete Edition (EPIC) | 8 | 2026-11-09 | 22 | 95% | [#409](https://github.com/GameNative/gamenative-compat/issues/409) |
| 375 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 62% |  |
| 376 | [x] | FINAL FANTASY TYPE-0 HD (STEAM) | 8 | 2026-11-10 | 21 | 77% |  |
| 377 | [x] | Guacamelee! Gold Edition (STEAM) | 8 | 2026-11-11 | 21 | 64% | [#322](https://github.com/GameNative/gamenative-compat/issues/322) |
| 378 | [x] | Tiny Glade (STEAM) | 8 | 2026-11-09 | 21 | 53% |  |
| 379 | [x] | Batman™: Arkham Origins (GOG) | 8 | 2026-11-09 | 20 | 88% |  |
| 380 | [x] | Rayman Origins (GOG) | 8 | 2026-11-09 | 20 | 38% |  |
| 381 | [x] | Pillars of Eternity (STEAM) | 8 | 2026-11-21 | 20 | 100% |  |
| 382 | [x] | Soul's Remnant (STEAM) | 8 | 2026-11-11 | 20 | n/a |  |
| 383 | [x] | Blaster Master Zero (STEAM) | 7 | 2026-11-11 | 24 | 87% |  |
| 384 | [x] | WORLD OF FINAL FANTASY (STEAM) | 7 | 2026-11-09 | 22 | 87% |  |
| 385 | [x] | Pocket Mirror ~ GoldenerTraum (STEAM) | 7 | 2026-11-09 | 21 | 82% |  |
| 386 | [x] | CULTIC (STEAM) | 7 | 2026-11-09 | 20 | 53% |  |
| 387 | [x] | GRANDIA HD Remaster (STEAM) | 7 | 2026-11-09 | 20 | 94% |  |
| 388 | [x] | Legend of Grimrock 2 (STEAM) | 7 | 2026-11-09 | 20 | 90% | [#352](https://github.com/GameNative/gamenative-compat/issues/352) |
| 389 | [x] | Need for Speed: Undercover (STEAM) | 7 | 2026-11-11 | 20 | n/a | [#292](https://github.com/GameNative/gamenative-compat/issues/292) |
| 390 | [x] | SKALD: Against the Black Priory (STEAM) | 7 | 2026-11-09 | 20 | 92% |  |
| 391 | [x] | Life is Strange Remastered (STEAM) | 6 | 2026-11-09 | 22 | 89% | [#436](https://github.com/GameNative/gamenative-compat/issues/436) |
| 392 | [x] | Crimzon Clover World EXplosion (STEAM) | 6 | 2026-11-09 | 20 | 73% |  |
| 393 | [x] | GRIP: Combat Racing (STEAM) | 5 | 2026-11-09 | 27 | 91% |  |
| 394 | [x] | Wizard of Legend (EPIC) | 5 | 2026-11-09 | 20 | 82% |  |
