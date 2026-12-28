# GameNative compatibility worklist

Generated: `2026-12-28T04:15:11.764Z` · Ratings since: `2026-09-29T04:15:11.764Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 101 |
| Fix shipped, waiting for ratings | 5 |
| First launch fails | 215 |
| Mixed | 381 |
| Works | 1039 |
| Total | 1835 |

## Does not work (94)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 493 | 619 | 80% (since fix) | Does not open (90%) | 51% | today | 51% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 77 | 82 | 94% (14d) | Does not open (79%) | 24% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Silver Palace (EPIC) | 68 | 70 | 97% (14d) | Does not open (89%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | Path of Exile 2 (STEAM) | 54 | 67 | 81% (14d) | Does not open (80%) | 58% | today | 59% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 5 | [ ] | ELDEN RING (STEAM) | 87 | 93 | 94% (since fix) | Does not open (89%) | 55% | today | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | The Witcher: Enhanced Edition (GOG) | 30 | 30 | 100% (14d) | Does not open (75%) | 13% | 4d ago | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 7 | [ ] | BioShock (STEAM) | 28 | 35 | 80% (14d) | Does not open (57%) | 42% | 9d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 28 | 34 | 82% (14d) | Does not open (86%) | 49% | today | 47% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [ ] | Phasmophobia (STEAM) | 23 | 26 | 88% (14d) | Does not open (80%) | 33% | today | 31% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 10 | [x] 2026-10-18 | Project Zomboid (STEAM) | 117 | 142 | 82% (since fix) | Does not open (72%) | 32% | 1d ago | 33% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 11 | [ ] | Dead by Daylight (STEAM) | 41 | 56 | 73% (since fix) | Does not open (85%) | 51% | today | 51% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 12 | [ ] | Sifu (EPIC) | 18 | 24 | 75% (14d) | Does not open (83%) | 49% | today | 45% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 13 | [ ] | Bloons TD 6 (EPIC) | 18 | 25 | 72% (14d) | Does not open (89%) | 31% | today | 29% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 14 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 16 | 22 | 73% (14d) | Does not open (80%) | 43% | 1d ago | 40% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 15 | [ ] | VRChat (STEAM) | 29 | 35 | 83% (since fix) | Does not open (84%) | 28% | today | 28% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 16 | [ ] | Hogwarts Legacy (EPIC) | 19 | 20 | 95% (last 20) | Does not open (84%) | 24% | today | 19% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 17 | [ ] | Saints Row 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 35% | 1d ago | 38% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 18 | [ ] | eFootball™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 51% | today | 52% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 19 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 26 | 36 | 72% (since fix) | Controller issues (52%) | 58% | today | 58% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 20 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 20% | today | 16% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 21 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 54% | 3d ago | 57% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 22 | [ ] | Order of the Sinking Star (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 51% | 1d ago | 49% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 23 | [ ] | [REDACTED] (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 28% | 3d ago | 28% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 24 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (76%) | 35% | 2d ago | 30% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 25 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 59% | 5d ago | 52% |  |
| 26 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | 48% | 1d ago | 47% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 27 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 33% | 3d ago | 34% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 28 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 35% | today | 35% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 29 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 4% | today | 4% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 30 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 18% | 11d ago | 20% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 31 | [ ] | Backpack Hero (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 28% | 2d ago | 25% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 32 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 32% | today | 29% | [#606](https://github.com/GameNative/gamenative-compat/issues/606) |
| 33 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 18% | 1d ago | 18% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 34 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 42% | today | 48% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 35 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (70%) | 15% | 2d ago | 17% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 36 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 24% | 1d ago | 25% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 37 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 17 | 76% (since fix) | Does not open (73%) | 42% | today | 39% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 38 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (87%) | 0% | 5d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 39 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 19% | 4d ago | 20% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 40 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 36% | 15d ago | 40% | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 41 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 50% | 1d ago | 45% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 42 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 47% | 2d ago | 47% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 43 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 50% | 3d ago | 52% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 44 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 14% | 21d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 45 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 20% | 2d ago | 20% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 46 | [ ] | Rayman Legends (STEAM) | 9 | 11 | 82% (since fix) | Does not open (93%) | 20% | 2d ago | 20% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 47 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 27% | 2d ago | 28% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 48 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 28% | 19d ago | 25% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 49 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 38% | 2d ago | 28% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 50 | [ ] | Blood West (EPIC) | 17 | 20 | 85% (last 20) | Does not open (71%) | 41% | today | 37% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 51 | [ ] | Astral Ascent (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 23% | today | 11% | [#607](https://github.com/GameNative/gamenative-compat/issues/607) |
| 52 | [ ] | Dead Island 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 38% | 2d ago | 32% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 53 | [ ] | Counter-Strike:Global Offensive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 45% | today | 44% |  |
| 54 | [ ] | MudRunner (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 31% | 1d ago | 21% | [#608](https://github.com/GameNative/gamenative-compat/issues/608) |
| 55 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 15% | 18d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 56 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 15 | 73% (since fix) | Does not open (85%) | 55% | 2d ago | 53% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 57 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 59% | 15d ago | 56% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 58 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 43% | 4d ago | 43% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 59 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | 5d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 60 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 15% | 44d ago | 17% | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 61 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 9% | 7d ago | 7% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 62 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (80%) | 17% | 5d ago | 15% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 63 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 57% | 6d ago | 57% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 64 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 21% | 3d ago | 22% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 65 | [ ] | AK-xolotl: Together (EPIC) | 19 | 20 | 95% (last 20) | Does not open (78%) | 13% | today | 14% |  |
| 66 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 1d ago | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 67 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 27% | 1d ago | 28% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 68 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 44% | 7d ago | 41% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 69 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 5d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 70 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | 17% | 3d ago | 19% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 71 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (71%) | 8% | 12d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 72 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 25% | 3d ago | 25% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 73 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (59%) | 54% | 6d ago | 46% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 74 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (79%) | 26% | 6d ago | 27% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 75 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 19% | 2d ago | 13% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 76 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 17% | 28d ago | 18% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 77 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 23% | today | 23% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 78 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 50% | today | 53% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 79 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 25% | 10d ago | 25% | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 80 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 17% | 6d ago | 11% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 81 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 6% | 15d ago | 8% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 82 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 50% | 4d ago | 46% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 83 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (95%) | 12% | 4d ago | 8% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 84 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 13% | 1d ago | 11% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 85 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (77%) | 0% | 3d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 86 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 15% | 9d ago | 9% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 87 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 33% | today | 30% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 88 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 0% | 5d ago | 0% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 89 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 42% | 2d ago | 40% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 90 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 31% | 13d ago | 31% | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 91 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (61%) | 39% | 2d ago | 40% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 92 | [ ] | Wizard101 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 54% | today | 53% |  |
| 93 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 42% | 3d ago | 37% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 94 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 17% | 1d ago | 19% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |

## Probably does not work (101)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 34 | 54 | 63% (14d) | Does not open (88%) | 54% | today | 51% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | Car Park Capital (STEAM) | 21 | 22 | 95% (14d) | No graphics (64%) | n/a | today | n/a |  |
| 3 | [ ] | The Sims™ 4 (STEAM) | 53 | 81 | 65% (since fix) | Does not open (88%) | 59% | today | 59% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 4 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 5 | [ ] | Horizon Chase Turbo (EPIC) | 12 | 21 | 57% (14d) | Does not open (85%) | 43% | today | 36% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 6 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 41% | 1d ago | 39% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 7 | [ ] | Control (EPIC) | 12 | 20 | 60% (last 20) | Does not open (55%) | 52% | today | 51% |  |
| 8 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 29d ago | n/a |  |
| 9 | [ ] | BeamNG.drive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 54% | today | 52% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 10 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 54% | today | 54% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 11 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 54% | 4d ago | 51% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 12 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 28% | 1d ago | 29% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 13 | [ ] | Bread and Fred (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 46% | today | 40% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 25 | 41 | 61% (since fix) | Does not open (75%) | 39% | today | 42% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [ ] | Injustice™ 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 56% | today | 53% |  |
| 16 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 52% | 3d ago | 52% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 17 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (74%) | 41% | today | 38% |  |
| 18 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 48% | 1d ago | 56% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 19 | [ ] | Borderlands 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 59% | today | 62% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 20 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 35% | today | 28% |  |
| 21 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (59%) | 55% | today | 53% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 22 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 5d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 23 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 48% | 2d ago | 49% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 24 | [ ] | LEGO® Worlds (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 56% | today | 50% |  |
| 25 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (57%) | 32% | today | 27% |  |
| 26 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 46% | 2d ago | 47% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 27 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 55d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 28 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 7d ago | n/a |  |
| 29 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 10 | 20 | 50% (last 20) | Does not open (98%) | 50% | today | 50% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 30 | [ ] | Max Payne 3 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (83%) | 40% | 4d ago | 41% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 31 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 9d ago | n/a |  |
| 32 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 9d ago | n/a |  |
| 33 | [ ] | Super Meat Boy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 40% | today | 38% |  |
| 34 | [ ] | South Park The Fractured But Whole (STEAM) | 9 | 17 | 53% (since fix) | Does not open (88%) | 43% | today | 41% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 35 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (59%) | 33% | 2d ago | 35% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 36 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Controller issues (43%) | 51% | today | 49% |  |
| 37 | [ ] | Mafia II (Classic) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 30% | today | 34% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 38 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 48% | 3d ago | 48% |  |
| 39 | [ ] | The Witcher 3: Wild Hunt — Remastered (GOG) | 10 | 20 | 50% (last 20) | Does not open (53%) | 53% | today | 52% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 40 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 9d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 41 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (50%) | n/a | 37d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 42 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | n/a | 14d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 43 | [ ] | Diablo® IV (STEAM) | 17 | 26 | 65% (since fix) | Does not open (72%) | 46% | today | 48% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 44 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | 1d ago | n/a |  |
| 45 | [ ] | The Isle (STEAM) | 6 | 11 | 55% (since fix) | Does not open (70%) | 40% | today | 45% |  |
| 46 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 44d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 47 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 10d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 48 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (54%) | 59% | 3d ago | 57% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 49 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 62d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 50 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 1d ago | n/a |  |
| 51 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 31d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 52 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | n/a | 12d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 53 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 8d ago | n/a |  |
| 54 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 13d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 55 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 11d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 56 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (86%) | n/a | 2d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 57 | [ ] | Sol Cesto (EPIC) | 16 | 20 | 80% (last 20) | Does not open (56%) | n/a | 2d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 58 | [ ] | Salt and Sanctuary (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 35% | 3d ago | 25% |  |
| 59 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 26d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 60 | [ ] | PAYDAY: The Heist (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | n/a | today | n/a |  |
| 61 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 49% | today | 50% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 62 | [ ] | Sorry We're Closed (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 29% | 4d ago | 27% |  |
| 63 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 8d ago | n/a |  |
| 64 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 32d ago | n/a |  |
| 65 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 19d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 66 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 13d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 67 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 28% | today | 30% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 68 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 27% | 7d ago | 29% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 69 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 58% | 5d ago | 59% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 70 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 2d ago | n/a |  |
| 71 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (69%) | 53% | 6d ago | 50% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 72 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 25% | 3d ago | 22% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 73 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 50% | 14d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 74 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | n/a | 4d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 75 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 29d ago | n/a |  |
| 76 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 26d ago | n/a |  |
| 77 | [ ] | Eastern Exorcist (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 45% | 3d ago | 45% |  |
| 78 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 47d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 79 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 21d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 80 | [ ] | Maneater (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 33% | today | 29% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 81 | [ ] | My Summer Car (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 56% | 2d ago | 62% |  |
| 82 | [ ] | Overwatch® (STEAM) | 11 | 18 | 61% (since fix) | Does not open (72%) | 42% | today | 42% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 83 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 45% | 11d ago | 48% |  |
| 84 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 21d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 85 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (33%) | n/a | 10d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 86 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 47% | today | 38% |  |
| 87 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 42% | 1d ago | 42% |  |
| 88 | [ ] | Dying Light (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | 59% | today | 54% |  |
| 89 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | 2d ago | n/a |  |
| 90 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 59% | 6d ago | 65% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 91 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | 5d ago | n/a |  |
| 92 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 32% | 4d ago | 26% |  |
| 93 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 45% | 12d ago | 44% |  |
| 94 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 5d ago | n/a |  |
| 95 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 5d ago | n/a |  |
| 96 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 2d ago | n/a |  |
| 97 | [ ] | Look Outside (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 98 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (91%) | 42% | 6d ago | 39% |  |
| 99 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | n/a | 19d ago | n/a |  |
| 100 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 5d ago | n/a |  |
| 101 | [ ] | Barotrauma (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 48% | today | 44% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |

## Fix shipped, waiting for ratings (5)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 4 | 3 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 8d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 8 | 7 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 14d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 5 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 8 | 5 | 1d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (215)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 73 | 113 | 65% (14d) | Does not open (73%) | 90% | today | 90% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 64 | 98 | 65% (14d) | Does not open (59%) | 94% | today | 95% |  |
| 3 | [ ] | Terraria (STEAM) | 62 | 99 | 63% (14d) | Does not open (53%) | 67% | today | 69% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 111 | 192 | 58% (since fix) | Does not open (52%) | 72% | today | 70% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 55 | 77 | 71% (14d) | Does not open (57%) | 85% | today | 84% |  |
| 6 | [ ] | Grand Theft Auto V Legacy (STEAM) | 204 | 271 | 75% (since fix) | Does not open (87%) | 83% | today | 83% |  |
| 7 | [ ] | Call of Duty: Black Ops III (STEAM) | 37 | 45 | 82% (14d) | Does not open (85%) | 67% | today | 66% |  |
| 8 | [ ] | Catherine Classic (STEAM) | 36 | 48 | 75% (14d) | No graphics (42%) | 91% | 1d ago | 90% |  |
| 9 | [ ] | Valheim (STEAM) | 128 | 213 | 60% (since fix) | Does not open (51%) | 84% | today | 84% |  |
| 10 | [ ] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 32 | 62 | 52% (14d) | Does not open (65%) | 83% | today | 83% |  |
| 11 | [ ] | Half-Life (STEAM) | 32 | 61 | 52% (14d) | Does not open (58%) | 79% | today | 79% |  |
| 12 | [ ] | Baldur's Gate 3 (STEAM) | 30 | 48 | 63% (14d) | Does not open (75%) | 76% | today | 77% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 24 | 30 | 80% (14d) | Does not open (55%) | 93% | 1d ago | 94% |  |
| 14 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 23 | 37 | 62% (14d) | Does not open (78%) | 61% | today | 59% |  |
| 15 | [ ] | Red Dead Redemption 2 (STEAM) | 87 | 144 | 60% (since fix) | Does not open (90%) | 81% | today | 82% |  |
| 16 | [ ] | Tetris® Effect: Connected (STEAM) | 20 | 39 | 51% (14d) | Does not open (67%) | 93% | today | 92% |  |
| 17 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 20 | 22 | 91% (14d) | Does not open (88%) | 76% | 1d ago | 78% |  |
| 18 | [ ] | The Forest (STEAM) | 19 | 25 | 76% (14d) | Does not open (63%) | 87% | today | 88% |  |
| 19 | [ ] | ROB RUN (STEAM) | 19 | 33 | 58% (14d) | Does not open (75%) | 76% | today | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 20 | [ ] | Assetto Corsa (STEAM) | 18 | 32 | 56% (14d) | Does not open (48%) | 70% | today | 71% |  |
| 21 | [ ] | Counter-Strike 2 (STEAM) | 87 | 142 | 61% (since fix) | Does not open (67%) | 63% | today | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 22 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 17 | 33 | 52% (14d) | Does not open (50%) | 92% | today | 93% |  |
| 23 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 17 | 21 | 81% (14d) | Controller issues (35%) | 67% | 1d ago | 64% |  |
| 24 | [ ] | Factorio (STEAM) | 16 | 28 | 57% (14d) | Does not open (46%) | 84% | today | 85% |  |
| 25 | [ ] | Team Fortress 2 (STEAM) | 16 | 25 | 64% (14d) | Does not open (66%) | 69% | today | 70% |  |
| 26 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 16 | 23 | 70% (14d) | Does not open (51%) | 74% | today | 77% |  |
| 27 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (55%) | 93% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 28 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 15 | 28 | 54% (14d) | Does not open (59%) | 86% | today | 86% |  |
| 29 | [ ] | Graveyard Keeper (EPIC) | 15 | 25 | 60% (14d) | Does not open (85%) | 65% | today | 63% |  |
| 30 | [ ] | Hogwarts Legacy (STEAM) | 32 | 62 | 52% (since fix) | Does not open (78%) | 60% | today | 62% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 31 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (68%) | 81% | 3d ago | 81% |  |
| 32 | [ ] | Devil May Cry 5 (STEAM) | 13 | 26 | 50% (14d) | Does not open (88%) | 73% | today | 73% |  |
| 33 | [ ] | Grand Theft Auto: Vice City (STEAM) | 16 | 20 | 80% (last 20) | Does not open (41%) | 64% | 1d ago | 63% |  |
| 34 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 95% | 2d ago | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 35 | [ ] | Garry's Mod (STEAM) | 44 | 88 | 50% (since fix) | Does not open (77%) | 69% | today | 71% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 36 | [ ] | Rocket League (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 73% | 1d ago | 72% |  |
| 37 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 86% | 1d ago | 87% |  |
| 38 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 60% | 1d ago | 59% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 39 | [ ] | Dead Space (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 70% | today | 69% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 40 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (43%) | 74% | 1d ago | 72% |  |
| 41 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 73% | 1d ago | 71% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 42 | [ ] | Control Ultimate Edition (STEAM) | 10 | 20 | 50% (14d) | Does not open (60%) | 71% | 2d ago | 72% |  |
| 43 | [ ] | Door Kickers: Action Squad (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 97% | 1d ago | 96% |  |
| 44 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 95% | 4d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 45 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 75% | today | 80% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 46 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | 96% | today | 95% |  |
| 47 | [ ] | Deadlock (STEAM) | 14 | 20 | 70% (last 20) | Does not open (51%) | 75% | today | 76% |  |
| 48 | [ ] | Grand Theft Auto V (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 89% | today | 88% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 49 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 86% | 1d ago | 87% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 50 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 65% | 2d ago | 68% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 51 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 68% | 1d ago | 67% |  |
| 52 | [ ] | One More Lawn (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 61% | today | 58% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 53 | [ ] | 7 Days to Die (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 86% | 1d ago | 88% |  |
| 54 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 80% | today | 83% |  |
| 55 | [ ] | Dumpster Gang (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 86% | today | 89% |  |
| 56 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (71%) | 92% | today | 94% |  |
| 57 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 69% | today | 65% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 58 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 88% | 1d ago | 89% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 59 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 91% | 4d ago | 92% |  |
| 60 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (42%) | 79% | today | 77% |  |
| 61 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (97%) | 95% | today | 98% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 62 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 60% | 3d ago | 59% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 63 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 76% | today | 75% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 64 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 73% | today | 70% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 65 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 75% | 2d ago | 77% |  |
| 66 | [ ] | Far Cry 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 79% | 2d ago | 79% |  |
| 67 | [ ] | Alabaster Dawn (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (37%) | 69% | today | 67% |  |
| 68 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (45%) | 67% | 1d ago | 68% |  |
| 69 | [ ] | Fable - The Lost Chapters (STEAM) | 14 | 20 | 70% (last 20) | Does not open (43%) | 84% | 2d ago | 85% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 70 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 85% | 4d ago | 86% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 71 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 88% | 3d ago | 92% |  |
| 72 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (94%) | 97% | 1d ago | 97% |  |
| 73 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 63% | 2d ago | 58% |  |
| 74 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 65% | today | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 75 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (55%) | 88% | 2d ago | 91% |  |
| 76 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 67% | 3d ago | n/a |  |
| 77 | [ ] | Milki Delivery (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 95% | 1d ago | 94% |  |
| 78 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 67% | 13d ago | 71% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 79 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 62% | 4d ago | 61% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 80 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (89%) | 85% | today | 84% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 81 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 5d ago | 100% |  |
| 82 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (73%) | 87% | 3d ago | 95% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 83 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 62% | 1d ago | 58% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 84 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (81%) | 94% | today | 97% |  |
| 85 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 84% | 1d ago | 87% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 86 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 93% | 2d ago | 90% |  |
| 87 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 22 | 43 | 51% (since fix) | Does not open (75%) | 75% | 2d ago | 73% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 88 | [ ] | DAEMON X MACHINA (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 67% | today | 66% |  |
| 89 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 66% | 7d ago | 67% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 90 | [ ] | Astral Party  (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 86% | 4d ago | 85% |  |
| 91 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (60%) | 70% | 8d ago | 66% |  |
| 92 | [ ] | Overcooked! 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (93%) | 73% | today | 71% |  |
| 93 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 80% | 1d ago | 79% |  |
| 94 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 84% | 2d ago | 84% |  |
| 95 | [ ] | Peggle Deluxe (STEAM) | 14 | 27 | 52% (since fix) | Does not open (86%) | 76% | today | 74% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 96 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 85% | 4d ago | 83% |  |
| 97 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 62% | 14d ago | 67% |  |
| 98 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 70% | 7d ago | 74% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 99 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 76% | 2d ago | 77% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 100 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 69% | 2d ago | 74% |  |
| 101 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 91% | 1d ago | 88% |  |
| 102 | [ ] | Bad Cheese (EPIC) | 13 | 20 | 65% (last 20) | Does not open (94%) | 60% | 1d ago | 58% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 103 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (60%) | 92% | 3d ago | 96% |  |
| 104 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 82% | today | 77% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 105 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 100% | 2d ago | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 106 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 77% | 5d ago | 81% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 107 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 91% | 1d ago | 92% |  |
| 108 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 60% | today | 60% |  |
| 109 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (37%) | 64% | 5d ago | 69% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 110 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 68% | today | 73% |  |
| 111 | [ ] | Rune Factory 3 Special (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 91% | today | 95% |  |
| 112 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 75% | 4d ago | 83% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 113 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 75% | 23d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 114 | [ ] | GRADIUS origin collection (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (50%) | 81% | today | 87% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 115 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 69% | today | 67% |  |
| 116 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 86% | 3d ago | 94% |  |
| 117 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 75% | 1d ago | 76% |  |
| 118 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 80% | today | 81% |  |
| 119 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 67% | 9d ago | 73% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 120 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 88% | today | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 121 | [ ] | Disgaea 5 Complete (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 91% | today | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 122 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 62% | 1d ago | 55% |  |
| 123 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 61% | 1d ago | 57% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 124 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 77% | 20d ago | 79% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 125 | [ ] | Minecraft Dungeons II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 76% | 1d ago | 77% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 126 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 80% | 2d ago | 79% |  |
| 127 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 80% | 7d ago | 82% |  |
| 128 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 81% | 1d ago | 80% |  |
| 129 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (92%) | 86% | today | 82% |  |
| 130 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 90% | 4d ago | 91% |  |
| 131 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (74%) | 78% | 9d ago | 82% |  |
| 132 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 70% | 1d ago | 77% |  |
| 133 | [ ] | Dishonored 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 70% | today | 68% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 134 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 74% | 8d ago | 74% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 135 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 66% | 5d ago | 66% |  |
| 136 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 89% | today | 89% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 137 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 75% | 2d ago | 80% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 138 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 65% | 4d ago | 71% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 139 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (69%) | 79% | today | 73% |  |
| 140 | [ ] | Disney Dreamlight Valley (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 66% | today | 65% |  |
| 141 | [ ] | V Rising (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 68% | 3d ago | 66% |  |
| 142 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | 72% | 30d ago | 76% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 143 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 78% | 1d ago | 80% |  |
| 144 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 85% | today | 83% |  |
| 145 | [ ] | Rez Infinite (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | 76% | 3d ago | 76% |  |
| 146 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 81% | 14d ago | 87% |  |
| 147 | [ ] | Gothic 1 Classic (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 76% | today | 76% |  |
| 148 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (55%) | 76% | 6d ago | 79% |  |
| 149 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 6d ago | 100% |  |
| 150 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (82%) | 96% | today | 96% |  |
| 151 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 90% | 1d ago | 89% |  |
| 152 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 88% | 1d ago | 87% |  |
| 153 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 86% | today | 85% |  |
| 154 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 61% | today | 64% |  |
| 155 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 83% | 15d ago | 86% |  |
| 156 | [ ] | Freedom Planet (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (75%) | 93% | today | 93% |  |
| 157 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 75% | 5d ago | 73% |  |
| 158 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 81% | 2d ago | 84% |  |
| 159 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 75% | 15d ago | 71% |  |
| 160 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (88%) | 81% | 14d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 161 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (60%) | 83% | today | 85% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 162 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 68% | 3d ago | 67% |  |
| 163 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 90% | 6d ago | 86% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 164 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 67% | 2d ago | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 165 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | 3d ago | 85% |  |
| 166 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 67% | 7d ago | 80% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 167 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 76% | 8d ago | 81% |  |
| 168 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 68% | today | 70% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 169 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 84% | 5d ago | 84% |  |
| 170 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (56%) | 82% | 4d ago | 85% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 171 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 75% | 15d ago | 73% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 172 | [ ] | Okami HD (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (78%) | 95% | today | 94% |  |
| 173 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 84% | today | 85% |  |
| 174 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 100% | today | 100% |  |
| 175 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 95% | 7d ago | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 176 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 75% | 10d ago | 75% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 177 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 91% | 14d ago | 90% |  |
| 178 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 72% | 2d ago | 68% |  |
| 179 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 9d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 180 | [ ] | Darksiders (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 74% | today | 74% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 181 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 6d ago | 70% |  |
| 182 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 69% | 9d ago | 67% |  |
| 183 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (53%) | 89% | today | 90% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 184 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 67% | 2d ago | 75% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 185 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 71% | 4d ago | 71% |  |
| 186 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 75% | 4d ago | 76% |  |
| 187 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 1d ago | 96% |  |
| 188 | [ ] | Black Mesa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 79% | today | 88% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 189 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 68% | 4d ago | 66% |  |
| 190 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 86% | today | 85% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 191 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 89% | 4d ago | 88% |  |
| 192 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 85% | 1d ago | 86% |  |
| 193 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 72% | 9d ago | 71% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 194 | [ ] | Assault Android Cactus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 74% | 4d ago | 73% |  |
| 195 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 76% | 2d ago | 73% |  |
| 196 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (82%) | 75% | 1d ago | 79% |  |
| 197 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 86% | 18d ago | 88% |  |
| 198 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 93% | 5d ago | 88% |  |
| 199 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 71% | 4d ago | 70% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 200 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 82% | 14d ago | n/a |  |
| 201 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 11 | 20 | 55% (last 20) | Does not open (45%) | 79% | 4d ago | 82% |  |
| 202 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 64% | 6d ago | 64% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 203 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (69%) | 80% | 3d ago | 94% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 204 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 92% | today | 92% |  |
| 205 | [ ] | Capcom Arcade Stadium (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 93% | today | 91% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 206 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 79% | today | 80% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 207 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (75%) | 81% | 1d ago | 80% |  |
| 208 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 77% | 16d ago | 77% |  |
| 209 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 81% | 8d ago | 81% |  |
| 210 | [ ] | Far Far West (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 74% | 3d ago | 73% |  |
| 211 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 69% | 5d ago | 75% |  |
| 212 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 88% | today | 83% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 213 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 62% | 2d ago | 58% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 214 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 83% | 4d ago | 83% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 215 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 65% | 1d ago | 62% |  |

## Recently recovered (165)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 692 | 2026-12-04 | 957 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 266 | 2026-12-17 | 465 | 67% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 175 | 2026-12-10 | 257 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 171 | 2026-12-04 | 413 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 159 | 76% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 130 | 2026-12-09 | 239 | 73% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 124 | 2026-12-06 | 165 | 59% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Hogwarts Legacy (STEAM) | 123 | 2026-12-27 | 192 | 60% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 9 | [x] | Catherine Classic (STEAM) | 114 | 2026-12-04 | 181 | 91% |  |
| 10 | [x] | Garry's Mod (STEAM) | 99 | 2026-12-14 | 179 | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | Just Cause 2 (STEAM) | 88 | 2026-12-24 | 128 | 62% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 12 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 80 | 2026-12-23 | 123 | 72% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 77 | 2026-11-29 | 170 | 75% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 14 | [x] | Bully: Scholarship Edition (STEAM) | 74 | 2026-12-11 | 210 | 82% |  |
| 15 | [x] | Welcome to Elderfield (STEAM) | 74 | 2026-12-08 | 125 | 65% |  |
| 16 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 74 | 2026-12-23 | 92 | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 17 | [x] | Pathogenic (STEAM) | 69 | 2026-12-07 | 198 | 79% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 18 | [x] | Cry of Fear (STEAM) | 66 | 2026-12-16 | 98 | 67% |  |
| 19 | [x] | OMORI (STEAM) | 65 | 2026-12-07 | 108 | 38% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 20 | [x] | Sonic Adventure™ 2  (STEAM) | 63 | 2026-12-18 | 119 | 39% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 21 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 60 | 2026-12-09 | 79 | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 22 | [x] | DOOM 3: BFG Edition (STEAM) | 57 | 2026-12-28 | 97 | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 23 | [x] | MapleStory (STEAM) | 55 | 2026-12-08 | 63 | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 24 | [x] | Happy Wheels (STEAM) | 52 | 2026-12-26 | 72 | 63% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 25 | [x] | Last Epoch (STEAM) | 50 | 2026-12-18 | 79 | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 26 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 49 | 2026-12-03 | 79 | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 27 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 48 | 2026-12-06 | 118 | 81% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 28 | [x] | Prototype (STEAM) | 47 | 2026-12-27 | 81 | 61% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 29 | [x] | POSTAL 2 (STEAM) | 46 | 2026-12-13 | 97 | 66% |  |
| 30 | [x] | Far Cry® 3 (STEAM) | 45 | 2026-12-19 | 66 | 63% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 31 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 74 | 86% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 32 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 43 | 2026-12-08 | 69 | 85% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 33 | [x] | Transistor (STEAM) | 43 | 2026-12-03 | 55 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 34 | [x] | Detroit: Become Human (STEAM) | 42 | 2026-12-24 | 44 | 70% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 35 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 81 | 63% |  |
| 36 | [x] | Peggle Deluxe (STEAM) | 41 | 2026-12-21 | 68 | 76% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 37 | [x] | Moonstone Island (STEAM) | 40 | 2026-12-21 | 71 | 51% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 38 | [x] | Absolute Drift (EPIC) | 39 | 2026-12-05 | 169 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Mark of the Deep (EPIC) | 37 | 2026-12-13 | 63 | 52% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 40 | [x] | Hello Kitty Island Adventure (STEAM) | 35 | 2026-12-25 | 112 | 63% |  |
| 41 | [x] | Hi-Fi RUSH (STEAM) | 33 | 2026-12-12 | 72 | 75% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 42 | [x] | Call of Duty: World at War (STEAM) | 33 | 2026-12-22 | 57 | 78% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 43 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 81% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 44 | [x] | Art of Rally (EPIC) | 31 | 2026-12-10 | 70 | 84% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 45 | [x] | One More Lawn (STEAM) | 31 | 2026-12-21 | 45 | 61% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 46 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 112 | 72% |  |
| 47 | [x] | Slow Roads (STEAM) | 29 | 2026-12-24 | 55 | 64% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 48 | [x] | Hollow Knight: Silksong (GOG) | 28 | 2026-12-04 | 73 | 79% |  |
| 49 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 69 | 90% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 50 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 48 | 86% |  |
| 51 | [x] | Black Mesa (STEAM) | 28 | 2026-12-20 | 42 | 79% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 52 | [x] | Watch_Dogs (STEAM) | 27 | 2026-12-13 | 52 | 76% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 53 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 38 | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 54 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 27 | 2026-12-27 | 37 | 65% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 55 | [x] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 26 | 2026-12-28 | 65 | 60% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 56 | [x] | BioShock (2007) (STEAM) | 26 | 2026-12-25 | 60 | 63% |  |
| 57 | [x] | Trackmania (STEAM) | 26 | 2026-12-17 | 47 | 65% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 58 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 43 | 62% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 59 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 67% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 60 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 90% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 61 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 25 | 2026-11-29 | 47 | 74% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 62 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 85% |  |
| 63 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 100 | 53% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 64 | [x] | Watch_Dogs 2 (STEAM) | 24 | 2026-11-30 | 71 | 81% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 65 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 39 | 77% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 66 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 53 | 72% |  |
| 67 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 29 | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 68 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 25 | 75% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 69 | [x] | Deliver At All Costs (EPIC) | 22 | 2026-12-16 | 38 | 82% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 70 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 22 | 2026-12-27 | 37 | 60% |  |
| 71 | [x] | Ultimate Custom Night (STEAM) | 22 | 2026-11-29 | 33 | 68% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 72 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 95% |  |
| 73 | [x] | Overcooked! 2 (EPIC) | 21 | 2026-12-04 | 40 | 73% |  |
| 74 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-21 | 36 | 65% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 75 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 21 | 2026-12-24 | 33 | 67% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 76 | [x] | Borderlands GOTY (STEAM) | 21 | 2026-12-23 | 32 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 77 | [x] | One-armed robber (STEAM) | 21 | 2026-12-27 | 31 | 68% |  |
| 78 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 75% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 79 | [x] | Dungeon Rampage Remastered (STEAM) | 21 | 2026-12-23 | 22 | 67% |  |
| 80 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-28 | 51 | 60% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 81 | [x] | Beyond: Two Souls (STEAM) | 20 | 2026-11-30 | 30 | 74% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 82 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 83 | [x] | Alien: Isolation (EPIC) | 19 | 2026-12-06 | 52 | 62% |  |
| 84 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 19 | 2026-12-11 | 49 | 45% |  |
| 85 | [x] | Rivals of Aether II (STEAM) | 19 | 2026-12-19 | 36 | 71% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 86 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 34 | 86% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 87 | [x] | Changed (STEAM) | 19 | 2026-12-21 | 24 | 65% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 88 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 51 | 84% |  |
| 89 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 46 | 71% |  |
| 90 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 26 | 66% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 91 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 25 | 78% |  |
| 92 | [x] | GRADIUS origin collection (STEAM) | 18 | 2026-12-13 | 22 | 81% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 93 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 21 | 75% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 94 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 77% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 95 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 40 | 86% |  |
| 96 | [x] | Chained Echoes (GOG) | 17 | 2026-12-17 | 33 | 46% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 97 | [x] | Grim Dawn (GOG) | 17 | 2026-12-26 | 32 | 64% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 98 | [x] | DAEMON X MACHINA (EPIC) | 17 | 2026-12-25 | 29 | 67% |  |
| 99 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 76% |  |
| 100 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 101 | [x] | Half-Life: Blue Shift (STEAM) | 17 | 2026-12-21 | 20 | 72% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 102 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 70% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 103 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 29 | 81% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 104 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 27 | 86% |  |
| 105 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 79% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 106 | [x] | Metro: Last Light Complete Edition (STEAM) | 16 | 2026-12-16 | 25 | 75% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 107 | [x] | Opus Magnum (STEAM) | 16 | 2026-12-05 | 24 | 85% |  |
| 108 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 109 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 15 | 2026-12-05 | 48 | 72% |  |
| 110 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 47 | 84% |  |
| 111 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 36 | 44% |  |
| 112 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 35 | 59% |  |
| 113 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 60% |  |
| 114 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 15 | 2026-12-11 | 28 | 58% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 115 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 80% |  |
| 116 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 25 | 61% |  |
| 117 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 118 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 119 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 120 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 2026-12-20 | 20 | 67% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 121 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-20 | 33 | 62% |  |
| 122 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 27 | 71% |  |
| 123 | [x] | Faster Than Light (EPIC) | 14 | 2026-12-17 | 26 | 90% |  |
| 124 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 125 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 73% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 126 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 127 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 128 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 129 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 130 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 41 | 82% |  |
| 131 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 29 | 23% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 132 | [x] | No Socks RPG (STEAM) | 13 | 2026-12-22 | 28 | 86% |  |
| 133 | [x] | Sol Cesto (STEAM) | 13 | 2026-12-08 | 28 | 55% |  |
| 134 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 25 | 92% |  |
| 135 | [x] | STAR WARS™ Episode I: Racer (GOG) | 13 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 136 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 95% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 137 | [x] | Darksiders (STEAM) | 13 | 2026-12-16 | 20 | 74% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 138 | [x] | Hitman 2: Silent Assassin (STEAM) | 13 | 2026-12-28 | 20 | 72% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 139 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 28 | 92% |  |
| 140 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 23 | 75% |  |
| 141 | [x] | Lost Planet: Extreme Condition (STEAM) | 12 | 2026-12-26 | 23 | 62% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 142 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 12 | 2026-12-24 | 22 | 83% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 143 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 144 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 145 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 20 | 76% |  |
| 146 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 147 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 148 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 29 | 80% |  |
| 149 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 24 | 77% |  |
| 150 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 151 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 82% |  |
| 152 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 153 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 28 | 75% |  |
| 154 | [x] | CrossCode (GOG) | 10 | 2026-12-16 | 21 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 155 | [x] | Antichamber (STEAM) | 10 | 2026-12-26 | 21 | 58% |  |
| 156 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 157 | [x] | Asphalt Legends  (STEAM) | 9 | 2026-12-22 | 25 | 55% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 158 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 159 | [x] | Outbound (STEAM) | 9 | 2026-12-21 | 20 | n/a |  |
| 160 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 26 | 94% |  |
| 161 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 162 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 163 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 23 | 94% |  |
| 164 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 165 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 25 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
