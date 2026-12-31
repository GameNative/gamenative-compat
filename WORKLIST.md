# GameNative compatibility worklist

Generated: `2026-12-31T04:15:11.896Z` · Ratings since: `2026-10-02T04:15:11.896Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 93 |
| Probably does not work | 99 |
| Fix shipped, waiting for ratings | 5 |
| First launch fails | 217 |
| Mixed | 376 |
| Works | 1053 |
| Total | 1843 |

## Does not work (93)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 519 | 649 | 80% (since fix) | Does not open (90%) | 50% | today | 49% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 83 | 89 | 93% (14d) | Does not open (81%) | 25% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Path of Exile 2 (STEAM) | 53 | 66 | 80% (14d) | Does not open (79%) | 57% | today | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 4 | [ ] | Silver Palace (EPIC) | 53 | 55 | 96% (14d) | Does not open (88%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 5 | [ ] | ELDEN RING (STEAM) | 102 | 110 | 93% (since fix) | Does not open (90%) | 55% | today | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | Another Crab's Treasure (EPIC) | 25 | 28 | 89% (14d) | Does not open (82%) | 30% | today | 28% |  |
| 7 | [ ] | The Witcher: Enhanced Edition (GOG) | 24 | 24 | 100% (14d) | Does not open (72%) | 16% | 7d ago | 16% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 124 | 149 | 83% (since fix) | Does not open (73%) | 30% | today | 30% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Phasmophobia (STEAM) | 22 | 27 | 81% (14d) | Does not open (79%) | 33% | today | 32% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 10 | [ ] | Dead by Daylight (STEAM) | 43 | 58 | 74% (since fix) | Does not open (85%) | 50% | today | 48% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [ ] | Sifu (EPIC) | 19 | 23 | 83% (14d) | Does not open (83%) | 49% | 1d ago | 48% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 12 | [ ] | Bloons TD 6 (EPIC) | 19 | 25 | 76% (14d) | Does not open (89%) | 31% | 2d ago | 30% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 13 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 19 | 24 | 79% (14d) | Does not open (86%) | 45% | today | 45% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 14 | [ ] | Hogwarts Legacy (EPIC) | 18 | 20 | 90% (last 20) | Does not open (84%) | 19% | today | 15% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 15 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 16 | 22 | 73% (14d) | Does not open (84%) | 38% | today | 38% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 16 | [ ] | BioShock (STEAM) | 17 | 20 | 85% (last 20) | Does not open (58%) | 41% | 12d ago | 40% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 17 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 33 | 44 | 75% (since fix) | Controller issues (50%) | 58% | today | 58% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 18 | [ ] | [REDACTED] (EPIC) | 20 | 20 | 100% (last 20) | Does not open (67%) | 29% | today | 29% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 19 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 35% | today | 32% | [#606](https://github.com/GameNative/gamenative-compat/issues/606) |
| 20 | [ ] | VRChat (STEAM) | 30 | 36 | 83% (since fix) | Does not open (84%) | 26% | 1d ago | 26% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 21 | [ ] | Injustice™ 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 53% | today | 51% |  |
| 22 | [ ] | Cat Quest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (61%) | 28% | today | 26% |  |
| 23 | [ ] | eFootball™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 54% | 3d ago | 55% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 24 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 21% | today | 19% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 25 | [ ] | Order of the Sinking Star (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 52% | 1d ago | 49% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 26 | [ ] | Cyberpunk 2077 (GOG) | 14 | 20 | 70% (last 20) | Does not open (64%) | 50% | 2d ago | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 27 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (78%) | 31% | 5d ago | 31% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 28 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 27% | 1d ago | 29% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 29 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 58% | 1d ago | 53% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 30 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 47% | 1d ago | 45% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 31 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 32% | 1d ago | 33% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 32 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 32% | 6d ago | 34% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 33 | [ ] | Backpack Hero (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 25% | 2d ago | 27% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 34 | [ ] | Dirt Town (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 13% | 2d ago | 14% | [#613](https://github.com/GameNative/gamenative-compat/issues/613) |
| 35 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 4% | today | 5% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 36 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 17% | 2d ago | 17% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 37 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 19% | 2d ago | 15% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 38 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 50% | 1d ago | 52% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 39 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 41% | 2d ago | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 40 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (73%) | 9% | 1d ago | 9% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 41 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 19% | 1d ago | 21% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 42 | [ ] | Lossless Scaling (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 1d ago | 0% | [#614](https://github.com/GameNative/gamenative-compat/issues/614) |
| 43 | [ ] | Scott Pilgrim vs The World (STEAM) | 14 | 18 | 78% (since fix) | Does not open (73%) | 33% | 1d ago | 29% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 44 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (88%) | 0% | today | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 45 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (91%) | 13% | 7d ago | 13% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 46 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 36% | 18d ago | 40% | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 47 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | 5d ago | 51% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 48 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 58% | 4d ago | 55% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 49 | [ ] | Rayman Legends (STEAM) | 10 | 12 | 83% (since fix) | Does not open (93%) | 19% | 1d ago | 17% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 50 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 14% | 24d ago | 10% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 51 | [ ] | DNF Duel (EPIC) | 18 | 20 | 90% (last 20) | Does not open (77%) | 35% | today | 34% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 52 | [ ] | Bad Cheese (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 48% | 1d ago | 53% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 53 | [ ] | Counter-Strike:Global Offensive (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 41% | 1d ago | 42% | [#610](https://github.com/GameNative/gamenative-compat/issues/610) |
| 54 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 21% | 5d ago | 22% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 55 | [ ] | Astral Ascent (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 23% | 3d ago | 19% | [#607](https://github.com/GameNative/gamenative-compat/issues/607) |
| 56 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 37% | 5d ago | 30% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 57 | [ ] | Blood West (EPIC) | 17 | 20 | 85% (last 20) | Does not open (71%) | 34% | 3d ago | 34% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 58 | [ ] | Dead Island 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 39% | 5d ago | 36% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 59 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (73%) | 7% | today | 7% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 60 | [ ] | Need for Speed™ Heat  (STEAM) | 10 | 11 | 91% (since fix) | Does not open (75%) | 17% | today | 16% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 61 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 14% | 21d ago | 15% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 62 | [ ] | Wizard101 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 49% | 1d ago | 49% | [#612](https://github.com/GameNative/gamenative-compat/issues/612) |
| 63 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 36% | 7d ago | 36% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 64 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 22% | 1d ago | 23% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 65 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 0% | 8d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 66 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 13% | 47d ago | 14% | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 67 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 10% | 10d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 68 | [ ] | AK-xolotl: Together (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 18% | 3d ago | 18% | [#611](https://github.com/GameNative/gamenative-compat/issues/611) |
| 69 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 4d ago | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 70 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 29% | 4d ago | 29% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 71 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 48% | 10d ago | 45% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 72 | [ ] | Saints Row: The Third (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 40% | 2d ago | 43% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 73 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 27% | 3d ago | 30% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 74 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 28% | 6d ago | 28% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 75 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 52% | 9d ago | 44% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 76 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 13% | 5d ago | 13% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 77 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 11 | 11 | 100% (since fix) | Does not open (100%) | 22% | today | 22% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 78 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 15% | 1d ago | 8% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 79 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (94%) | 33% | 15d ago | 36% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 80 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (74%) | 59% | today | 58% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 81 | [ ] | Prince of Persia The Lost Crown (STEAM) | 12 | 13 | 92% (since fix) | Does not open (95%) | 7% | today | 5% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 82 | [ ] | Burnout™ Paradise Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (94%) | 21% | 1d ago | 18% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 83 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 8% | 18d ago | 9% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 84 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (77%) | 7% | 6d ago | 8% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 85 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 20% | 12d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 86 | [ ] | Eastern Exorcist (EPIC) | 14 | 20 | 70% (last 20) | Does not open (55%) | 50% | 1d ago | 50% | [#615](https://github.com/GameNative/gamenative-compat/issues/615) |
| 87 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 12% | 1d ago | 10% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 88 | [ ] | Changed (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 59% | 2d ago | 65% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 89 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 48% | 1d ago | 45% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 90 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 38% | 16d ago | 33% | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 91 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 41% | 2d ago | 45% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 92 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 19% | 1d ago | 19% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 93 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 36% | 6d ago | 33% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |

## Probably does not work (99)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 35 | 60 | 58% (14d) | Does not open (89%) | 57% | today | 54% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | Car Park Capital (STEAM) | 19 | 20 | 95% (last 20) | No graphics (64%) | n/a | 3d ago | n/a |  |
| 3 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 15 | 28 | 54% (14d) | Does not open (79%) | 57% | 2d ago | 56% |  |
| 4 | [ ] | Hogwarts Legacy (STEAM) | 37 | 71 | 52% (since fix) | Does not open (78%) | 59% | today | 61% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 5 | [ ] | Monument Valley 3 (EPIC) | 14 | 21 | 67% (14d) | Does not open (91%) | 27% | today | 28% |  |
| 6 | [ ] | The Sims™ 4 (STEAM) | 53 | 85 | 62% (since fix) | Does not open (88%) | 55% | today | 57% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 7 | [ ] | Horizon Chase Turbo (EPIC) | 13 | 21 | 62% (14d) | Does not open (86%) | 41% | today | 37% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 8 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 9 | [ ] | Saints Row 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (98%) | 31% | today | 32% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 10 | [ ] | Cassette Beasts (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 45% | today | 43% |  |
| 11 | [ ] | BeamNG.drive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 51% | today | 50% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 12 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 40% | today | 40% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 13 | [ ] | DREDGE (EPIC) | 11 | 20 | 55% (last 20) | Does not open (80%) | 56% | today | 57% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 14 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 32d ago | n/a |  |
| 15 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 52% | today | 49% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 16 | [ ] | Control (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 53% | 2d ago | 52% |  |
| 17 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 28% | 1d ago | 28% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 18 | [ ] | Bread and Fred (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 40% | 2d ago | 38% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 19 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 26 | 43 | 60% (since fix) | Does not open (75%) | 44% | today | 46% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 20 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 56% | 4d ago | 59% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 21 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 30% | today | 27% |  |
| 22 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 8d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 23 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 59% | 16d ago | 60% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 24 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (89%) | 52% | today | 52% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 25 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | n/a | 22d ago | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 26 | [ ] | DAEMON X MACHINA (EPIC) | 12 | 20 | 60% (last 20) | Does not open (94%) | 53% | 1d ago | 56% |  |
| 27 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 53% | today | 53% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 28 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 58d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 29 | [ ] | Call of Duty: Black Ops II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 50% | today | 51% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 30 | [ ] | Super Meat Boy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (86%) | 41% | today | 39% |  |
| 31 | [ ] | Max Payne 3 (STEAM) | 16 | 25 | 64% (since fix) | Does not open (81%) | 48% | 2d ago | 45% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 32 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 10d ago | n/a |  |
| 33 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 58% | 1d ago | 58% |  |
| 34 | [ ] | Diablo® IV (STEAM) | 19 | 28 | 68% (since fix) | Does not open (94%) | 50% | today | 52% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 35 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Does not open (40%) | 53% | 1d ago | 52% |  |
| 36 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 12d ago | n/a |  |
| 37 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 12d ago | n/a |  |
| 38 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 56% | 1d ago | 54% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 39 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 35% | 5d ago | 36% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 40 | [ ] | Mafia II (Classic) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (81%) | 40% | 3d ago | 41% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 41 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 16 | 69% (since fix) | Does not open (83%) | 54% | today | 53% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 42 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 6d ago | 50% |  |
| 43 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (50%) | n/a | 40d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 44 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | n/a | 17d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 45 | [ ] | MudRunner (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 29% | 1d ago | 21% | [#608](https://github.com/GameNative/gamenative-compat/issues/608) |
| 46 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 56% | 1d ago | 57% |  |
| 47 | [ ] | The Witcher 3: Wild Hunt — Remastered (GOG) | 10 | 20 | 50% (last 20) | Does not open (53%) | 53% | 3d ago | 53% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 48 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 12d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 49 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | n/a | 47d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 50 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 13d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 51 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | 4d ago | n/a |  |
| 52 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (98%) | n/a | 65d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 53 | [ ] | Rune Factory 5 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | n/a | 1d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 54 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 4d ago | n/a |  |
| 55 | [ ] | Sorry We're Closed (EPIC) | 13 | 20 | 65% (last 20) | Does not open (83%) | 28% | 1d ago | 20% |  |
| 56 | [ ] | Salt and Sanctuary (EPIC) | 11 | 20 | 55% (last 20) | Does not open (90%) | 32% | today | 22% |  |
| 57 | [ ] | The Isle (STEAM) | 6 | 11 | 55% (since fix) | Does not open (70%) | 38% | 3d ago | 36% |  |
| 58 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 34d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 59 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 11d ago | n/a |  |
| 60 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (88%) | n/a | today | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 61 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 14d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 62 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (85%) | n/a | 5d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 63 | [ ] | Sol Cesto (EPIC) | 15 | 20 | 75% (last 20) | Does not open (59%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 64 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 50% | 3d ago | 52% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 65 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 30% | 10d ago | 30% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 66 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 11d ago | n/a |  |
| 67 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (70%) | n/a | 16d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 68 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 30% | 2d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 69 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 54% | 8d ago | 56% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 70 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 5d ago | n/a |  |
| 71 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 59% | 9d ago | 53% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 72 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 24d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 73 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 45% | 17d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 74 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | n/a | 7d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 75 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 24% | 6d ago | 24% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 76 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (60%) | n/a | 1d ago | n/a |  |
| 77 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 29d ago | n/a |  |
| 78 | [ ] | Overwatch® (STEAM) | 11 | 19 | 58% (since fix) | Does not open (64%) | 46% | 1d ago | 43% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 79 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 50d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 80 | [ ] | Maneater (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 28% | 3d ago | 25% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 81 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (33%) | n/a | 13d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 82 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | 1d ago | n/a |  |
| 83 | [ ] | Game Dev Tycoon (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | n/a | today | n/a |  |
| 84 | [ ] | LONESTAR (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | n/a | 1d ago | n/a |  |
| 85 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 43% | 14d ago | 44% |  |
| 86 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 24d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 87 | [ ] | Alba - A Wildlife Adventure (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 26% | today | 24% |  |
| 88 | [ ] | Dying Light (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 52% | 3d ago | 54% |  |
| 89 | [ ] | The Lord of The Rings: Return to Moria™ (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | n/a | today | n/a |  |
| 90 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 43% | 4d ago | 43% |  |
| 91 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 8d ago | n/a |  |
| 92 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 35% | 15d ago | 37% |  |
| 93 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 8d ago | n/a |  |
| 94 | [ ] | Tower and Sword of Succubus (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 1d ago | n/a |  |
| 95 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | 1d ago | n/a |  |
| 96 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 5d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 97 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 8d ago | n/a |  |
| 98 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | n/a | today | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 99 | [ ] | Songs of Conquest (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | n/a | today | n/a |  |

## Fix shipped, waiting for ratings (5)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | today | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 2 | Assassin's Creed II (STEAM) | n/a | 9 | 8 | 2d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 3 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 4 | 4 | today | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 4 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 8 | 5 | 4d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 5 | tModLoader (STEAM) | n/a | 5 | 3 | today | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |

## Works, but the first launch usually fails (217)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 79 | 110 | 72% (14d) | Does not open (58%) | 94% | today | 94% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 71 | 111 | 64% (14d) | Does not open (70%) | 90% | today | 90% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 124 | 211 | 59% (since fix) | Does not open (54%) | 70% | today | 69% |  |
| 4 | [ ] | Terraria (STEAM) | 57 | 82 | 70% (14d) | Does not open (54%) | 67% | today | 68% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 53 | 84 | 63% (14d) | Does not open (58%) | 85% | today | 84% |  |
| 6 | [ ] | Grand Theft Auto V Legacy (STEAM) | 215 | 312 | 69% (since fix) | Does not open (86%) | 82% | today | 82% |  |
| 7 | [ ] | Catherine Classic (STEAM) | 38 | 50 | 76% (14d) | No graphics (53%) | 89% | today | 88% |  |
| 8 | [ ] | Call of Duty: Black Ops III (STEAM) | 37 | 46 | 80% (14d) | Does not open (84%) | 64% | today | 64% |  |
| 9 | [ ] | Valheim (STEAM) | 138 | 230 | 60% (since fix) | Does not open (50%) | 84% | today | 84% |  |
| 10 | [ ] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 28 | 55 | 51% (14d) | Does not open (67%) | 83% | today | 83% |  |
| 11 | [ ] | The Forest (STEAM) | 26 | 31 | 84% (14d) | Does not open (64%) | 86% | today | 87% |  |
| 12 | [ ] | Hatsune Miku: Project DIVA Mega Mix+ (STEAM) | 24 | 41 | 59% (14d) | Does not open (88%) | 83% | today | 84% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 23 | 26 | 88% (14d) | Does not open (55%) | 95% | today | 96% |  |
| 14 | [ ] | Red Dead Redemption 2 (STEAM) | 90 | 151 | 60% (since fix) | Does not open (90%) | 79% | today | 80% |  |
| 15 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 21 | 37 | 57% (14d) | Does not open (53%) | 93% | today | 94% |  |
| 16 | [ ] | ROB RUN (STEAM) | 21 | 32 | 66% (14d) | Does not open (75%) | 74% | today | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 17 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 23 | 91% (14d) | Does not open (86%) | 80% | today | 81% |  |
| 18 | [ ] | Assetto Corsa (STEAM) | 21 | 25 | 84% (14d) | Does not open (51%) | 69% | today | 72% |  |
| 19 | [ ] | Baldur's Gate 3 (STEAM) | 18 | 36 | 50% (14d) | Does not open (75%) | 77% | 1d ago | 77% |  |
| 20 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 18 | 21 | 86% (14d) | Does not open (54%) | 76% | today | 77% |  |
| 21 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 18 | 35 | 51% (14d) | Does not open (59%) | 88% | today | 89% |  |
| 22 | [ ] | Being a DIK (STEAM) | 18 | 27 | 67% (14d) | Does not open (76%) | 82% | today | 82% |  |
| 23 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 18 | 25 | 72% (14d) | Does not open (34%) | 64% | today | 64% |  |
| 24 | [ ] | Counter-Strike 2 (STEAM) | 88 | 143 | 62% (since fix) | Does not open (67%) | 63% | 1d ago | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 25 | [ ] | Deadlock (STEAM) | 17 | 21 | 81% (14d) | Does not open (47%) | 79% | 2d ago | 80% |  |
| 26 | [ ] | Graveyard Keeper (EPIC) | 17 | 27 | 63% (14d) | Does not open (80%) | 61% | 1d ago | 59% |  |
| 27 | [ ] | Factorio (STEAM) | 16 | 28 | 57% (14d) | Does not open (42%) | 88% | 2d ago | 87% |  |
| 28 | [ ] | Fallout: New Vegas (EPIC) | 16 | 20 | 80% (last 20) | Does not open (72%) | 80% | today | 80% |  |
| 29 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (55%) | 93% | 2d ago | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 30 | [ ] | Alabaster Dawn (STEAM) | 13 | 20 | 65% (14d) | No graphics (39%) | 72% | today | 71% |  |
| 31 | [ ] | Garry's Mod (STEAM) | 51 | 100 | 51% (since fix) | Does not open (77%) | 69% | today | 70% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 32 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (40%) | 71% | 1d ago | 72% |  |
| 33 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 17 | 20 | 85% (last 20) | Does not open (77%) | 96% | today | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 34 | [ ] | Grand Theft Auto: Vice City (STEAM) | 17 | 20 | 85% (last 20) | Does not open (40%) | 63% | today | 62% |  |
| 35 | [ ] | Devil May Cry 5 (STEAM) | 11 | 22 | 50% (14d) | Does not open (88%) | 77% | 3d ago | 76% |  |
| 36 | [ ] | Divinity: Original Sin 2 (STEAM) | 11 | 22 | 50% (14d) | Does not open (76%) | 82% | today | 83% |  |
| 37 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 11 | 20 | 55% (14d) | Does not open (87%) | 67% | 1d ago | 67% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 38 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | 97% | 2d ago | 97% |  |
| 39 | [ ] | Dead Space (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 71% | 1d ago | 71% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 40 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 65% | 6d ago | 64% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 41 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 41 | 80 | 51% (since fix) | Does not open (57%) | 83% | 2d ago | 83% |  |
| 42 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 66% | today | 67% |  |
| 43 | [ ] | Rocket League (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 75% | today | 74% |  |
| 44 | [ ] | Door Kickers: Action Squad (STEAM) | 11 | 20 | 55% (last 20) | No graphics (53%) | 91% | today | 93% |  |
| 45 | [ ] | Noita (STEAM) | 10 | 20 | 50% (14d) | No graphics (56%) | 91% | today | 90% |  |
| 46 | [ ] | One More Lawn (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 61% | 1d ago | 58% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 47 | [ ] | Pillars of Eternity (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | 2d ago | 97% |  |
| 48 | [ ] | Dead as Disco (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 81% | today | 80% |  |
| 49 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 65% | today | 63% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 50 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 69% | 1d ago | 67% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 51 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 14 | 20 | 70% (last 20) | Does not open (72%) | 63% | today | 61% |  |
| 52 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (63%) | 100% | 7d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 53 | [ ] | Pigeon Agents (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 71% | 1d ago | 74% |  |
| 54 | [ ] | Dub Night Live (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 68% | today | 68% |  |
| 55 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 92% | today | 91% |  |
| 56 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 76% | 2d ago | 78% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 57 | [ ] | Fable - The Lost Chapters (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 84% | 1d ago | 83% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 58 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 63% | today | 63% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 59 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (46%) | 81% | 1d ago | 80% |  |
| 60 | [ ] | Last Epoch (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 76% | today | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 61 | [ ] | Resident Evil 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 86% | today | 86% |  |
| 62 | [ ] | 7 Days to Die (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 87% | today | 88% |  |
| 63 | [ ] | Grand Theft Auto V (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 91% | 1d ago | 90% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 64 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 75% | today | 73% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 65 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 62% | 5d ago | 65% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 66 | [ ] | Milki Delivery (STEAM) | 14 | 20 | 70% (last 20) | Does not open (56%) | 94% | today | 94% |  |
| 67 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (71%) | 96% | 1d ago | 96% |  |
| 68 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 82% | today | 85% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 69 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 10 | 20 | 50% (last 20) | Does not open (58%) | 81% | 3d ago | 85% |  |
| 70 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (96%) | 95% | 3d ago | 98% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 71 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 90% | 1d ago | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 72 | [ ] | Stumble Guys (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 60% | today | 60% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 73 | [ ] | Dumpster Gang (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 84% | today | 88% |  |
| 74 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 84% | 1d ago | 85% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 75 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 73% | 4d ago | 73% |  |
| 76 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 74% | today | 76% |  |
| 77 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 92% | 6d ago | 92% |  |
| 78 | [ ] | DiRT Rally 2.0 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 85% | 1d ago | 85% |  |
| 79 | [ ] | Borderlands 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 73% | 1d ago | 72% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 80 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Controller issues (47%) | 75% | today | 70% |  |
| 81 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 61% | 2d ago | 56% |  |
| 82 | [ ] | Slow Roads (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | 69% | today | 73% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 83 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 16 | 20 | 80% (last 20) | No graphics (48%) | 92% | 1d ago | 91% |  |
| 84 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (93%) | 87% | 2d ago | 87% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 85 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (68%) | 83% | 6d ago | 90% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 86 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 66% | 4d ago | 63% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 87 | [ ] | Yakuza: Like a Dragon (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 67% | today | 68% |  |
| 88 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (77%) | 97% | 1d ago | 97% |  |
| 89 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 81% | today | 81% |  |
| 90 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 76% | today | 77% |  |
| 91 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 1d ago | 100% |  |
| 92 | [ ] | Mortal Kombat 11 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (74%) | 71% | today | 69% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 93 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 83% | 5d ago | n/a |  |
| 94 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 80% | 2d ago | 80% |  |
| 95 | [ ] | Deponia (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 89% | 1d ago | 89% |  |
| 96 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 22 | 44 | 50% (since fix) | Does not open (79%) | 72% | today | 71% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 97 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 68% | 1d ago | 70% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 98 | [ ] | Mafia: Definitive Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 71% | today | 72% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 99 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (56%) | 71% | 11d ago | 69% |  |
| 100 | [ ] | Overcooked! 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (93%) | 73% | 1d ago | 73% |  |
| 101 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 80% | 4d ago | 81% |  |
| 102 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 92% | 2d ago | 91% |  |
| 103 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 63% | 10d ago | 62% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 104 | [ ] | Peggle Deluxe (STEAM) | 14 | 27 | 52% (since fix) | Does not open (85%) | 80% | 3d ago | 81% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 105 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 7d ago | 82% |  |
| 106 | [ ] | Rez Infinite (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 82% | 2d ago | 79% |  |
| 107 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (56%) | 64% | 1d ago | 60% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 108 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (77%) | 72% | 5d ago | 74% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 109 | [ ] | Astral Party  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 89% | 2d ago | 88% |  |
| 110 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (50%) | 77% | today | 83% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 111 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 100% | 5d ago | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 112 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 83% | 8d ago | 85% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 113 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 12 | 20 | 60% (last 20) | Does not open (50%) | 79% | 1d ago | 82% |  |
| 114 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 79% | 1d ago | 79% |  |
| 115 | [ ] | Cyberpunk 2077 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 77% | today | 76% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 116 | [ ] | Palia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 87% | today | 83% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 117 | [ ] | Street Fighter™ 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 81% | today | 83% |  |
| 118 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 92% | 4d ago | 93% |  |
| 119 | [ ] | Stardew Valley (GOG) | 10 | 20 | 50% (last 20) | Controller issues (61%) | 65% | today | 71% |  |
| 120 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 76% | 7d ago | 80% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 121 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 64% | 26d ago | 64% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 122 | [ ] | Minecraft Dungeons II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 81% | 1d ago | 80% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 123 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 70% | 3d ago | 68% |  |
| 124 | [ ] | Rune Factory 3 Special (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 93% | 3d ago | 96% |  |
| 125 | [ ] | Disgaea 5 Complete (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 90% | 3d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 126 | [ ] | Black Mesa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 88% | 1d ago | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 127 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 62% | 12d ago | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 128 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 83% | 3d ago | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 129 | [ ] | Digimon Survive (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (84%) | 96% | today | 96% |  |
| 130 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 68% | 1d ago | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 131 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 73% | 4d ago | 70% |  |
| 132 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 63% | today | 67% |  |
| 133 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 84% | 4d ago | 82% |  |
| 134 | [ ] | KINGDOM HEARTS HD 2.8 Final Chapter Prologue (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 91% | 1d ago | 90% |  |
| 135 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 69% | 3d ago | 69% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 136 | [ ] | Heartopia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 95% | 1d ago | 95% |  |
| 137 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 94% | 7d ago | 93% |  |
| 138 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (67%) | 81% | 2d ago | 79% |  |
| 139 | [ ] | ONE PIECE: Grand Gourmet (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 96% | 1d ago | 95% |  |
| 140 | [ ] | V Rising (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 70% | 1d ago | 72% |  |
| 141 | [ ] | Dishonored 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 62% | 3d ago | 61% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 142 | [ ] | River City Girls 2 (EPIC) | 12 | 20 | 60% (last 20) | No graphics (64%) | 60% | today | 61% |  |
| 143 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (47%) | 88% | 2d ago | 94% |  |
| 144 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 91% | 2d ago | 90% |  |
| 145 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 78% | 2d ago | 80% |  |
| 146 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (92%) | 86% | 2d ago | 83% |  |
| 147 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 72% | 5d ago | 76% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 148 | [ ] | PAYDAY: The Heist (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 82% | 3d ago | 82% |  |
| 149 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 76% | 1d ago | 79% |  |
| 150 | [ ] | Disney Dreamlight Valley (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 68% | 3d ago | 68% |  |
| 151 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 88% | today | 88% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 152 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (86%) | 77% | 17d ago | 77% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 153 | [ ] | Aliens versus Predator Classic 2000 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (80%) | 75% | today | 79% |  |
| 154 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 82% | 2d ago | 83% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 155 | [ ] | Darksiders (STEAM) | 14 | 20 | 70% (last 20) | Does not open (54%) | 71% | 1d ago | 71% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 156 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 69% | today | 69% |  |
| 157 | [ ] | Assault Android Cactus (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 79% | 1d ago | 75% |  |
| 158 | [ ] | Dead Rising 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 87% | today | 89% |  |
| 159 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 9d ago | 100% |  |
| 160 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 86% | 1d ago | 86% |  |
| 161 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 91% | today | 91% |  |
| 162 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 86% | 3d ago | 86% |  |
| 163 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 64% | 3d ago | 67% |  |
| 164 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 81% | 18d ago | 85% |  |
| 165 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 73% | 8d ago | 75% |  |
| 166 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 79% | 5d ago | 82% |  |
| 167 | [ ] | Football Manager 27 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 88% | today | 88% |  |
| 168 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 73% | 10d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 169 | [ ] | Sonic Superstars (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 85% | today | 86% |  |
| 170 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 70% | today | 72% |  |
| 171 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 79% | 11d ago | 79% |  |
| 172 | [ ] | Opus Magnum (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 85% | today | 85% |  |
| 173 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 92% | 9d ago | 92% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 174 | [ ] | Far Far West (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 71% | 1d ago | 70% |  |
| 175 | [ ] | Gothic 1 Classic (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 76% | 2d ago | 76% |  |
| 176 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 84% | today | 86% |  |
| 177 | [ ] | Okami HD (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (83%) | 95% | 1d ago | 94% |  |
| 178 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 84% | 1d ago | 84% |  |
| 179 | [ ] | Borderlands GOTY (STEAM) | 10 | 20 | 50% (last 20) | Does not open (93%) | 67% | 1d ago | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 180 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | 6d ago | 85% |  |
| 181 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 82% | 3d ago | 84% |  |
| 182 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 96% | 3d ago | 96% |  |
| 183 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 85% | 7d ago | 84% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 184 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 92% | 2d ago | 91% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 185 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (93%) | 70% | 2d ago | 76% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 186 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 71% | 12d ago | 77% |  |
| 187 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (53%) | 82% | 3d ago | 88% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 188 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 65% | today | 67% |  |
| 189 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 67% | 7d ago | 67% |  |
| 190 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 74% | 7d ago | 74% |  |
| 191 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 68% | today | 66% |  |
| 192 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 75% | 2d ago | 73% |  |
| 193 | [ ] | Akane (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 89% | today | 89% |  |
| 194 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (80%) | 86% | 4d ago | 86% |  |
| 195 | [ ] | Metro: Last Light Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (45%) | 71% | 1d ago | 73% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 196 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 92% | 2d ago | 92% |  |
| 197 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 4d ago | 96% |  |
| 198 | [ ] | Metro Exodus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 87% | today | 87% |  |
| 199 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 62% | 2d ago | 59% |  |
| 200 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 77% | 3d ago | 83% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 201 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 89% | 7d ago | 88% |  |
| 202 | [ ] | Dark Sector (STEAM) | 12 | 20 | 60% (last 20) | No graphics (55%) | 90% | today | 89% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 203 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 62% | 9d ago | 62% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 204 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 85% | 21d ago | 82% |  |
| 205 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 63% | 7d ago | 63% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 206 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (67%) | 94% | 6d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 207 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 91% | 17d ago | 90% |  |
| 208 | [ ] | Capcom Arcade Stadium (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 94% | 3d ago | 93% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 209 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 81% | 3d ago | 79% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 210 | [ ] | CICADAMATA" (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 76% | today | 75% |  |
| 211 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (75%) | 67% | 4d ago | 67% |  |
| 212 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (40%) | 62% | 1d ago | 67% |  |
| 213 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 69% | 11d ago | 69% |  |
| 214 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 90% | 7d ago | 90% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 215 | [ ] | SWORN (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 90% | 2d ago | 90% |  |
| 216 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 76% | 8d ago | 87% |  |
| 217 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 73% | today | 75% |  |

## Recently recovered (159)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 672 | 2026-12-04 | 940 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 276 | 2026-12-17 | 472 | 67% |  |
| 3 | [x] | Rocket League® (EPIC) | 266 | 2026-12-31 | 362 | 45% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 4 | [x] | Counter-Strike 2 (STEAM) | 175 | 2026-12-10 | 254 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [x] | Buckshot Roulette (STEAM) | 172 | 2026-12-04 | 415 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 127 | 2026-12-09 | 236 | 74% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | Borderlands 2 (EPIC) | 112 | 2026-12-29 | 140 | 73% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 8 | [x] | Garry's Mod (STEAM) | 103 | 2026-12-14 | 182 | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Catherine Classic (STEAM) | 101 | 2026-12-04 | 164 | 89% |  |
| 10 | [x] | Bully: Scholarship Edition (STEAM) | 77 | 2026-12-11 | 217 | 82% |  |
| 11 | [x] | Just Cause 2 (STEAM) | 77 | 2026-12-24 | 116 | 57% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 12 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 75 | 2026-12-23 | 121 | 76% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [x] | Minecraft Dungeons II (STEAM) | 74 | 2026-12-20 | 94 | 81% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 14 | [x] | Pathogenic (STEAM) | 73 | 2026-12-07 | 206 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 15 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 72 | 2026-12-23 | 90 | 67% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 16 | [x] | Counter-Strike (STEAM) | 65 | 2026-12-31 | 141 | 63% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 17 | [x] | OMORI (STEAM) | 63 | 2026-12-07 | 107 | 39% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 18 | [x] | Cry of Fear (STEAM) | 62 | 2026-12-16 | 92 | 73% |  |
| 19 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 61 | 2026-12-09 | 85 | 87% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 20 | [x] | Welcome to Elderfield (STEAM) | 60 | 2026-12-08 | 106 | 70% |  |
| 21 | [x] | DOOM 3: BFG Edition (STEAM) | 59 | 2026-12-28 | 101 | 65% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 22 | [x] | Sonic Adventure™ 2  (STEAM) | 57 | 2026-12-18 | 111 | 39% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 23 | [x] | MapleStory (STEAM) | 55 | 2026-12-08 | 63 | 83% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 24 | [x] | Last Epoch (STEAM) | 52 | 2026-12-18 | 80 | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 25 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 50 | 2026-12-03 | 76 | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 26 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 44 | 2026-12-06 | 112 | 82% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 27 | [x] | Prototype (STEAM) | 43 | 2026-12-27 | 77 | 65% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 28 | [x] | Until Then (STEAM) | 43 | 2026-12-10 | 74 | 85% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 29 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 43 | 2026-12-08 | 68 | 84% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 30 | [x] | Happy Wheels (STEAM) | 43 | 2026-12-26 | 61 | 62% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 31 | [x] | Hello Kitty Island Adventure (STEAM) | 42 | 2026-12-25 | 125 | 67% |  |
| 32 | [x] | POSTAL 2 (STEAM) | 42 | 2026-12-13 | 94 | 71% |  |
| 33 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 86 | 65% |  |
| 34 | [x] | Peggle Deluxe (STEAM) | 39 | 2026-12-21 | 66 | 80% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 35 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 164 | 93% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 36 | [x] | Mark of the Deep (EPIC) | 38 | 2026-12-13 | 66 | 60% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 37 | [x] | Far Cry® 3 (STEAM) | 38 | 2026-12-19 | 59 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 38 | [x] | Moonstone Island (STEAM) | 37 | 2026-12-21 | 66 | 59% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 39 | [x] | Detroit: Become Human (STEAM) | 37 | 2026-12-24 | 39 | 63% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 40 | [x] | Transistor (STEAM) | 36 | 2026-12-03 | 50 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 41 | [x] | Call of Duty: World at War (STEAM) | 34 | 2026-12-22 | 57 | 82% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 42 | [x] | One More Lawn (STEAM) | 33 | 2026-12-30 | 49 | 61% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 43 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 71 | 84% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 44 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 76 | 80% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 45 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 30 | 2026-12-12 | 114 | 79% |  |
| 46 | [x] | Hi-Fi RUSH (STEAM) | 30 | 2026-12-12 | 72 | 78% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 47 | [x] | Stumble Guys (STEAM) | 29 | 2026-12-30 | 51 | 60% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 48 | [x] | Hollow Knight: Silksong (GOG) | 28 | 2026-12-04 | 76 | 79% |  |
| 49 | [x] | BioShock (2007) (STEAM) | 28 | 2026-12-25 | 70 | 63% |  |
| 50 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 69 | 88% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 51 | [x] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 27 | 2026-12-28 | 68 | 62% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 52 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 49 | 65% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 53 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 38 | 71% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 54 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 27 | 2026-12-27 | 37 | 62% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 55 | [x] | Alien: Isolation (EPIC) | 26 | 2026-12-06 | 83 | 66% |  |
| 56 | [x] | Watch_Dogs (STEAM) | 26 | 2026-12-13 | 51 | 78% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 57 | [x] | Slow Roads (STEAM) | 26 | 2026-12-24 | 48 | 69% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 58 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 43 | 66% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 59 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 92% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 60 | [x] | War Thunder (STEAM) | 26 | 2026-12-30 | 33 | 65% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 61 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 42 | 89% |  |
| 62 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 98 | 48% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 63 | [x] | Doki Doki Literature Club Plus! (EPIC) | 24 | 2026-12-30 | 49 | 63% |  |
| 64 | [x] | Plague Inc: Evolved (STEAM) | 24 | 2026-12-21 | 40 | 67% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 65 | [x] | Black Mesa (STEAM) | 24 | 2026-12-20 | 39 | 88% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 66 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 38 | 83% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 67 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 51 | 73% |  |
| 68 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 25 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 69 | [x] | My Singing Monsters (STEAM) | 23 | 2026-12-31 | 25 | 69% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 70 | [x] | Overcooked! 2 (EPIC) | 22 | 2026-12-04 | 41 | 73% |  |
| 71 | [x] | Supermarket Together (STEAM) | 22 | 2026-12-30 | 28 | 64% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 72 | [x] | Dungeon Rampage Remastered (STEAM) | 22 | 2026-12-23 | 23 | 75% |  |
| 73 | [x] | Deliver At All Costs (EPIC) | 21 | 2026-12-16 | 35 | 85% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 74 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 21 | 2026-12-10 | 27 | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 75 | [x] | GRADIUS origin collection (STEAM) | 21 | 2026-12-13 | 26 | 77% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 76 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 64% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 77 | [x] | Darksiders Warmastered Edition (STEAM) | 20 | 2026-12-07 | 71 | 93% |  |
| 78 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 20 | 2026-12-24 | 31 | 70% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 79 | [x] | One-armed robber (STEAM) | 20 | 2026-12-27 | 31 | 69% |  |
| 80 | [x] | South Park The Fractured But Whole (STEAM) | 20 | 2026-12-30 | 31 | 48% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 81 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 82 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 19 | 2026-12-11 | 55 | 48% |  |
| 83 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 35 | 39% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 84 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 34 | 77% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 85 | [x] | Borderlands GOTY (STEAM) | 19 | 2026-12-23 | 31 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 86 | [x] | Mafia: Definitive Edition (STEAM) | 19 | 2026-12-21 | 26 | 71% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 87 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 78% |  |
| 88 | [x] | LEGO® Worlds (STEAM) | 17 | 2026-12-31 | 39 | 61% |  |
| 89 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 38 | 87% |  |
| 90 | [x] | Rivals of Aether II (STEAM) | 17 | 2026-12-19 | 32 | 69% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 91 | [x] | Grim Dawn (GOG) | 17 | 2026-12-31 | 30 | 62% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 92 | [x] | Darksiders (STEAM) | 17 | 2026-12-16 | 24 | 71% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 93 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 79% |  |
| 94 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-30 | 24 | 82% |  |
| 95 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 62% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 96 | [x] | Half-Life: Blue Shift (STEAM) | 17 | 2026-12-21 | 20 | 72% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 97 | [x] | STAR WARS™ Republic Commando (STEAM) | 17 | 2026-12-16 | 20 | 72% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 98 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 16 | 2026-12-09 | 32 | 54% |  |
| 99 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 29 | 84% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 100 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 81% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 101 | [x] | Saints Row IV Re-Elected (EPIC) | 15 | 2026-12-08 | 48 | 84% |  |
| 102 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 15 | 2026-12-05 | 46 | 68% |  |
| 103 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 46 | 87% |  |
| 104 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 27 | 79% |  |
| 105 | [x] | Metro: Last Light Complete Edition (STEAM) | 15 | 2026-12-16 | 25 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 106 | [x] | No More Heroes (STEAM) | 15 | 2026-12-07 | 25 | 85% |  |
| 107 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 64% |  |
| 108 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 23 | 85% |  |
| 109 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 110 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 111 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 2026-12-20 | 20 | 73% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 112 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 35 | 47% |  |
| 113 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-30 | 33 | 73% |  |
| 114 | [x] | Goat Simulator (STEAM) | 14 | 2026-12-09 | 31 | 61% |  |
| 115 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 25 | 67% |  |
| 116 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 117 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 92% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 118 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 119 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 120 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 121 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 42 | 82% |  |
| 122 | [x] | River City Girls 2 (EPIC) | 13 | 2026-12-31 | 29 | 60% |  |
| 123 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 29 | 25% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 124 | [x] | Sol Cesto (STEAM) | 13 | 2026-12-08 | 28 | 53% |  |
| 125 | [x] | STAR WARS™ Episode I: Racer (GOG) | 13 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 126 | [x] | My Summer Car (STEAM) | 13 | 2026-12-30 | 26 | 65% |  |
| 127 | [x] | No Socks RPG (STEAM) | 13 | 2026-12-22 | 26 | 86% |  |
| 128 | [x] | STEINS;GATE RE:BOOT (STEAM) | 13 | 2026-12-20 | 21 | 79% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 129 | [x] | Hitman 2: Silent Assassin (STEAM) | 13 | 2026-12-28 | 20 | 72% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 130 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 12 | 2026-12-11 | 26 | 62% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 131 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 23 | 74% |  |
| 132 | [x] | Dark Sector (STEAM) | 12 | 2026-12-04 | 21 | 90% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 133 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 134 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-29 | 20 | 62% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 135 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 136 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 20 | 75% |  |
| 137 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 138 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 30 | 76% |  |
| 139 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 24 | 85% |  |
| 140 | [x] | Antichamber (STEAM) | 11 | 2026-12-26 | 23 | 62% |  |
| 141 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 11 | 2026-12-24 | 21 | 90% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 142 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 143 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 91% |  |
| 144 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 145 | [x] | Asphalt Legends  (STEAM) | 10 | 2026-12-22 | 26 | 55% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 146 | [x] | Barotrauma (STEAM) | 10 | 2026-12-29 | 26 | 50% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 147 | [x] | CrossCode (GOG) | 10 | 2026-12-16 | 22 | 80% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 148 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 149 | [x] | Brothers - A Tale of Two Sons (EPIC) | 9 | 2026-12-16 | 21 | 86% |  |
| 150 | [x] | Faster Than Light (EPIC) | 9 | 2026-12-17 | 20 | 90% |  |
| 151 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 152 | [x] | Outbound (STEAM) | 9 | 2026-12-21 | 20 | n/a |  |
| 153 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 27 | 95% |  |
| 154 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 155 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 23 | 88% |  |
| 156 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 157 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 5 | 2026-12-04 | 22 | 78% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 158 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 29 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
| 159 | [x] | Yakuza 3 Remastered (STEAM) | 1 | 2026-12-29 | 21 | 100% |  |
