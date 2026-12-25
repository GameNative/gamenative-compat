# GameNative compatibility worklist

Generated: `2026-12-25T04:15:11.747Z` · Ratings since: `2026-09-26T04:15:11.747Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 83 |
| Probably does not work | 103 |
| Fix shipped, waiting for ratings | 8 |
| First launch fails | 227 |
| Mixed | 390 |
| Works | 1006 |
| Total | 1817 |

## Does not work (83)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 439 | 559 | 79% (since fix) | Does not open (88%) | 54% | today | 53% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | Silver Palace (EPIC) | 67 | 70 | 96% (14d) | Does not open (89%) | 24% | today | 22% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 3 | [ ] | RimWorld (STEAM) | 63 | 63 | 100% (14d) | Does not open (76%) | 24% | today | 22% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | BioShock (STEAM) | 58 | 72 | 81% (14d) | Does not open (56%) | 45% | 6d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 5 | [ ] | Path of Exile 2 (STEAM) | 41 | 55 | 75% (14d) | Does not open (72%) | 57% | today | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 6 | [ ] | ELDEN RING (STEAM) | 65 | 70 | 93% (since fix) | Does not open (87%) | 52% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 7 | [ ] | The Witcher: Enhanced Edition (GOG) | 31 | 31 | 100% (14d) | Does not open (75%) | 10% | 1d ago | 12% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 8 | [ ] | Dungeon Clawler (EPIC) | 30 | 39 | 77% (14d) | Does not open (92%) | 43% | today | 40% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 9 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 27 | 34 | 79% (14d) | Does not open (85%) | 52% | today | 50% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 10 | [ ] | Dead by Daylight (STEAM) | 41 | 54 | 76% (since fix) | Does not open (85%) | 51% | today | 53% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [x] 2026-10-18 | Project Zomboid (STEAM) | 112 | 137 | 82% (since fix) | Does not open (72%) | 31% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 12 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 27 | 70% (14d) | Does not open (80%) | 49% | 1d ago | 45% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 13 | [ ] | Sifu (EPIC) | 17 | 24 | 71% (14d) | Does not open (81%) | 54% | today | 42% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 14 | [ ] | Bloons TD 6 (EPIC) | 17 | 22 | 77% (14d) | Does not open (89%) | 35% | today | 32% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 15 | [ ] | Hogwarts Legacy (EPIC) | 19 | 20 | 95% (last 20) | Does not open (86%) | 32% | today | 19% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 16 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (78%) | 37% | today | 34% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 17 | [ ] | VRChat (STEAM) | 25 | 30 | 83% (since fix) | Does not open (82%) | 25% | 1d ago | 26% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 18 | [ ] | Saints Row 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 36% | today | 37% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 19 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (72%) | 58% | 3d ago | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 20 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (93%) | 56% | today | 61% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 21 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 23 | 32 | 72% (since fix) | Controller issues (54%) | 54% | today | 55% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 22 | [ ] | [REDACTED] (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 32% | today | 24% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 23 | [ ] | Bread and Fred (EPIC) | 15 | 20 | 75% (last 20) | Does not open (62%) | 52% | 1d ago | 38% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 24 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 50% | today | 47% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 25 | [ ] | Castlevania Anniversary Collection (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 42% | 3d ago | 31% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 26 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 31% | today | 36% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 27 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 38% | 1d ago | 38% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 28 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 3% | today | 2% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 29 | [ ] | Backpack Hero (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 31% | today | 24% |  |
| 30 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 41% | 1d ago | 43% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 31 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 14% | 2d ago | 13% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 32 | [ ] | Path of Exile (STEAM) | 17 | 20 | 85% (last 20) | Does not open (81%) | 24% | 1d ago | 15% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 33 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (74%) | 13% | 1d ago | 20% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 34 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 24% | 1d ago | 22% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 35 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (68%) | 46% | 6d ago | 45% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 36 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (88%) | 0% | 2d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 37 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 11% | 1d ago | 14% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 38 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 18 | 20 | 90% (last 20) | Does not open (100%) | 50% | today | 41% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 39 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 46% | 4d ago | 43% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 40 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 30% | 12d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 41 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 59% | today | 50% |  |
| 42 | [ ] | Rayman Legends (STEAM) | 9 | 10 | 90% (since fix) | Does not open (94%) | 23% | 5d ago | 22% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 43 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 18% | 18d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 44 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 53% | 16d ago | 25% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 45 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 52% | 10d ago | 29% (drop) | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 46 | [ ] | Metro 2033 Redux (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 23% | 2d ago | 26% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 47 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 45% | 1d ago | 26% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 48 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 21% | 1d ago | 16% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 49 | [ ] | Blood West (EPIC) | 16 | 20 | 80% (last 20) | Does not open (77%) | 45% | today | 38% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 50 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 17% | 15d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 51 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (77%) | 14% | 2d ago | 16% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 52 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 40% | 1d ago | 40% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 53 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | 0% | 11d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 54 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | 2d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 55 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 0% | 41d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 56 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 9% | 4d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 57 | [ ] | Metro Last Light Redux (EPIC) | 16 | 20 | 80% (last 20) | Does not open (80%) | 32% | 1d ago | 33% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 58 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 41% | 4d ago | 35% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 59 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 10% | today | 15% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 60 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 9d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 61 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 21% | today | 23% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 62 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 36% | today | 25% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 63 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 7d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 64 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (79%) | 29% | 3d ago | 27% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 65 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 2d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 66 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 17% | 25d ago | 20% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 67 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 27% | 5d ago | 27% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 68 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 56% | 3d ago | 52% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 69 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 25% | 7d ago | 30% | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 70 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 10% | 3d ago | 9% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 71 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 6% | 12d ago | 8% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 72 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 49% | 1d ago | 45% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 73 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 35% | 1d ago | 8% (drop) | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 74 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (92%) | 12% | 1d ago | 6% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 75 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (79%) | 5% | today | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 76 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 15% | 6d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 77 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 17% | 5d ago | 13% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 78 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 0% | 2d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 79 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 33% | 11d ago | 35% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 80 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 38% | 1d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 81 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 41% | today | 36% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 82 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 21% | 5d ago | 25% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 83 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 50% | 4d ago | 50% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (103)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 2 | [ ] | The Sims™ 4 (STEAM) | 53 | 77 | 69% (since fix) | Does not open (87%) | 59% | today | 58% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 3 | [ ] | eFootball™ (STEAM) | 13 | 21 | 62% (14d) | Does not open (69%) | 53% | today | 56% |  |
| 4 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 51% | today | 44% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 5 | [ ] | Hogwarts Legacy (STEAM) | 25 | 48 | 52% (since fix) | Does not open (75%) | 59% | today | 61% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 6 | [ ] | Control (EPIC) | 13 | 20 | 65% (last 20) | Does not open (57%) | 55% | today | 54% |  |
| 7 | [ ] | BeamNG.drive (STEAM) | 12 | 20 | 60% (14d) | Does not open (79%) | 56% | today | 54% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 8 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 11 | 20 | 55% (14d) | Does not open (100%) | 12% | today | 14% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 9 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 26d ago | n/a |  |
| 10 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (52%) | 55% | 1d ago | 66% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 11 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | n/a | 8d ago | n/a |  |
| 12 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 48% | today | 49% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 13 | [ ] | Cyberpunk 2077 (GOG) | 13 | 20 | 65% (last 20) | Does not open (59%) | 56% | today | 52% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 23 | 39 | 59% (since fix) | Does not open (75%) | 44% | today | 41% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 48% | today | 51% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 16 | [ ] | L.A. Noire (STEAM) | 16 | 25 | 64% (since fix) | Does not open (92%) | 48% | 1d ago | 54% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 17 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 2d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 18 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 43% | 9d ago | 43% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 19 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 52% | today | 49% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 20 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (68%) | 44% | today | 30% |  |
| 21 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 41% | today | 41% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 22 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (54%) | 27% | today | 22% |  |
| 23 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 52d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 24 | [ ] | Max Payne 3 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (84%) | 36% | 1d ago | 32% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 25 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 4d ago | n/a |  |
| 26 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 27 | [ ] | Mafia II (Classic) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 26% | today | 25% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 28 | [ ] | South Park The Fractured But Whole (STEAM) | 9 | 13 | 69% (since fix) | Does not open (89%) | 37% | 1d ago | 35% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 29 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 6d ago | n/a |  |
| 30 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 55% | today | 50% |  |
| 31 | [ ] | Cassette Beasts (EPIC) | 10 | 20 | 50% (last 20) | Does not open (73%) | 49% | today | 39% |  |
| 32 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 6d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 33 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 37% | 4d ago | 39% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 34 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 41% | 12d ago | 19% (drop) |  |
| 35 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 34d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 36 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 41d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 37 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 7d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 38 | [ ] | Delver (STEAM) | 12 | 20 | 60% (last 20) | Does not open (87%) | n/a | 4d ago | n/a |  |
| 39 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 59d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 40 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 32d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 41 | [ ] | Sol Cesto (EPIC) | 17 | 20 | 85% (last 20) | Does not open (58%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 42 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 24d ago | n/a |  |
| 43 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 9 | 13 | 69% (since fix) | Does not open (82%) | 57% | today | 56% |  |
| 44 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 28d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 45 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | n/a | 9d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 46 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 5d ago | n/a |  |
| 47 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 33% | 4d ago | 30% |  |
| 48 | [ ] | Cat Quest II (EPIC) | 12 | 20 | 60% (last 20) | Does not open (38%) | 58% | today | 49% |  |
| 49 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 57% | 1d ago | 52% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 50 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 10d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 51 | [ ] | Counter-Strike:Global Offensive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 44% | 1d ago | 39% |  |
| 52 | [ ] | Salt and Sanctuary (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 45% | today | 27% |  |
| 53 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 23d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 54 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 8d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 55 | [ ] | Sorry We're Closed (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 38% | 1d ago | 29% |  |
| 56 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (70%) | 42% | 8d ago | 45% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 57 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 5d ago | n/a |  |
| 58 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 29d ago | n/a |  |
| 59 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 16d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 60 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 10d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 61 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 29% | 4d ago | 29% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 62 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (72%) | 57% | today | 56% |  |
| 63 | [ ] | Counter-Strike: Condition Zero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 49% | today | 46% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 64 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 58% | 2d ago | 60% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 65 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 10d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 66 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 25% | 3d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 67 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 54% | 11d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 68 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | n/a | 1d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 69 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 26d ago | n/a |  |
| 70 | [ ] | Eastern Exorcist (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 50% | today | 40% |  |
| 71 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 44d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 72 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 50% | 3d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 73 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 18d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 74 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 25% | today | 24% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 75 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 23d ago | n/a |  |
| 76 | [ ] | Happy Wheels (STEAM) | 11 | 20 | 55% (last 20) | Does not open (48%) | 55% | 1d ago | 52% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 77 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 42% | 8d ago | 41% |  |
| 78 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 7d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 79 | [ ] | Overwatch® (STEAM) | 10 | 16 | 63% (since fix) | Does not open (68%) | 52% | 1d ago | 50% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 80 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 18d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 81 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 17d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 82 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | n/a | 5d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 83 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 57% | 6d ago | 64% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 84 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 11d ago | n/a |  |
| 85 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (91%) | n/a | today | n/a |  |
| 86 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | 1d ago | n/a |  |
| 87 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | n/a | 3d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 88 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | 2d ago | n/a |  |
| 89 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | today | 42% |  |
| 90 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 37% | 1d ago | 27% |  |
| 91 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 2d ago | n/a |  |
| 92 | [ ] | Songs of Conquest (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | n/a | today | n/a |  |
| 93 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 56% | 6d ago | 48% |  |
| 94 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (91%) | 41% | 3d ago | 35% |  |
| 95 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 49% | today | 51% |  |
| 96 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 2d ago | n/a |  |
| 97 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 31% | 18d ago | 25% |  |
| 98 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (64%) | 59% | 7d ago | 59% |  |
| 99 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 58% | today | 55% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 100 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 6d ago | n/a |  |
| 101 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | n/a | 16d ago | n/a |  |
| 102 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (33%) | n/a | 2d ago | n/a |  |
| 103 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 2d ago | n/a |  |

## Fix shipped, waiting for ratings (8)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 2026-12-21 | 6 | 2 | today | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 3 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 5d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 4 | Detroit: Become Human (STEAM) | 2026-12-21 | 0 | 0 | 4d ago | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 5 | Assassin's Creed II (STEAM) | n/a | 7 | 6 | 2d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 6 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 20d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 7 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 11d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 8 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 1 | 0 | today | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (227)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Blasphemous (STEAM) | 81 | 156 | 52% (14d) | Does not open (56%) | 81% | today | 79% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 77 | 120 | 64% (14d) | Does not open (72%) | 89% | today | 89% |  |
| 3 | [ ] | Terraria (STEAM) | 58 | 88 | 66% (14d) | Does not open (51%) | 66% | today | 70% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 94 | 163 | 58% (since fix) | Does not open (47%) | 73% | today | 70% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 54 | 79 | 68% (14d) | Does not open (57%) | 85% | today | 82% |  |
| 6 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 53 | 80 | 66% (14d) | Does not open (60%) | 94% | today | 94% |  |
| 7 | [ ] | Grand Theft Auto V Legacy (STEAM) | 193 | 259 | 75% (since fix) | Does not open (86%) | 86% | today | 84% |  |
| 8 | [ ] | Call of Duty: Black Ops III (STEAM) | 40 | 49 | 82% (14d) | Does not open (84%) | 70% | today | 68% |  |
| 9 | [ ] | Baldur's Gate 3 (STEAM) | 35 | 54 | 65% (14d) | Does not open (74%) | 75% | today | 78% |  |
| 10 | [ ] | Valheim (STEAM) | 123 | 204 | 60% (since fix) | Does not open (53%) | 81% | today | 81% |  |
| 11 | [ ] | Catherine Classic (STEAM) | 32 | 44 | 73% (14d) | No graphics (40%) | 89% | today | 90% |  |
| 12 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 30 | 44 | 68% (14d) | Does not open (48%) | 74% | today | 76% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 30 | 36 | 83% (14d) | Does not open (56%) | 92% | today | 94% |  |
| 14 | [ ] | Half-Life (STEAM) | 29 | 54 | 54% (14d) | Does not open (60%) | 78% | today | 77% |  |
| 15 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 23 | 24 | 96% (14d) | Does not open (89%) | 77% | 1d ago | 79% |  |
| 16 | [ ] | Red Dead Redemption 2 (STEAM) | 78 | 131 | 60% (since fix) | Does not open (89%) | 83% | today | 81% |  |
| 17 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 20 | 23 | 87% (14d) | Controller issues (35%) | 63% | 1d ago | 60% |  |
| 18 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 19 | 32 | 59% (14d) | Does not open (80%) | 66% | today | 59% |  |
| 19 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 19 | 30 | 63% (14d) | Does not open (46%) | 77% | today | 73% |  |
| 20 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 19 | 29 | 66% (14d) | Does not open (70%) | 72% | today | 77% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 21 | [ ] | Counter-Strike 2 (STEAM) | 84 | 135 | 62% (since fix) | Does not open (69%) | 63% | 1d ago | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 22 | [ ] | Tetris® Effect: Connected (STEAM) | 18 | 32 | 56% (14d) | Does not open (68%) | 92% | today | 92% |  |
| 23 | [ ] | ROB RUN (STEAM) | 17 | 33 | 52% (14d) | Does not open (76%) | 77% | today | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 24 | [ ] | Assetto Corsa (STEAM) | 17 | 31 | 55% (14d) | Does not open (44%) | 76% | 2d ago | 75% |  |
| 25 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (68%) | 79% | today | 79% |  |
| 26 | [ ] | Devil May Cry 5 (STEAM) | 16 | 28 | 57% (14d) | Does not open (84%) | 69% | today | 70% |  |
| 27 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 15 | 26 | 58% (14d) | Does not open (49%) | 91% | today | 92% |  |
| 28 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 15 | 26 | 58% (14d) | Does not open (64%) | 85% | 1d ago | 88% |  |
| 29 | [ ] | Graveyard Keeper (EPIC) | 15 | 23 | 65% (14d) | Does not open (85%) | 62% | today | 60% |  |
| 30 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 75% | 1d ago | 74% |  |
| 31 | [ ] | The Forest (STEAM) | 15 | 20 | 75% (last 20) | Does not open (62%) | 87% | today | 88% |  |
| 32 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 98% | 3d ago | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 33 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 87% | 1d ago | 87% |  |
| 34 | [ ] | Garry's Mod (STEAM) | 40 | 75 | 53% (since fix) | Does not open (77%) | 67% | today | 70% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 35 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (51%) | 94% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 36 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 95% | 1d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 37 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (89%) | 67% | 2d ago | 54% |  |
| 38 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 36 | 71 | 51% (since fix) | Does not open (59%) | 90% | today | 91% |  |
| 39 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 60% | 1d ago | 52% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 40 | [ ] | Control Ultimate Edition (STEAM) | 10 | 20 | 50% (14d) | Does not open (62%) | 78% | today | 76% |  |
| 41 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 90% | 6d ago | 86% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 42 | [ ] | Ultra Street Fighter IV (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 85% | today | 88% |  |
| 43 | [ ] | Grand Theft Auto: Vice City (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 68% | today | 61% |  |
| 44 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 62% | 1d ago | 60% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 45 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 72% | 4d ago | 71% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 46 | [ ] | Dead Space (STEAM) | 15 | 20 | 75% (last 20) | Does not open (61%) | 70% | today | 69% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 47 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 78% | 2d ago | 78% |  |
| 48 | [ ] | Dumpster Gang (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 77% | 3d ago | 88% |  |
| 49 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 87% | 1d ago | 89% |  |
| 50 | [ ] | Lethal Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 82% | 4d ago | 84% |  |
| 51 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 33 | 64 | 52% (since fix) | Does not open (67%) | 70% | today | 70% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 52 | [ ] | Door Kickers: Action Squad (STEAM) | 12 | 20 | 60% (last 20) | No graphics (58%) | 97% | 1d ago | 96% |  |
| 53 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (68%) | 67% | 1d ago | 69% |  |
| 54 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 92% | 1d ago | 93% |  |
| 55 | [ ] | Injustice™ 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 60% | 1d ago | 54% |  |
| 56 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 60% | today | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 57 | [ ] | American Truck Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 77% | today | 72% |  |
| 58 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 74% | 1d ago | 76% |  |
| 59 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (96%) | 95% | today | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 60 | [ ] | SurrounDead (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (73%) | 93% | today | 96% |  |
| 61 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (50%) | 78% | 4d ago | 76% |  |
| 62 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (74%) | 60% | today | 64% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 63 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 83% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 64 | [ ] | Deadlock (STEAM) | 12 | 20 | 60% (last 20) | Does not open (48%) | 75% | today | 72% |  |
| 65 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 95% | 1d ago | 96% |  |
| 66 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 79% | 1d ago | 86% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 67 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (45%) | 67% | today | 67% |  |
| 68 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 88% | today | 94% |  |
| 69 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 74% | 1d ago | 65% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 70 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 76% | 2d ago | 75% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 71 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (38%) | 67% | 1d ago | 67% |  |
| 72 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 77% | 11d ago | 71% |  |
| 73 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (91%) | 83% | 1d ago | 82% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 74 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 67% | 1d ago | 58% |  |
| 75 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 94% | today | 95% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 76 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 2d ago | 100% |  |
| 77 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 73% | today | n/a |  |
| 78 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 62% | 3d ago | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 79 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 71% | 10d ago | 74% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 80 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 62% | 1d ago | 60% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 81 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (73%) | 90% | today | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 82 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 90% | 2d ago | 88% |  |
| 83 | [ ] | Prey (STEAM) | 11 | 20 | 55% (last 20) | Does not open (53%) | 77% | today | 77% |  |
| 84 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 69% | 2d ago | 61% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 85 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (60%) | 92% | today | 90% |  |
| 86 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 63% | 4d ago | 63% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 87 | [ ] | Astral Party  (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 85% | 1d ago | 83% |  |
| 88 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (57%) | 75% | 5d ago | 67% |  |
| 89 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 67% | 11d ago | 63% |  |
| 90 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 98% | 4d ago | 96% |  |
| 91 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 21 | 42 | 50% (since fix) | Does not open (76%) | 70% | today | 68% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 92 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 84% | 1d ago | 80% |  |
| 93 | [ ] | Rune Factory 3 Special (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 90% | 3d ago | 94% |  |
| 94 | [ ] | DAEMON X MACHINA (EPIC) | 16 | 20 | 80% (last 20) | Does not open (93%) | 64% | 1d ago | 61% |  |
| 95 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 68% | 5d ago | 72% |  |
| 96 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 67% | 22d ago | 55% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 97 | [ ] | Peggle Deluxe (STEAM) | 13 | 23 | 57% (since fix) | Does not open (88%) | 70% | today | 66% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 98 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 92% | 6d ago | n/a |  |
| 99 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 80% | today | 77% |  |
| 100 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (41%) | 82% | 1d ago | 81% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 101 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (61%) | 90% | today | 94% |  |
| 102 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 84% | 13d ago | 86% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 103 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 68% | 2d ago | 77% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 104 | [ ] | Fallout 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 68% | 2d ago | 61% |  |
| 105 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 89% | 6d ago | 91% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 106 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 73% | 2d ago | 70% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 107 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 70% | 12d ago | 62% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 108 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 79% | 1d ago | 74% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 109 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (37%) | 67% | 2d ago | 70% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 110 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 86% | 4d ago | 92% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 111 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 9d ago | n/a |  |
| 112 | [ ] | Being a DIK (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 79% | 2d ago | 77% |  |
| 113 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 76% | 1d ago | 82% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 114 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 67% | 7d ago | 72% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 115 | [ ] | SnowRunner (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 80% | 2d ago | 85% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 116 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 87% | today | 93% |  |
| 117 | [ ] | Caravan SandWitch (EPIC) | 12 | 20 | 60% (last 20) | Does not open (66%) | 73% | 2d ago | 77% |  |
| 118 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (54%) | 66% | today | 59% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 119 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 64% | 3d ago | 62% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 120 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 80% | 6d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 121 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 90% | 3d ago | 91% |  |
| 122 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 72% | today | 68% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 123 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 74% | 17d ago | 75% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 124 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 83% | 3d ago | 91% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 125 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 84% | 4d ago | 83% |  |
| 126 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 77% | 6d ago | 82% |  |
| 127 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 62% | 1d ago | 62% |  |
| 128 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 79% | 4d ago | 77% |  |
| 129 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (92%) | 83% | today | n/a |  |
| 130 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 60% | today | 62% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 131 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 95% | 1d ago | 96% |  |
| 132 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 91% | 5d ago | n/a |  |
| 133 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 61% | 13d ago | 69% |  |
| 134 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 74% | 5d ago | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 135 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (69%) | 75% | 5d ago | n/a |  |
| 136 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 85% | 2d ago | 87% |  |
| 137 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 70% | 3d ago | 77% |  |
| 138 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 88% | 3d ago | 86% |  |
| 139 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 77% | today | 78% |  |
| 140 | [ ] | MX Bikes (STEAM) | 11 | 20 | 55% (last 20) | No graphics (47%) | 79% | 2d ago | 91% |  |
| 141 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 67% | 2d ago | 65% |  |
| 142 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 72% | 2d ago | 70% |  |
| 143 | [ ] | Elite Dangerous (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 83% | 3d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 144 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 76% | 2d ago | 79% |  |
| 145 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 67% | 1d ago | 69% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 146 | [ ] | V Rising (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 75% | today | 69% |  |
| 147 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (33%) | 78% | 7d ago | 76% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 148 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (81%) | 85% | 2d ago | 93% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 149 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 62% | 27d ago | 73% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 150 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (67%) | 89% | today | 90% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 151 | [ ] | Rez Infinite (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | 67% | today | 75% |  |
| 152 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 70% | 11d ago | 85% |  |
| 153 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 74% | 3d ago | 80% |  |
| 154 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 3d ago | 100% |  |
| 155 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (87%) | 92% | 4d ago | 95% |  |
| 156 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 64% | 9d ago | 65% |  |
| 157 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 76% | 12d ago | 78% |  |
| 158 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 72% | 2d ago | 69% |  |
| 159 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 96% | 6d ago | 95% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 160 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 73% | 12d ago | 67% |  |
| 161 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 79% | 11d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 162 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 86% | 2d ago | 85% |  |
| 163 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 92% | 5d ago | 92% |  |
| 164 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 83% | today | 82% |  |
| 165 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (71%) | 96% | 6d ago | 95% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 166 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 83% | today | 83% |  |
| 167 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 64% | 4d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 168 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 92% | 13d ago | n/a |  |
| 169 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 68% | 5d ago | 86% |  |
| 170 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 93% | 3d ago | 86% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 171 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 83% | 12d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 172 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 75% | 6d ago | 76% |  |
| 173 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (56%) | 83% | 1d ago | 93% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 174 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 80% | 12d ago | 77% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 175 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 4d ago | n/a |  |
| 176 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 100% | 2d ago | 100% |  |
| 177 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 64% | today | 69% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 178 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 81% | 2d ago | 80% |  |
| 179 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 63% | 7d ago | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 180 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 75% | today | 89% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 181 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 78% | 2d ago | 74% |  |
| 182 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 67% | today | 67% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 183 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 74% | 1d ago | 76% |  |
| 184 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 94% | 4d ago | 93% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 185 | [ ] | Control Ultimate Edition (GOG) | 12 | 20 | 60% (last 20) | Does not open (81%) | 76% | today | 75% |  |
| 186 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 81% | 6d ago | 80% |  |
| 187 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 92% | 11d ago | 90% |  |
| 188 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 75% | 1d ago | 67% |  |
| 189 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 67% | 1d ago | 73% |  |
| 190 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 83% | 1d ago | 88% |  |
| 191 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 72% | 3d ago | 68% |  |
| 192 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 90% | 1d ago | 88% |  |
| 193 | [ ] | Tabletop Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (40%) | 69% | today | 79% |  |
| 194 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 90% | 6d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 195 | [ ] | Darksiders (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 71% | 1d ago | 74% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 196 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 3d ago | n/a |  |
| 197 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 95% | 15d ago | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 198 | [ ] | Tell Me Why (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 91% | today | n/a |  |
| 199 | [ ] | Capcom Arcade Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 95% | today | 93% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 200 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 67% | 4d ago | 77% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 201 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 60% | 5d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 202 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 91% | 2d ago | 86% |  |
| 203 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 63% | 14d ago | 62% |  |
| 204 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 65% | 1d ago | 60% |  |
| 205 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (63%) | 65% | 3d ago | 73% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 206 | [ ] | Assault Android Cactus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 76% | 1d ago | 75% |  |
| 207 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 69% | 2d ago | 70% |  |
| 208 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 81% | 15d ago | 85% |  |
| 209 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (69%) | 79% | today | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 210 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 96% | 5d ago | 91% |  |
| 211 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 76% | 1d ago | 67% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 212 | [ ] | Subnautica 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 93% | 3d ago | 93% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 213 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 73% | 11d ago | n/a |  |
| 214 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 11 | 20 | 55% (last 20) | Does not open (45%) | 78% | 1d ago | 80% |  |
| 215 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 74% | 3d ago | 71% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 216 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 89% | 11d ago | 87% |  |
| 217 | [ ] | Deus Ex™ GOTY Edition (GOG) | 12 | 20 | 60% (last 20) | Does not open (67%) | 62% | today | 52% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 218 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 81% | 7d ago | 86% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 219 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 60% | 9d ago | 64% |  |
| 220 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 91% | 5d ago | 88% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 221 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 90% | 2d ago | 89% |  |
| 222 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 77% | 13d ago | 82% |  |
| 223 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 79% | 5d ago | 77% |  |
| 224 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 83% | 1d ago | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 225 | [ ] | Far Far West (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 77% | today | 74% |  |
| 226 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 86% | 2d ago | 90% |  |
| 227 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 79% | 5d ago | 80% |  |

## Recently recovered (171)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 726 | 2026-12-04 | 988 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 267 | 2026-12-17 | 458 | 66% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 259 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 172 | 2026-12-04 | 405 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 67% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 129 | 2026-12-09 | 240 | 70% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 126 | 2026-12-06 | 166 | 61% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Borderlands 2 (EPIC) | 113 | 2026-12-25 | 138 | 60% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 9 | [x] | Catherine Classic (STEAM) | 112 | 2026-12-04 | 181 | 89% |  |
| 10 | [x] | Welcome to Elderfield (STEAM) | 104 | 2026-12-08 | 157 | 58% |  |
| 11 | [x] | Garry's Mod (STEAM) | 99 | 2026-12-14 | 171 | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 12 | [x] | Just Cause 2 (STEAM) | 95 | 2026-12-24 | 135 | 60% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 13 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 89 | 2026-12-23 | 133 | 70% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 14 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 82 | 2026-11-29 | 176 | 78% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 15 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 79 | 2026-12-23 | 89 | 62% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 16 | [x] | Bully: Scholarship Edition (STEAM) | 75 | 2026-12-11 | 210 | 72% |  |
| 17 | [x] | Horizon Chase Turbo (EPIC) | 71 | 2026-12-03 | 187 | 51% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 18 | [x] | Pathogenic (STEAM) | 70 | 2026-12-07 | 201 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | OMORI (STEAM) | 68 | 2026-12-07 | 105 | 42% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 20 | [x] | Sonic Adventure™ 2  (STEAM) | 67 | 2026-12-18 | 119 | 37% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 21 | [x] | Cry of Fear (STEAM) | 65 | 2026-12-16 | 98 | 67% |  |
| 22 | [x] | DOOM 3: BFG Edition (STEAM) | 59 | 2026-12-25 | 99 | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 23 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 58 | 2026-12-09 | 75 | 83% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 24 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 61 | 83% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 25 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 53 | 2026-12-25 | 89 | 60% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 26 | [x] | Last Epoch (STEAM) | 53 | 2026-12-18 | 84 | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 27 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 50 | 2026-12-06 | 117 | 83% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 28 | [x] | Far Cry® 3 (STEAM) | 50 | 2026-12-19 | 71 | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 29 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 48 | 2026-12-08 | 77 | 79% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 30 | [x] | Peggle Deluxe (STEAM) | 47 | 2026-12-21 | 72 | 70% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 31 | [x] | Transistor (STEAM) | 47 | 2026-12-03 | 59 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 32 | [x] | POSTAL 2 (STEAM) | 45 | 2026-12-13 | 96 | 62% |  |
| 33 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 45 | 2026-12-03 | 74 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 34 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 74 | 85% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 35 | [x] | Moonstone Island (STEAM) | 43 | 2026-12-21 | 75 | 50% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 36 | [x] | Detroit: Become Human (STEAM) | 42 | 2026-12-24 | 44 | 59% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 37 | [x] | Poppy Playtime (STEAM) | 39 | 2026-12-08 | 77 | 68% |  |
| 38 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 169 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Hollow Knight: Silksong (GOG) | 37 | 2026-12-04 | 88 | 81% |  |
| 40 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 57 | 57% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 41 | [x] | Call of Duty: World at War (STEAM) | 35 | 2026-12-22 | 57 | 71% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 42 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 35 | 2026-11-25 | 47 | 80% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 43 | [x] | Art of Rally (EPIC) | 34 | 2026-12-10 | 71 | 85% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 44 | [x] | Hi-Fi RUSH (STEAM) | 33 | 2026-12-12 | 68 | 68% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 45 | [x] | Hello Kitty Island Adventure (STEAM) | 32 | 2026-12-25 | 104 | 59% |  |
| 46 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 77 | 77% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 47 | [x] | Slow Roads (STEAM) | 30 | 2026-12-24 | 58 | 67% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 48 | [x] | Watch_Dogs (STEAM) | 30 | 2026-12-13 | 54 | 73% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 49 | [x] | River City Girls (EPIC) | 30 | 2026-12-08 | 48 | 66% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 50 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 114 | 67% |  |
| 51 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 29 | 2026-11-29 | 50 | 72% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 52 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 40 | 93% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 53 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 49 | 87% |  |
| 54 | [x] | Black Mesa (STEAM) | 28 | 2026-12-20 | 41 | 75% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 55 | [x] | One More Lawn (STEAM) | 28 | 2026-12-21 | 40 | 62% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 56 | [x] | Saints Row: The Third (STEAM) | 28 | 2026-12-16 | 28 | 64% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 57 | [x] | Mortal Kombat Komplete Edition (STEAM) | 27 | 2026-12-16 | 69 | 75% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 58 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 48 | 58% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 59 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 38 | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 60 | [x] | Watch_Dogs 2 (STEAM) | 26 | 2026-11-30 | 71 | 83% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 61 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 42 | 69% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 62 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 71% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 63 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 71% |  |
| 64 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 100 | 58% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 65 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 39 | 68% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 66 | [x] | A Plague Tale: Innocence (STEAM) | 24 | 2026-12-05 | 26 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 67 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 67% |  |
| 68 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 53 | 61% |  |
| 69 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 23 | 2026-12-24 | 39 | 67% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 70 | [x] | Deliver At All Costs (EPIC) | 22 | 2026-12-16 | 38 | 83% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 71 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 38 | 83% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 72 | [x] | Borderlands GOTY (STEAM) | 22 | 2026-12-23 | 32 | 60% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 73 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 86% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 74 | [x] | My Singing Monsters (STEAM) | 22 | 2026-12-25 | 24 | 60% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 75 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 98% |  |
| 76 | [x] | Rivals of Aether II (STEAM) | 21 | 2026-12-19 | 36 | 67% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 77 | [x] | Changed (STEAM) | 21 | 2026-12-21 | 26 | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 78 | [x] | Dungeon Rampage Remastered (STEAM) | 21 | 2026-12-23 | 22 | 73% |  |
| 79 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 67% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 80 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 20 | 2026-12-11 | 50 | 50% |  |
| 81 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 37 | 77% |  |
| 82 | [x] | Injustice™ 2 (STEAM) | 20 | 2026-12-22 | 36 | 60% |  |
| 83 | [x] | Plague Inc: Evolved (STEAM) | 20 | 2026-12-21 | 35 | 59% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 84 | [x] | Ultimate Custom Night (STEAM) | 20 | 2026-11-29 | 32 | 64% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 85 | [x] | Beyond: Two Souls (STEAM) | 20 | 2026-11-30 | 30 | 74% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 86 | [x] | Big Walk (STEAM) | 20 | 2026-11-29 | 26 | 76% |  |
| 87 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 83% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 88 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 35 | 34% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 89 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 54 | 81% |  |
| 90 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 68% |  |
| 91 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 28 | 63% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 92 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 62% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 93 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 74% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 94 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 20 | 91% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 95 | [x] | BioShock (2007) (STEAM) | 17 | 2026-12-25 | 36 | 55% |  |
| 96 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 33 | 56% |  |
| 97 | [x] | Metro: Last Light Complete Edition (STEAM) | 17 | 2026-12-16 | 26 | 63% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 98 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 68% |  |
| 99 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 80% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 100 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 51 | 72% |  |
| 101 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 34 | 54% |  |
| 102 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 70% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 103 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 81% |  |
| 104 | [x] | DAEMON X MACHINA (EPIC) | 16 | 2026-12-25 | 27 | 64% |  |
| 105 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 74% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 106 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 26 | 76% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 107 | [x] | Opus Magnum (STEAM) | 16 | 2026-12-05 | 23 | 92% |  |
| 108 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 64% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 109 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 110 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 88% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 111 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 46 | 84% |  |
| 112 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 36 | 47% |  |
| 113 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 32 | 25% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 114 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 56% |  |
| 115 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 15 | 2026-12-11 | 28 | 58% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 116 | [x] | My Summer Car (STEAM) | 15 | 2026-12-24 | 27 | 63% |  |
| 117 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 84% |  |
| 118 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 64% |  |
| 119 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 120 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 121 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 122 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 123 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-20 | 32 | 73% |  |
| 124 | [x] | Faster Than Light (EPIC) | 14 | 2026-12-17 | 27 | 100% |  |
| 125 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 27 | 75% |  |
| 126 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 127 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 128 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 90% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 129 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 130 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 131 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 132 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 133 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 134 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 39 | 81% |  |
| 135 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 37 | 88% |  |
| 136 | [x] | FINAL FANTASY VII (2013) (STEAM) | 13 | 2026-12-25 | 28 | 65% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 137 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 79% |  |
| 138 | [x] | CrossCode (GOG) | 13 | 2026-12-16 | 24 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 139 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 91% |  |
| 140 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 2026-12-24 | 23 | 83% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 141 | [x] | Darksiders (STEAM) | 13 | 2026-12-16 | 21 | 71% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 142 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 95% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 143 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 144 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 145 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 27 | 90% |  |
| 146 | [x] | No Socks RPG (STEAM) | 12 | 2026-12-22 | 27 | 83% |  |
| 147 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 26 | 77% |  |
| 148 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 24 | 67% |  |
| 149 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 21 | 60% |  |
| 150 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 151 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 152 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 20 | 69% |  |
| 153 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 154 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 155 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 26 | 74% |  |
| 156 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 23 | n/a |  |
| 157 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 158 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 73% |  |
| 159 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 160 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 31 | 70% |  |
| 161 | [x] | Asphalt Legends  (STEAM) | 10 | 2026-12-22 | 26 | 35% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 162 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 163 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 164 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 165 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 26 | 93% |  |
| 166 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 167 | [x] | ENDLESS Space™ 2 (STEAM) | 8 | 2026-12-25 | 20 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 168 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 169 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 21 | 87% |  |
| 170 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 171 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 25 | 80% | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
