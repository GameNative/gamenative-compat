# GameNative compatibility worklist

Generated: `2026-12-15T04:15:12.087Z` · Ratings since: `2026-09-16T04:15:12.087Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 104 |
| Fix shipped, waiting for ratings | 14 |
| First launch fails | 248 |
| Mixed | 418 |
| Works | 984 |
| Total | 1859 |

## Does not work (91)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 355 | 465 | 76% (since fix) | Does not open (89%) | 57% | today | 64% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 44 | 47 | 94% (since fix) | Does not open (87%) | 56% | today | 57% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | RimWorld (STEAM) | 39 | 41 | 95% (14d) | Does not open (66%) | 45% | today | 18% (drop) | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | Dead by Daylight (STEAM) | 31 | 39 | 79% (since fix) | Does not open (81%) | 52% | today | 53% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 5 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 24 | 32 | 75% (14d) | Does not open (79%) | 50% | today | 67% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 6 | [x] 2026-10-18 | Project Zomboid (STEAM) | 95 | 110 | 86% (since fix) | Does not open (71%) | 30% | today | 36% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 7 | [ ] | Path of Exile 2 (STEAM) | 21 | 29 | 72% (14d) | Does not open (71%) | 48% | today | 46% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 8 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 21 | 30 | 70% (14d) | Does not open (58%) | 43% | 2d ago | 59% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 9 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 20 | 23 | 87% (14d) | Does not open (85%) | 44% | today | 50% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 10 | [ ] | VRChat (STEAM) | 17 | 21 | 81% (since fix) | Does not open (84%) | 30% | today | 36% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 11 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 39% | 1d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 12 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 51% | 3d ago | 53% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 13 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 12 | 16 | 75% (since fix) | Controller issues (52%) | 49% | today | 49% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 14 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 25% | 3d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 15 | [ ] | Phasmophobia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 34% | 1d ago | 39% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 16 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 41% | today | 26% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 17 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 50% | today | 62% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 18 | [ ] | Hogwarts Legacy (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 47% | 2d ago | 19% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 19 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 36% | 1d ago | 46% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 20 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 43% | 2d ago | 43% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 21 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 44% | 1d ago | 33% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 22 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 9% | 3d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 23 | [ ] | Mafia II (Classic) (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 24% | today | 20% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 24 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (49%) | 59% | today | 53% |  |
| 25 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 33% | 2d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 26 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 48% | 2d ago | 42% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 27 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (71%) | 56% | 6d ago | 40% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 28 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 26% | 4d ago | 12% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 29 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 20% | 8d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 30 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 18% | 9d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 31 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 53% | 4d ago | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 32 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 6% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 33 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 53% | today | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 34 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 51% | 2d ago | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 35 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 14 | 20 | 70% (last 20) | Does not open (88%) | 52% | today | n/a |  |
| 36 | [ ] | Last Epoch (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 55% | 1d ago | 47% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 37 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (88%) | 54% | 8d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 38 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 57% | 1d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 39 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 10% | 5d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 40 | [ ] | Call of Duty: Black Ops II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 46% | 1d ago | 43% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 41 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 23% | 2d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 42 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (71%) | 10% | 11d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 43 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 21% | 2d ago | 25% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 44 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (69%) | 14% | 4d ago | 15% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 42% | 5d ago | 36% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 8% | 3d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 47 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 55% | 4d ago | 71% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 48 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 31d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 49 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 0% | 1d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 50 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 36% | 26d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 51 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 44% | 4d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 52 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 56% | 21d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 53 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 32% | 2d ago | 24% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 54 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (65%) | 17% | 2d ago | 23% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 55 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (57%) | 0% | 48d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 56 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 10% | 15d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 57 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 0% | 11d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 58 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 25% | 5d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 59 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 33% | 13d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 60 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 0% | 6d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 61 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 13% | 27d ago | 14% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 62 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 15% | 2d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 63 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 23% | 5d ago | 12% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 64 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 15% | 13d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 65 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 7% | 4d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 66 | [ ] | Call of Duty® (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 0% | today | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 67 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 41% | 3d ago | 17% (drop) | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 68 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 19% | 7d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 69 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | 4% | 3d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 70 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (68%) | 12% | 4d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 71 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 0% | 30d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 72 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 39% | 2d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 73 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 57% | 17d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 74 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (52%) | 51% | 4d ago | 50% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 75 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (48%) | 51% | 24d ago | 46% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 76 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | 2d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 77 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | 17% | 7d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 78 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 35% | 1d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 79 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (58%) | 50% | today | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 80 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 21% | 6d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 81 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 12% | 9d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 82 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 31% | 7d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 83 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 18d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 84 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 24% | 8d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 85 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (53%) | 57% | 7d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 86 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 42% | 8d ago | 17% (drop) | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 87 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 16% | 5d ago | 36% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 88 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 38% | 1d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 89 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 53% | 2d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 90 | [ ] | FINAL FANTASY VIII (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 56% | today | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 91 | [ ] | Arcade Paradise (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 55% | 1d ago | n/a | [#577](https://github.com/GameNative/gamenative-compat/issues/577) |

## Probably does not work (104)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | BioShock (STEAM) | 47 | 69 | 68% (14d) | Does not open (49%) | 55% | today | 45% |  |
| 2 | [ ] | Terraria (STEAM) | 33 | 63 | 52% (14d) | Does not open (50%) | 59% | today | 69% |  |
| 3 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 4 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 16d ago | n/a |  |
| 5 | [ ] | BeamNG.drive (STEAM) | 13 | 25 | 52% (14d) | Does not open (79%) | 59% | today | 46% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 6 | [ ] | The Sims™ 4 (STEAM) | 30 | 52 | 58% (since fix) | Does not open (83%) | 55% | 1d ago | 65% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 7 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 53% | 2d ago | 50% |  |
| 8 | [ ] | Saints Row 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (97%) | 39% | today | 43% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 9 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 29 | 53 | 55% (since fix) | Does not open (70%) | 51% | 2d ago | 74% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 10 | [ ] | Castlevania Anniversary Collection (EPIC) | 11 | 20 | 55% (last 20) | Does not open (71%) | 57% | 2d ago | 26% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 11 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (97%) | 58% | 1d ago | 36% (drop) | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 12 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (88%) | 56% | today | 85% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 13 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 8d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 14 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 36 | 64% (since fix) | Does not open (71%) | 49% | 1d ago | 73% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 15 | [ ] | Far Cry® 3 (STEAM) | 8 | 14 | 57% (since fix) | Does not open (86%) | 58% | 1d ago | 56% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 16 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 42d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 17 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 57% | 4d ago | n/a |  |
| 18 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 41% | 1d ago | 45% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 19 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 52% | 2d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 20 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | 16d ago | n/a |  |
| 21 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 65d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 22 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | No graphics (45%) | n/a | 24d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 23 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 30% | 3d ago | 38% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 24 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 31d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 25 | [ ] | Max Payne 3 (STEAM) | 11 | 18 | 61% (since fix) | Does not open (87%) | 53% | 5d ago | 42% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 26 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 48% | 1d ago | 42% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 27 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 59% | 3d ago | 62% |  |
| 28 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (63%) | n/a | 3d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 29 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 22d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 30 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 14d ago | n/a |  |
| 31 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 20d ago | n/a |  |
| 32 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 49d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 33 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 18d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 34 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | today | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 35 | [ ] | Slow Roads (STEAM) | 13 | 20 | 65% (last 20) | Does not open (38%) | 30% | 2d ago | n/a |  |
| 36 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 46d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 37 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | n/a | 3d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 38 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 11d ago | n/a |  |
| 39 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 9d ago | n/a |  |
| 40 | [ ] | Fallout (STEAM) | 12 | 20 | 60% (last 20) | Does not open (56%) | 47% | 1d ago | 38% |  |
| 41 | [ ] | Chained Echoes (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 53% | 2d ago | 36% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 42 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 16d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 43 | [ ] | Metro Last Light Redux (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 15% | today | n/a |  |
| 44 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 34d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 45 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 3d ago | n/a |  |
| 46 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 19d ago | n/a |  |
| 47 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 6d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 48 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | today | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 49 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | n/a | 11d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 50 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 6% | 9d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 51 | [ ] | Blood West (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 53% | 2d ago | 43% |  |
| 52 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 54% | 18d ago | n/a |  |
| 53 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 16d ago | n/a |  |
| 54 | [ ] | Poker Night 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | n/a | 3d ago | n/a |  |
| 55 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (59%) | 57% | 2d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 56 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 51% | today | 42% |  |
| 57 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 16d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 58 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 6d ago | n/a |  |
| 59 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | n/a | 1d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 60 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 48% | today | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 61 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 18% | 8d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 62 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 38% | 19d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 63 | [ ] | Super Meat Boy Forever (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 50% | 1d ago | n/a |  |
| 64 | [ ] | Diablo® IV (STEAM) | 10 | 19 | 53% (since fix) | Does not open (58%) | 56% | today | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 65 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 7d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 66 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 20d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 67 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 55d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 68 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | 5d ago | 79% |  |
| 69 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 8d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 70 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 51% | 1d ago | 33% |  |
| 71 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 17d ago | n/a |  |
| 72 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | n/a | 7d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 73 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 37d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 74 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 10d ago | n/a |  |
| 75 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 59% | 4d ago | 64% |  |
| 76 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 40% | 13d ago | n/a |  |
| 77 | [ ] | Overwatch® (STEAM) | 9 | 14 | 64% (since fix) | Does not open (59%) | 55% | 1d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 78 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 46% | 13d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 79 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 20d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 80 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 81 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 5d ago | n/a |  |
| 82 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 9d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 83 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 84 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 30% | 7d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 85 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 8d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 86 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 50% | 3d ago | n/a |  |
| 87 | [ ] | SimCity 4 Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | 4d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 88 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 59% | 3d ago | 50% |  |
| 89 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 45% | 6d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 90 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 91 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 56% | 8d ago | n/a |  |
| 92 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 47% | today | n/a |  |
| 93 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 59% | 3d ago | 64% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 94 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 37% | 1d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 95 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 8d ago | n/a |  |
| 96 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 53% | 1d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 97 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 21d ago | n/a |  |
| 98 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 13d ago | n/a |  |
| 99 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 9d ago | n/a |  |
| 100 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 10d ago | n/a |  |
| 101 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 11d ago | n/a |  |
| 102 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 54% | 10d ago | n/a |  |
| 103 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | 55% | 3d ago | n/a |  |
| 104 | [ ] | Sort Them Ducks (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (70%) | n/a | 1d ago | n/a |  |

## Fix shipped, waiting for ratings (14)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 1d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Trackmania (STEAM) | n/a | 9 | 1 | 2d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 4 | 4 | 2d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 10d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 6 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 1d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 7 | South Park The Fractured But Whole (STEAM) | n/a | 8 | 8 | 1d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 8 | Rayman Legends (STEAM) | n/a | 9 | 9 | 2d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 7d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 28d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 11 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 13d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 12 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | 5d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 5 | 2 | today | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 5d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (248)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 64 | 92 | 70% (14d) | Does not open (59%) | 95% | today | 94% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 162 | 219 | 74% (since fix) | Does not open (86%) | 87% | today | 88% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 47 | 66 | 71% (14d) | Does not open (56%) | 85% | today | 79% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 42 | 76 | 55% (since fix) | Does not open (44%) | 82% | today | 70% |  |
| 5 | [ ] | MONSTER HUNTER RISE (STEAM) | 41 | 80 | 51% (14d) | Does not open (81%) | 68% | today | 81% |  |
| 6 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 36 | 54 | 67% (14d) | Does not open (48%) | 75% | today | 84% |  |
| 7 | [ ] | Baldur's Gate 3 (STEAM) | 33 | 57 | 58% (14d) | Does not open (71%) | 82% | today | 85% |  |
| 8 | [ ] | Valheim (STEAM) | 88 | 156 | 56% (since fix) | Does not open (50%) | 78% | today | 72% |  |
| 9 | [ ] | Assassin's Creed (STEAM) | 26 | 40 | 65% (14d) | Controller issues (66%) | 82% | today | 86% |  |
| 10 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 25 | 26 | 96% (14d) | Does not open (76%) | 96% | today | 93% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 11 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 23 | 23 | 100% (14d) | Does not open (50%) | 89% | 1d ago | 92% |  |
| 12 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 23 | 33 | 70% (14d) | Does not open (72%) | 71% | 1d ago | 77% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 13 | [ ] | Resident Evil 2 (STEAM) | 22 | 44 | 50% (14d) | Does not open (62%) | 82% | today | 76% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 22 | 23 | 96% (14d) | Does not open (90%) | 81% | today | 89% |  |
| 15 | [ ] | Grand Theft Auto V (EPIC) | 22 | 28 | 79% (14d) | Does not open (89%) | 83% | 1d ago | 83% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 16 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 21 | 34 | 62% (14d) | Does not open (78%) | 88% | today | 85% |  |
| 17 | [ ] | Devil May Cry 5 (STEAM) | 19 | 32 | 59% (14d) | Does not open (85%) | 65% | today | 61% |  |
| 18 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 8 | 11 | 73% (since fix) | Does not open (71%) | 62% | today | 51% |  |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 71 | 115 | 62% (since fix) | Does not open (69%) | 66% | today | 72% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (62%) | 83% | today | 77% |  |
| 21 | [ ] | Call of Duty: Black Ops III (STEAM) | 17 | 33 | 52% (14d) | Does not open (77%) | 79% | today | 74% |  |
| 22 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 17 | 31 | 55% (14d) | Does not open (46%) | 83% | today | 77% |  |
| 23 | [ ] | Lethal Company (STEAM) | 17 | 24 | 71% (14d) | Does not open (63%) | 82% | 2d ago | 71% |  |
| 24 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (14d) | Does not open (94%) | 64% | 1d ago | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 25 | [ ] | Dead Island Definitive Edition (STEAM) | 15 | 21 | 71% (14d) | Does not open (59%) | 88% | today | 91% |  |
| 26 | [ ] | Bread and Fred (EPIC) | 15 | 25 | 60% (14d) | Does not open (58%) | 61% | 2d ago | 33% (drop) |  |
| 27 | [ ] | Fallout: New Vegas Ultimate Edition (GOG) | 14 | 28 | 50% (14d) | Does not open (59%) | 81% | today | 83% |  |
| 28 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 14 | 21 | 67% (14d) | Does not open (41%) | 75% | today | 80% |  |
| 29 | [ ] | 7 Days to Die (STEAM) | 16 | 20 | 80% (last 20) | Does not open (66%) | 88% | today | 90% |  |
| 30 | [ ] | Assetto Corsa (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (44%) | 83% | today | 84% |  |
| 31 | [ ] | Rocket League (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 81% | 2d ago | 70% |  |
| 32 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 24 | 54% (14d) | Does not open (77%) | 70% | today | 57% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 33 | [ ] | Resident Evil 3 (STEAM) | 12 | 22 | 55% (14d) | Does not open (77%) | 86% | 2d ago | 86% |  |
| 34 | [ ] | ASTRONEER (STEAM) | 12 | 22 | 55% (14d) | Does not open (59%) | 80% | 1d ago | 72% |  |
| 35 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (35%) | 86% | 4d ago | 90% |  |
| 36 | [ ] | Garry's Mod (STEAM) | 34 | 57 | 60% (since fix) | Does not open (83%) | 61% | today | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 37 | [ ] | One More Lawn (STEAM) | 18 | 20 | 90% (last 20) | Does not open (59%) | 62% | today | n/a |  |
| 38 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (61%) | 90% | today | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 39 | [ ] | DREDGE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (83%) | 65% | today | 45% (drop) | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 40 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 31 | 57 | 54% (since fix) | Does not open (71%) | 89% | today | 93% |  |
| 41 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 76% | today | 70% |  |
| 42 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 12 | 20 | 60% (last 20) | Does not open (72%) | 63% | today | 50% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 43 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 85% | 1d ago | 45% (drop) |  |
| 44 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 90% | 2d ago | 100% |  |
| 45 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 95% | today | 100% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 46 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 71% | today | 72% |  |
| 47 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 75% | 2d ago | 78% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 48 | [ ] | Hello Kitty Island Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 67% | today | 43% (drop) |  |
| 49 | [ ] | Dead Space (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 69% | 1d ago | 66% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 50 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 87% | today | 87% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 51 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 85% | 5d ago | 69% |  |
| 52 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 91% | 1d ago | n/a |  |
| 53 | [ ] | SurrounDead (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (72%) | 78% | today | 83% |  |
| 54 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 85% | 2d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 55 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 80% | 1d ago | 85% |  |
| 56 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 67% | 1d ago | 60% |  |
| 57 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (43%) | 78% | 3d ago | 67% |  |
| 58 | [ ] | Until Then (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 74% | 3d ago | 88% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 59 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 76% | 2d ago | 81% |  |
| 60 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (93%) | 90% | 1d ago | 75% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 61 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 17d ago | n/a |  |
| 62 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (70%) | 62% | 6d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 63 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (59%) | 62% | 4d ago | 40% (drop) | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 64 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 75% | 5d ago | 80% |  |
| 65 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 62% | 3d ago | 60% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 66 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (46%) | 77% | 1d ago | 47% (drop) |  |
| 67 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 87% | 1d ago | n/a |  |
| 68 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 89% | today | 84% |  |
| 69 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 12 | 20 | 60% (last 20) | Does not open (97%) | 78% | today | 79% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 70 | [ ] | Tales of ARISE (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (62%) | 90% | today | 94% |  |
| 71 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 61% | 2d ago | 44% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 72 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 98% | today | 94% |  |
| 73 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 78% | 4d ago | n/a |  |
| 74 | [ ] | Crypt of the NecroDancer (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 84% | today | 81% |  |
| 75 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (63%) | 88% | 1d ago | 89% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 76 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 12 | 20 | 60% (last 20) | Does not open (50%) | 79% | today | 58% (drop) |  |
| 77 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 75% | 12d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 78 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 79% | today | 70% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 79 | [ ] | FINAL FANTASY (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 83% | 1d ago | 87% |  |
| 80 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 29 | 52% (since fix) | Controller issues (74%) | 89% | 1d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 81 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | today | 30% (drop) |  |
| 82 | [ ] | Fate/stay night REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 100% | 2d ago | 94% |  |
| 83 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 91% | 3d ago | 91% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 84 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 82% | 3d ago | n/a |  |
| 85 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 84% | 4d ago | 90% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 86 | [ ] | Disgaea 5 Complete (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 83% | 1d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 87 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 72% | 1d ago | 77% |  |
| 88 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 68% | 2d ago | 17% (drop) |  |
| 89 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (52%) | 75% | 2d ago | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 90 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (65%) | 91% | today | 94% |  |
| 91 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 83% | 2d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 92 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 69% | 7d ago | 69% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 93 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 78% | 4d ago | n/a |  |
| 94 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 62% | 16d ago | 40% (drop) | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 95 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 71% | 1d ago | 40% (drop) |  |
| 96 | [ ] | Cyberpunk 2077 (GOG) | 10 | 20 | 50% (last 20) | Does not open (64%) | 67% | today | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 97 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 87% | 1d ago | 100% |  |
| 98 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 71% | 9d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 99 | [ ] | Gambonanza (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 96% | 1d ago | n/a |  |
| 100 | [ ] | Darksiders Warmastered Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 93% | today | 100% |  |
| 101 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 84% | 4d ago | 88% |  |
| 102 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 93% | 2d ago | n/a |  |
| 103 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (61%) | 84% | today | 61% |  |
| 104 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 85% | 6d ago | 89% |  |
| 105 | [ ] | Disco Elysium - The Final Cut (EPIC) | 10 | 20 | 50% (last 20) | Does not open (76%) | 79% | 1d ago | 83% |  |
| 106 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (40%) | 84% | today | 72% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 107 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 72% | 2d ago | 78% |  |
| 108 | [ ] | Sable (EPIC) | 14 | 20 | 70% (last 20) | No graphics (45%) | 88% | 3d ago | 100% |  |
| 109 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 9d ago | n/a |  |
| 110 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 76% | 3d ago | 69% |  |
| 111 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 71% | 7d ago | 50% (drop) |  |
| 112 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (62%) | 74% | 1d ago | 85% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 113 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 61% | 7d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 114 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 67% | 8d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 115 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 78% | 3d ago | 86% |  |
| 116 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 60% | today | 85% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 117 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 74% | 1d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 118 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 66% | today | 62% |  |
| 119 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 71% | 2d ago | 60% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 120 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 64% | 4d ago | 40% (drop) | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 121 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 91% | 2d ago | n/a |  |
| 122 | [ ] | Delver (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 87% | today | n/a |  |
| 123 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 91% | 3d ago | 89% |  |
| 124 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 78% | today | 58% (drop) |  |
| 125 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 78% | 11d ago | 77% |  |
| 126 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 83% | today | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 127 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | 6d ago | 100% |  |
| 128 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 77% | 4d ago | 79% |  |
| 129 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 2d ago | n/a |  |
| 130 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 62% | 13d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 131 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 88% | today | 88% |  |
| 132 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 75% | 1d ago | 92% |  |
| 133 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 82% | 5d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 134 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 70% | 5d ago | 89% |  |
| 135 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 88% | 1d ago | 91% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 136 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 87% | 11d ago | n/a |  |
| 137 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 65% | 3d ago | n/a |  |
| 138 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 66% | today | 82% |  |
| 139 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 80% | 5d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 140 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | 82% | 2d ago | n/a |  |
| 141 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (53%) | 100% | 5d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 142 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 68% | 31d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 143 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 67% | 5d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 144 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 76% | today | n/a |  |
| 145 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 61% | 2d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 146 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 75% | 9d ago | n/a |  |
| 147 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 81% | 10d ago | n/a |  |
| 148 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 82% | 8d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 149 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 76% | 1d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 150 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 92% | 3d ago | 90% |  |
| 151 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 96% | 8d ago | n/a |  |
| 152 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (50%) | 62% | today | n/a |  |
| 153 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 73% | 2d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 154 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (48%) | 78% | 2d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 155 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 88% | 14d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 156 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 86% | 2d ago | n/a |  |
| 157 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 61% | 3d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 158 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 90% | 7d ago | 92% |  |
| 159 | [ ] | Ratatan (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 89% | 1d ago | 92% |  |
| 160 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (75%) | 71% | 4d ago | n/a |  |
| 161 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 70% | 6d ago | 73% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 162 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 79% | 2d ago | 76% |  |
| 163 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | today | 94% |  |
| 164 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 84% | 5d ago | 92% |  |
| 165 | [ ] | Trailmakers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (43%) | 93% | today | 90% |  |
| 166 | [ ] | Tearscape (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (71%) | 92% | 2d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 167 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 86% | 2d ago | 83% |  |
| 168 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 93% | 3d ago | n/a |  |
| 169 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 20 | 70% (last 20) | Does not open (50%) | 81% | today | 79% |  |
| 170 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 21d ago | n/a |  |
| 171 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 76% | 2d ago | n/a |  |
| 172 | [ ] | Tabletop Simulator (STEAM) | 13 | 20 | 65% (last 20) | Does not open (36%) | 74% | today | n/a |  |
| 173 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 72% | 1d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 174 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 60% | 13d ago | n/a |  |
| 175 | [ ] | Limbus Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 79% | today | 68% |  |
| 176 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 70% | today | 50% (drop) |  |
| 177 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 92% | today | 100% |  |
| 178 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 94% | 9d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 179 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 70% | today | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 180 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 80% | 1d ago | n/a |  |
| 181 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 76% | 2d ago | 72% |  |
| 182 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 71% | 3d ago | n/a |  |
| 183 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 74% | 6d ago | 75% |  |
| 184 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 94% | 6d ago | 95% |  |
| 185 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (69%) | 93% | 2d ago | n/a | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 186 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 80% | today | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 187 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 60% | 2d ago | 50% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 188 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 75% | today | 73% |  |
| 189 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 63% | 7d ago | 58% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 190 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 62% | 8d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 191 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (70%) | 92% | 2d ago | 92% |  |
| 192 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 87% | 2d ago | 91% |  |
| 193 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 61% | today | 73% |  |
| 194 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (80%) | 64% | 7d ago | 75% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 195 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (54%) | 100% | 2d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 196 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 80% | 8d ago | 70% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 197 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 94% | 5d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 198 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 69% | 6d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 199 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 67% | today | 56% |  |
| 200 | [ ] | Ultimate Custom Night (STEAM) | 11 | 20 | 55% (last 20) | No graphics (57%) | 63% | today | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 201 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 73% | 5d ago | n/a |  |
| 202 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 75% | 1d ago | n/a |  |
| 203 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (67%) | 72% | 3d ago | 64% |  |
| 204 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 95% | 1d ago | 90% |  |
| 205 | [ ] | Rustler - Grand Theft Horse (EPIC) | 14 | 20 | 70% (last 20) | Does not open (58%) | 63% | 1d ago | n/a |  |
| 206 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 68% | 7d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 207 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 74% | 11d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 208 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 70% | 1d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 209 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 67% | 1d ago | n/a |  |
| 210 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 67% | 1d ago | n/a |  |
| 211 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 93% | 3d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 212 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 86% | 6d ago | n/a |  |
| 213 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 64% | 1d ago | n/a |  |
| 214 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 86% | 3d ago | 84% |  |
| 215 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 100% | 19d ago | n/a |  |
| 216 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (40%) | 71% | 2d ago | 45% (drop) |  |
| 217 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 64% | 2d ago | 47% |  |
| 218 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 91% | 7d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 219 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 88% | today | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 220 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 92% | 9d ago | n/a |  |
| 221 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 77% | 3d ago | 93% |  |
| 222 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 71% | 3d ago | n/a |  |
| 223 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 85% | 6d ago | n/a |  |
| 224 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 12 | 20 | 60% (last 20) | Does not open (57%) | 85% | today | n/a |  |
| 225 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (86%) | 75% | 5d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 226 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 81% | 5d ago | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 227 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 62% | 8d ago | n/a |  |
| 228 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 72% | 1d ago | n/a |  |
| 229 | [ ] | CrossCode (GOG) | 11 | 20 | 55% (last 20) | Does not open (84%) | 80% | today | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 230 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 64% | 8d ago | n/a |  |
| 231 | [ ] | Ace Attorney Investigations Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 89% | today | 85% |  |
| 232 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (77%) | 93% | 8d ago | n/a |  |
| 233 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 79% | 6d ago | n/a |  |
| 234 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 68% | today | 75% |  |
| 235 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | 6d ago | n/a |  |
| 236 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 93% | 19d ago | n/a |  |
| 237 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 62% | 15d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 238 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 92% | 1d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 239 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 8d ago | n/a |  |
| 240 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (44%) | 73% | today | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 241 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 75% | 7d ago | n/a |  |
| 242 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 79% | 15d ago | n/a |  |
| 243 | [ ] | Football Manager 26 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 78% | today | n/a |  |
| 244 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 60% | 25d ago | n/a |  |
| 245 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 90% | 5d ago | 88% |  |
| 246 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 88% | today | 100% |  |
| 247 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 65% | today | 55% |  |
| 248 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 74% | 7d ago | n/a |  |

## Recently recovered (170)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 892 | 2026-12-04 | 1154 | 74% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | MONSTER HUNTER RISE (STEAM) | 237 | 2026-11-17 | 511 | 68% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 181 | 2026-12-10 | 261 | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Welcome to Elderfield (STEAM) | 162 | 2026-12-08 | 220 | 50% |  |
| 5 | [x] | Buckshot Roulette (STEAM) | 161 | 2026-12-04 | 377 | 76% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 6 | [x] | DREDGE (EPIC) | 160 | 2026-12-06 | 203 | 65% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] | Metro 2033 Redux (STEAM) | 135 | 2026-12-09 | 256 | 59% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [x] | Garry's Mod (STEAM) | 134 | 2026-12-14 | 199 | 61% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Hogwarts Legacy (STEAM) | 116 | 2026-12-03 | 175 | 49% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 10 | [x] | Euro Truck Simulator 2 (STEAM) | 95 | 2026-11-23 | 177 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 11 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 95 | 2026-11-29 | 173 | 76% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 12 | [x] | OMORI (STEAM) | 88 | 2026-12-07 | 126 | 42% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 13 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 146 | 86% |  |
| 14 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 81 | 2026-12-09 | 115 | 62% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [x] | Pathogenic (STEAM) | 77 | 2026-12-07 | 193 | 69% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 16 | [x] | BioShock Remastered (EPIC) | 74 | 2026-12-14 | 118 | 62% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 17 | [x] | Horizon Chase Turbo (EPIC) | 70 | 2026-12-03 | 199 | 68% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 18 | [x] | Counter-Strike (STEAM) | 70 | 2026-12-13 | 146 | 44% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 19 | [x] | ROB RUN (STEAM) | 70 | 2026-11-17 | 106 | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 20 | [x] | Bully: Scholarship Edition (STEAM) | 67 | 2026-12-11 | 194 | 45% |  |
| 21 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 67 | 2026-11-23 | 88 | 79% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 22 | [x] | Transistor (STEAM) | 60 | 2026-12-03 | 70 | 45% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 23 | [x] | POSTAL 2 (STEAM) | 55 | 2026-12-13 | 105 | 56% |  |
| 24 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 65 | 75% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 25 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 59 | 71% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 26 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 53 | 2026-12-06 | 122 | 78% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 27 | [x] | Bloodstained: Ritual of the Night (EPIC) | 52 | 2026-12-08 | 102 | 63% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 28 | [x] | Fallout: New Vegas PCR (STEAM) | 52 | 2026-11-20 | 84 | 74% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 29 | [x] | GRID (STEAM) | 51 | 2026-11-21 | 74 | 38% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 30 | [x] | Hi-Fi RUSH (STEAM) | 50 | 2026-12-12 | 87 | 60% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 31 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-16 | 84 | 61% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 32 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 48 | 2026-12-08 | 78 | 74% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 33 | [x] | FINAL FANTASY XIII (STEAM) | 47 | 2026-11-22 | 370 | 77% |  |
| 34 | [x] | Absolute Drift (EPIC) | 47 | 2026-12-05 | 187 | 86% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 35 | [x] | Until Then (STEAM) | 47 | 2026-12-10 | 75 | 74% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 36 | [x] | Sifu (EPIC) | 44 | 2026-12-11 | 97 | 66% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 37 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 44 | 2026-11-25 | 58 | 78% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 38 | [x] | Necesse (STEAM) | 44 | 2026-11-22 | 53 | 72% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 39 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 78 | 66% |  |
| 40 | [x] | Watch_Dogs (STEAM) | 42 | 2026-12-13 | 65 | 54% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 41 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 41 | 2026-11-29 | 60 | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 42 | [x] | Watch_Dogs 2 (STEAM) | 40 | 2026-11-30 | 53 | 79% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 43 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 38 | 2026-12-03 | 73 | 90% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 44 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 68 | 78% |  |
| 45 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 54 | 69% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 46 | [x] | DOOM 64 (EPIC) | 34 | 2026-12-06 | 100 | 60% |  |
| 47 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 77 | 76% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 48 | [x] | Sonic Generations (STEAM) | 32 | 2026-12-03 | 41 | 70% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 49 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 76% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 50 | [x] | Yume Nikki (STEAM) | 31 | 2026-11-20 | 54 | 59% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 51 | [x] | Borderlands GOTY (STEAM) | 31 | 2026-12-07 | 42 | 69% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 52 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 120 | 56% |  |
| 53 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 39 | 82% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 54 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 52 | 88% |  |
| 55 | [x] | River City Girls (EPIC) | 28 | 2026-12-08 | 51 | 71% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 56 | [x] | METAL SLUG 3 (STEAM) | 28 | 2026-11-24 | 41 | 78% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 57 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 33 | 64% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 58 | [x] | Mortal Kombat Komplete Edition (STEAM) | 27 | 2026-12-16 | 73 | 60% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 59 | [x] | Cat Quest (EPIC) | 27 | 2026-12-16 | 65 | 44% |  |
| 60 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 26 | 2026-11-17 | 45 | 71% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 61 | [x] | A Plague Tale: Innocence (STEAM) | 26 | 2026-12-05 | 30 | 74% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 62 | [x] | Supermarket Together (STEAM) | 25 | 2026-11-18 | 32 | 83% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 63 | [x] | Alien: Isolation (EPIC) | 24 | 2026-12-06 | 58 | 87% |  |
| 64 | [x] | Deliver At All Costs (EPIC) | 24 | 2026-12-16 | 43 | 61% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 65 | [x] | Breathedge (STEAM) | 24 | 2026-11-23 | 43 | 88% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 66 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 37 | 66% |  |
| 67 | [x] | One More Lawn (STEAM) | 23 | 2026-12-14 | 32 | 62% |  |
| 68 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 23 | 2026-11-19 | 25 | 68% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 69 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 71 | 93% |  |
| 70 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 22 | 2026-12-11 | 53 | 52% |  |
| 71 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 40 | 73% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 72 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 69% |  |
| 73 | [x] | Romestead (STEAM) | 22 | 2026-12-08 | 33 | 62% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 74 | [x] | Opus Magnum (STEAM) | 22 | 2026-12-05 | 32 | 93% |  |
| 75 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 67% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 76 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 31 | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 77 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 83% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 78 | [x] | Elite Dangerous (STEAM) | 22 | 2026-12-14 | 23 | 62% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 79 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 21 | 2026-12-16 | 54 | 62% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 80 | [x] | Flotsam (EPIC) | 21 | 2026-11-20 | 46 | 52% |  |
| 81 | [x] | Metro 2033 (STEAM) | 21 | 2026-11-29 | 38 | 68% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 82 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-09 | 35 | 63% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 83 | [x] | CrossCode (GOG) | 21 | 2026-12-16 | 30 | 80% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 84 | [x] | STAR WARS™ Republic Commando (STEAM) | 21 | 2026-12-16 | 23 | 80% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 85 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 75% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 86 | [x] | MudRunner (EPIC) | 20 | 2026-12-11 | 40 | 68% |  |
| 87 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 91% |  |
| 88 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 89 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 90 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 32 | 63% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 91 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 19 | 2026-12-11 | 31 | 61% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 92 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 54 | 87% |  |
| 93 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 70% |  |
| 94 | [x] | Sol Cesto (STEAM) | 18 | 2026-12-08 | 31 | 64% |  |
| 95 | [x] | Lucid Blocks (STEAM) | 18 | 2026-12-16 | 29 | 64% |  |
| 96 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 53% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 97 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 21 | 61% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 98 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 17 | 2026-12-05 | 52 | 74% |  |
| 99 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 38 | 64% |  |
| 100 | [x] | No More Heroes (STEAM) | 17 | 2026-12-07 | 30 | 73% |  |
| 101 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 29 | 86% |  |
| 102 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 103 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 34 | 53% |  |
| 104 | [x] | Look Outside (GOG) | 16 | 2026-11-29 | 25 | 67% |  |
| 105 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 106 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 107 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 93% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 108 | [x] | Delver (STEAM) | 15 | 2026-12-05 | 28 | 87% |  |
| 109 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 24 | 81% |  |
| 110 | [x] | Rustler - Grand Theft Horse (EPIC) | 15 | 2026-12-04 | 22 | 63% |  |
| 111 | [x] | [REDACTED] (EPIC) | 15 | 2026-12-14 | 22 | 71% |  |
| 112 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 113 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 114 | [x] | Gothic II: Gold Classic (STEAM) | 15 | 2026-12-16 | 22 | 60% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 115 | [x] | LET IT DIE (STEAM) | 15 | 2026-12-16 | 21 | 70% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 116 | [x] | Maneater (STEAM) | 15 | 2026-11-29 | 21 | 68% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 117 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 74% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 118 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 119 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 47 | 69% |  |
| 120 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 34 | 31% |  |
| 121 | [x] | Assassin's Creed Odyssey (STEAM) | 14 | 2026-12-13 | 33 | 27% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 122 | [x] | DAEMON X MACHINA (EPIC) | 14 | 2026-12-05 | 30 | 63% |  |
| 123 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 124 | [x] | Mortal Shell (EPIC) | 14 | 2026-12-12 | 24 | 65% |  |
| 125 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 126 | [x] | State of Decay 2 (STEAM) | 14 | 2026-12-14 | 23 | 62% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 127 | [x] | Hotline Miami (GOG) | 14 | 2026-11-18 | 22 | 75% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 128 | [x] | Dark Sector (STEAM) | 14 | 2026-12-04 | 21 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 129 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 130 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 20 | 68% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 131 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 132 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 34 | 77% |  |
| 133 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 87% |  |
| 134 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 13 | 2026-12-09 | 26 | 55% |  |
| 135 | [x] | Katana ZERO (GOG) | 13 | 2026-12-14 | 23 | 60% |  |
| 136 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 137 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 22 | 100% |  |
| 138 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 139 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 140 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 71% |  |
| 141 | [x] | This War of Mine (STEAM) | 12 | 2026-11-17 | 28 | 79% |  |
| 142 | [x] | Mini Metro (STEAM) | 12 | 2026-11-16 | 27 | 81% |  |
| 143 | [x] | Drop Duchy (EPIC) | 12 | 2026-12-11 | 21 | 60% |  |
| 144 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 145 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 20 | 62% |  |
| 146 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 147 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 72% |  |
| 148 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 149 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 25 | 100% |  |
| 150 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 55% |  |
| 151 | [x] | Strider (STEAM) | 11 | 2026-11-20 | 25 | 79% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 152 | [x] | Football Manager 2024 (EPIC) | 11 | 2026-12-10 | 24 | 33% |  |
| 153 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 24 | 61% |  |
| 154 | [x] | Hitman: Absolution (GOG) | 11 | 2026-12-14 | 23 | 82% |  |
| 155 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 22 | 75% |  |
| 156 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 157 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 158 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 75% |  |
| 159 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 35 | 77% |  |
| 160 | [x] | Rollout Inline (STEAM) | 10 | 2026-12-13 | 26 | 60% |  |
| 161 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 56% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 162 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | 90% |  |
| 163 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 21 | 24% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 164 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 165 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 166 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 167 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 168 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 9 | 2026-11-16 | 20 | 87% |  |
| 169 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 53% |  |
| 170 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
