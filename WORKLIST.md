# GameNative compatibility worklist

Generated: `2026-12-29T04:15:11.837Z` · Ratings since: `2026-09-30T04:15:11.837Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 101 |
| Probably does not work | 96 |
| Fix shipped, waiting for ratings | 6 |
| First launch fails | 219 |
| Mixed | 367 |
| Works | 1042 |
| Total | 1831 |

## Does not work (101)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 504 | 631 | 80% (since fix) | Does not open (90%) | 50% | today | 50% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 84 | 90 | 93% (14d) | Does not open (80%) | 25% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Path of Exile 2 (STEAM) | 57 | 71 | 80% (14d) | Does not open (79%) | 57% | today | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 4 | [ ] | Silver Palace (EPIC) | 57 | 59 | 97% (14d) | Does not open (89%) | 24% | today | 22% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 5 | [ ] | ELDEN RING (STEAM) | 89 | 95 | 94% (since fix) | Does not open (89%) | 56% | today | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | The Witcher: Enhanced Edition (GOG) | 30 | 30 | 100% (14d) | Does not open (72%) | 13% | 5d ago | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 7 | [ ] | Phasmophobia (STEAM) | 23 | 26 | 88% (14d) | Does not open (80%) | 32% | 1d ago | 30% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 118 | 143 | 83% (since fix) | Does not open (72%) | 32% | today | 33% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 22 | 28 | 79% (14d) | Does not open (86%) | 47% | 1d ago | 46% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 10 | [ ] | Dead by Daylight (STEAM) | 41 | 56 | 73% (since fix) | Does not open (85%) | 51% | 1d ago | 50% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [ ] | BioShock (STEAM) | 21 | 26 | 81% (14d) | Does not open (58%) | 42% | 10d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 12 | [ ] | Bloons TD 6 (EPIC) | 20 | 27 | 74% (14d) | Does not open (90%) | 31% | today | 30% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 13 | [ ] | Sifu (EPIC) | 19 | 24 | 79% (14d) | Does not open (83%) | 48% | today | 47% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 14 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 16 | 20 | 80% (14d) | Does not open (80%) | 44% | 2d ago | 42% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 15 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 31 | 41 | 76% (since fix) | Controller issues (52%) | 58% | today | 59% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 16 | [ ] | VRChat (STEAM) | 29 | 35 | 83% (since fix) | Does not open (84%) | 27% | 1d ago | 27% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 17 | [ ] | Hogwarts Legacy (EPIC) | 19 | 20 | 95% (last 20) | Does not open (84%) | 20% | 1d ago | 17% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 18 | [ ] | Saints Row 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 33% | 2d ago | 35% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 19 | [ ] | eFootball™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 54% | 1d ago | 56% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 20 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 20% | 1d ago | 16% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 21 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 57% | 4d ago | 58% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 22 | [ ] | Order of the Sinking Star (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 52% | 2d ago | 49% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 23 | [ ] | [REDACTED] (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 31% | 4d ago | 31% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 24 | [ ] | Cyberpunk 2077 (GOG) | 14 | 20 | 70% (last 20) | Does not open (64%) | 54% | today | 52% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 25 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (76%) | 32% | 3d ago | 31% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 26 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 57% | 6d ago | 51% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 27 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | 49% | 2d ago | 47% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 28 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 32% | 4d ago | 33% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 29 | [ ] | Backpack Hero (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 23% | today | 25% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 30 | [ ] | Dirt Town (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 12% | today | 13% |  |
| 31 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 35% | 1d ago | 34% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 32 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 3% | 1d ago | 3% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 33 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 29% | 12d ago | 31% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 34 | [ ] | One More Lawn (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 59% | today | 56% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 35 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 35% | 1d ago | 32% | [#606](https://github.com/GameNative/gamenative-compat/issues/606) |
| 36 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 18% | today | 18% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 37 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 23% | today | 19% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 38 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 38% | today | 42% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 39 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (70%) | 17% | 3d ago | 17% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 40 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 21% | 2d ago | 23% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 41 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (87%) | 0% | 6d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 42 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 18% | 5d ago | 19% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 43 | [ ] | Lossless Scaling (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | today | 0% |  |
| 44 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 17 | 76% (since fix) | Does not open (73%) | 41% | 1d ago | 38% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 45 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 33% | 16d ago | 36% | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 46 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 50% | 2d ago | 45% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 47 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 45% | 3d ago | 47% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 48 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 48% | today | 50% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 49 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 15% | 22d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 50 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 27% | 3d ago | 28% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 51 | [ ] | Rayman Legends (STEAM) | 9 | 11 | 82% (since fix) | Does not open (93%) | 18% | 3d ago | 17% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 52 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 29% | 20d ago | 20% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 53 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 34% | 3d ago | 27% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 54 | [ ] | Astral Ascent (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 26% | 1d ago | 19% | [#607](https://github.com/GameNative/gamenative-compat/issues/607) |
| 55 | [ ] | Dead Island 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 38% | 3d ago | 35% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 56 | [ ] | Blood West (EPIC) | 17 | 20 | 85% (last 20) | Does not open (71%) | 38% | 1d ago | 35% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 57 | [ ] | Cat Quest II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (40%) | 49% | today | 48% |  |
| 58 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 57% | today | 58% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 59 | [ ] | Counter-Strike:Global Offensive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 45% | 1d ago | 46% | [#610](https://github.com/GameNative/gamenative-compat/issues/610) |
| 60 | [ ] | MudRunner (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 28% | 2d ago | 21% | [#608](https://github.com/GameNative/gamenative-compat/issues/608) |
| 61 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 17% | 19d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 62 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 15 | 73% (since fix) | Does not open (85%) | 53% | 3d ago | 52% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 63 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 40% | 5d ago | 40% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 64 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | 6d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 65 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 9% | 8d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 66 | [ ] | AK-xolotl: Together (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 14% | 1d ago | 14% | [#611](https://github.com/GameNative/gamenative-compat/issues/611) |
| 67 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 2d ago | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 68 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 15% | 45d ago | 17% | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 69 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (78%) | 15% | 6d ago | 13% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 70 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | 18% | 4d ago | 18% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 71 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 21% | 4d ago | 22% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 72 | [ ] | Saints Row: The Third (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 50% | today | 50% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 73 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (71%) | 8% | 13d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 74 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 26% | 4d ago | 26% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 75 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 26% | 2d ago | 26% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 76 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 44% | 8d ago | 41% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 77 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 12% | 3d ago | 12% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 78 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (58%) | 0% | 6d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 79 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 21% | 29d ago | 18% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 80 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 23% | 1d ago | 23% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 81 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 59% | 1d ago | 59% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 82 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (59%) | 50% | 7d ago | 45% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 83 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (79%) | 29% | 7d ago | 29% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 84 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 29% | 11d ago | 29% | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 85 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 17% | 7d ago | 10% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 86 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 7% | 16d ago | 8% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 87 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (94%) | 33% | 13d ago | 36% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 88 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (72%) | 51% | 5d ago | 49% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 89 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 13% | 2d ago | 10% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 90 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (77%) | 4% | 4d ago | 5% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 91 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 17% | 10d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 92 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (95%) | 10% | 5d ago | 8% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 93 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 35% | 1d ago | 31% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 94 | [ ] | Wizard101 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 55% | today | 54% | [#612](https://github.com/GameNative/gamenative-compat/issues/612) |
| 95 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 0% | 6d ago | 0% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 96 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | 50% | 14d ago | 50% | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 97 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 36% | 14d ago | 31% | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 98 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (55%) | 38% | today | 42% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 99 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 40% | 3d ago | 37% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 100 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 41% | 4d ago | 36% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 101 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 18% | 2d ago | 18% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |

## Probably does not work (96)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 34 | 55 | 62% (14d) | Does not open (88%) | 55% | today | 53% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | Car Park Capital (STEAM) | 21 | 22 | 95% (14d) | No graphics (64%) | n/a | 1d ago | n/a |  |
| 3 | [ ] | The Sims™ 4 (STEAM) | 53 | 82 | 65% (since fix) | Does not open (88%) | 57% | today | 58% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 4 | [ ] | Hogwarts Legacy (STEAM) | 33 | 63 | 52% (since fix) | Does not open (79%) | 59% | today | 61% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 5 | [ ] | Horizon Chase Turbo (EPIC) | 13 | 22 | 59% (14d) | Does not open (86%) | 42% | today | 38% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 6 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 7 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 39% | today | 39% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 8 | [ ] | BeamNG.drive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 52% | today | 52% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 9 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 30d ago | n/a |  |
| 10 | [ ] | Control (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 51% | today | 51% |  |
| 11 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 55% | today | 54% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 12 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 53% | today | 51% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 13 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 28% | 2d ago | 28% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 14 | [ ] | Cassette Beasts (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 42% | today | 40% |  |
| 15 | [ ] | Injustice™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 54% | today | 52% |  |
| 16 | [ ] | Bread and Fred (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 43% | today | 41% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 17 | [ ] | Cat Quest (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 31% | today | 29% |  |
| 18 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 25 | 41 | 61% (since fix) | Does not open (75%) | 39% | 1d ago | 42% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 19 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 59% | today | 56% |  |
| 20 | [ ] | Stumble Guys (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 54% | today | 54% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 21 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 53% | 2d ago | 57% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 22 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 59% | today | 50% |  |
| 23 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 6d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 24 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 34% | 1d ago | 28% |  |
| 25 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 48% | 3d ago | 49% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 26 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 56d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 27 | [ ] | Max Payne 3 (STEAM) | 16 | 25 | 64% (since fix) | Does not open (82%) | 43% | today | 42% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 28 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 50% | 3d ago | 50% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 29 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 10 | 20 | 50% (last 20) | Does not open (98%) | 53% | 1d ago | 53% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 30 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 8d ago | n/a |  |
| 31 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 10d ago | n/a |  |
| 32 | [ ] | Bad Cheese (EPIC) | 13 | 20 | 65% (last 20) | Does not open (94%) | 58% | 2d ago | 58% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 33 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 10d ago | n/a |  |
| 34 | [ ] | Super Meat Boy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 42% | 1d ago | 39% |  |
| 35 | [ ] | South Park The Fractured But Whole (STEAM) | 9 | 18 | 50% (since fix) | Does not open (88%) | 40% | today | 38% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 36 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 34% | 3d ago | 35% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 37 | [ ] | River City Girls (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 58% | today | 56% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 38 | [ ] | Mafia II (Classic) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 33% | 1d ago | 34% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 39 | [ ] | The Witcher 3: Wild Hunt — Remastered (GOG) | 10 | 20 | 50% (last 20) | Does not open (53%) | 54% | 1d ago | 55% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 40 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 45% | 4d ago | 45% |  |
| 41 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 58% | 1d ago | 58% |  |
| 42 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 10d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 43 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (50%) | n/a | 38d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 44 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | n/a | 15d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 45 | [ ] | Diablo® IV (STEAM) | 17 | 26 | 65% (since fix) | Does not open (81%) | 46% | 1d ago | 48% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 46 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 45d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 47 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 11d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 48 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | 2d ago | n/a |  |
| 49 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 56% | today | 50% |  |
| 50 | [ ] | The Isle (STEAM) | 6 | 11 | 55% (since fix) | Does not open (70%) | 43% | 1d ago | 45% |  |
| 51 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 63d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 52 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 2d ago | n/a |  |
| 53 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 58% | 2d ago | 55% |  |
| 54 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 32d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 55 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 14d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 56 | [ ] | Sol Cesto (EPIC) | 16 | 20 | 80% (last 20) | Does not open (54%) | n/a | 3d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 57 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 9d ago | n/a |  |
| 58 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 12d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 59 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (86%) | n/a | 3d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 60 | [ ] | PAYDAY: The Heist (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | n/a | 1d ago | n/a |  |
| 61 | [ ] | Salt and Sanctuary (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 35% | 4d ago | 25% |  |
| 62 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 9d ago | n/a |  |
| 63 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 50% | 1d ago | 52% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 64 | [ ] | Sorry We're Closed (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 35% | 5d ago | 33% |  |
| 65 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 30% | 8d ago | 30% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 66 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 56% | 6d ago | 59% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 67 | [ ] | Halo: Spartan Assault (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | n/a | today | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 68 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 3d ago | n/a |  |
| 69 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 31% | today | 33% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 70 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 45% | 15d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 71 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | n/a | 5d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 72 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 30d ago | n/a |  |
| 73 | [ ] | My Summer Car (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 59% | today | 63% |  |
| 74 | [ ] | Eastern Exorcist (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 45% | 4d ago | 45% |  |
| 75 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 48d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 76 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 59% | 7d ago | 53% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 77 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 22d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 78 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 15% | 4d ago | 17% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 79 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 27d ago | n/a |  |
| 80 | [ ] | Overwatch® (STEAM) | 11 | 18 | 61% (since fix) | Does not open (64%) | 44% | 1d ago | 42% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 81 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 45% | 12d ago | 48% |  |
| 82 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 22d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 83 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (33%) | n/a | 11d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 84 | [ ] | Maneater (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 28% | 1d ago | 28% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 85 | [ ] | Dying Light (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 56% | 1d ago | 51% |  |
| 86 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | 3d ago | n/a |  |
| 87 | [ ] | Game Dev Tycoon (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | n/a | today | n/a |  |
| 88 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 44% | 2d ago | 44% |  |
| 89 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | 6d ago | n/a |  |
| 90 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 27% | 5d ago | 25% |  |
| 91 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 38% | 13d ago | 41% |  |
| 92 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 6d ago | n/a |  |
| 93 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 6d ago | n/a |  |
| 94 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 3d ago | n/a |  |
| 95 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 6d ago | n/a |  |
| 96 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | 20d ago | n/a |  |

## Fix shipped, waiting for ratings (6)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 5 | 3 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 9d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 9 | 8 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 24d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 15d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 8 | 5 | 2d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (219)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 71 | 110 | 65% (14d) | Does not open (73%) | 90% | today | 90% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 62 | 94 | 66% (14d) | Does not open (59%) | 94% | today | 95% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 115 | 200 | 58% (since fix) | Does not open (53%) | 72% | today | 71% |  |
| 4 | [ ] | Grand Theft Auto V Legacy (STEAM) | 205 | 295 | 69% (since fix) | Does not open (87%) | 83% | today | 83% |  |
| 5 | [ ] | Terraria (STEAM) | 52 | 74 | 70% (14d) | Does not open (53%) | 67% | today | 69% |  |
| 6 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 50 | 75 | 67% (14d) | Does not open (57%) | 83% | today | 83% |  |
| 7 | [ ] | Call of Duty: Black Ops III (STEAM) | 38 | 46 | 83% (14d) | Does not open (84%) | 64% | today | 64% |  |
| 8 | [ ] | Catherine Classic (STEAM) | 36 | 49 | 73% (14d) | No graphics (42%) | 90% | today | 90% |  |
| 9 | [ ] | Valheim (STEAM) | 129 | 218 | 59% (since fix) | Does not open (51%) | 84% | today | 84% |  |
| 10 | [ ] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 32 | 62 | 52% (14d) | Does not open (67%) | 81% | today | 82% |  |
| 11 | [ ] | Half-Life (STEAM) | 32 | 61 | 52% (14d) | Does not open (58%) | 80% | today | 80% |  |
| 12 | [ ] | Baldur's Gate 3 (STEAM) | 26 | 46 | 57% (14d) | Does not open (75%) | 77% | today | 77% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 24 | 30 | 80% (14d) | Does not open (55%) | 93% | 2d ago | 94% |  |
| 14 | [ ] | Red Dead Redemption 2 (STEAM) | 89 | 146 | 61% (since fix) | Does not open (90%) | 81% | today | 81% |  |
| 15 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 21 | 36 | 58% (14d) | Does not open (78%) | 60% | today | 58% |  |
| 16 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 20 | 34 | 59% (14d) | Does not open (51%) | 93% | today | 93% |  |
| 17 | [ ] | ROB RUN (STEAM) | 20 | 33 | 61% (14d) | Does not open (76%) | 76% | today | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 18 | [ ] | The Forest (STEAM) | 20 | 26 | 77% (14d) | Does not open (63%) | 86% | today | 87% |  |
| 19 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 20 | 22 | 91% (14d) | Does not open (86%) | 79% | today | 79% |  |
| 20 | [ ] | Hatsune Miku: Project DIVA Mega Mix+ (STEAM) | 19 | 38 | 50% (14d) | Does not open (83%) | 83% | today | 84% |  |
| 21 | [ ] | Assetto Corsa (STEAM) | 19 | 33 | 58% (14d) | Does not open (50%) | 70% | today | 72% |  |
| 22 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 18 | 24 | 75% (14d) | Does not open (34%) | 65% | today | 64% |  |
| 23 | [ ] | Counter-Strike 2 (STEAM) | 87 | 142 | 61% (since fix) | Does not open (67%) | 63% | 1d ago | 64% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 24 | [ ] | Deadlock (STEAM) | 17 | 21 | 81% (14d) | Does not open (47%) | 79% | today | 80% |  |
| 25 | [ ] | Factorio (STEAM) | 16 | 29 | 55% (14d) | Does not open (46%) | 85% | today | 85% |  |
| 26 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 16 | 31 | 52% (14d) | Does not open (59%) | 88% | today | 88% |  |
| 27 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (55%) | 94% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 28 | [ ] | Team Fortress 2 (STEAM) | 15 | 27 | 56% (14d) | Does not open (66%) | 68% | today | 69% |  |
| 29 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 15 | 21 | 71% (14d) | Does not open (51%) | 74% | 1d ago | 75% |  |
| 30 | [ ] | Graveyard Keeper (EPIC) | 15 | 25 | 60% (14d) | Does not open (85%) | 64% | 1d ago | 62% |  |
| 31 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (70%) | 81% | 4d ago | 82% |  |
| 32 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (41%) | 74% | today | 74% |  |
| 33 | [ ] | Grand Theft Auto: Vice City (STEAM) | 16 | 20 | 80% (last 20) | Does not open (41%) | 61% | 2d ago | 62% |  |
| 34 | [ ] | Devil May Cry 5 (STEAM) | 12 | 23 | 52% (14d) | Does not open (88%) | 72% | 1d ago | 73% |  |
| 35 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (14d) | Does not open (86%) | 96% | today | 96% |  |
| 36 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 96% | 3d ago | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 37 | [ ] | Garry's Mod (STEAM) | 45 | 90 | 50% (since fix) | Does not open (77%) | 70% | today | 71% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 38 | [ ] | Control Ultimate Edition (STEAM) | 11 | 21 | 52% (14d) | Does not open (60%) | 70% | today | 72% |  |
| 39 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 41 | 80 | 51% (since fix) | Does not open (58%) | 88% | today | 88% |  |
| 40 | [ ] | Rocket League (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 74% | 2d ago | 73% |  |
| 41 | [ ] | Dead as Disco (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 82% | today | 81% |  |
| 42 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 71% | 1d ago | 70% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 43 | [ ] | Pillars of Eternity (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | today | 96% |  |
| 44 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 85% | 2d ago | 86% |  |
| 45 | [ ] | Door Kickers: Action Squad (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 94% | today | 93% |  |
| 46 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 69% | 2d ago | 68% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 47 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 100% | 5d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 48 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 76% | today | 80% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 49 | [ ] | Grand Theft Auto V (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 89% | today | 88% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 50 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 84% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 51 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (59%) | 66% | today | 62% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 52 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 61% | today | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 53 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 68% | 2d ago | 68% |  |
| 54 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 68% | 3d ago | 68% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 55 | [ ] | Dumpster Gang (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 85% | 1d ago | 89% |  |
| 56 | [ ] | 7 Days to Die (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 87% | 2d ago | 88% |  |
| 57 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 10 | 20 | 50% (last 20) | Does not open (58%) | 81% | 1d ago | 83% |  |
| 58 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (71%) | 95% | 1d ago | 95% |  |
| 59 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 86% | 2d ago | 90% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 60 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 91% | today | 91% |  |
| 61 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (42%) | 80% | 1d ago | 79% |  |
| 62 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (96%) | 94% | 1d ago | 98% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 63 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 76% | 1d ago | 75% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 64 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 77% | today | 74% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 65 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 76% | today | 77% |  |
| 66 | [ ] | Alabaster Dawn (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (35%) | 71% | 1d ago | 69% |  |
| 67 | [ ] | Far Cry 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 81% | 3d ago | 81% |  |
| 68 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 70% | 2d ago | 70% |  |
| 69 | [ ] | Castlevania Dominus Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (94%) | 97% | today | 97% |  |
| 70 | [ ] | Fable - The Lost Chapters (STEAM) | 14 | 20 | 70% (last 20) | Does not open (43%) | 85% | 3d ago | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 71 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 85% | 5d ago | 86% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 72 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 89% | 4d ago | 92% |  |
| 73 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 65% | 1d ago | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 74 | [ ] | A Short Hike (EPIC) | 10 | 20 | 50% (last 20) | Does not open (70%) | 83% | today | 85% |  |
| 75 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (55%) | 88% | 3d ago | 91% |  |
| 76 | [ ] | Borderlands 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 64% | 1d ago | 65% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 77 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 67% | 4d ago | n/a |  |
| 78 | [ ] | DAEMON X MACHINA (EPIC) | 13 | 20 | 65% (last 20) | Does not open (94%) | 65% | today | 65% |  |
| 79 | [ ] | Milki Delivery (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 94% | 2d ago | 94% |  |
| 80 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (90%) | 85% | today | 84% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 81 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 64% | 14d ago | 65% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 82 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 65% | 5d ago | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 83 | [ ] | Being a DIK (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 74% | today | 76% |  |
| 84 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (69%) | 91% | 4d ago | 95% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 85 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 87% | 2d ago | 87% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 86 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 62% | 2d ago | 59% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 87 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (81%) | 94% | 1d ago | 97% |  |
| 88 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 80% | today | 80% |  |
| 89 | [ ] | Fallout 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 67% | today | 64% |  |
| 90 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 6d ago | 100% |  |
| 91 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 93% | 3d ago | 91% |  |
| 92 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 22 | 43 | 51% (since fix) | Does not open (74%) | 74% | 3d ago | 70% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 93 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 91% | today | 88% |  |
| 94 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 69% | 8d ago | 69% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 95 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (60%) | 69% | 9d ago | 67% |  |
| 96 | [ ] | Overcooked! 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (93%) | 76% | 1d ago | 76% |  |
| 97 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 80% | 2d ago | 79% |  |
| 98 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 67% | 8d ago | 67% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 99 | [ ] | Peggle Deluxe (STEAM) | 14 | 27 | 52% (since fix) | Does not open (86%) | 76% | 1d ago | 75% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 100 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 5d ago | 82% |  |
| 101 | [ ] | Rez Infinite (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 82% | today | 82% |  |
| 102 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | 75% | 3d ago | 76% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 103 | [ ] | Astral Party  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 87% | today | 86% |  |
| 104 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 81% | today | 82% |  |
| 105 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (64%) | 69% | today | 75% |  |
| 106 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (58%) | 92% | 4d ago | 96% |  |
| 107 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 81% | 1d ago | 77% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 108 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 100% | 3d ago | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 109 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 80% | 6d ago | 82% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 110 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (37%) | 62% | 6d ago | 67% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 111 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 93% | 2d ago | 92% |  |
| 112 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 82% | today | 83% |  |
| 113 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 70% | 1d ago | 69% |  |
| 114 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 68% | today | 72% |  |
| 115 | [ ] | Rune Factory 3 Special (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 92% | 1d ago | 95% |  |
| 116 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 76% | 5d ago | 80% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 117 | [ ] | GRADIUS origin collection (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (50%) | 81% | 1d ago | 87% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 118 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 78% | 1d ago | 78% |  |
| 119 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 75% | 21d ago | 77% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 120 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 67% | 10d ago | 73% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 121 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 88% | 1d ago | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 122 | [ ] | Disgaea 5 Complete (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 91% | 1d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 123 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 82% | 2d ago | 80% |  |
| 124 | [ ] | KINGDOM HEARTS HD 2.8 Final Chapter Prologue (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 87% | today | 89% |  |
| 125 | [ ] | Minecraft Dungeons II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 77% | 2d ago | 78% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 126 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 92% | 5d ago | 94% |  |
| 127 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 79% | 10d ago | 82% |  |
| 128 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 70% | 2d ago | 74% |  |
| 129 | [ ] | Dishonored 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 68% | 1d ago | 66% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 130 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 76% | today | 77% |  |
| 131 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (67%) | 79% | today | 75% |  |
| 132 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (50%) | 89% | today | 94% |  |
| 133 | [ ] | V Rising (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 67% | today | 67% |  |
| 134 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 81% | today | 82% |  |
| 135 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 87% | today | 89% |  |
| 136 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (92%) | 86% | today | 82% |  |
| 137 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 91% | 1d ago | 91% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 138 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 75% | 3d ago | 80% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 139 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 72% | 9d ago | 72% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 140 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 86% | today | 85% |  |
| 141 | [ ] | Disney Dreamlight Valley (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 67% | 1d ago | 65% |  |
| 142 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 65% | 6d ago | 66% |  |
| 143 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 76% | today | 79% |  |
| 144 | [ ] | Changed (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 64% | today | 71% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 145 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 85% | 15d ago | 88% |  |
| 146 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 7d ago | 100% |  |
| 147 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (82%) | 96% | 1d ago | 96% |  |
| 148 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 63% | 1d ago | 66% |  |
| 149 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 83% | 16d ago | 86% |  |
| 150 | [ ] | Freedom Planet (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (75%) | 93% | 1d ago | 93% |  |
| 151 | [ ] | Heartopia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 94% | today | 94% |  |
| 152 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 81% | 16d ago | 79% |  |
| 153 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (86%) | 81% | 15d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 154 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 84% | today | 86% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 155 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 85% | 1d ago | 85% |  |
| 156 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 69% | 4d ago | 68% |  |
| 157 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (55%) | 76% | 7d ago | 80% |  |
| 158 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 82% | today | 82% |  |
| 159 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 90% | 2d ago | 90% |  |
| 160 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 67% | 3d ago | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 161 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 86% | 1d ago | 86% |  |
| 162 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 71% | 6d ago | 73% |  |
| 163 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 80% | 3d ago | 83% |  |
| 164 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 69% | 8d ago | 82% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 165 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 76% | 9d ago | 81% |  |
| 166 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 89% | 7d ago | 86% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 167 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 68% | 1d ago | 70% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 168 | [ ] | Gothic 1 Classic (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 76% | today | 75% |  |
| 169 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 81% | 5d ago | 84% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 170 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 79% | 16d ago | 78% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 171 | [ ] | Okami HD (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (78%) | 93% | today | 92% |  |
| 172 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 90% | 4d ago | 89% |  |
| 173 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 84% | 1d ago | 85% |  |
| 174 | [ ] | DiRT Rally 2.0 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 93% | today | 92% |  |
| 175 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 100% | 1d ago | 100% |  |
| 176 | [ ] | Assault Android Cactus (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 78% | today | 73% |  |
| 177 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 95% | today | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 178 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 65% | today | 72% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 179 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (45%) | 71% | 11d ago | 72% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 180 | [ ] | ONE PIECE: Grand Gourmet (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (85%) | 95% | today | 95% |  |
| 181 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 72% | today | 69% |  |
| 182 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 79% | today | 92% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 183 | [ ] | Darksiders (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 73% | today | 73% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 184 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 7d ago | 70% |  |
| 185 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 60% | 10d ago | 62% |  |
| 186 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (53%) | 88% | 1d ago | 90% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 187 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 92% | 15d ago | 92% |  |
| 188 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 67% | 5d ago | 67% |  |
| 189 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 93% | today | 92% |  |
| 190 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 71% | 5d ago | 72% |  |
| 191 | [ ] | Black Mesa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 83% | 1d ago | 88% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 192 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 88% | 5d ago | 88% |  |
| 193 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 86% | 2d ago | 87% |  |
| 194 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (67%) | 75% | today | 73% |  |
| 195 | [ ] | Dark Sector (STEAM) | 12 | 20 | 60% (last 20) | No graphics (55%) | 89% | today | 88% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 196 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (82%) | 80% | 2d ago | 80% |  |
| 197 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 90% | 19d ago | 88% |  |
| 198 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 2d ago | 96% |  |
| 199 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 67% | 5d ago | 67% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 200 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 83% | 15d ago | 90% |  |
| 201 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 11 | 20 | 55% (last 20) | Does not open (45%) | 82% | 5d ago | 82% |  |
| 202 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 62% | today | 59% |  |
| 203 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 77% | 1d ago | 83% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 204 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 62% | today | 68% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 205 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 64% | 7d ago | 64% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 206 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (69%) | 89% | 4d ago | 94% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 207 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 92% | 1d ago | 92% |  |
| 208 | [ ] | Capcom Arcade Stadium (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 93% | 1d ago | 92% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 209 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 76% | 1d ago | 75% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 210 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (75%) | 75% | 2d ago | 75% |  |
| 211 | [ ] | Far Far West (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 74% | today | 73% |  |
| 212 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 71% | 6d ago | 83% |  |
| 213 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 80% | today | 78% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 214 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 79% | 17d ago | 79% |  |
| 215 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 76% | 9d ago | 76% |  |
| 216 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 62% | 3d ago | 58% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 217 | [ ] | SWORN (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 90% | today | 90% |  |
| 218 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 82% | 5d ago | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 219 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 71% | 2d ago | 74% |  |

## Recently recovered (164)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 683 | 2026-12-04 | 951 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 266 | 2026-12-17 | 464 | 67% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 175 | 2026-12-10 | 257 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 171 | 2026-12-04 | 412 | 82% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Metro 2033 Redux (STEAM) | 129 | 2026-12-09 | 239 | 74% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 6 | [x] | DREDGE (EPIC) | 122 | 2026-12-06 | 165 | 56% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] | Minecraft Dungeons II (STEAM) | 114 | 2026-12-20 | 138 | 77% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 8 | [x] | Catherine Classic (STEAM) | 113 | 2026-12-04 | 180 | 90% |  |
| 9 | [x] | Borderlands 2 (EPIC) | 112 | 2026-12-29 | 139 | 64% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 10 | [x] | Garry's Mod (STEAM) | 99 | 2026-12-14 | 177 | 70% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | Just Cause 2 (STEAM) | 79 | 2026-12-24 | 118 | 62% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 77 | 2026-11-29 | 171 | 75% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 77 | 2026-12-23 | 120 | 72% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 14 | [x] | Bully: Scholarship Edition (STEAM) | 74 | 2026-12-11 | 213 | 83% |  |
| 15 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 73 | 2026-12-23 | 91 | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 16 | [x] | Pathogenic (STEAM) | 70 | 2026-12-07 | 198 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 17 | [x] | Cry of Fear (STEAM) | 65 | 2026-12-16 | 97 | 70% |  |
| 18 | [x] | OMORI (STEAM) | 64 | 2026-12-07 | 107 | 38% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 19 | [x] | Sonic Adventure™ 2  (STEAM) | 61 | 2026-12-18 | 114 | 40% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 20 | [x] | Welcome to Elderfield (STEAM) | 61 | 2026-12-08 | 110 | 67% |  |
| 21 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 60 | 2026-12-09 | 80 | 84% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 22 | [x] | DOOM 3: BFG Edition (STEAM) | 57 | 2026-12-28 | 98 | 61% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 23 | [x] | MapleStory (STEAM) | 55 | 2026-12-08 | 63 | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 24 | [x] | Last Epoch (STEAM) | 50 | 2026-12-18 | 79 | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 25 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 50 | 2026-12-03 | 78 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 26 | [x] | Happy Wheels (STEAM) | 49 | 2026-12-26 | 68 | 60% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 27 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 47 | 2026-12-06 | 118 | 79% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 28 | [x] | Prototype (STEAM) | 46 | 2026-12-27 | 82 | 64% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 29 | [x] | POSTAL 2 (STEAM) | 45 | 2026-12-13 | 98 | 70% |  |
| 30 | [x] | Until Then (STEAM) | 43 | 2026-12-10 | 73 | 86% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 31 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 43 | 2026-12-08 | 69 | 85% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 32 | [x] | Far Cry® 3 (STEAM) | 43 | 2026-12-19 | 64 | 64% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 33 | [x] | Detroit: Become Human (STEAM) | 42 | 2026-12-24 | 44 | 67% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 34 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 81 | 65% |  |
| 35 | [x] | Peggle Deluxe (STEAM) | 41 | 2026-12-21 | 68 | 76% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 36 | [x] | Moonstone Island (STEAM) | 40 | 2026-12-21 | 71 | 51% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 37 | [x] | Absolute Drift (EPIC) | 39 | 2026-12-05 | 165 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 38 | [x] | Transistor (STEAM) | 39 | 2026-12-03 | 52 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 39 | [x] | Mark of the Deep (EPIC) | 38 | 2026-12-13 | 64 | 54% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 40 | [x] | Hello Kitty Island Adventure (STEAM) | 37 | 2026-12-25 | 116 | 65% |  |
| 41 | [x] | Hi-Fi RUSH (STEAM) | 34 | 2026-12-12 | 74 | 76% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 42 | [x] | Call of Duty: World at War (STEAM) | 33 | 2026-12-22 | 57 | 81% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 43 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 81% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 44 | [x] | Art of Rally (EPIC) | 31 | 2026-12-10 | 70 | 86% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 45 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 112 | 71% |  |
| 46 | [x] | Slow Roads (STEAM) | 29 | 2026-12-24 | 54 | 62% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 47 | [x] | Hollow Knight: Silksong (GOG) | 28 | 2026-12-04 | 73 | 80% |  |
| 48 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 69 | 90% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 49 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 50 | 89% |  |
| 50 | [x] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 27 | 2026-12-28 | 68 | 59% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 51 | [x] | BioShock (2007) (STEAM) | 27 | 2026-12-25 | 64 | 62% |  |
| 52 | [x] | Watch_Dogs (STEAM) | 27 | 2026-12-13 | 52 | 78% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 53 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 27 | 2026-12-27 | 37 | 68% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 54 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 37 | 65% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 55 | [x] | Trackmania (STEAM) | 26 | 2026-12-17 | 47 | 60% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 56 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 43 | 62% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 57 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 64% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 58 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 89% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 59 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 25 | 2026-11-29 | 47 | 75% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 60 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 85% |  |
| 61 | [x] | Black Mesa (STEAM) | 25 | 2026-12-20 | 39 | 83% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 62 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 100 | 50% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 63 | [x] | Watch_Dogs 2 (STEAM) | 24 | 2026-11-30 | 71 | 83% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 64 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 39 | 80% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 65 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 54 | 73% |  |
| 66 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 25 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 67 | [x] | Alien: Isolation (EPIC) | 22 | 2026-12-06 | 67 | 65% |  |
| 68 | [x] | Ultimate Custom Night (STEAM) | 22 | 2026-11-29 | 33 | 68% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 69 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 95% |  |
| 70 | [x] | Overcooked! 2 (EPIC) | 21 | 2026-12-04 | 40 | 76% |  |
| 71 | [x] | Deliver At All Costs (EPIC) | 21 | 2026-12-16 | 37 | 81% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 72 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-21 | 36 | 67% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 73 | [x] | One-armed robber (STEAM) | 21 | 2026-12-27 | 31 | 69% |  |
| 74 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 21 | 2026-12-10 | 27 | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 75 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 58% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 76 | [x] | Dungeon Rampage Remastered (STEAM) | 21 | 2026-12-23 | 22 | 67% |  |
| 77 | [x] | Rivals of Aether II (STEAM) | 20 | 2026-12-19 | 36 | 71% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 78 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 20 | 2026-12-24 | 32 | 65% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 79 | [x] | Borderlands GOTY (STEAM) | 20 | 2026-12-23 | 31 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 80 | [x] | Beyond: Two Souls (STEAM) | 20 | 2026-11-30 | 30 | 72% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 81 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 82 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 19 | 2026-12-11 | 54 | 47% |  |
| 83 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 35 | 43% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 84 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 34 | 77% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 85 | [x] | Big Walk (STEAM) | 19 | 2026-11-29 | 25 | 76% |  |
| 86 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 51 | 83% |  |
| 87 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 46 | 74% |  |
| 88 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-25 | 32 | 65% |  |
| 89 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 26 | 69% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 90 | [x] | Changed (STEAM) | 18 | 2026-12-21 | 24 | 64% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 91 | [x] | GRADIUS origin collection (STEAM) | 18 | 2026-12-13 | 22 | 81% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 92 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 21 | 75% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 93 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 94 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 40 | 86% |  |
| 95 | [x] | Grim Dawn (GOG) | 17 | 2026-12-26 | 32 | 64% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 96 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 76% |  |
| 97 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 98 | [x] | Half-Life: Blue Shift (STEAM) | 17 | 2026-12-21 | 20 | 72% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 99 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 16 | 2026-12-09 | 32 | 62% |  |
| 100 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 29 | 83% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 101 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 76% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 102 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 26 | 90% |  |
| 103 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 104 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 15 | 2026-12-05 | 47 | 70% |  |
| 105 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 47 | 85% |  |
| 106 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 36 | 61% |  |
| 107 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 36 | 44% |  |
| 108 | [x] | Metro 2033 (STEAM) | 15 | 2026-11-29 | 30 | 68% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 109 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 15 | 2026-12-11 | 28 | 55% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 110 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 26 | 81% |  |
| 111 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 25 | 63% |  |
| 112 | [x] | Metro: Last Light Complete Edition (STEAM) | 15 | 2026-12-16 | 24 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 113 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 23 | 85% |  |
| 114 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 115 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 116 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 117 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 2026-12-20 | 20 | 69% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 118 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 27 | 67% |  |
| 119 | [x] | Faster Than Light (EPIC) | 14 | 2026-12-17 | 26 | n/a |  |
| 120 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 121 | [x] | Darksiders (STEAM) | 14 | 2026-12-16 | 21 | 73% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 122 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 123 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 124 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 125 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 126 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 41 | 82% |  |
| 127 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 29 | 26% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 128 | [x] | No Socks RPG (STEAM) | 13 | 2026-12-22 | 29 | 86% |  |
| 129 | [x] | Sol Cesto (STEAM) | 13 | 2026-12-08 | 28 | 56% |  |
| 130 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 25 | 92% |  |
| 131 | [x] | STEINS;GATE RE:BOOT (STEAM) | 13 | 2026-12-20 | 22 | 79% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 132 | [x] | Gloomwood (STEAM) | 13 | 2026-12-24 | 21 | 75% |  |
| 133 | [x] | Hitman 2: Silent Assassin (STEAM) | 13 | 2026-12-28 | 20 | 72% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 134 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 28 | 92% |  |
| 135 | [x] | STAR WARS™ Episode I: Racer (GOG) | 12 | 2026-12-08 | 24 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 136 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 23 | 71% |  |
| 137 | [x] | Lost Planet: Extreme Condition (STEAM) | 12 | 2026-12-26 | 23 | 62% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 138 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 12 | 2026-12-24 | 22 | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 139 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 140 | [x] | Dark Sector (STEAM) | 12 | 2026-12-04 | 20 | 89% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 141 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-29 | 20 | 62% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 142 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 143 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 144 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 145 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 29 | 77% |  |
| 146 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 24 | 79% |  |
| 147 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 148 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 83% |  |
| 149 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 150 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 28 | 80% |  |
| 151 | [x] | Barotrauma (STEAM) | 10 | 2026-12-29 | 25 | 45% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 152 | [x] | CrossCode (GOG) | 10 | 2026-12-16 | 22 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 153 | [x] | Antichamber (STEAM) | 10 | 2026-12-26 | 21 | 57% |  |
| 154 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 155 | [x] | Asphalt Legends  (STEAM) | 9 | 2026-12-22 | 25 | 57% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 156 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 157 | [x] | Outbound (STEAM) | 9 | 2026-12-21 | 20 | n/a |  |
| 158 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 27 | 95% |  |
| 159 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 160 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 23 | 94% |  |
| 161 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 162 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 5 | 2026-12-04 | 21 | 79% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 163 | [x] | Yakuza 3 Remastered (STEAM) | 2 | 2026-12-29 | 20 | 93% |  |
| 164 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 25 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
