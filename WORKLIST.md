# GameNative compatibility worklist

Generated: `2026-12-30T04:15:12.135Z` · Ratings since: `2026-10-01T04:15:12.135Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 94 |
| Probably does not work | 99 |
| Fix shipped, waiting for ratings | 6 |
| First launch fails | 218 |
| Mixed | 371 |
| Works | 1040 |
| Total | 1828 |

## Does not work (94)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 514 | 642 | 80% (since fix) | Does not open (90%) | 50% | today | 49% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 83 | 89 | 93% (14d) | Does not open (81%) | 24% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Path of Exile 2 (STEAM) | 55 | 69 | 80% (14d) | Does not open (79%) | 57% | 1d ago | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 4 | [ ] | Silver Palace (EPIC) | 55 | 57 | 96% (14d) | Does not open (88%) | 24% | today | 22% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 5 | [ ] | ELDEN RING (STEAM) | 95 | 102 | 93% (since fix) | Does not open (90%) | 56% | today | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | The Witcher: Enhanced Edition (GOG) | 28 | 28 | 100% (14d) | Does not open (72%) | 12% | 6d ago | 13% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 7 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 23 | 29 | 79% (14d) | Does not open (86%) | 47% | today | 47% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 121 | 146 | 83% (since fix) | Does not open (72%) | 31% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Phasmophobia (STEAM) | 21 | 24 | 88% (14d) | Does not open (80%) | 31% | 2d ago | 29% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 10 | [ ] | Dead by Daylight (STEAM) | 41 | 56 | 73% (since fix) | Does not open (85%) | 51% | 2d ago | 50% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [ ] | Sifu (EPIC) | 20 | 25 | 80% (14d) | Does not open (83%) | 46% | today | 45% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 12 | [ ] | Bloons TD 6 (EPIC) | 20 | 26 | 77% (14d) | Does not open (90%) | 30% | 1d ago | 29% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 13 | [ ] | Hogwarts Legacy (EPIC) | 18 | 20 | 90% (last 20) | Does not open (84%) | 20% | today | 16% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 14 | [ ] | BioShock (STEAM) | 17 | 20 | 85% (last 20) | Does not open (58%) | 42% | 11d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 15 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 16 | 22 | 73% (14d) | Does not open (84%) | 41% | today | 41% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 16 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 33 | 43 | 77% (since fix) | Controller issues (50%) | 57% | today | 58% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 17 | [ ] | VRChat (STEAM) | 30 | 36 | 83% (since fix) | Does not open (84%) | 28% | today | 28% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 18 | [ ] | Saints Row 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (98%) | 31% | today | 33% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 19 | [ ] | [REDACTED] (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 29% | today | 29% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 20 | [ ] | eFootball™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 55% | 2d ago | 57% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 21 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 17% | 2d ago | 15% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 22 | [ ] | Order of the Sinking Star (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 51% | today | 48% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 23 | [ ] | Cyberpunk 2077 (GOG) | 14 | 20 | 70% (last 20) | Does not open (64%) | 54% | 1d ago | 52% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 24 | [ ] | Cassette Beasts (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | 43% | today | 41% |  |
| 25 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (76%) | 32% | 4d ago | 31% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 26 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 27% | today | 29% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 27 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 58% | today | 52% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 28 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 49% | today | 47% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 29 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 33% | today | 34% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 30 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 30% | 5d ago | 32% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 31 | [ ] | Backpack Hero (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 23% | 1d ago | 24% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 32 | [ ] | Dirt Town (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 13% | 1d ago | 14% | [#613](https://github.com/GameNative/gamenative-compat/issues/613) |
| 33 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 4% | 2d ago | 5% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 34 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 36% | 2d ago | 33% | [#606](https://github.com/GameNative/gamenative-compat/issues/606) |
| 35 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 18% | 1d ago | 18% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 36 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 23% | 1d ago | 19% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 37 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (76%) | 50% | today | 52% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 38 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 38% | 1d ago | 43% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 39 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (73%) | 15% | today | 15% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 40 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 20% | today | 22% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 41 | [ ] | Lossless Scaling (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | today | 0% | [#614](https://github.com/GameNative/gamenative-compat/issues/614) |
| 42 | [ ] | Scott Pilgrim vs The World (STEAM) | 14 | 18 | 78% (since fix) | Does not open (73%) | 42% | today | 38% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 43 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (87%) | 0% | 7d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 44 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 13% | 6d ago | 13% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 45 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 36% | 17d ago | 40% | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 46 | [ ] | Rayman Legends (STEAM) | 10 | 12 | 83% (since fix) | Does not open (93%) | 18% | today | 17% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 47 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 48% | 3d ago | 43% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 48 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 46% | 4d ago | 48% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 49 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 15% | 23d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 50 | [ ] | Bad Cheese (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 53% | today | 53% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 51 | [ ] | Counter-Strike:Global Offensive (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 43% | today | 44% | [#610](https://github.com/GameNative/gamenative-compat/issues/610) |
| 52 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 27% | 4d ago | 28% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 53 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 37% | 4d ago | 30% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 54 | [ ] | Blood West (EPIC) | 17 | 20 | 85% (last 20) | Does not open (71%) | 38% | 2d ago | 35% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 55 | [ ] | Astral Ascent (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 23% | 2d ago | 19% | [#607](https://github.com/GameNative/gamenative-compat/issues/607) |
| 56 | [ ] | Dead Island 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 32% | 4d ago | 33% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 57 | [ ] | DNF Duel (EPIC) | 18 | 20 | 90% (last 20) | Does not open (77%) | 33% | today | 34% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 58 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 13% | 20d ago | 15% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 59 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 15 | 73% (since fix) | Does not open (85%) | 49% | 4d ago | 47% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 60 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 33% | 6d ago | 33% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 61 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 0% | 7d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 62 | [ ] | Wizard101 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 52% | today | 51% | [#612](https://github.com/GameNative/gamenative-compat/issues/612) |
| 63 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 19% | today | 20% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 64 | [ ] | AK-xolotl: Together (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 17% | 2d ago | 17% | [#611](https://github.com/GameNative/gamenative-compat/issues/611) |
| 65 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 13% | 46d ago | 14% | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 66 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 10% | 9d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 67 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (78%) | 15% | 7d ago | 14% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 68 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 3d ago | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 69 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 24% | 3d ago | 24% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 70 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 42% | 9d ago | 39% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 71 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | 22% | 5d ago | 22% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 72 | [ ] | Saints Row: The Third (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 44% | 1d ago | 47% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 73 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (71%) | 7% | 14d ago | 7% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 74 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 27% | 2d ago | 30% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 75 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 59% | 2d ago | 59% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 76 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 28% | 5d ago | 28% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 77 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 51% | 8d ago | 45% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 78 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 12% | 4d ago | 12% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 79 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 14% | today | 7% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 80 | [ ] | Burnout™ Paradise Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (94%) | 22% | today | 19% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 81 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 8% | 17d ago | 9% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 82 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (94%) | 33% | 14d ago | 36% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 83 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (72%) | 52% | 6d ago | 51% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 84 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 12% | today | 10% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 85 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (77%) | 4% | 5d ago | 4% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 86 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 17% | 11d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 87 | [ ] | Eastern Exorcist (EPIC) | 14 | 20 | 70% (last 20) | Does not open (55%) | 45% | today | 45% |  |
| 88 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (95%) | 10% | 6d ago | 8% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 89 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 35% | 2d ago | 32% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 90 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 45% | today | 43% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 91 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 36% | 15d ago | 31% | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 92 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (55%) | 38% | 1d ago | 42% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 93 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 19% | today | 19% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 94 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 37% | 5d ago | 32% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |

## Probably does not work (99)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 34 | 58 | 59% (14d) | Does not open (88%) | 56% | today | 54% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | Car Park Capital (STEAM) | 19 | 20 | 95% (last 20) | No graphics (64%) | n/a | 2d ago | n/a |  |
| 3 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 15 | 28 | 54% (14d) | Does not open (78%) | 58% | 1d ago | 57% |  |
| 4 | [ ] | Hogwarts Legacy (STEAM) | 34 | 64 | 53% (since fix) | Does not open (78%) | 59% | today | 61% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 5 | [ ] | The Sims™ 4 (STEAM) | 53 | 83 | 64% (since fix) | Does not open (88%) | 57% | today | 58% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 6 | [ ] | Monument Valley 3 (EPIC) | 13 | 20 | 65% (14d) | Does not open (90%) | 26% | today | 27% |  |
| 7 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 8 | [ ] | Horizon Chase Turbo (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 43% | 1d ago | 38% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 9 | [ ] | Injustice™ 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (90%) | 52% | today | 51% |  |
| 10 | [ ] | BeamNG.drive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 52% | 1d ago | 52% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 11 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 11 | 20 | 55% (last 20) | Does not open (74%) | 40% | today | 39% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 12 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 31d ago | n/a |  |
| 13 | [ ] | DREDGE (EPIC) | 10 | 20 | 50% (last 20) | Does not open (80%) | 57% | today | 58% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 14 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 57% | 1d ago | 56% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 15 | [ ] | Control (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 52% | 1d ago | 52% |  |
| 16 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 53% | 1d ago | 50% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 17 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 26% | today | 26% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 18 | [ ] | Bread and Fred (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 40% | 1d ago | 38% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 19 | [ ] | Cat Quest (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 31% | 1d ago | 28% |  |
| 20 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 26 | 42 | 62% (since fix) | Does not open (75%) | 41% | today | 45% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 21 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 58% | 3d ago | 61% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 22 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 59% | 1d ago | 53% |  |
| 23 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 7d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 24 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 33% | 2d ago | 29% |  |
| 25 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 58% | 15d ago | 59% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 26 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | n/a | 21d ago | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 27 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 57d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 28 | [ ] | Max Payne 3 (STEAM) | 16 | 25 | 64% (since fix) | Does not open (81%) | 45% | 1d ago | 42% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 29 | [ ] | Call of Duty: Black Ops II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 48% | today | 49% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 30 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 50% | today | 50% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 31 | [ ] | Super Meat Boy (EPIC) | 12 | 20 | 60% (last 20) | Does not open (83%) | 39% | today | 37% |  |
| 32 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 54% | today | 54% |  |
| 33 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 10 | 20 | 50% (last 20) | Does not open (98%) | 53% | 2d ago | 53% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 34 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 9d ago | n/a |  |
| 35 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Does not open (40%) | 52% | today | 51% |  |
| 36 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 11d ago | n/a |  |
| 37 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 31% | 4d ago | 33% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 38 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 11d ago | n/a |  |
| 39 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 56% | today | 54% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 40 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 5d ago | 50% |  |
| 41 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (50%) | n/a | 39d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 42 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | n/a | 16d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 43 | [ ] | Diablo® IV (STEAM) | 17 | 26 | 65% (since fix) | Does not open (81%) | 48% | 2d ago | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 44 | [ ] | MudRunner (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 30% | today | 22% | [#608](https://github.com/GameNative/gamenative-compat/issues/608) |
| 45 | [ ] | Mafia II (Classic) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 40% | 2d ago | 41% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 46 | [ ] | The Witcher 3: Wild Hunt — Remastered (GOG) | 10 | 20 | 50% (last 20) | Does not open (53%) | 51% | 2d ago | 51% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 47 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 11d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 48 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 46d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 49 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 12d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 50 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | 3d ago | n/a |  |
| 51 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 53% | today | 53% |  |
| 52 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 64d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 53 | [ ] | Sorry We're Closed (EPIC) | 13 | 20 | 65% (last 20) | Does not open (83%) | 33% | today | 31% |  |
| 54 | [ ] | The Isle (STEAM) | 6 | 11 | 55% (since fix) | Does not open (70%) | 45% | 2d ago | n/a |  |
| 55 | [ ] | Rune Factory 5 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | n/a | today | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 56 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 3d ago | n/a |  |
| 57 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 15d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 58 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 33d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 59 | [ ] | Sol Cesto (EPIC) | 15 | 20 | 75% (last 20) | Does not open (54%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 60 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 10d ago | n/a |  |
| 61 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 13d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 62 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (85%) | n/a | 4d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 63 | [ ] | Salt and Sanctuary (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 35% | 5d ago | 25% |  |
| 64 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 47% | 2d ago | 49% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 65 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 15d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 66 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 30% | 9d ago | 30% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 67 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 10d ago | n/a |  |
| 68 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 53% | 7d ago | 56% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 69 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 4d ago | n/a |  |
| 70 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 31% | 1d ago | 33% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 71 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (60%) | n/a | today | n/a |  |
| 72 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 49d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 73 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 59% | 8d ago | 53% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 74 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 23d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 75 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 50% | 16d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 76 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 21% | 5d ago | 22% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 77 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | n/a | 6d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 78 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 28d ago | n/a |  |
| 79 | [ ] | Overwatch® (STEAM) | 11 | 19 | 58% (since fix) | Does not open (64%) | 47% | today | 46% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 80 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 23d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 81 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (33%) | n/a | 12d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 82 | [ ] | Maneater (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 28% | 2d ago | 28% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 83 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | today | n/a |  |
| 84 | [ ] | LONESTAR (EPIC) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | today | n/a |  |
| 85 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 42% | 13d ago | 44% |  |
| 86 | [ ] | Dying Light (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 52% | 2d ago | 52% |  |
| 87 | [ ] | Game Dev Tycoon (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | n/a | 1d ago | n/a |  |
| 88 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 45% | 3d ago | 45% |  |
| 89 | [ ] | River City Girls 2 (EPIC) | 10 | 20 | 50% (last 20) | No graphics (56%) | 59% | today | 59% |  |
| 90 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 58% | 8d ago | 58% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 91 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 26% | 6d ago | 24% |  |
| 92 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 7d ago | n/a |  |
| 93 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 36% | 14d ago | 39% |  |
| 94 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 7d ago | n/a |  |
| 95 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 4d ago | n/a |  |
| 96 | [ ] | Tower and Sword of Succubus (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | today | n/a |  |
| 97 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | today | n/a |  |
| 98 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 4d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 99 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 7d ago | n/a |  |

## Fix shipped, waiting for ratings (6)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 9 | 4 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 10d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 9 | 8 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 25d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 16d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 8 | 5 | 3d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (218)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 77 | 106 | 73% (14d) | Does not open (58%) | 94% | today | 95% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 75 | 113 | 66% (14d) | Does not open (70%) | 90% | today | 90% |  |
| 3 | [ ] | Terraria (STEAM) | 58 | 82 | 71% (14d) | Does not open (53%) | 67% | today | 68% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 117 | 202 | 58% (since fix) | Does not open (53%) | 71% | today | 70% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 208 | 305 | 68% (since fix) | Does not open (87%) | 82% | today | 83% |  |
| 6 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 52 | 79 | 66% (14d) | Does not open (57%) | 84% | today | 83% |  |
| 7 | [ ] | Catherine Classic (STEAM) | 38 | 51 | 75% (14d) | No graphics (44%) | 90% | today | 90% |  |
| 8 | [ ] | Call of Duty: Black Ops III (STEAM) | 37 | 46 | 80% (14d) | Does not open (85%) | 65% | today | 65% |  |
| 9 | [ ] | Valheim (STEAM) | 134 | 225 | 60% (since fix) | Does not open (51%) | 84% | today | 84% |  |
| 10 | [ ] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 33 | 60 | 55% (14d) | Does not open (68%) | 83% | today | 84% |  |
| 11 | [ ] | Red Dead Redemption 2 (STEAM) | 89 | 149 | 60% (since fix) | Does not open (90%) | 80% | today | 81% |  |
| 12 | [ ] | The Forest (STEAM) | 22 | 27 | 81% (14d) | Does not open (64%) | 86% | today | 88% |  |
| 13 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 22 | 24 | 92% (14d) | Does not open (86%) | 80% | today | 80% |  |
| 14 | [ ] | Baldur's Gate 3 (STEAM) | 21 | 39 | 54% (14d) | Does not open (75%) | 77% | today | 78% |  |
| 15 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 21 | 36 | 58% (14d) | Does not open (51%) | 93% | today | 93% |  |
| 16 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 21 | 24 | 88% (14d) | Does not open (54%) | 94% | today | 95% |  |
| 17 | [ ] | Hatsune Miku: Project DIVA Mega Mix+ (STEAM) | 20 | 37 | 54% (14d) | Does not open (83%) | 83% | today | 85% |  |
| 18 | [ ] | ROB RUN (STEAM) | 20 | 32 | 63% (14d) | Does not open (76%) | 75% | 1d ago | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 19 | [ ] | Assetto Corsa (STEAM) | 18 | 31 | 58% (14d) | Does not open (50%) | 71% | 1d ago | 73% |  |
| 20 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 18 | 34 | 53% (14d) | Does not open (61%) | 89% | today | 88% |  |
| 21 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 18 | 23 | 78% (14d) | Does not open (34%) | 64% | 1d ago | 64% |  |
| 22 | [ ] | Counter-Strike 2 (STEAM) | 88 | 143 | 62% (since fix) | Does not open (67%) | 64% | today | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 23 | [ ] | Deadlock (STEAM) | 17 | 21 | 81% (14d) | Does not open (47%) | 78% | 1d ago | 79% |  |
| 24 | [ ] | Graveyard Keeper (EPIC) | 17 | 27 | 63% (14d) | Does not open (80%) | 62% | today | 60% |  |
| 25 | [ ] | Factorio (STEAM) | 16 | 28 | 57% (14d) | Does not open (43%) | 88% | 1d ago | 88% |  |
| 26 | [ ] | Fallout: New Vegas (EPIC) | 17 | 20 | 85% (last 20) | Does not open (71%) | 80% | today | 81% |  |
| 27 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (55%) | 93% | 1d ago | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 28 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 14 | 20 | 70% (14d) | Does not open (51%) | 75% | 2d ago | 76% |  |
| 29 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (40%) | 71% | today | 72% |  |
| 30 | [ ] | Garry's Mod (STEAM) | 49 | 95 | 52% (since fix) | Does not open (78%) | 68% | today | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 31 | [ ] | Devil May Cry 5 (STEAM) | 12 | 23 | 52% (14d) | Does not open (88%) | 74% | 2d ago | 74% |  |
| 32 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (77%) | 96% | today | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 33 | [ ] | Grand Theft Auto: Vice City (STEAM) | 16 | 20 | 80% (last 20) | Does not open (41%) | 63% | 3d ago | 64% |  |
| 34 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | 96% | 1d ago | 96% |  |
| 35 | [ ] | Divinity: Original Sin 2 (STEAM) | 11 | 22 | 50% (14d) | Does not open (76%) | 81% | today | 83% |  |
| 36 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 11 | 20 | 55% (14d) | Does not open (87%) | 66% | today | 66% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 37 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 61% | 5d ago | 61% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 38 | [ ] | Dead Space (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 71% | today | 71% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 39 | [ ] | Rocket League (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 73% | today | 72% |  |
| 40 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 41 | 80 | 51% (since fix) | Does not open (57%) | 87% | 1d ago | 87% |  |
| 41 | [ ] | Noita (STEAM) | 10 | 20 | 50% (last 20) | No graphics (57%) | 90% | 1d ago | 90% |  |
| 42 | [ ] | Dead as Disco (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 81% | 1d ago | 80% |  |
| 43 | [ ] | One More Lawn (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 61% | today | 58% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 44 | [ ] | Pillars of Eternity (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 96% | 1d ago | 96% |  |
| 45 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 85% | 3d ago | 87% |  |
| 46 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 70% | today | 67% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 47 | [ ] | Far Cry 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 80% | today | 80% |  |
| 48 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 69% | today | 69% |  |
| 49 | [ ] | Door Kickers: Action Squad (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 91% | 1d ago | 93% |  |
| 50 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 100% | 6d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 51 | [ ] | Pigeon Agents (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 74% | today | 77% |  |
| 52 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 91% | today | 91% |  |
| 53 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 63% | today | 61% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 54 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 76% | 1d ago | 79% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 55 | [ ] | Fable - The Lost Chapters (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 87% | today | 86% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 56 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 87% | today | 88% |  |
| 57 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (46%) | 80% | today | 79% |  |
| 58 | [ ] | Grand Theft Auto V (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 90% | today | 89% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 59 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (59%) | 70% | today | 66% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 60 | [ ] | Being a DIK (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 82% | today | 82% |  |
| 61 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 66% | 4d ago | 69% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 62 | [ ] | Last Epoch (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 75% | today | 75% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 63 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (71%) | 96% | today | 96% |  |
| 64 | [ ] | Dumpster Gang (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 84% | 2d ago | 88% |  |
| 65 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 10 | 20 | 50% (last 20) | Does not open (58%) | 82% | 2d ago | 85% |  |
| 66 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 86% | 3d ago | 89% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 67 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | today | 57% |  |
| 68 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (96%) | 95% | 2d ago | 98% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 69 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 60% | today | 59% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 70 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 90% | today | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 71 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 78% | 1d ago | 76% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 72 | [ ] | Milki Delivery (STEAM) | 13 | 20 | 65% (last 20) | Does not open (53%) | 94% | today | 94% |  |
| 73 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 84% | today | 85% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 74 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 76% | 1d ago | 77% |  |
| 75 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 72% | 3d ago | 72% |  |
| 76 | [ ] | Castlevania Dominus Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (94%) | 97% | 1d ago | 97% |  |
| 77 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 91% | 5d ago | 91% |  |
| 78 | [ ] | DiRT Rally 2.0 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 89% | today | 88% |  |
| 79 | [ ] | Alabaster Dawn (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (35%) | 75% | today | 73% |  |
| 80 | [ ] | Borderlands 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 73% | today | 73% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 81 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 73% | 5d ago | n/a |  |
| 82 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 16 | 20 | 80% (last 20) | No graphics (48%) | 88% | today | 91% |  |
| 83 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (90%) | 86% | 1d ago | 86% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 84 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (69%) | 90% | 5d ago | 95% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 85 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 67% | 6d ago | 65% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 86 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (77%) | 92% | today | 97% |  |
| 87 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | today | 100% |  |
| 88 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 64% | 3d ago | 62% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 89 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 80% | 1d ago | 80% |  |
| 90 | [ ] | Fallout 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 67% | 1d ago | 65% |  |
| 91 | [ ] | Deponia (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 89% | today | 89% |  |
| 92 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 22 | 43 | 51% (since fix) | Does not open (76%) | 73% | 4d ago | 69% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 93 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 85% | 4d ago | 90% |  |
| 94 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 68% | today | 70% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 95 | [ ] | DAEMON X MACHINA (EPIC) | 12 | 20 | 60% (last 20) | Does not open (94%) | 61% | today | 60% |  |
| 96 | [ ] | Overcooked! 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (93%) | 73% | today | 73% |  |
| 97 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 92% | 1d ago | 90% |  |
| 98 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 70% | 9d ago | 71% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 99 | [ ] | Peggle Deluxe (STEAM) | 14 | 27 | 52% (since fix) | Does not open (85%) | 80% | 2d ago | 79% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 100 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (60%) | 69% | 10d ago | 67% |  |
| 101 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 82% | 3d ago | 81% |  |
| 102 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | today | 76% |  |
| 103 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 62% | 9d ago | 61% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 104 | [ ] | Rez Infinite (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 86% | 1d ago | 84% |  |
| 105 | [ ] | Astral Party  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 86% | 1d ago | 84% |  |
| 106 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 6d ago | 82% |  |
| 107 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 62% | today | 58% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 108 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 74% | 4d ago | 75% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 109 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (61%) | 68% | 1d ago | 74% |  |
| 110 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 81% | 2d ago | 77% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 111 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 100% | 4d ago | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 112 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 81% | 7d ago | 82% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 113 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 12 | 20 | 60% (last 20) | Does not open (50%) | 81% | today | 83% |  |
| 114 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 77% | today | 77% |  |
| 115 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 94% | 3d ago | 93% |  |
| 116 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 82% | 1d ago | 83% |  |
| 117 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (50%) | 80% | today | 86% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 118 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (38%) | 64% | 7d ago | 69% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 119 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 66% | 1d ago | 70% |  |
| 120 | [ ] | Rune Factory 3 Special (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 92% | 2d ago | 95% |  |
| 121 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 76% | 6d ago | 80% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 122 | [ ] | Minecraft Dungeons II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | 79% | today | 80% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 123 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 70% | 2d ago | 69% |  |
| 124 | [ ] | Black Mesa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 84% | today | 89% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 125 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 79% | 22d ago | 79% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 126 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 67% | 11d ago | 73% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 127 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 83% | 2d ago | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 128 | [ ] | Disgaea 5 Complete (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 91% | 2d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 129 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 70% | 3d ago | n/a |  |
| 130 | [ ] | KINGDOM HEARTS HD 2.8 Final Chapter Prologue (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 89% | today | 91% |  |
| 131 | [ ] | Heartopia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 95% | today | 94% |  |
| 132 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 71% | today | 71% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 133 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 78% | 11d ago | 80% |  |
| 134 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 83% | 3d ago | 81% |  |
| 135 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 94% | 6d ago | 94% |  |
| 136 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (67%) | 79% | 1d ago | 75% |  |
| 137 | [ ] | ONE PIECE: Grand Gourmet (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 96% | today | 95% |  |
| 138 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 68% | 3d ago | 73% |  |
| 139 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (50%) | 89% | 1d ago | 94% |  |
| 140 | [ ] | V Rising (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 70% | today | 70% |  |
| 141 | [ ] | Dishonored 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 66% | 2d ago | 63% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 142 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 80% | 1d ago | 80% |  |
| 143 | [ ] | PAYDAY: The Heist (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 90% | 2d ago | 90% |  |
| 144 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 91% | 1d ago | 90% |  |
| 145 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 66% | 7d ago | 66% |  |
| 146 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (92%) | 87% | 1d ago | 83% |  |
| 147 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (77%) | 92% | 2d ago | 92% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 148 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 72% | 4d ago | 76% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 149 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 72% | 1d ago | 74% |  |
| 150 | [ ] | Changed (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 61% | 1d ago | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 151 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 86% | 16d ago | 88% |  |
| 152 | [ ] | Assault Android Cactus (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 79% | today | 75% |  |
| 153 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (55%) | 77% | today | 81% |  |
| 154 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 8d ago | 100% |  |
| 155 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (82%) | 97% | 2d ago | 97% |  |
| 156 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 85% | today | 85% |  |
| 157 | [ ] | Disney Dreamlight Valley (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 66% | 2d ago | 65% |  |
| 158 | [ ] | Freedom Planet (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (75%) | 93% | today | 93% |  |
| 159 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (86%) | 80% | 16d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 160 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 83% | 1d ago | 85% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 161 | [ ] | Darksiders (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 72% | today | 72% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 162 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 83% | 2d ago | 83% |  |
| 163 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 70% | 5d ago | 70% |  |
| 164 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 91% | 3d ago | 90% |  |
| 165 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 86% | 2d ago | 86% |  |
| 166 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 61% | 2d ago | 63% |  |
| 167 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 83% | 17d ago | 86% |  |
| 168 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 86% | today | 85% |  |
| 169 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 73% | 7d ago | 75% |  |
| 170 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 78% | 4d ago | 81% |  |
| 171 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 75% | 9d ago | 80% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 172 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 76% | 10d ago | 81% |  |
| 173 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 86% | 8d ago | 86% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 174 | [ ] | Far Far West (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 81% | today | 80% |  |
| 175 | [ ] | Gothic 1 Classic (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 79% | 1d ago | 79% |  |
| 176 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 85% | 6d ago | 84% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 177 | [ ] | Okami HD (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (79%) | 92% | today | 92% |  |
| 178 | [ ] | Borderlands GOTY (STEAM) | 10 | 20 | 50% (last 20) | Does not open (94%) | 67% | today | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 179 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 88% | 5d ago | 88% |  |
| 180 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 83% | 2d ago | 84% |  |
| 181 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 96% | 2d ago | 96% |  |
| 182 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 95% | 1d ago | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 183 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 70% | 1d ago | 78% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 184 | [ ] | My Summer Car (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 61% | 1d ago | 62% |  |
| 185 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 84% | today | 85% |  |
| 186 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 79% | 1d ago | 92% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 187 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 8d ago | 70% |  |
| 188 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 65% | 11d ago | 67% |  |
| 189 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (53%) | 86% | 2d ago | 92% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 190 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 92% | 16d ago | 92% |  |
| 191 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 67% | 6d ago | 67% |  |
| 192 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 70% | 6d ago | 71% |  |
| 193 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 72% | 1d ago | 69% |  |
| 194 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 87% | 6d ago | 87% |  |
| 195 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (67%) | 75% | 1d ago | 73% |  |
| 196 | [ ] | Dark Sector (STEAM) | 12 | 20 | 60% (last 20) | No graphics (55%) | 89% | 1d ago | 88% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 197 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (80%) | 80% | 3d ago | 80% |  |
| 198 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 90% | 20d ago | 88% |  |
| 199 | [ ] | Metro: Last Light Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (45%) | 72% | today | 74% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 200 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 93% | 1d ago | 92% |  |
| 201 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 3d ago | 96% |  |
| 202 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 90% | 16d ago | n/a |  |
| 203 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 62% | 1d ago | 59% |  |
| 204 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 77% | 2d ago | 83% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 205 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 65% | 6d ago | 65% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 206 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | 95% | 5d ago | 94% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 207 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 93% | today | 92% |  |
| 208 | [ ] | Capcom Arcade Stadium (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 93% | 2d ago | 92% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 209 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 77% | 2d ago | 76% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 210 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (75%) | 73% | 3d ago | 73% |  |
| 211 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 10 | 20 | 50% (last 20) | Does not open (45%) | 84% | today | 84% |  |
| 212 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 73% | 7d ago | 85% |  |
| 213 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (40%) | 62% | today | 67% |  |
| 214 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 71% | 10d ago | 71% |  |
| 215 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 86% | 18d ago | 86% |  |
| 216 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 82% | 6d ago | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 217 | [ ] | SWORN (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 90% | 1d ago | 89% |  |
| 218 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 71% | 3d ago | 74% |  |

## Recently recovered (158)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 672 | 2026-12-04 | 940 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 274 | 2026-12-17 | 472 | 67% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 175 | 2026-12-10 | 255 | 64% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 172 | 2026-12-04 | 413 | 83% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Metro 2033 Redux (STEAM) | 128 | 2026-12-09 | 237 | 74% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 6 | [x] | Catherine Classic (STEAM) | 115 | 2026-12-04 | 182 | 90% |  |
| 7 | [x] | Borderlands 2 (EPIC) | 112 | 2026-12-29 | 140 | 73% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 8 | [x] | Garry's Mod (STEAM) | 102 | 2026-12-14 | 180 | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Minecraft Dungeons II (STEAM) | 94 | 2026-12-20 | 116 | 79% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 10 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 77 | 2026-12-23 | 121 | 74% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 11 | [x] | Just Cause 2 (STEAM) | 77 | 2026-12-24 | 116 | 62% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 12 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 77 | 2026-12-23 | 95 | 66% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 13 | [x] | Bully: Scholarship Edition (STEAM) | 75 | 2026-12-11 | 214 | 82% |  |
| 14 | [x] | Pathogenic (STEAM) | 73 | 2026-12-07 | 206 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 15 | [x] | OMORI (STEAM) | 63 | 2026-12-07 | 106 | 39% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 16 | [x] | Cry of Fear (STEAM) | 63 | 2026-12-16 | 94 | 72% |  |
| 17 | [x] | Welcome to Elderfield (STEAM) | 60 | 2026-12-08 | 107 | 66% |  |
| 18 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 60 | 2026-12-09 | 83 | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 19 | [x] | Sonic Adventure™ 2  (STEAM) | 59 | 2026-12-18 | 112 | 40% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 20 | [x] | DOOM 3: BFG Edition (STEAM) | 59 | 2026-12-28 | 100 | 63% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 21 | [x] | MapleStory (STEAM) | 55 | 2026-12-08 | 63 | 83% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 22 | [x] | Last Epoch (STEAM) | 51 | 2026-12-18 | 79 | 75% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 23 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 50 | 2026-12-03 | 77 | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 24 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 47 | 2026-12-06 | 115 | 80% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 25 | [x] | Happy Wheels (STEAM) | 47 | 2026-12-26 | 65 | 63% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 26 | [x] | Prototype (STEAM) | 44 | 2026-12-27 | 79 | 63% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 27 | [x] | POSTAL 2 (STEAM) | 43 | 2026-12-13 | 95 | 70% |  |
| 28 | [x] | Until Then (STEAM) | 43 | 2026-12-10 | 74 | 86% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 29 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 43 | 2026-12-08 | 69 | 84% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 30 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 82 | 64% |  |
| 31 | [x] | Far Cry® 3 (STEAM) | 40 | 2026-12-19 | 61 | 64% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 32 | [x] | Moonstone Island (STEAM) | 39 | 2026-12-21 | 68 | 53% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 33 | [x] | Peggle Deluxe (STEAM) | 39 | 2026-12-21 | 66 | 80% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 34 | [x] | Transistor (STEAM) | 39 | 2026-12-03 | 52 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 35 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 164 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 36 | [x] | Mark of the Deep (EPIC) | 38 | 2026-12-13 | 65 | 60% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 37 | [x] | Detroit: Become Human (STEAM) | 38 | 2026-12-24 | 40 | 62% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 38 | [x] | Hello Kitty Island Adventure (STEAM) | 37 | 2026-12-25 | 119 | 67% |  |
| 39 | [x] | Call of Duty: World at War (STEAM) | 35 | 2026-12-22 | 59 | 82% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 40 | [x] | Hi-Fi RUSH (STEAM) | 34 | 2026-12-12 | 76 | 76% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 41 | [x] | One More Lawn (STEAM) | 33 | 2026-12-30 | 49 | 61% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 42 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 71 | 85% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 43 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 76 | 81% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 44 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 30 | 2026-12-12 | 114 | 77% |  |
| 45 | [x] | Stumble Guys (STEAM) | 29 | 2026-12-30 | 52 | 60% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 46 | [x] | Hollow Knight: Silksong (GOG) | 28 | 2026-12-04 | 73 | 78% |  |
| 47 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 69 | 88% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 48 | [x] | BioShock (2007) (STEAM) | 28 | 2026-12-25 | 67 | 63% |  |
| 49 | [x] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 27 | 2026-12-28 | 68 | 63% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 50 | [x] | Watch_Dogs (STEAM) | 27 | 2026-12-13 | 52 | 79% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 51 | [x] | Slow Roads (STEAM) | 27 | 2026-12-24 | 51 | 64% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 52 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 27 | 2026-12-27 | 37 | 66% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 53 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 37 | 67% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 54 | [x] | Trackmania (STEAM) | 26 | 2026-12-17 | 48 | 62% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 55 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 43 | 64% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 56 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 86% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 57 | [x] | War Thunder (STEAM) | 26 | 2026-12-30 | 33 | 61% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 58 | [x] | Alien: Isolation (EPIC) | 25 | 2026-12-06 | 79 | 66% |  |
| 59 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 85% |  |
| 60 | [x] | Black Mesa (STEAM) | 25 | 2026-12-20 | 40 | 84% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 61 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 102 | 52% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 62 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 38 | 81% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 63 | [x] | Watch_Dogs 2 (STEAM) | 23 | 2026-11-30 | 77 | 83% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 64 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 53 | 73% |  |
| 65 | [x] | South Park The Fractured But Whole (STEAM) | 23 | 2026-12-30 | 33 | 42% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 66 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 25 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 67 | [x] | Overcooked! 2 (EPIC) | 22 | 2026-12-04 | 41 | 73% |  |
| 68 | [x] | Supermarket Together (STEAM) | 22 | 2026-12-30 | 28 | 62% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 69 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 70 | 93% |  |
| 70 | [x] | Doki Doki Literature Club Plus! (EPIC) | 21 | 2026-12-30 | 46 | 60% |  |
| 71 | [x] | Deliver At All Costs (EPIC) | 21 | 2026-12-16 | 36 | 85% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 72 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-21 | 36 | 68% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 73 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 21 | 2026-12-10 | 27 | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 74 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 55% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 75 | [x] | Dungeon Rampage Remastered (STEAM) | 21 | 2026-12-23 | 22 | 73% |  |
| 76 | [x] | Borderlands GOTY (STEAM) | 20 | 2026-12-23 | 32 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 77 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 20 | 2026-12-24 | 31 | 70% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 78 | [x] | One-armed robber (STEAM) | 20 | 2026-12-27 | 30 | 70% |  |
| 79 | [x] | Beyond: Two Souls (STEAM) | 20 | 2026-11-30 | 27 | 71% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 80 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 81 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 19 | 2026-12-11 | 55 | 43% |  |
| 82 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 35 | 38% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 83 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 34 | 77% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 84 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 46 | 78% |  |
| 85 | [x] | Rivals of Aether II (STEAM) | 18 | 2026-12-19 | 33 | 71% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 86 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-25 | 32 | 61% |  |
| 87 | [x] | Darksiders (STEAM) | 18 | 2026-12-16 | 25 | 72% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 88 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 25 | 70% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 89 | [x] | Changed (STEAM) | 18 | 2026-12-21 | 24 | 61% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 90 | [x] | GRADIUS origin collection (STEAM) | 18 | 2026-12-13 | 23 | 80% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 91 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 21 | 72% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 92 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 40 | 86% |  |
| 93 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 76% |  |
| 94 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-30 | 24 | 90% |  |
| 95 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 96 | [x] | Half-Life: Blue Shift (STEAM) | 17 | 2026-12-21 | 20 | 72% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 97 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 16 | 2026-12-09 | 32 | 60% |  |
| 98 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 29 | 83% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 99 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 77% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 100 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 26 | 90% |  |
| 101 | [x] | Saints Row IV Re-Elected (EPIC) | 15 | 2026-12-08 | 47 | 83% |  |
| 102 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 47 | 87% |  |
| 103 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 15 | 2026-12-05 | 46 | 68% |  |
| 104 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 36 | 47% |  |
| 105 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 34 | 63% |  |
| 106 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 15 | 2026-12-11 | 28 | 59% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 107 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 27 | 81% |  |
| 108 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 25 | 61% |  |
| 109 | [x] | Metro: Last Light Complete Edition (STEAM) | 15 | 2026-12-16 | 25 | 72% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 110 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 111 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 22 | 83% |  |
| 112 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 113 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 2026-12-20 | 20 | 75% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 114 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-30 | 33 | 70% |  |
| 115 | [x] | My Summer Car (STEAM) | 14 | 2026-12-30 | 26 | 61% |  |
| 116 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 25 | 67% |  |
| 117 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 118 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 119 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 120 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 121 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 122 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 41 | 82% |  |
| 123 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 29 | 26% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 124 | [x] | No Socks RPG (STEAM) | 13 | 2026-12-22 | 28 | 87% |  |
| 125 | [x] | Sol Cesto (STEAM) | 13 | 2026-12-08 | 28 | 56% |  |
| 126 | [x] | STAR WARS™ Episode I: Racer (GOG) | 13 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 127 | [x] | Gloomwood (STEAM) | 13 | 2026-12-24 | 21 | 75% |  |
| 128 | [x] | STEINS;GATE RE:BOOT (STEAM) | 13 | 2026-12-20 | 21 | 79% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 129 | [x] | Hitman 2: Silent Assassin (STEAM) | 13 | 2026-12-28 | 20 | 72% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 130 | [x] | Brothers - A Tale of Two Sons (EPIC) | 12 | 2026-12-16 | 24 | 93% |  |
| 131 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 23 | 70% |  |
| 132 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 12 | 2026-12-24 | 22 | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 133 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 134 | [x] | Dark Sector (STEAM) | 12 | 2026-12-04 | 20 | 89% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 135 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-29 | 20 | 62% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 136 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 137 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 138 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 139 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 30 | 76% |  |
| 140 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 23 | 86% |  |
| 141 | [x] | Antichamber (STEAM) | 11 | 2026-12-26 | 23 | 62% |  |
| 142 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 143 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 90% |  |
| 144 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 145 | [x] | Barotrauma (STEAM) | 10 | 2026-12-29 | 26 | 48% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 146 | [x] | CrossCode (GOG) | 10 | 2026-12-16 | 22 | 80% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 147 | [x] | Faster Than Light (EPIC) | 10 | 2026-12-17 | 21 | n/a |  |
| 148 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 149 | [x] | Asphalt Legends  (STEAM) | 9 | 2026-12-22 | 25 | 55% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 150 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 151 | [x] | Outbound (STEAM) | 9 | 2026-12-21 | 20 | n/a |  |
| 152 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 27 | 100% |  |
| 153 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 154 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 23 | 88% |  |
| 155 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 156 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 5 | 2026-12-04 | 21 | 78% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 157 | [x] | Yakuza 3 Remastered (STEAM) | 2 | 2026-12-29 | 21 | 100% |  |
| 158 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 25 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
