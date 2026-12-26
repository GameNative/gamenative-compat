# GameNative compatibility worklist

Generated: `2026-12-26T04:15:11.841Z` · Ratings since: `2026-09-27T04:15:11.841Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 104 |
| Fix shipped, waiting for ratings | 6 |
| First launch fails | 221 |
| Mixed | 382 |
| Works | 1018 |
| Total | 1821 |

## Does not work (90)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 464 | 586 | 79% (since fix) | Does not open (89%) | 53% | today | 52% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 74 | 77 | 96% (14d) | Does not open (78%) | 24% | today | 21% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Silver Palace (EPIC) | 69 | 72 | 96% (14d) | Does not open (90%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | BioShock (STEAM) | 50 | 62 | 81% (14d) | Does not open (56%) | 45% | 7d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 5 | [ ] | ELDEN RING (STEAM) | 79 | 84 | 94% (since fix) | Does not open (89%) | 53% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | Path of Exile 2 (STEAM) | 45 | 60 | 75% (14d) | Does not open (72%) | 58% | today | 59% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 7 | [ ] | Dungeon Clawler (EPIC) | 33 | 45 | 73% (14d) | Does not open (88%) | 47% | today | 44% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 8 | [ ] | The Witcher: Enhanced Edition (GOG) | 31 | 31 | 100% (14d) | Does not open (75%) | 13% | 2d ago | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 9 | [ ] | Dead by Daylight (STEAM) | 41 | 55 | 75% (since fix) | Does not open (85%) | 49% | today | 51% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 10 | [ ] | Phasmophobia (STEAM) | 23 | 25 | 92% (14d) | Does not open (80%) | 36% | today | 33% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 11 | [x] 2026-10-18 | Project Zomboid (STEAM) | 114 | 139 | 82% (since fix) | Does not open (71%) | 31% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 12 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 22 | 29 | 76% (14d) | Does not open (87%) | 48% | today | 47% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 13 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 20 | 27 | 74% (14d) | Does not open (80%) | 46% | today | 43% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 14 | [ ] | Bloons TD 6 (EPIC) | 19 | 24 | 79% (14d) | Does not open (89%) | 33% | today | 30% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 15 | [ ] | Saints Row 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 35% | today | 38% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 16 | [ ] | Hogwarts Legacy (EPIC) | 19 | 20 | 95% (last 20) | Does not open (86%) | 31% | today | 21% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 17 | [ ] | Sifu (EPIC) | 16 | 23 | 70% (14d) | Does not open (82%) | 55% | today | 47% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 18 | [ ] | VRChat (STEAM) | 26 | 31 | 84% (since fix) | Does not open (82%) | 26% | today | 26% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 19 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 25 | 34 | 74% (since fix) | Controller issues (53%) | 57% | today | 58% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 20 | [ ] | eFootball™ (STEAM) | 14 | 20 | 70% (14d) | Does not open (70%) | 53% | today | 55% |  |
| 21 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (93%) | 55% | 1d ago | 58% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 22 | [ ] | Order of the Sinking Star (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 56% | today | 53% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 23 | [ ] | [REDACTED] (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 32% | 1d ago | 27% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 24 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (74%) | 40% | today | 31% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 25 | [ ] | Path of Exile (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | 22% | today | 17% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 26 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 52% | today | 49% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 27 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 32% | 1d ago | 36% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 28 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 33% | 2d ago | 36% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 29 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 3% | today | 3% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 30 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 18% | 9d ago | n/a |  |
| 31 | [ ] | Backpack Hero (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 31% | today | 25% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 32 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 17% | today | 16% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 33 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 39% | 2d ago | 38% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 34 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (70%) | 12% | today | 17% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 35 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 24% | 2d ago | 22% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 36 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (74%) | 43% | 7d ago | 45% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 37 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (88%) | 0% | 3d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 38 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 12% | 2d ago | 14% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 39 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 30% | 13d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 40 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 47% | today | 45% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 41 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 55% | 1d ago | 50% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 42 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 17 | 20 | 85% (last 20) | Does not open (100%) | 52% | today | 42% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 43 | [ ] | Rayman Legends (STEAM) | 9 | 11 | 82% (since fix) | Does not open (93%) | 19% | today | 19% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 44 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 18% | 19d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 45 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 22% | today | 20% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 46 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 20% | today | 23% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 47 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 46% | 17d ago | 25% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 48 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 43% | today | 29% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 49 | [ ] | Dead Island 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 48% | today | 29% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 50 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 58% | 23d ago | 50% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 51 | [ ] | Blood West (EPIC) | 16 | 20 | 80% (last 20) | Does not open (77%) | 44% | 1d ago | 39% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 52 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 18% | 16d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 53 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 15 | 73% (since fix) | Does not open (85%) | 57% | today | 55% |  |
| 54 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 40% | 2d ago | 40% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 55 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | 0% | 12d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 56 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | 3d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 57 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 10% | 42d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 58 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 9% | 5d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 59 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (81%) | 18% | 3d ago | 17% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 60 | [ ] | Metro Last Light Redux (EPIC) | 16 | 20 | 80% (last 20) | Does not open (81%) | 29% | today | 29% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 61 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 21% | 1d ago | 22% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 62 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 36% | 1d ago | 25% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 63 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 37% | 5d ago | 35% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 64 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 28% | today | 7% (drop) | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 65 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 3d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 66 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 14% | 1d ago | 21% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 67 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 10d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 68 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 18% | 26d ago | 20% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 69 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 27% | 6d ago | 27% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 70 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 53% | 1d ago | 57% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 71 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (59%) | 57% | 4d ago | 52% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 72 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 8d ago | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 73 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (79%) | 27% | 4d ago | 30% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 74 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (74%) | 27% | 8d ago | 30% | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 75 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 10% | 4d ago | 12% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 76 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 6% | 13d ago | 8% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 77 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 47% | 2d ago | 45% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 78 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (96%) | 10% | 2d ago | 5% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 79 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (79%) | 5% | 1d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 80 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 15% | 7d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 81 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 16% | today | 11% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 82 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 33% | today | 30% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 83 | [ ] | Arcade Paradise (EPIC) | 17 | 20 | 85% (last 20) | Does not open (80%) | 40% | today | 25% | [#577](https://github.com/GameNative/gamenative-compat/issues/577) |
| 84 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 0% | today | 0% | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 85 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 0% | 3d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 86 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 38% | today | 37% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 87 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 37% | today | 36% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 88 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 21% | 6d ago | 25% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 89 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 45% | 1d ago | 42% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 90 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 50% | 5d ago | 50% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (104)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | The Sims™ 4 (STEAM) | 53 | 79 | 67% (since fix) | Does not open (87%) | 59% | today | 60% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 2 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 3 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (14d) | Does not open (76%) | 45% | today | 41% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 4 | [ ] | Hogwarts Legacy (STEAM) | 27 | 52 | 52% (since fix) | Does not open (76%) | 59% | today | 60% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 5 | [ ] | Control (EPIC) | 13 | 20 | 65% (last 20) | Does not open (57%) | 54% | 1d ago | 52% |  |
| 6 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 17% | 1d ago | 19% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 7 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 27d ago | n/a |  |
| 8 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (62%) | 52% | today | 41% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 9 | [ ] | BeamNG.drive (STEAM) | 10 | 20 | 50% (14d) | Does not open (80%) | 55% | today | 54% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 10 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (84%) | 58% | 2d ago | 51% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 11 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 57% | today | 67% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 12 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 58% | 1d ago | 59% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 13 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 51% | 1d ago | 51% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 14 | [ ] | Injustice™ 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 57% | today | 52% |  |
| 15 | [ ] | Cyberpunk 2077 (GOG) | 13 | 20 | 65% (last 20) | Does not open (59%) | 53% | 1d ago | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 16 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 23 | 39 | 59% (since fix) | Does not open (75%) | 43% | 1d ago | 43% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 17 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 50% | today | 52% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 18 | [ ] | L.A. Noire (STEAM) | 17 | 26 | 65% (since fix) | Does not open (92%) | 50% | today | 56% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 19 | [ ] | Cat Quest (EPIC) | 11 | 20 | 55% (last 20) | Does not open (56%) | 29% | today | 25% |  |
| 20 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 3d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 21 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (74%) | 47% | today | 41% |  |
| 22 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 49% | today | 47% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 23 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 42% | 10d ago | 42% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 24 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (68%) | 43% | 1d ago | 29% |  |
| 25 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 53d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 26 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 47% | today | 49% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 27 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 5d ago | n/a |  |
| 28 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 29 | [ ] | Max Payne 3 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (84%) | 37% | 2d ago | 35% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 30 | [ ] | Mafia II (Classic) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 30% | today | 30% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 31 | [ ] | South Park The Fractured But Whole (STEAM) | 9 | 15 | 60% (since fix) | Does not open (89%) | 37% | today | 36% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 32 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 7d ago | n/a |  |
| 33 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 1d ago | 50% |  |
| 34 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 35% | today | 38% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 35 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 7d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 36 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 38% | today | 21% |  |
| 37 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 35d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 38 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 42d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 39 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 8d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 40 | [ ] | Diablo® IV (STEAM) | 16 | 25 | 64% (since fix) | Does not open (70%) | 46% | today | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 41 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Controller issues (43%) | 56% | today | 50% |  |
| 42 | [ ] | Delver (STEAM) | 12 | 20 | 60% (last 20) | Does not open (87%) | n/a | 5d ago | n/a |  |
| 43 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 60d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 44 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 25d ago | n/a |  |
| 45 | [ ] | Super Meat Boy (EPIC) | 10 | 20 | 50% (last 20) | Does not open (82%) | 46% | today | 44% |  |
| 46 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 43% | today | 40% |  |
| 47 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 59% | 2d ago | 56% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 48 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 11d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 49 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 29d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 50 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | n/a | 10d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 51 | [ ] | Sol Cesto (EPIC) | 16 | 20 | 80% (last 20) | Does not open (58%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 52 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 6d ago | n/a |  |
| 53 | [ ] | Counter-Strike:Global Offensive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 45% | 2d ago | 42% |  |
| 54 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 9d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 55 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (86%) | n/a | today | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 56 | [ ] | Sorry We're Closed (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 38% | 2d ago | 29% |  |
| 57 | [ ] | Salt and Sanctuary (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 42% | 1d ago | 27% |  |
| 58 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 24d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 59 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 6d ago | n/a |  |
| 60 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 27% | 5d ago | 25% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 61 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 57% | 1d ago | 57% |  |
| 62 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 58% | 3d ago | 57% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 63 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 30d ago | n/a |  |
| 64 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 17d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 65 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 11d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 66 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 11d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 67 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 29% | 4d ago | 35% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 68 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 27d ago | n/a |  |
| 69 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 50% | today | 48% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 70 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 45d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 71 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | today | n/a |  |
| 72 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 53% | 4d ago | 40% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 73 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 19d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 74 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 27% | 1d ago | 24% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 75 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 58% | 12d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 76 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | n/a | 2d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 77 | [ ] | My Summer Car (STEAM) | 12 | 20 | 60% (last 20) | Does not open (58%) | 59% | today | 59% |  |
| 78 | [ ] | Eastern Exorcist (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 55% | 1d ago | 45% |  |
| 79 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 24d ago | n/a |  |
| 80 | [ ] | Car Park Capital (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | n/a | today | n/a |  |
| 81 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 47% | 9d ago | 48% |  |
| 82 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 19d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 83 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 18d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 84 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 8d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 85 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 57% | 7d ago | 64% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 86 | [ ] | Overwatch® (STEAM) | 10 | 16 | 63% (since fix) | Does not open (67%) | 48% | 2d ago | 48% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 87 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 12d ago | n/a |  |
| 88 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | today | n/a |  |
| 89 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | 3d ago | n/a |  |
| 90 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 53% | 1d ago | 42% |  |
| 91 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 36% | 2d ago | 28% |  |
| 92 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 3d ago | n/a |  |
| 93 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (91%) | n/a | 1d ago | n/a |  |
| 94 | [ ] | Deus Ex™ GOTY Edition (GOG) | 12 | 20 | 60% (last 20) | Does not open (67%) | 56% | 1d ago | 50% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 95 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 55% | 7d ago | 47% |  |
| 96 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (91%) | 41% | 4d ago | 39% |  |
| 97 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 3d ago | n/a |  |
| 98 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | today | n/a |  |
| 99 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (64%) | 58% | 8d ago | 58% |  |
| 100 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 52% | 1d ago | 54% |  |
| 101 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 35% | 19d ago | 31% |  |
| 102 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 7d ago | n/a |  |
| 103 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | n/a | 17d ago | n/a |  |
| 104 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 3d ago | n/a |  |

## Fix shipped, waiting for ratings (6)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 2026-12-21 | 7 | 3 | today | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 3 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 6d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 4 | Assassin's Creed II (STEAM) | n/a | 7 | 6 | 3d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 12d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 1 | 0 | 1d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (221)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Blasphemous (STEAM) | 78 | 156 | 50% (14d) | Does not open (57%) | 80% | today | 79% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 71 | 114 | 62% (14d) | Does not open (73%) | 89% | today | 89% |  |
| 3 | [ ] | Terraria (STEAM) | 59 | 91 | 65% (14d) | Does not open (51%) | 66% | today | 69% |  |
| 4 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 58 | 85 | 68% (14d) | Does not open (59%) | 94% | today | 94% |  |
| 5 | [ ] | Halo: The Master Chief Collection (STEAM) | 99 | 172 | 58% (since fix) | Does not open (49%) | 73% | today | 70% |  |
| 6 | [ ] | Grand Theft Auto V Legacy (STEAM) | 198 | 265 | 75% (since fix) | Does not open (87%) | 85% | today | 83% |  |
| 7 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 52 | 77 | 68% (14d) | Does not open (57%) | 85% | today | 83% |  |
| 8 | [ ] | Call of Duty: Black Ops III (STEAM) | 41 | 50 | 82% (14d) | Does not open (84%) | 70% | today | 68% |  |
| 9 | [ ] | Catherine Classic (STEAM) | 35 | 47 | 74% (14d) | No graphics (41%) | 90% | today | 91% |  |
| 10 | [ ] | Baldur's Gate 3 (STEAM) | 34 | 54 | 63% (14d) | Does not open (74%) | 75% | today | 77% |  |
| 11 | [ ] | Valheim (STEAM) | 124 | 208 | 60% (since fix) | Does not open (52%) | 81% | today | 82% |  |
| 12 | [ ] | Half-Life (STEAM) | 27 | 52 | 52% (14d) | Does not open (59%) | 79% | today | 78% |  |
| 13 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 27 | 41 | 66% (14d) | Does not open (50%) | 73% | today | 76% |  |
| 14 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 25 | 31 | 81% (14d) | Does not open (55%) | 93% | today | 94% |  |
| 15 | [ ] | Red Dead Redemption 2 (STEAM) | 83 | 138 | 60% (since fix) | Does not open (90%) | 82% | today | 81% |  |
| 16 | [ ] | Tetris® Effect: Connected (STEAM) | 20 | 34 | 59% (14d) | Does not open (67%) | 92% | today | 91% |  |
| 17 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 19 | 32 | 59% (14d) | Does not open (80%) | 65% | today | 59% |  |
| 18 | [ ] | ROB RUN (STEAM) | 19 | 34 | 56% (14d) | Does not open (75%) | 77% | today | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 19 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 19 | 22 | 86% (14d) | Controller issues (35%) | 64% | 2d ago | 62% |  |
| 20 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 76% | today | 77% |  |
| 21 | [ ] | Counter-Strike 2 (STEAM) | 84 | 138 | 61% (since fix) | Does not open (68%) | 65% | today | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 22 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 17 | 29 | 59% (14d) | Does not open (49%) | 92% | today | 92% |  |
| 23 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 17 | 21 | 81% (14d) | No graphics (53%) | 94% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 24 | [ ] | The Forest (STEAM) | 16 | 20 | 80% (14d) | Does not open (60%) | 88% | today | 88% |  |
| 25 | [ ] | Assetto Corsa (STEAM) | 16 | 30 | 53% (14d) | Does not open (44%) | 74% | 3d ago | 73% |  |
| 26 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 16 | 27 | 59% (14d) | Does not open (61%) | 85% | today | 88% |  |
| 27 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (68%) | 78% | 1d ago | 80% |  |
| 28 | [ ] | Graveyard Keeper (EPIC) | 15 | 24 | 63% (14d) | Does not open (85%) | 67% | today | 66% |  |
| 29 | [ ] | Team Fortress 2 (STEAM) | 14 | 24 | 58% (14d) | Does not open (68%) | 68% | today | 70% |  |
| 30 | [ ] | Devil May Cry 5 (STEAM) | 14 | 27 | 52% (14d) | Does not open (86%) | 70% | today | 71% |  |
| 31 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 98% | today | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 32 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 74% | today | 72% |  |
| 33 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 13 | 22 | 59% (14d) | Does not open (70%) | 73% | today | 78% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 34 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 87% | today | 87% |  |
| 35 | [ ] | Control Ultimate Edition (STEAM) | 12 | 22 | 55% (14d) | Does not open (60%) | 76% | today | 75% |  |
| 36 | [ ] | Garry's Mod (STEAM) | 42 | 80 | 53% (since fix) | Does not open (77%) | 68% | today | 70% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 37 | [ ] | Factorio (STEAM) | 11 | 21 | 52% (14d) | Does not open (52%) | 86% | today | 85% |  |
| 38 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 95% | 2d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 39 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (89%) | 65% | 3d ago | 53% |  |
| 40 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 10 | 20 | 50% (14d) | Does not open (46%) | 77% | 1d ago | 74% |  |
| 41 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 36 | 72 | 50% (since fix) | Does not open (59%) | 91% | today | 90% |  |
| 42 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (39%) | 75% | today | 75% |  |
| 43 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 88% | 7d ago | 86% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 44 | [ ] | Grand Theft Auto: Vice City (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 67% | 1d ago | 62% |  |
| 45 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (87%) | 84% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 46 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 63% | 2d ago | 60% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 47 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 74% | 5d ago | 71% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 48 | [ ] | Dead Space (STEAM) | 15 | 20 | 75% (last 20) | Does not open (61%) | 68% | 1d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 49 | [ ] | 7 Days to Die (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 86% | 2d ago | 88% |  |
| 50 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 33 | 65 | 51% (since fix) | Does not open (66%) | 70% | today | 73% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 51 | [ ] | Lethal Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 82% | 5d ago | 84% |  |
| 52 | [ ] | Dumpster Gang (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 80% | today | 88% |  |
| 53 | [ ] | Door Kickers: Action Squad (STEAM) | 12 | 20 | 60% (last 20) | No graphics (58%) | 97% | 2d ago | 96% |  |
| 54 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (68%) | 70% | 2d ago | 70% |  |
| 55 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 92% | 2d ago | 94% |  |
| 56 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (48%) | 79% | 5d ago | 78% |  |
| 57 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (96%) | 95% | 1d ago | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 58 | [ ] | Deadlock (STEAM) | 12 | 20 | 60% (last 20) | Does not open (48%) | 77% | today | 75% |  |
| 59 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 76% | today | 76% |  |
| 60 | [ ] | Far Cry 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 80% | today | 79% |  |
| 61 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 74% | today | 70% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 62 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (37%) | 67% | today | 67% |  |
| 63 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (73%) | 94% | today | 96% |  |
| 64 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 63% | today | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 65 | [ ] | DiRT Rally (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 97% | today | 97% |  |
| 66 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 78% | 2d ago | 83% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 67 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (45%) | 68% | today | 67% |  |
| 68 | [ ] | Fable - The Lost Chapters (STEAM) | 14 | 20 | 70% (last 20) | Does not open (43%) | 85% | today | 84% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 69 | [ ] | Borderlands 2 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 63% | today | 63% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 70 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 88% | 1d ago | 94% |  |
| 71 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 68% | today | 59% |  |
| 72 | [ ] | American Truck Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 77% | today | 74% |  |
| 73 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (91%) | 82% | today | 81% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 74 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 76% | 3d ago | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 75 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (55%) | 92% | today | 91% |  |
| 76 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (64%) | 92% | 1d ago | 93% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 77 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 73% | 1d ago | n/a |  |
| 78 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 3d ago | 100% |  |
| 79 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 70% | 11d ago | 73% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 80 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 65% | 2d ago | 62% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 81 | [ ] | DAEMON X MACHINA (EPIC) | 16 | 20 | 80% (last 20) | Does not open (93%) | 67% | today | 64% |  |
| 82 | [ ] | Overcooked! 2 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (93%) | 75% | today | 68% |  |
| 83 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (73%) | 90% | 1d ago | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 84 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 86% | today | n/a |  |
| 85 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 22 | 43 | 51% (since fix) | Does not open (76%) | 72% | today | 69% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 86 | [ ] | Astral Party  (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 85% | 2d ago | 83% |  |
| 87 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 95% | today | 93% |  |
| 88 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (51%) | 78% | today | 79% |  |
| 89 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 68% | 3d ago | 61% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 90 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 65% | 5d ago | 66% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 91 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (57%) | 73% | 6d ago | 67% |  |
| 92 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 65% | 12d ago | 63% |  |
| 93 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 85% | 2d ago | 81% |  |
| 94 | [ ] | Rune Factory 3 Special (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 90% | 4d ago | 94% |  |
| 95 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 63% | 5d ago | 73% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 96 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | 83% | today | 87% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 97 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (65%) | 68% | today | 71% |  |
| 98 | [ ] | TBH: Task Bar Hero (STEAM) | 14 | 20 | 70% (last 20) | Does not open (45%) | 71% | today | 71% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 99 | [ ] | Peggle Deluxe (STEAM) | 13 | 24 | 54% (since fix) | Does not open (87%) | 73% | today | 69% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 100 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 81% | 1d ago | 77% |  |
| 101 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (61%) | 91% | 1d ago | 95% |  |
| 102 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 88% | today | 93% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 103 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 69% | 3d ago | 78% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 104 | [ ] | Castlevania Dominus Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (94%) | 97% | today | 97% |  |
| 105 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 80% | 2d ago | 75% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 106 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 67% | 13d ago | 60% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 107 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (37%) | 69% | 3d ago | 73% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 108 | [ ] | Disgaea 5 Complete (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 90% | today | 92% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 109 | [ ] | Fallout 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 66% | today | 59% |  |
| 110 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 71% | 8d ago | 75% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 111 | [ ] | SnowRunner (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 80% | 3d ago | 85% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 112 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 87% | 1d ago | 94% |  |
| 113 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 67% | 10d ago | n/a |  |
| 114 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (54%) | 64% | 1d ago | 60% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 115 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 60% | 4d ago | 57% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 116 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 75% | 2d ago | 82% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 117 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 60% | 21d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 118 | [ ] | Caravan SandWitch (EPIC) | 12 | 20 | 60% (last 20) | Does not open (66%) | 74% | 3d ago | 79% |  |
| 119 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 89% | 4d ago | 91% |  |
| 120 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (95%) | 70% | 1d ago | 66% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 121 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 76% | 18d ago | 77% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 122 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 80% | 7d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 123 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 81% | today | 81% |  |
| 124 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 80% | 5d ago | 79% |  |
| 125 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (92%) | 82% | 1d ago | n/a |  |
| 126 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 78% | 4d ago | 83% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 127 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 95% | 2d ago | 97% |  |
| 128 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 76% | 7d ago | 80% |  |
| 129 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 65% | 2d ago | 63% |  |
| 130 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | 6d ago | n/a |  |
| 131 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (69%) | 73% | 6d ago | n/a |  |
| 132 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 88% | today | 88% |  |
| 133 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 70% | 4d ago | 76% |  |
| 134 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 63% | 3d ago | 64% |  |
| 135 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 72% | 3d ago | 71% |  |
| 136 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 67% | 2d ago | 71% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 137 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 73% | 6d ago | 69% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 138 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 79% | 1d ago | 80% |  |
| 139 | [ ] | V Rising (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 74% | 1d ago | 68% |  |
| 140 | [ ] | Elite Dangerous (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 83% | 4d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 141 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (40%) | 77% | 8d ago | 76% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 142 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 81% | 3d ago | 88% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 143 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 73% | today | 79% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 144 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 76% | 3d ago | 81% |  |
| 145 | [ ] | Rez Infinite (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | 67% | 1d ago | 75% |  |
| 146 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 71% | 12d ago | 86% |  |
| 147 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 4d ago | 100% |  |
| 148 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (87%) | 93% | 5d ago | 95% |  |
| 149 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 60% | 10d ago | 62% |  |
| 150 | [ ] | Football Manager 27 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 87% | today | 84% |  |
| 151 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 79% | 13d ago | 84% |  |
| 152 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 72% | 3d ago | 70% |  |
| 153 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 79% | today | 86% |  |
| 154 | [ ] | DRAGON BALL: Sparking! ZERO (STEAM) | 5 | 10 | 50% (since fix) | Does not open (55%) | 62% | today | 61% |  |
| 155 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 67% | 28d ago | 77% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 156 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (88%) | 83% | 12d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 157 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 71% | 4d ago | 79% |  |
| 158 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 88% | today | 86% |  |
| 159 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 64% | today | 60% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 160 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 93% | 6d ago | 92% |  |
| 161 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 82% | 1d ago | 82% |  |
| 162 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 71% | 13d ago | 67% |  |
| 163 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 64% | 5d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 164 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (67%) | 89% | today | 91% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 165 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 86% | today | 80% |  |
| 166 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 68% | 6d ago | 80% |  |
| 167 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 94% | 4d ago | 88% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 168 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 75% | 7d ago | 76% |  |
| 169 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (56%) | 83% | 2d ago | 94% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 170 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 83% | 1d ago | 84% |  |
| 171 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 84% | today | 84% |  |
| 172 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 100% | 3d ago | 100% |  |
| 173 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 64% | 1d ago | 71% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 174 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 80% | 3d ago | 80% |  |
| 175 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 80% | 1d ago | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 176 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 11 | 20 | 55% (last 20) | Does not open (76%) | 91% | today | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 177 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 75% | 13d ago | 71% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 178 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 69% | 1d ago | 70% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 179 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 76% | 2d ago | 78% |  |
| 180 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 94% | 5d ago | 93% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 181 | [ ] | Control Ultimate Edition (GOG) | 12 | 20 | 60% (last 20) | Does not open (81%) | 71% | 1d ago | 75% |  |
| 182 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 68% | 8d ago | 76% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 183 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 76% | 7d ago | 80% |  |
| 184 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 92% | 12d ago | 90% |  |
| 185 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 75% | 2d ago | 67% |  |
| 186 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 88% | 2d ago | 88% |  |
| 187 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 67% | 2d ago | 73% |  |
| 188 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 69% | today | 67% |  |
| 189 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 7d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 190 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 4d ago | n/a |  |
| 191 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 95% | 16d ago | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 192 | [ ] | Darksiders (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 71% | 2d ago | 74% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 193 | [ ] | Tell Me Why (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 90% | 1d ago | n/a |  |
| 194 | [ ] | Capcom Arcade Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 95% | 1d ago | 93% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 195 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 67% | today | 73% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 196 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 91% | 3d ago | 86% |  |
| 197 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 67% | 2d ago | 62% |  |
| 198 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 86% | 2d ago | 85% |  |
| 199 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 65% | 4d ago | 73% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 200 | [ ] | Assault Android Cactus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 76% | 2d ago | 77% |  |
| 201 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 75% | today | 71% |  |
| 202 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 70% | 4d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 203 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 85% | 16d ago | 86% |  |
| 204 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 100% | 6d ago | 96% |  |
| 205 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 76% | 2d ago | 70% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 206 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 70% | 12d ago | n/a |  |
| 207 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 11 | 20 | 55% (last 20) | Does not open (45%) | 79% | 2d ago | 81% |  |
| 208 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 88% | 12d ago | 88% |  |
| 209 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (69%) | 79% | 1d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 210 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 62% | 10d ago | 64% |  |
| 211 | [ ] | Subnautica 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 93% | 4d ago | 93% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 212 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 94% | 6d ago | 88% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 213 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 91% | 3d ago | 90% |  |
| 214 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 74% | 4d ago | 71% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 215 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 82% | 14d ago | 82% |  |
| 216 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 80% | 6d ago | 79% |  |
| 217 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 62% | today | 58% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 218 | [ ] | Far Far West (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 74% | 1d ago | 70% |  |
| 219 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 92% | 3d ago | 90% |  |
| 220 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 83% | 2d ago | 82% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 221 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (33%) | 64% | 3d ago | 64% |  |

## Recently recovered (167)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 717 | 2026-12-04 | 981 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 266 | 2026-12-17 | 460 | 66% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 176 | 2026-12-10 | 258 | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 169 | 2026-12-04 | 404 | 82% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 71% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 130 | 2026-12-09 | 241 | 71% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 125 | 2026-12-06 | 165 | 61% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Catherine Classic (STEAM) | 114 | 2026-12-04 | 182 | 90% |  |
| 9 | [x] | Borderlands 2 (EPIC) | 113 | 2026-12-25 | 139 | 63% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 10 | [x] | Welcome to Elderfield (STEAM) | 101 | 2026-12-08 | 153 | 58% |  |
| 11 | [x] | Garry's Mod (STEAM) | 100 | 2026-12-14 | 174 | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 12 | [x] | Just Cause 2 (STEAM) | 93 | 2026-12-24 | 133 | 65% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 13 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 83 | 2026-12-23 | 127 | 70% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 14 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 79 | 2026-11-29 | 173 | 77% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 15 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 77 | 2026-12-23 | 95 | 63% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 16 | [x] | Bully: Scholarship Edition (STEAM) | 76 | 2026-12-11 | 208 | 75% |  |
| 17 | [x] | Horizon Chase Turbo (EPIC) | 70 | 2026-12-03 | 186 | 50% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 18 | [x] | Pathogenic (STEAM) | 69 | 2026-12-07 | 199 | 81% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | OMORI (STEAM) | 68 | 2026-12-07 | 105 | 40% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 20 | [x] | Cry of Fear (STEAM) | 66 | 2026-12-16 | 98 | 68% |  |
| 21 | [x] | Happy Wheels (STEAM) | 65 | 2026-12-26 | 88 | 60% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 22 | [x] | Sonic Adventure™ 2  (STEAM) | 63 | 2026-12-18 | 116 | 36% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 23 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 60 | 2026-12-09 | 78 | 84% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 24 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 61 | 78% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 25 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 50 | 2026-12-06 | 118 | 80% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 26 | [x] | Last Epoch (STEAM) | 49 | 2026-12-18 | 78 | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 27 | [x] | Far Cry® 3 (STEAM) | 48 | 2026-12-19 | 68 | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 28 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 47 | 2026-12-03 | 77 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 29 | [x] | POSTAL 2 (STEAM) | 46 | 2026-12-13 | 98 | 62% |  |
| 30 | [x] | Transistor (STEAM) | 46 | 2026-12-03 | 58 | 64% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 31 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 74 | 85% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 32 | [x] | Moonstone Island (STEAM) | 43 | 2026-12-21 | 76 | 49% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 33 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 43 | 2026-12-08 | 70 | 78% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 34 | [x] | Peggle Deluxe (STEAM) | 42 | 2026-12-21 | 67 | 73% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 35 | [x] | Detroit: Become Human (STEAM) | 42 | 2026-12-24 | 44 | 63% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 36 | [x] | Poppy Playtime (STEAM) | 39 | 2026-12-08 | 78 | 67% |  |
| 37 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 167 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 38 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 58 | 55% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 39 | [x] | Hello Kitty Island Adventure (STEAM) | 34 | 2026-12-25 | 106 | 59% |  |
| 40 | [x] | Hollow Knight: Silksong (GOG) | 34 | 2026-12-04 | 86 | 82% |  |
| 41 | [x] | Art of Rally (EPIC) | 34 | 2026-12-10 | 71 | 83% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 42 | [x] | Call of Duty: World at War (STEAM) | 34 | 2026-12-22 | 56 | 74% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 43 | [x] | Hi-Fi RUSH (STEAM) | 33 | 2026-12-12 | 71 | 69% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 44 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 74% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 45 | [x] | River City Girls (EPIC) | 30 | 2026-12-08 | 48 | 64% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 46 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 114 | 67% |  |
| 47 | [x] | Slow Roads (STEAM) | 29 | 2026-12-24 | 57 | 69% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 48 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 29 | 2026-11-29 | 51 | 72% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 49 | [x] | Watch_Dogs (STEAM) | 28 | 2026-12-13 | 53 | 73% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 50 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 48 | 87% |  |
| 51 | [x] | Black Mesa (STEAM) | 28 | 2026-12-20 | 41 | 80% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 52 | [x] | One More Lawn (STEAM) | 28 | 2026-12-21 | 40 | 63% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 53 | [x] | Mortal Kombat Komplete Edition (STEAM) | 27 | 2026-12-16 | 68 | 76% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 54 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 48 | 63% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 55 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 38 | 65% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 56 | [x] | Watch_Dogs 2 (STEAM) | 26 | 2026-11-30 | 71 | 82% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 57 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 42 | 68% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 58 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 70% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 59 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 94% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 60 | [x] | Saints Row: The Third (STEAM) | 26 | 2026-12-16 | 26 | 60% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 61 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 77% |  |
| 62 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 100 | 53% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 63 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 39 | 69% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 64 | [x] | A Plague Tale: Innocence (STEAM) | 24 | 2026-12-05 | 26 | 75% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 65 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 53 | 64% |  |
| 66 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 29 | 88% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 67 | [x] | Alien: Isolation (EPIC) | 22 | 2026-12-06 | 56 | 65% |  |
| 68 | [x] | Deliver At All Costs (EPIC) | 22 | 2026-12-16 | 38 | 83% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 69 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 38 | 91% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 70 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 22 | 2026-12-24 | 38 | 67% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 71 | [x] | Borderlands GOTY (STEAM) | 22 | 2026-12-23 | 33 | 64% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 72 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 98% |  |
| 73 | [x] | Overcooked! 2 (EPIC) | 21 | 2026-12-04 | 39 | 75% |  |
| 74 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-21 | 36 | 62% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 75 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 60% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 76 | [x] | Dungeon Rampage Remastered (STEAM) | 21 | 2026-12-23 | 22 | 73% |  |
| 77 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 20 | 2026-12-11 | 50 | 50% |  |
| 78 | [x] | Rivals of Aether II (STEAM) | 20 | 2026-12-19 | 35 | 69% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 79 | [x] | Ultimate Custom Night (STEAM) | 20 | 2026-11-29 | 32 | 64% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 80 | [x] | Beyond: Two Souls (STEAM) | 20 | 2026-11-30 | 30 | 73% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 81 | [x] | Big Walk (STEAM) | 20 | 2026-11-29 | 26 | 76% |  |
| 82 | [x] | Changed (STEAM) | 20 | 2026-12-21 | 25 | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 83 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 83% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 84 | [x] | BioShock (2007) (STEAM) | 19 | 2026-12-25 | 44 | 58% |  |
| 85 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 36 | 38% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 86 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 52 | 87% |  |
| 87 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 46 | 71% |  |
| 88 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 28 | 65% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 89 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 67% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 90 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 21 | 73% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 91 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 76% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 92 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 42 | 85% |  |
| 93 | [x] | Grim Dawn (GOG) | 17 | 2026-12-26 | 32 | 70% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 94 | [x] | Metro: Last Light Complete Edition (STEAM) | 17 | 2026-12-16 | 26 | 68% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 95 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 68% |  |
| 96 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 80% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 97 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 50 | 70% |  |
| 98 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 73% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 99 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 28 | 85% |  |
| 100 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 28 | 76% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 101 | [x] | DAEMON X MACHINA (EPIC) | 16 | 2026-12-25 | 27 | 67% |  |
| 102 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 74% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 103 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 104 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 88% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 105 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 46 | 84% |  |
| 106 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 36 | 47% |  |
| 107 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 33 | 57% |  |
| 108 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 58% |  |
| 109 | [x] | Sol Cesto (STEAM) | 15 | 2026-12-08 | 31 | 61% |  |
| 110 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 15 | 2026-12-11 | 28 | 57% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 111 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 26 | 81% |  |
| 112 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 60% |  |
| 113 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 23 | 86% |  |
| 114 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 115 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 116 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 117 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 2026-12-20 | 20 | 64% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 118 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-20 | 32 | 67% |  |
| 119 | [x] | Faster Than Light (EPIC) | 14 | 2026-12-17 | 27 | 91% |  |
| 120 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 27 | 75% |  |
| 121 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 122 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 123 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 73% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 124 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 125 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 126 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 127 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 128 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 129 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 40 | 81% |  |
| 130 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 30 | 24% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 131 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 80% |  |
| 132 | [x] | Lost Planet: Extreme Condition (STEAM) | 13 | 2026-12-26 | 24 | 62% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 133 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 90% |  |
| 134 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 2026-12-24 | 23 | 83% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 135 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 95% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 136 | [x] | Darksiders (STEAM) | 13 | 2026-12-16 | 20 | 71% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 137 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 138 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 139 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 27 | 91% |  |
| 140 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-25 | 27 | 65% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 141 | [x] | No Socks RPG (STEAM) | 12 | 2026-12-22 | 27 | 82% |  |
| 142 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 26 | 82% |  |
| 143 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 23 | 67% |  |
| 144 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 21 | 62% |  |
| 145 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 21 | 75% |  |
| 146 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 147 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 148 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 149 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 150 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 26 | 76% |  |
| 151 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 152 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 70% |  |
| 153 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 154 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 31 | n/a |  |
| 155 | [x] | Asphalt Legends  (STEAM) | 10 | 2026-12-22 | 26 | 44% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 156 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 157 | [x] | CrossCode (GOG) | 10 | 2026-12-16 | 21 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 158 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 159 | [x] | Antichamber (STEAM) | 10 | 2026-12-26 | 20 | 64% |  |
| 160 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 161 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 162 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 26 | 94% |  |
| 163 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 164 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 165 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 21 | 88% |  |
| 166 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | n/a |  |
| 167 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 25 | 80% | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
