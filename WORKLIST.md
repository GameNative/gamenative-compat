# GameNative compatibility worklist

Generated: `2026-12-17T04:15:11.902Z` · Ratings since: `2026-09-18T04:15:11.902Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 92 |
| Probably does not work | 95 |
| Fix shipped, waiting for ratings | 13 |
| First launch fails | 249 |
| Mixed | 401 |
| Works | 996 |
| Total | 1846 |

## Does not work (92)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 361 | 475 | 76% (since fix) | Does not open (89%) | 58% | today | 62% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 59 | 80 | 74% (14d) | Does not open (54%) | 50% | today | 42% |  |
| 3 | [ ] | RimWorld (STEAM) | 42 | 42 | 100% (14d) | Does not open (67%) | 43% | today | 22% (drop) | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | ELDEN RING (STEAM) | 44 | 47 | 94% (since fix) | Does not open (87%) | 53% | 2d ago | 53% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 5 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (81%) | 52% | 1d ago | 53% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 6 | [ ] | Silver Palace (EPIC) | 26 | 27 | 96% (14d) | Does not open (96%) | 18% | today | 15% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 7 | [ ] | Path of Exile 2 (STEAM) | 23 | 29 | 79% (14d) | Does not open (71%) | 51% | today | 50% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 98 | 114 | 86% (since fix) | Does not open (70%) | 31% | 1d ago | 36% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 20 | 24 | 83% (14d) | Does not open (84%) | 49% | today | 50% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 10 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 19 | 26 | 73% (14d) | Does not open (58%) | 46% | 1d ago | 60% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 11 | [ ] | VRChat (STEAM) | 19 | 23 | 83% (since fix) | Does not open (84%) | 30% | today | 35% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 12 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 51% | today | 58% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 13 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 35% | 3d ago | 30% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 14 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 33% | today | 36% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 15 | [ ] | Hogwarts Legacy (EPIC) | 15 | 20 | 75% (last 20) | Does not open (84%) | 46% | today | 21% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 16 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 41% | 1d ago | 34% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 17 | [ ] | Saints Row 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 40% | today | 44% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 18 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 18% | today | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 19 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 12 | 16 | 75% (since fix) | Controller issues (52%) | 51% | 2d ago | 54% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 20 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 41% | today | 33% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 21 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 55% | today | 65% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 22 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 36% | 3d ago | 41% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 23 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 44% | 3d ago | 36% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 24 | [ ] | Last Epoch (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 59% | today | 57% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 25 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 5% | 5d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 26 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 6% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 27 | [ ] | Scott Pilgrim vs The World (STEAM) | 11 | 14 | 79% (since fix) | Does not open (71%) | 50% | today | 45% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 28 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 38% | 4d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 29 | [ ] | Mafia II (Classic) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (77%) | 22% | 1d ago | 15% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 30 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 57% | 1d ago | 64% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 31 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (68%) | 54% | 4d ago | 56% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 32 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 18% | 11d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 33 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 31% | 6d ago | 21% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 34 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 12% | 10d ago | 10% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 35 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 52% | 4d ago | 63% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 36 | [ ] | The Witcher: Enhanced Edition (GOG) | 18 | 20 | 90% (last 20) | Does not open (67%) | 12% | today | 17% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 37 | [ ] | Call of Duty: Black Ops II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 43% | today | 41% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 38 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 58% | 3d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 39 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 23% | 4d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 40 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 10% | 7d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 41 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 7% | today | 8% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 42 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (83%) | 0% | 13d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 43 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 22% | 4d ago | 30% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 44 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (69%) | 12% | 6d ago | 12% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 45 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 58% | 6d ago | 71% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 46 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 0% | 33d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 47 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 44% | 7d ago | 36% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 48 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 0% | 3d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 49 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 45% | 28d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 50 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 48% | 6d ago | 40% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 51 | [ ] | Fallout (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 49% | today | 43% |  |
| 52 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 33% | 1d ago | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 53 | [ ] | [REDACTED] (EPIC) | 14 | 20 | 70% (last 20) | Does not open (62%) | 58% | today | 31% (drop) |  |
| 54 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | 25% | 1d ago | 22% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 55 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (57%) | 0% | 50d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 56 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (80%) | 7% | 1d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 57 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 31% | 7d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 58 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 15% | today | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 59 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 11% | 17d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 60 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 35% | 1d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 61 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 57% | 15d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 62 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 14% | 29d ago | 14% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 63 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 12% | 4d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 64 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 7% | today | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 65 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 41% | 5d ago | 21% (drop) | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 66 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (93%) | 20% | 7d ago | 12% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 67 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 5% | 5d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 68 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 18% | 5d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 69 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 8% | 15d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 70 | [ ] | Call of Duty® (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 0% | 2d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 71 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (77%) | 23% | 9d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 72 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (67%) | 12% | 6d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 73 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 43% | 4d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 74 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 57% | 19d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 75 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (51%) | 54% | 1d ago | 47% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 76 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 0% | 32d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 77 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 53% | 26d ago | 47% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 78 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (58%) | 50% | 2d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 79 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | 4d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 80 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 11% | 11d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 81 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 10% | 1d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 82 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 20d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 83 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 35% | 3d ago | 42% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 84 | [ ] | DNF Duel (EPIC) | 15 | 20 | 75% (last 20) | Does not open (67%) | 41% | 1d ago | 17% (drop) | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 85 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 28% | 10d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 86 | [ ] | Mafia: Definitive Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 54% | today | 65% |  |
| 87 | [ ] | Resident Evil (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 32% | today | 10% (drop) | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 88 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 15% | 7d ago | 28% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 89 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 54% | 4d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 90 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 41% | 3d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 91 | [ ] | Arcade Paradise (EPIC) | 15 | 20 | 75% (last 20) | Does not open (83%) | 43% | 1d ago | n/a | [#577](https://github.com/GameNative/gamenative-compat/issues/577) |
| 92 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 54% | 4d ago | 50% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (95)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 8d ago | n/a |  |
| 2 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 17 | 25 | 68% (14d) | Does not open (79%) | 51% | today | 64% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 3 | [ ] | The Sims™ 4 (STEAM) | 48 | 70 | 69% (since fix) | Does not open (86%) | 56% | today | 69% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 4 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 9 | 13 | 69% (since fix) | Does not open (72%) | 58% | today | 51% |  |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 18d ago | n/a |  |
| 6 | [ ] | BeamNG.drive (STEAM) | 13 | 23 | 57% (14d) | Does not open (79%) | 58% | 1d ago | 50% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 7 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | n/a | today | n/a |  |
| 8 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 55 | 55% (since fix) | Does not open (69%) | 53% | today | 69% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 9 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 53% | 4d ago | 54% |  |
| 10 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 50% | 1d ago | 35% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 11 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 43% | 1d ago | 41% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 12 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (88%) | 58% | 2d ago | 80% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 13 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (58%) | 51% | 6d ago | 36% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 14 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 10d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 15 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 37 | 65% (since fix) | Does not open (73%) | 48% | 1d ago | 73% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 16 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 58% | 4d ago | 45% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 17 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 44d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 18 | [ ] | Far Cry® 3 (STEAM) | 8 | 15 | 53% (since fix) | Does not open (85%) | 58% | 1d ago | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 19 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 59% | 2d ago | 28% (drop) |  |
| 20 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 54% | 4d ago | 58% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 21 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 47% | today | 22% (drop) |  |
| 22 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | 1d ago | n/a |  |
| 23 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (96%) | n/a | today | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 24 | [ ] | Max Payne 3 (STEAM) | 12 | 19 | 63% (since fix) | Does not open (87%) | 54% | 1d ago | 38% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 25 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 26d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 26 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 33d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 27 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (64%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 28 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 1d ago | n/a |  |
| 29 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 50% | 1d ago | 42% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 30 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 59% | 5d ago | 57% |  |
| 31 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 24d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 32 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 16d ago | n/a |  |
| 33 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | n/a | 11d ago | n/a |  |
| 34 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 51d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 35 | [ ] | Sonic Adventure™ 2  (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 31% | today | 37% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 36 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 2d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 37 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 20d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 38 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | today | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 39 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 48d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 40 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 13d ago | n/a |  |
| 41 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (64%) | 55% | today | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 42 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 4d ago | n/a |  |
| 43 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 18d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 44 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | n/a | 13d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 45 | [ ] | Metro Last Light Redux (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 27% | 1d ago | 38% |  |
| 46 | [ ] | Super Meat Boy Forever (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 55% | 1d ago | 36% |  |
| 47 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 36d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 48 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (100%) | n/a | 5d ago | n/a |  |
| 49 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | n/a | 9d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 50 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 21d ago | n/a |  |
| 51 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 8d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 52 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 2d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 53 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 9% | 11d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 54 | [ ] | Blood West (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 57% | 4d ago | 47% |  |
| 55 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 18d ago | n/a |  |
| 56 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 15d ago | n/a |  |
| 57 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 50% | 1d ago | 41% |  |
| 58 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 18d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 59 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 8d ago | n/a |  |
| 60 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 51% | 2d ago | 82% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 61 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 10d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 62 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 40% | 21d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 63 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 47% | today | 36% |  |
| 64 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | n/a | 9d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 65 | [ ] | Tyr (STEAM) | 14 | 20 | 70% (last 20) | Directx error (36%) | n/a | today | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 66 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 58% | 10d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 67 | [ ] | Counter-Strike: Condition Zero (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 52% | today | 50% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 68 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 57d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 69 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 14 | 20 | 70% (last 20) | Does not open (84%) | n/a | today | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 70 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 29% | today | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 71 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 10d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 72 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 12d ago | n/a |  |
| 73 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 38% | 15d ago | n/a |  |
| 74 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 19d ago | n/a |  |
| 75 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 9d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 76 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 7d ago | n/a |  |
| 77 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 78 | [ ] | Overwatch® (STEAM) | 9 | 14 | 64% (since fix) | Does not open (65%) | 52% | 3d ago | 50% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 79 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 48% | 15d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 80 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 22d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 81 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 82 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 10d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 83 | [ ] | Redout 2 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (91%) | n/a | today | n/a |  |
| 84 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 8d ago | n/a |  |
| 85 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 11d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 86 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 39% | 2d ago | n/a |  |
| 87 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 50% | today | n/a |  |
| 88 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 45% | 8d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 89 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 40% | 3d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 90 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 15d ago | n/a |  |
| 91 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 23d ago | n/a |  |
| 92 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 12d ago | n/a |  |
| 93 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 11d ago | n/a |  |
| 94 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 10d ago | n/a |  |
| 95 | [ ] | Shadow of the Tomb Raider: Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (67%) | 59% | 1d ago | 40% |  |

## Fix shipped, waiting for ratings (13)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | today | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 5 | 4 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 12d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 3d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | today | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | Rayman Legends (STEAM) | n/a | 9 | 9 | 4d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 8 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 9d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 15d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 30d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 11 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | today | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 12 | XCOM: Enemy Unknown (STEAM) | n/a | 5 | 2 | 2d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 13 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 7d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (249)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto V Legacy (STEAM) | 166 | 225 | 74% (since fix) | Does not open (87%) | 85% | today | 85% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 49 | 75 | 65% (14d) | Does not open (59%) | 95% | today | 94% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 45 | 61 | 74% (14d) | Does not open (56%) | 85% | today | 77% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 48 | 89 | 54% (since fix) | Does not open (43%) | 81% | today | 71% |  |
| 5 | [ ] | Terraria (STEAM) | 38 | 66 | 58% (14d) | Does not open (52%) | 60% | today | 69% |  |
| 6 | [ ] | Baldur's Gate 3 (STEAM) | 38 | 61 | 62% (14d) | Does not open (71%) | 81% | today | 82% |  |
| 7 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 37 | 56 | 66% (14d) | Does not open (50%) | 71% | today | 75% |  |
| 8 | [ ] | Valheim (STEAM) | 93 | 163 | 57% (since fix) | Does not open (50%) | 79% | today | 78% |  |
| 9 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 29 | 45 | 64% (14d) | Does not open (79%) | 87% | today | 85% |  |
| 10 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 24 | 27 | 89% (14d) | Does not open (50%) | 90% | 1d ago | 92% |  |
| 11 | [ ] | No Man's Sky (STEAM) | 69 | 139 | 50% (since fix) | Controller issues (54%) | 82% | today | 82% |  |
| 12 | [ ] | Call of Duty: Black Ops III (STEAM) | 22 | 38 | 58% (14d) | Does not open (77%) | 76% | today | 70% |  |
| 13 | [ ] | Grand Theft Auto V (EPIC) | 22 | 27 | 81% (14d) | Does not open (89%) | 86% | 3d ago | 83% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 22 | 95% (14d) | Does not open (90%) | 82% | today | 86% |  |
| 15 | [ ] | Fallout: New Vegas (EPIC) | 20 | 21 | 95% (14d) | Does not open (66%) | 84% | 1d ago | 79% |  |
| 16 | [ ] | Assassin's Creed (STEAM) | 19 | 35 | 54% (14d) | Controller issues (66%) | 84% | today | 87% |  |
| 17 | [ ] | Devil May Cry 5 (STEAM) | 19 | 31 | 61% (14d) | Does not open (86%) | 67% | today | 66% |  |
| 18 | [ ] | Counter-Strike 2 (STEAM) | 72 | 118 | 61% (since fix) | Does not open (68%) | 69% | today | 73% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 19 | [ ] | Portal (STEAM) | 17 | 34 | 50% (14d) | Graphics glitches (37%) | 90% | today | 91% |  |
| 20 | [ ] | Lethal Company (STEAM) | 17 | 25 | 68% (14d) | Does not open (62%) | 82% | 1d ago | 73% |  |
| 21 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 94% | today | 89% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 22 | [ ] | Red Dead Redemption 2 (STEAM) | 50 | 99 | 51% (since fix) | Does not open (95%) | 84% | today | 83% |  |
| 23 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 16 | 27 | 59% (14d) | Does not open (47%) | 82% | 1d ago | 75% |  |
| 24 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (14d) | Does not open (93%) | 65% | 1d ago | 61% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 25 | [ ] | Dead Island Definitive Edition (STEAM) | 15 | 22 | 68% (14d) | Does not open (59%) | 88% | today | 90% |  |
| 26 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 15 | 22 | 68% (14d) | Does not open (72%) | 71% | today | 77% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 27 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 21 | 67% (14d) | Does not open (73%) | 66% | 1d ago | 48% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 28 | [ ] | Team Fortress 2 (STEAM) | 13 | 25 | 52% (14d) | Does not open (64%) | 75% | today | 68% |  |
| 29 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 14 | 20 | 70% (last 20) | No graphics (58%) | 94% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 30 | [ ] | 7 Days to Die (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 86% | today | 86% |  |
| 31 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 12 | 21 | 57% (14d) | Does not open (82%) | 68% | 2d ago | 54% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 32 | [ ] | Garry's Mod (STEAM) | 36 | 59 | 61% (since fix) | Does not open (83%) | 65% | today | 70% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 33 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 79% | 1d ago | 70% |  |
| 34 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 72% | today | 67% |  |
| 35 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (39%) | 76% | today | 81% |  |
| 36 | [ ] | Resident Evil 3 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 88% | today | 86% |  |
| 37 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (14d) | Does not open (63%) | 82% | today | 87% |  |
| 38 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 61% | 1d ago | 36% (drop) |  |
| 39 | [ ] | Catherine Classic (STEAM) | 17 | 20 | 85% (last 20) | No graphics (36%) | 86% | today | 88% |  |
| 40 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 73% | 1d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 41 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 31 | 59 | 53% (since fix) | Does not open (69%) | 88% | 1d ago | 91% |  |
| 42 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 61% | today | 71% |  |
| 43 | [ ] | DREDGE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (83%) | 68% | 1d ago | 50% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 44 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 70% | 1d ago | 81% |  |
| 45 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 85% | 1d ago | 52% (drop) |  |
| 46 | [ ] | Hello Kitty Island Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 67% | today | 57% |  |
| 47 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 77% | 1d ago | 74% |  |
| 48 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 96% | 2d ago | 100% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 49 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 96% | 1d ago | 100% |  |
| 50 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 79% | 4d ago | 79% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 51 | [ ] | Control Ultimate Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 88% | today | 81% |  |
| 52 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (71%) | 67% | 1d ago | 40% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 53 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 12 | 20 | 60% (last 20) | Does not open (97%) | 77% | today | 78% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 54 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 85% | 7d ago | 74% |  |
| 55 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 85% | 2d ago | 87% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 56 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 3d ago | n/a |  |
| 57 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 61% | 1d ago | 57% |  |
| 58 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (60%) | 82% | 4d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 59 | [ ] | SurrounDead (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (72%) | 79% | 2d ago | 84% |  |
| 60 | [ ] | How to Fish (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 82% | 1d ago | 74% |  |
| 61 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (42%) | 74% | 5d ago | 62% |  |
| 62 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 78% | today | 80% |  |
| 63 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 81% | 1d ago | 86% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 64 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (49%) | 62% | 2d ago | 62% |  |
| 65 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 62% | today | 60% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 66 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 19d ago | n/a |  |
| 67 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (93%) | 89% | 3d ago | 76% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 68 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (63%) | 89% | today | 91% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 69 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (72%) | 69% | 8d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 70 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (79%) | 62% | 5d ago | 56% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 71 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 90% | 3d ago | 80% |  |
| 72 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 71% | 7d ago | 72% |  |
| 73 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (46%) | 76% | 1d ago | 57% |  |
| 74 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 89% | 1d ago | 88% |  |
| 75 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 65% | 2d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 76 | [ ] | Until Then (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 77% | today | 88% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 77 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 76% | today | n/a |  |
| 78 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 89% | 1d ago | 95% |  |
| 79 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 98% | 2d ago | 95% |  |
| 80 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 76% | 14d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 81 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 70% | 6d ago | n/a |  |
| 82 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 12 | 20 | 60% (last 20) | Does not open (52%) | 77% | 1d ago | 53% (drop) |  |
| 83 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (56%) | 62% | 1d ago | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 84 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 29 | 52% (since fix) | Controller issues (74%) | 94% | 3d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 85 | [ ] | Fate/stay night REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 100% | 4d ago | 94% |  |
| 86 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (76%) | 93% | 5d ago | 93% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 87 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 83% | 5d ago | n/a |  |
| 88 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 83% | 6d ago | 92% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 89 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (87%) | 60% | 10d ago | 70% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 90 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (85%) | 81% | today | 73% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 91 | [ ] | Disgaea 5 Complete (STEAM) | 17 | 20 | 85% (last 20) | Does not open (71%) | 85% | today | 93% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 92 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 67% | 4d ago | 15% (drop) |  |
| 93 | [ ] | Delver (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 93% | today | n/a |  |
| 94 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (65%) | 91% | today | 95% |  |
| 95 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | 76% | 4d ago | 82% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 96 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 80% | 4d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 97 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 70% | 9d ago | 71% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 98 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 75% | 11d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 99 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 82% | 6d ago | n/a |  |
| 100 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 64% | 18d ago | 45% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 101 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 70% | 3d ago | 50% (drop) |  |
| 102 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 80% | 6d ago | 86% |  |
| 103 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 94% | 3d ago | 100% |  |
| 104 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 90% | 4d ago | n/a |  |
| 105 | [ ] | Gambonanza (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 96% | 3d ago | 100% |  |
| 106 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 85% | 8d ago | 90% |  |
| 107 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 62% | today | 86% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 108 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (61%) | 80% | 2d ago | 55% (drop) |  |
| 109 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 67% | 23d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 110 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 74% | 9d ago | 59% |  |
| 111 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (39%) | 82% | 1d ago | 76% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 112 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 76% | 4d ago | 78% |  |
| 113 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 64% | 9d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 114 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 66% | 10d ago | 60% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 115 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 22d ago | n/a |  |
| 116 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (61%) | 78% | today | 85% |  |
| 117 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 73% | 5d ago | 69% |  |
| 118 | [ ] | Darksiders Warmastered Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 94% | 1d ago | 95% |  |
| 119 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 75% | 3d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 120 | [ ] | LET IT DIE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 75% | 1d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 121 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 75% | 1d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 122 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (67%) | 88% | today | 85% |  |
| 123 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 89% | today | 93% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 124 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 67% | 1d ago | 55% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 125 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 64% | 6d ago | 48% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 126 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 91% | 4d ago | 90% |  |
| 127 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (88%) | 92% | 1d ago | 90% |  |
| 128 | [ ] | Sable (EPIC) | 12 | 20 | 60% (last 20) | No graphics (47%) | 89% | 1d ago | 100% |  |
| 129 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 79% | today | 89% |  |
| 130 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 91% | 1d ago | 87% |  |
| 131 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (69%) | 74% | 13d ago | 75% |  |
| 132 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 95% | 8d ago | 93% |  |
| 133 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 77% | 6d ago | 78% |  |
| 134 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 4d ago | n/a |  |
| 135 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 82% | 7d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 136 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 67% | 7d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 137 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 71% | 3d ago | 92% |  |
| 138 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 88% | 13d ago | n/a |  |
| 139 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 84% | today | 83% |  |
| 140 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 71% | today | 86% |  |
| 141 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 65% | 11d ago | n/a |  |
| 142 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 75% | 1d ago | 71% |  |
| 143 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 79% | 12d ago | n/a |  |
| 144 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 65% | 2d ago | 82% |  |
| 145 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 75% | 33d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 146 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (42%) | 94% | 7d ago | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 147 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 69% | 2d ago | n/a |  |
| 148 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 68% | 4d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 149 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 64% | 1d ago | 67% |  |
| 150 | [ ] | Cat Quest II (EPIC) | 11 | 20 | 55% (last 20) | No graphics (42%) | 66% | today | 46% (drop) |  |
| 151 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (74%) | 96% | today | 90% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 152 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 81% | 4d ago | n/a |  |
| 153 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 78% | 3d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 154 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 93% | 9d ago | 93% |  |
| 155 | [ ] | DAEMON X MACHINA (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 65% | 1d ago | 50% |  |
| 156 | [ ] | Ratatan (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 89% | 3d ago | 93% |  |
| 157 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 90% | today | 70% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 158 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 79% | 4d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 159 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (48%) | 81% | 4d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 160 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 91% | 16d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 161 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 83% | today | 85% |  |
| 162 | [ ] | Capcom Arcade Stadium (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 100% | 1d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 163 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | 61% | 5d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 164 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 85% | 5d ago | n/a |  |
| 165 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 20 | 70% (last 20) | Does not open (50%) | 81% | 2d ago | 80% |  |
| 166 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 71% | 6d ago | n/a |  |
| 167 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 72% | 3d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 168 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 62% | 20d ago | n/a |  |
| 169 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 62% | 8d ago | 61% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 170 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 80% | 4d ago | 76% |  |
| 171 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 87% | 7d ago | 88% |  |
| 172 | [ ] | Trailmakers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (43%) | 93% | 2d ago | 93% |  |
| 173 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 93% | 1d ago | 82% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 174 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (67%) | 94% | 11d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 175 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 74% | today | 76% |  |
| 176 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (43%) | 61% | 9d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 177 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 23d ago | n/a |  |
| 178 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 75% | 4d ago | n/a |  |
| 179 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 62% | 4d ago | 67% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 180 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 76% | 4d ago | 71% |  |
| 181 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 73% | 1d ago | 75% |  |
| 182 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 92% | 2d ago | 100% |  |
| 183 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 77% | today | 68% |  |
| 184 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (36%) | 69% | 1d ago | 85% |  |
| 185 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 79% | 3d ago | n/a |  |
| 186 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 67% | 5d ago | 58% |  |
| 187 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 91% | 4d ago | 93% |  |
| 188 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 90% | 8d ago | 95% |  |
| 189 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 62% | 2d ago | 69% |  |
| 190 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 84% | 2d ago | 70% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 191 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (54%) | 100% | 4d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 192 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 78% | 10d ago | 75% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 193 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 61% | 9d ago | 62% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 194 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (59%) | 65% | 2d ago | 60% |  |
| 195 | [ ] | Ultimate Custom Night (STEAM) | 11 | 20 | 55% (last 20) | No graphics (67%) | 65% | 2d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 196 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 63% | 6d ago | 67% |  |
| 197 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (83%) | 69% | 9d ago | 81% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 198 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 63% | 9d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 199 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 71% | 3d ago | 73% |  |
| 200 | [ ] | Rustler - Grand Theft Horse (EPIC) | 14 | 20 | 70% (last 20) | Does not open (64%) | 67% | 3d ago | n/a |  |
| 201 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 89% | 7d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 202 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (46%) | 96% | 5d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 203 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 64% | 8d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 204 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 86% | 8d ago | n/a |  |
| 205 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | 7d ago | n/a |  |
| 206 | [ ] | Injustice™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 69% | today | 61% |  |
| 207 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 75% | 3d ago | n/a |  |
| 208 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 89% | 5d ago | 87% |  |
| 209 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (67%) | 74% | 5d ago | 62% |  |
| 210 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 97% | 3d ago | 93% |  |
| 211 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 88% | 1d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 212 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 100% | 21d ago | n/a |  |
| 213 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 67% | 3d ago | n/a |  |
| 214 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 69% | 1d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 215 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 62% | 5d ago | 56% |  |
| 216 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 64% | 3d ago | n/a |  |
| 217 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 75% | 1d ago | n/a |  |
| 218 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 81% | 2d ago | 58% (drop) | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 219 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 83% | 11d ago | n/a |  |
| 220 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 61% | 5d ago | 67% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 221 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 79% | 5d ago | 94% |  |
| 222 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 83% | 5d ago | n/a |  |
| 223 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 85% | 8d ago | n/a |  |
| 224 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 81% | 7d ago | 90% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 225 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 77% | 3d ago | 75% |  |
| 226 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 70% | 4d ago | 53% |  |
| 227 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 91% | 9d ago | 91% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 228 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 60% | 10d ago | n/a |  |
| 229 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (55%) | 60% | 10d ago | n/a |  |
| 230 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (77%) | 93% | 10d ago | n/a |  |
| 231 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | 8d ago | n/a |  |
| 232 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 79% | 7d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 233 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 65% | 3d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 234 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (54%) | 77% | today | n/a |  |
| 235 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 69% | today | n/a |  |
| 236 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 81% | today | 77% |  |
| 237 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 91% | 3d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 238 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 79% | 17d ago | n/a |  |
| 239 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 82% | today | 92% |  |
| 240 | [ ] | CrossCode (GOG) | 10 | 20 | 50% (last 20) | Does not open (82%) | 91% | today | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 241 | [ ] | Football Manager 26 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 74% | 2d ago | 82% |  |
| 242 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 88% | today | 82% |  |
| 243 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (44%) | 75% | 2d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 244 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 60% | 27d ago | n/a |  |
| 245 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 88% | 1d ago | 93% |  |
| 246 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | 60% | 5d ago | n/a |  |
| 247 | [ ] | Beatblock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 86% | today | 83% |  |
| 248 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 64% | 12d ago | n/a |  |
| 249 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 62% | 2d ago | 54% |  |

## Recently recovered (180)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 837 | 2026-12-04 | 1097 | 75% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 288 | 2026-12-17 | 499 | 60% |  |
| 3 | [x] | MONSTER HUNTER RISE (STEAM) | 234 | 2026-11-17 | 507 | 70% |  |
| 4 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 260 | 69% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [x] | Buckshot Roulette (STEAM) | 167 | 2026-12-04 | 385 | 79% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 6 | [x] | DREDGE (EPIC) | 151 | 2026-12-06 | 191 | 68% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] | Welcome to Elderfield (STEAM) | 150 | 2026-12-08 | 204 | 52% |  |
| 8 | [x] | Metro 2033 Redux (STEAM) | 134 | 2026-12-09 | 256 | 62% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 9 | [x] | Garry's Mod (STEAM) | 134 | 2026-12-14 | 197 | 65% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 10 | [x] | Hogwarts Legacy (STEAM) | 115 | 2026-12-03 | 175 | 53% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 11 | [x] | Euro Truck Simulator 2 (STEAM) | 93 | 2026-11-23 | 176 | 64% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 93 | 2026-11-29 | 175 | 79% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Catherine Classic (STEAM) | 85 | 2026-12-04 | 148 | 86% |  |
| 14 | [x] | OMORI (STEAM) | 82 | 2026-12-07 | 118 | 40% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 15 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 78 | 2026-12-09 | 112 | 62% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 16 | [x] | Pathogenic (STEAM) | 73 | 2026-12-07 | 190 | 72% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 17 | [x] | Horizon Chase Turbo (EPIC) | 72 | 2026-12-03 | 200 | 66% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 18 | [x] | Bully: Scholarship Edition (STEAM) | 70 | 2026-12-11 | 204 | 54% |  |
| 19 | [x] | ROB RUN (STEAM) | 70 | 2026-11-17 | 108 | 77% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 20 | [x] | BioShock Remastered (EPIC) | 69 | 2026-12-14 | 110 | 69% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 21 | [x] | Cry of Fear (STEAM) | 68 | 2026-12-16 | 109 | 62% |  |
| 22 | [x] | Counter-Strike (STEAM) | 67 | 2026-12-13 | 144 | 45% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 23 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 67 | 2026-11-23 | 89 | 81% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 24 | [x] | Transistor (STEAM) | 59 | 2026-12-03 | 69 | 43% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 25 | [x] | Peggle Deluxe (STEAM) | 58 | 2026-12-17 | 83 | 60% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 26 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 122 | 84% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 27 | [x] | Bloodstained: Ritual of the Night (EPIC) | 54 | 2026-12-08 | 103 | 66% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 28 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 65 | 79% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 29 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 59 | 75% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 30 | [x] | Fallout: New Vegas PCR (STEAM) | 52 | 2026-11-20 | 84 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 31 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 51 | 2026-12-08 | 80 | 81% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 32 | [x] | GRID (STEAM) | 51 | 2026-11-21 | 76 | 46% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 33 | [x] | POSTAL 2 (STEAM) | 50 | 2026-12-13 | 99 | 62% |  |
| 34 | [x] | Castlevania Anniversary Collection (EPIC) | 49 | 2026-12-16 | 104 | 67% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 35 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 308 | 73% |  |
| 36 | [x] | Hi-Fi RUSH (STEAM) | 48 | 2026-12-12 | 84 | 61% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 37 | [x] | Until Then (STEAM) | 47 | 2026-12-10 | 76 | 77% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 38 | [x] | Absolute Drift (EPIC) | 44 | 2026-12-05 | 180 | 91% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Sifu (EPIC) | 44 | 2026-12-11 | 98 | 70% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 40 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 44 | 2026-11-25 | 58 | 81% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 41 | [x] | Poppy Playtime (STEAM) | 43 | 2026-12-08 | 80 | 64% |  |
| 42 | [x] | Watch_Dogs (STEAM) | 42 | 2026-12-13 | 65 | 53% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 43 | [x] | Necesse (STEAM) | 42 | 2026-11-22 | 51 | 73% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 44 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 40 | 2026-11-29 | 59 | 69% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 45 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 39 | 2026-12-03 | 72 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 46 | [x] | Watch_Dogs 2 (STEAM) | 39 | 2026-11-30 | 57 | 92% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 47 | [x] | Saints Row: The Third (STEAM) | 38 | 2026-12-16 | 38 | 67% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 48 | [x] | A Plague Tale: Innocence (EPIC) | 37 | 2026-12-16 | 63 | 61% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 49 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 69 | 78% |  |
| 50 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 55 | 71% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 51 | [x] | Owlboy (STEAM) | 32 | 2026-12-03 | 77 | 78% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 52 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 75 | 85% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 53 | [x] | Rivals of Aether II (STEAM) | 32 | 2026-12-16 | 47 | 62% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 54 | [x] | Yume Nikki (STEAM) | 31 | 2026-11-20 | 55 | 61% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 55 | [x] | Borderlands GOTY (STEAM) | 31 | 2026-12-07 | 41 | 64% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 56 | [x] | Sonic Generations (STEAM) | 31 | 2026-12-03 | 40 | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 57 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 121 | 55% |  |
| 58 | [x] | Mortal Kombat Komplete Edition (STEAM) | 29 | 2026-12-16 | 75 | 62% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 59 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 52 | 67% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 60 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 40 | 90% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 61 | [x] | Trackmania (STEAM) | 28 | 2026-12-17 | 50 | 60% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 62 | [x] | HELLDIVERS™ (STEAM) | 28 | 2026-12-16 | 40 | 61% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 63 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 52 | 89% |  |
| 64 | [x] | METAL SLUG 3 (STEAM) | 27 | 2026-11-24 | 41 | 79% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 65 | [x] | War Thunder (STEAM) | 27 | 2026-12-12 | 33 | 65% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 66 | [x] | A Plague Tale: Innocence (STEAM) | 26 | 2026-12-05 | 29 | 75% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 67 | [x] | Mortal Kombat 11 (STEAM) | 25 | 2026-12-17 | 35 | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 68 | [x] | Supermarket Together (STEAM) | 25 | 2026-11-18 | 32 | 80% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 69 | [x] | Deliver At All Costs (EPIC) | 24 | 2026-12-16 | 43 | 68% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 70 | [x] | Breathedge (STEAM) | 24 | 2026-11-23 | 43 | 91% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 71 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 24 | 2026-11-17 | 43 | 74% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 72 | [x] | Dead Island 2 (EPIC) | 24 | 2026-12-16 | 38 | 65% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 73 | [x] | One More Lawn (STEAM) | 24 | 2026-12-14 | 34 | 61% |  |
| 74 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 90% |  |
| 75 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 37 | 59% |  |
| 76 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 23 | 2026-11-19 | 25 | 75% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 77 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 71 | 94% |  |
| 78 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 79% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 79 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 38 | 64% |  |
| 80 | [x] | Opus Magnum (STEAM) | 22 | 2026-12-05 | 32 | 85% |  |
| 81 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 66% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 82 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 31 | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 83 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 75% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 84 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 21 | 2026-12-16 | 53 | 64% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 85 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 52 | 53% |  |
| 86 | [x] | Flotsam (EPIC) | 21 | 2026-11-20 | 47 | 62% |  |
| 87 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 44 | 46% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 88 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-09 | 35 | 61% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 89 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 76% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 90 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 90% |  |
| 91 | [x] | STAR WARS™ Republic Commando (STEAM) | 20 | 2026-12-16 | 22 | 82% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 92 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 93 | [x] | MudRunner (EPIC) | 19 | 2026-12-11 | 39 | 67% |  |
| 94 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 19 | 2026-12-11 | 31 | 61% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 95 | [x] | CrossCode (GOG) | 19 | 2026-12-16 | 29 | 91% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 96 | [x] | Darksiders (STEAM) | 19 | 2026-12-16 | 29 | 65% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 97 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 19 | 2026-12-03 | 25 | 55% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 98 | [x] | Metro: Last Light Complete Edition (STEAM) | 19 | 2026-12-16 | 25 | 61% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 99 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 53 | 94% |  |
| 100 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 43 | 75% |  |
| 101 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-05 | 34 | 65% |  |
| 102 | [x] | Sol Cesto (STEAM) | 18 | 2026-12-08 | 31 | 64% |  |
| 103 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 64% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 104 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 38 | 70% |  |
| 105 | [x] | Ultimate Custom Night (STEAM) | 17 | 2026-11-29 | 30 | 65% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 106 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 107 | [x] | Lucid Blocks (STEAM) | 17 | 2026-12-16 | 27 | 60% |  |
| 108 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 24 | 83% |  |
| 109 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 23 | 75% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 110 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-16 | 23 | 80% |  |
| 111 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 49 | 73% |  |
| 112 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 34 | 58% |  |
| 113 | [x] | Delver (STEAM) | 16 | 2026-12-05 | 29 | 93% |  |
| 114 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 77% |  |
| 115 | [x] | My Summer Car (STEAM) | 16 | 2026-12-16 | 28 | 63% |  |
| 116 | [x] | Look Outside (GOG) | 16 | 2026-11-29 | 24 | 67% |  |
| 117 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 118 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 21 | 93% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 119 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 120 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 35 | 27% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 121 | [x] | Faster Than Light (EPIC) | 15 | 2026-12-17 | 28 | n/a |  |
| 122 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 75% |  |
| 123 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 124 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 125 | [x] | Hood Warfare 2 (STEAM) | 15 | 2026-12-17 | 22 | 62% |  |
| 126 | [x] | Maneater (STEAM) | 15 | 2026-11-29 | 21 | 63% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 127 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 74% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 128 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 129 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 47 | 71% |  |
| 130 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 35 | 38% |  |
| 131 | [x] | Metro 2033 (STEAM) | 14 | 2026-11-29 | 29 | 71% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 132 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 133 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 2026-12-09 | 23 | 81% |  |
| 134 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 135 | [x] | State of Decay 2 (STEAM) | 14 | 2026-12-14 | 23 | 69% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 136 | [x] | Dark Sector (STEAM) | 14 | 2026-12-04 | 21 | 89% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 137 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 138 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 139 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 140 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 34 | 79% |  |
| 141 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 88% |  |
| 142 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 13 | 2026-12-09 | 27 | 59% |  |
| 143 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 23 | 60% |  |
| 144 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 145 | [x] | Knightica (EPIC) | 13 | 2026-12-16 | 20 | 70% |  |
| 146 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 147 | [x] | Super Monkey Ball Banana Mania (STEAM) | 13 | 2026-12-07 | 20 | 88% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 148 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 149 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 83% |  |
| 150 | [x] | This War of Mine (STEAM) | 12 | 2026-11-17 | 28 | 77% |  |
| 151 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 22 | 75% |  |
| 152 | [x] | MEGA MAN X DiVE Offline (STEAM) | 12 | 2026-12-16 | 22 | 62% |  |
| 153 | [x] | Gloomwood (STEAM) | 12 | 2026-12-08 | 21 | 69% |  |
| 154 | [x] | Hotline Miami (GOG) | 12 | 2026-11-18 | 20 | 79% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 155 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 156 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 157 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 77% |  |
| 158 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 159 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 25 | 100% |  |
| 160 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | n/a |  |
| 161 | [x] | Football Manager 2024 (EPIC) | 11 | 2026-12-10 | 24 | 34% |  |
| 162 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 24 | 62% |  |
| 163 | [x] | Hitman: Absolution (GOG) | 11 | 2026-12-14 | 23 | 82% |  |
| 164 | [x] | Antichamber (STEAM) | 11 | 2026-12-17 | 21 | 60% |  |
| 165 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 166 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 75% |  |
| 167 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 168 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 33 | 75% |  |
| 169 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 56% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 170 | [x] | Strider (STEAM) | 10 | 2026-11-20 | 24 | 79% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 171 | [x] | Rollout Inline (STEAM) | 10 | 2026-12-13 | 23 | 60% |  |
| 172 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | 91% |  |
| 173 | [x] | Eastern Exorcist (EPIC) | 10 | 2026-12-16 | 21 | 64% |  |
| 174 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 21 | 29% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 175 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 176 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 177 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 178 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 179 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 180 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
