# GameNative compatibility worklist

Generated: `2026-12-27T04:15:11.806Z` · Ratings since: `2026-09-28T04:15:11.806Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 99 |
| Fix shipped, waiting for ratings | 6 |
| First launch fails | 218 |
| Mixed | 383 |
| Works | 1017 |
| Total | 1813 |

## Does not work (90)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 482 | 608 | 79% (since fix) | Does not open (89%) | 52% | today | 51% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 72 | 76 | 95% (14d) | Does not open (78%) | 24% | today | 21% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Silver Palace (EPIC) | 69 | 72 | 96% (14d) | Does not open (90%) | 25% | today | 22% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | Path of Exile 2 (STEAM) | 52 | 65 | 80% (14d) | Does not open (78%) | 57% | today | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 5 | [ ] | ELDEN RING (STEAM) | 84 | 90 | 93% (since fix) | Does not open (89%) | 55% | today | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | BioShock (STEAM) | 34 | 43 | 79% (14d) | Does not open (57%) | 44% | 8d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 7 | [ ] | The Witcher: Enhanced Edition (GOG) | 30 | 30 | 100% (14d) | Does not open (75%) | 13% | 3d ago | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 27 | 33 | 82% (14d) | Does not open (86%) | 51% | today | 49% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [ ] | Phasmophobia (STEAM) | 24 | 26 | 92% (14d) | Does not open (80%) | 34% | today | 31% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 10 | [ ] | Dead by Daylight (STEAM) | 41 | 55 | 75% (since fix) | Does not open (85%) | 50% | 1d ago | 51% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [x] 2026-10-18 | Project Zomboid (STEAM) | 117 | 142 | 82% (since fix) | Does not open (71%) | 31% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 12 | [ ] | Sifu (EPIC) | 17 | 23 | 74% (14d) | Does not open (83%) | 51% | today | 45% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 13 | [ ] | Bloons TD 6 (EPIC) | 17 | 23 | 74% (14d) | Does not open (89%) | 33% | today | 29% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 14 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 16 | 23 | 70% (14d) | Does not open (80%) | 44% | today | 41% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 15 | [ ] | Saints Row 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (98%) | 35% | today | 38% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 16 | [ ] | VRChat (STEAM) | 28 | 34 | 82% (since fix) | Does not open (84%) | 27% | today | 27% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 17 | [ ] | Hogwarts Legacy (EPIC) | 18 | 20 | 90% (last 20) | Does not open (84%) | 27% | today | 19% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 18 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 26 | 35 | 74% (since fix) | Controller issues (52%) | 59% | today | 59% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 19 | [ ] | eFootball™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 53% | 1d ago | 53% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 20 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (93%) | 52% | 2d ago | 56% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 21 | [ ] | Order of the Sinking Star (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 52% | today | 51% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 22 | [ ] | [REDACTED] (EPIC) | 19 | 20 | 95% (last 20) | Does not open (65%) | 33% | 2d ago | 28% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 23 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (74%) | 38% | 1d ago | 30% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 24 | [ ] | Path of Exile (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | 21% | 1d ago | 17% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 25 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (77%) | 51% | today | 48% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 26 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 34% | 2d ago | 36% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 27 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 31% | 3d ago | 33% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 28 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 2% | 1d ago | 3% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 29 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 17% | 10d ago | 20% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 30 | [ ] | Backpack Hero (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 30% | 1d ago | 25% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 31 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 33% | today | 30% |  |
| 32 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 20% | today | 19% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 33 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 38% | 3d ago | 43% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 34 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (70%) | 14% | 1d ago | 17% | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 35 | [ ] | Dust: An Elysian Tail (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 29% | today | 26% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 36 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (74%) | 40% | 8d ago | 39% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 37 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (87%) | 0% | 4d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 38 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 18% | 3d ago | 20% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 39 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 30% | 14d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 40 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 52% | today | 43% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 41 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 47% | 1d ago | 45% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 42 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 55% | 2d ago | 52% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 43 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 18% | 20d ago | 11% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 44 | [ ] | Rayman Legends (STEAM) | 9 | 11 | 82% (since fix) | Does not open (93%) | 18% | 1d ago | 18% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 45 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 23% | 1d ago | 20% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 46 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 25% | 1d ago | 26% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 47 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (78%) | 29% | 18d ago | 25% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 48 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 41% | 1d ago | 29% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 49 | [ ] | Dead Island 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 35% | 1d ago | 28% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 50 | [ ] | Blood West (EPIC) | 16 | 20 | 80% (last 20) | Does not open (77%) | 42% | 2d ago | 38% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 51 | [ ] | MudRunner (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 32% | today | 22% |  |
| 52 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 15 | 73% (since fix) | Does not open (85%) | 55% | 1d ago | 53% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 53 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 15% | 17d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 54 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 36% | 3d ago | 36% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 55 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | 4d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 56 | [ ] | LEGO® Worlds (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 43% | today | 40% |  |
| 57 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (81%) | 17% | 4d ago | 16% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 58 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | 0% | 13d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 59 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 10% | 43d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 60 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 10% | 6d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 61 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 57% | 5d ago | 57% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 62 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 20% | 2d ago | 21% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 63 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | today | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 64 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 28% | today | 28% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 65 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 41% | 6d ago | 38% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 66 | [ ] | Astral Ascent (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 29% | today | 11% |  |
| 67 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 4d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 68 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 15% | 2d ago | 20% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 69 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 11d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 70 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 25% | 7d ago | 25% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 71 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 33% | 2d ago | 25% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 72 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (59%) | 54% | 5d ago | 50% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 73 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (79%) | 29% | 5d ago | 30% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 74 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 22% | 1d ago | 7% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 75 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | 27% | 9d ago | 30% | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 76 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 17% | 27d ago | 19% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 77 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 17% | 5d ago | 12% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 78 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 53% | 2d ago | 56% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 79 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 30% | 11d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 80 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 48% | 3d ago | 46% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 81 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 6% | 14d ago | 8% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 82 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (78%) | 5% | 2d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 83 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 17% | 8d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 84 | [ ] | Prince of Persia The Lost Crown (STEAM) | 11 | 12 | 92% (since fix) | Does not open (96%) | 10% | 3d ago | 5% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 85 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 17% | today | 11% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 86 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 0% | 4d ago | 0% | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 87 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 39% | 1d ago | 37% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 88 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (63%) | 35% | 1d ago | 35% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 89 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 43% | 2d ago | 38% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 90 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 19% | today | 21% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |

## Probably does not work (99)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 34 | 50 | 68% (14d) | Does not open (88%) | 51% | today | 48% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | The Sims™ 4 (STEAM) | 53 | 79 | 67% (since fix) | Does not open (88%) | 56% | 1d ago | 58% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 3 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 4 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 43% | today | 40% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 5 | [ ] | Horizon Chase Turbo (EPIC) | 11 | 21 | 52% (14d) | Does not open (85%) | 43% | today | 35% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 6 | [ ] | Control (EPIC) | 13 | 20 | 65% (last 20) | Does not open (55%) | 53% | 2d ago | 52% |  |
| 7 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 28d ago | n/a |  |
| 8 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (62%) | 49% | 1d ago | 40% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 9 | [ ] | BeamNG.drive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 54% | 1d ago | 53% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 10 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 26% | today | 29% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 11 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 57% | 3d ago | 51% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 12 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 59% | 2d ago | 58% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 13 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 50% | 2d ago | 50% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 14 | [ ] | Cyberpunk 2077 (GOG) | 13 | 20 | 65% (last 20) | Does not open (59%) | 53% | 2d ago | 51% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 15 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 24 | 40 | 60% (since fix) | Does not open (75%) | 41% | today | 41% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 16 | [ ] | Injustice™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 56% | today | 53% |  |
| 17 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 50% | today | 56% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 18 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 51% | today | 53% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 19 | [ ] | Cat Quest (EPIC) | 11 | 20 | 55% (last 20) | Does not open (57%) | 32% | today | 28% |  |
| 20 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 4d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 21 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (74%) | 44% | 1d ago | 38% |  |
| 22 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 49% | 1d ago | 49% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 23 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 48% | 11d ago | 48% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 24 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (80%) | 46% | 1d ago | 48% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 25 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (68%) | 38% | 2d ago | 30% |  |
| 26 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 54d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 27 | [ ] | Max Payne 3 (STEAM) | 15 | 24 | 63% (since fix) | Does not open (83%) | 39% | 3d ago | 37% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 28 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 6d ago | n/a |  |
| 29 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 8d ago | n/a |  |
| 30 | [ ] | Bad Cheese (EPIC) | 13 | 20 | 65% (last 20) | Does not open (94%) | 57% | today | 53% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 31 | [ ] | Super Meat Boy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 42% | today | 40% |  |
| 32 | [ ] | South Park The Fractured But Whole (STEAM) | 9 | 16 | 56% (since fix) | Does not open (88%) | 42% | today | 38% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 33 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 8d ago | n/a |  |
| 34 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 2d ago | 50% |  |
| 35 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 34% | 1d ago | 36% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 36 | [ ] | Mafia II (Classic) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 34% | today | 36% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 37 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 8d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 38 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 36d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 39 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 43d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 40 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 9d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 41 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Controller issues (43%) | 53% | 1d ago | 49% |  |
| 42 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | today | n/a |  |
| 43 | [ ] | Diablo® IV (STEAM) | 16 | 25 | 64% (since fix) | Does not open (72%) | 52% | 1d ago | 54% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 44 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 61d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 45 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | today | n/a |  |
| 46 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 12d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 47 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 30d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 48 | [ ] | Sol Cesto (EPIC) | 16 | 20 | 80% (last 20) | Does not open (56%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 49 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 7d ago | n/a |  |
| 50 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | n/a | 7d ago | n/a |  |
| 51 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 10d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 52 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (86%) | n/a | 1d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 53 | [ ] | Counter-Strike:Global Offensive (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 45% | 3d ago | 43% |  |
| 54 | [ ] | Salt and Sanctuary (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 38% | 2d ago | 27% |  |
| 55 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 25d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 56 | [ ] | Sorry We're Closed (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 33% | 3d ago | 27% |  |
| 57 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 30% | 6d ago | 29% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 58 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 7d ago | n/a |  |
| 59 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 57% | 4d ago | 57% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 60 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 31d ago | n/a |  |
| 61 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 18d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 62 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 12d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 63 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 12d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 64 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 29% | 5d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 65 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 49% | 1d ago | 50% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 66 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 1d ago | n/a |  |
| 67 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 53% | 5d ago | 42% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 68 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 27% | 2d ago | 24% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 69 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 55% | 13d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 70 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | n/a | 3d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 71 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 28d ago | n/a |  |
| 72 | [ ] | My Summer Car (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 58% | 1d ago | 59% |  |
| 73 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 25d ago | n/a |  |
| 74 | [ ] | Eastern Exorcist (EPIC) | 12 | 20 | 60% (last 20) | Does not open (44%) | 45% | 2d ago | 45% |  |
| 75 | [ ] | Overwatch® (STEAM) | 11 | 17 | 65% (since fix) | Does not open (68%) | 43% | today | 42% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 76 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 46d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 77 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 20d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 78 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 45% | 10d ago | 48% |  |
| 79 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 20d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 80 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (33%) | n/a | 9d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 81 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 19d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 82 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 53% | 8d ago | 64% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 83 | [ ] | Car Park Capital (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | n/a | 1d ago | n/a |  |
| 84 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 38% | today | 40% |  |
| 85 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | 1d ago | n/a |  |
| 86 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | 2d ago | 42% |  |
| 87 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | 4d ago | n/a |  |
| 88 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 4d ago | n/a |  |
| 89 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (82%) | 58% | 8d ago | 52% |  |
| 90 | [ ] | Alba - A Wildlife Adventure (EPIC) | 11 | 20 | 55% (last 20) | Does not open (67%) | 36% | 3d ago | 28% |  |
| 91 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 50% | 11d ago | 47% |  |
| 92 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (100%) | n/a | 4d ago | n/a |  |
| 93 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 1d ago | n/a |  |
| 94 | [ ] | Look Outside (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 95 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (91%) | 41% | 5d ago | 39% |  |
| 96 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 32% | today | 30% |  |
| 97 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 54% | 2d ago | 56% |  |
| 98 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | n/a | 18d ago | n/a |  |
| 99 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 4d ago | n/a |  |

## Fix shipped, waiting for ratings (6)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 2 | 2 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 2026-12-21 | 8 | 3 | today | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 3 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 7d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 4 | Assassin's Creed II (STEAM) | n/a | 8 | 7 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 13d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 8 | 5 | today | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (218)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 68 | 110 | 62% (14d) | Does not open (73%) | 89% | today | 89% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 64 | 91 | 70% (14d) | Does not open (59%) | 94% | today | 95% |  |
| 3 | [ ] | Terraria (STEAM) | 62 | 97 | 64% (14d) | Does not open (52%) | 67% | today | 70% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 105 | 182 | 58% (since fix) | Does not open (50%) | 72% | today | 70% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 54 | 80 | 68% (14d) | Does not open (57%) | 85% | today | 84% |  |
| 6 | [ ] | Grand Theft Auto V Legacy (STEAM) | 202 | 269 | 75% (since fix) | Does not open (87%) | 84% | today | 83% |  |
| 7 | [ ] | Call of Duty: Black Ops III (STEAM) | 38 | 47 | 81% (14d) | Does not open (84%) | 68% | today | 67% |  |
| 8 | [ ] | Catherine Classic (STEAM) | 36 | 48 | 75% (14d) | No graphics (42%) | 90% | today | 91% |  |
| 9 | [ ] | Valheim (STEAM) | 126 | 211 | 60% (since fix) | Does not open (52%) | 82% | today | 83% |  |
| 10 | [ ] | Half-Life (STEAM) | 31 | 57 | 54% (14d) | Does not open (58%) | 79% | today | 78% |  |
| 11 | [ ] | Baldur's Gate 3 (STEAM) | 27 | 45 | 60% (14d) | Does not open (74%) | 74% | 1d ago | 76% |  |
| 12 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 27 | 33 | 82% (14d) | Does not open (55%) | 93% | today | 94% |  |
| 13 | [ ] | Red Dead Redemption 2 (STEAM) | 85 | 142 | 60% (since fix) | Does not open (90%) | 83% | today | 82% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 23 | 91% (14d) | Does not open (88%) | 75% | today | 77% |  |
| 15 | [ ] | Tetris® Effect: Connected (STEAM) | 20 | 35 | 57% (14d) | Does not open (67%) | 93% | today | 92% |  |
| 16 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 19 | 34 | 56% (14d) | Does not open (80%) | 65% | today | 60% |  |
| 17 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 19 | 24 | 79% (14d) | Controller issues (35%) | 66% | today | 64% |  |
| 18 | [ ] | The Forest (STEAM) | 18 | 24 | 75% (14d) | Does not open (63%) | 88% | today | 89% |  |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 86 | 140 | 61% (since fix) | Does not open (67%) | 64% | today | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 17 | 32 | 53% (14d) | Does not open (50%) | 92% | today | 92% |  |
| 21 | [ ] | ROB RUN (STEAM) | 17 | 31 | 55% (14d) | Does not open (75%) | 76% | 1d ago | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 22 | [ ] | Factorio (STEAM) | 16 | 26 | 62% (14d) | Does not open (46%) | 85% | today | 84% |  |
| 23 | [ ] | Team Fortress 2 (STEAM) | 16 | 26 | 62% (14d) | Does not open (67%) | 68% | today | 69% |  |
| 24 | [ ] | Assetto Corsa (STEAM) | 16 | 30 | 53% (14d) | Does not open (45%) | 72% | today | 72% |  |
| 25 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 16 | 29 | 55% (14d) | Does not open (60%) | 86% | today | 88% |  |
| 26 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | 94% | 1d ago | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 27 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 15 | 23 | 65% (14d) | Does not open (51%) | 73% | today | 76% |  |
| 28 | [ ] | Devil May Cry 5 (STEAM) | 15 | 27 | 56% (14d) | Does not open (86%) | 72% | today | 72% |  |
| 29 | [ ] | Graveyard Keeper (EPIC) | 15 | 24 | 63% (14d) | Does not open (85%) | 65% | 1d ago | 63% |  |
| 30 | [ ] | Fallout: New Vegas (EPIC) | 18 | 20 | 90% (last 20) | Does not open (68%) | 81% | 2d ago | 81% |  |
| 31 | [ ] | Grand Theft Auto: Vice City (STEAM) | 16 | 20 | 80% (last 20) | Does not open (41%) | 65% | today | 64% |  |
| 32 | [ ] | Hogwarts Legacy (STEAM) | 29 | 56 | 52% (since fix) | Does not open (78%) | 60% | today | 62% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 33 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 98% | 1d ago | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 34 | [ ] | Control Ultimate Edition (STEAM) | 12 | 22 | 55% (14d) | Does not open (60%) | 74% | 1d ago | 74% |  |
| 35 | [ ] | Rocket League (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 74% | today | 72% |  |
| 36 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 87% | today | 87% |  |
| 37 | [ ] | Garry's Mod (STEAM) | 42 | 83 | 51% (since fix) | Does not open (77%) | 69% | today | 71% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 38 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (43%) | 73% | today | 73% |  |
| 39 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 74% | today | 70% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 40 | [ ] | Door Kickers: Action Squad (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 97% | today | 96% |  |
| 41 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 38 | 74 | 51% (since fix) | Does not open (58%) | 88% | today | 88% |  |
| 42 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 95% | 3d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 43 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 74% | today | 79% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 44 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 64% | 4d ago | 53% |  |
| 45 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 89% | 8d ago | 88% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 46 | [ ] | One More Lawn (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 62% | today | 60% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 47 | [ ] | Dead Space (STEAM) | 15 | 20 | 75% (last 20) | Does not open (61%) | 69% | today | 69% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 48 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 86% | today | 87% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 49 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 61% | 1d ago | 67% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 50 | [ ] | 7 Days to Die (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 85% | today | 86% |  |
| 51 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 33 | 66 | 50% (since fix) | Does not open (66%) | 70% | today | 73% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 52 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 69% | today | 68% |  |
| 53 | [ ] | Dumpster Gang (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 85% | 1d ago | 88% |  |
| 54 | [ ] | Deadlock (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 75% | today | 75% |  |
| 55 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 88% | today | 89% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 56 | [ ] | just volleyball (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 92% | 3d ago | 94% |  |
| 57 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (46%) | 80% | today | 78% |  |
| 58 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (97%) | 95% | today | 98% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 59 | [ ] | Alabaster Dawn (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (37%) | 65% | today | 65% |  |
| 60 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 10 | 20 | 50% (last 20) | Does not open (58%) | 80% | today | 85% |  |
| 61 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 76% | 1d ago | 76% |  |
| 62 | [ ] | Far Cry 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 80% | 1d ago | 80% |  |
| 63 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 71% | 1d ago | 68% | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 64 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 68% | today | 68% |  |
| 65 | [ ] | SurrounDead (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (71%) | 93% | 1d ago | 95% |  |
| 66 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 64% | 1d ago | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 67 | [ ] | DiRT Rally (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 96% | 1d ago | 95% |  |
| 68 | [ ] | Fable - The Lost Chapters (STEAM) | 14 | 20 | 70% (last 20) | Does not open (43%) | 84% | 1d ago | 84% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 69 | [ ] | Borderlands 2 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 62% | 1d ago | 63% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 70 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 79% | 3d ago | 83% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 71 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 90% | 2d ago | 94% |  |
| 72 | [ ] | Castlevania Dominus Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (94%) | 97% | today | 97% |  |
| 73 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 66% | 1d ago | 58% |  |
| 74 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (91%) | 85% | 1d ago | 83% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 75 | [ ] | American Truck Simulator (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 78% | 1d ago | 76% |  |
| 76 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (55%) | 88% | 1d ago | 91% |  |
| 77 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 78% | 4d ago | 79% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 78 | [ ] | Milki Delivery (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 95% | today | 94% |  |
| 79 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (44%) | 64% | 2d ago | n/a |  |
| 80 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 4d ago | 100% |  |
| 81 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (73%) | 86% | 2d ago | 95% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 82 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 68% | 12d ago | 70% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 83 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (74%) | 69% | 3d ago | 64% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 84 | [ ] | DAEMON X MACHINA (EPIC) | 16 | 20 | 80% (last 20) | Does not open (93%) | 65% | 1d ago | 64% |  |
| 85 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 65% | today | 58% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 86 | [ ] | Overcooked! 2 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (93%) | 75% | 1d ago | 70% |  |
| 87 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 85% | today | 87% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 88 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 92% | 1d ago | n/a |  |
| 89 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 22 | 43 | 51% (since fix) | Does not open (76%) | 77% | 1d ago | 75% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 90 | [ ] | Astral Party  (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 85% | 3d ago | 83% |  |
| 91 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 82% | today | 80% |  |
| 92 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 79% | 1d ago | 80% |  |
| 93 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 68% | 6d ago | 69% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 94 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (60%) | 70% | 7d ago | 66% |  |
| 95 | [ ] | Rune Factory 3 Special (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 90% | 5d ago | 95% |  |
| 96 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 64% | 13d ago | 67% |  |
| 97 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 67% | 6d ago | 74% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 98 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 85% | 3d ago | 82% |  |
| 99 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (61%) | 69% | 1d ago | 73% |  |
| 100 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (84%) | 93% | today | 96% |  |
| 101 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 89% | today | 86% |  |
| 102 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 76% | 1d ago | 77% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 103 | [ ] | TBH: Task Bar Hero (STEAM) | 14 | 20 | 70% (last 20) | Does not open (45%) | 70% | 1d ago | 68% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 104 | [ ] | Peggle Deluxe (STEAM) | 13 | 25 | 52% (since fix) | Does not open (87%) | 73% | today | 71% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 105 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 75% | 4d ago | 81% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 106 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (60%) | 91% | 2d ago | 95% |  |
| 107 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (68%) | 88% | 1d ago | 93% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 108 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 61% | 14d ago | 53% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 109 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 81% | today | 77% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 110 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (37%) | 67% | 4d ago | 69% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 111 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 89% | today | 92% |  |
| 112 | [ ] | Disgaea 5 Complete (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 90% | 1d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 113 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 76% | 3d ago | 83% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 114 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 60% | 22d ago | n/a | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 115 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 87% | 2d ago | 94% |  |
| 116 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (54%) | 61% | 2d ago | 58% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 117 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 75% | today | 75% |  |
| 118 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 61% | today | 56% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 119 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 77% | 19d ago | 79% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 120 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 75% | 8d ago | 80% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 121 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 69% | today | 75% |  |
| 122 | [ ] | Dishonored 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 69% | 2d ago | 67% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 123 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 62% | today | 55% |  |
| 124 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 79% | today | 78% |  |
| 125 | [ ] | Minecraft Dungeons II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (81%) | 74% | today | 77% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 126 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 82% | 1d ago | 81% |  |
| 127 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 75% | 8d ago | 80% |  |
| 128 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 65% | 3d ago | 63% |  |
| 129 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 80% | 6d ago | 81% |  |
| 130 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (66%) | 72% | today | 78% |  |
| 131 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (92%) | 83% | 2d ago | 80% |  |
| 132 | [ ] | MapleStory (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 80% | today | 86% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 133 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 95% | 3d ago | 97% |  |
| 134 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 71% | 7d ago | 70% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 135 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (69%) | 77% | 7d ago | 70% |  |
| 136 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 93% | today | 93% |  |
| 137 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 63% | 4d ago | 65% |  |
| 138 | [ ] | Elite Dangerous (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 90% | 5d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 139 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 86% | today | 89% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 140 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 73% | 1d ago | 79% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 141 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 68% | 3d ago | 74% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 142 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 73% | 13d ago | 86% |  |
| 143 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 5d ago | 100% |  |
| 144 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 88% | today | 87% |  |
| 145 | [ ] | V Rising (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 72% | 2d ago | 69% |  |
| 146 | [ ] | DRAGON BALL: Sparking! ZERO (STEAM) | 5 | 10 | 50% (since fix) | Does not open (55%) | 60% | 1d ago | 60% |  |
| 147 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 71% | 29d ago | 80% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 148 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 77% | today | 81% |  |
| 149 | [ ] | Rez Infinite (STEAM) | 14 | 20 | 70% (last 20) | Does not open (85%) | 72% | 2d ago | 76% |  |
| 150 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 61% | 2d ago | 61% |  |
| 151 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (55%) | 74% | 5d ago | 79% |  |
| 152 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (81%) | 96% | today | 96% |  |
| 153 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 60% | 11d ago | 63% |  |
| 154 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 89% | today | 89% |  |
| 155 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 80% | 14d ago | 86% |  |
| 156 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 76% | 4d ago | 73% |  |
| 157 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 60% | today | 61% |  |
| 158 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 82% | 1d ago | 84% |  |
| 159 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 76% | 14d ago | 71% |  |
| 160 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (88%) | 83% | 13d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 161 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 64% | 6d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 162 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (67%) | 88% | 1d ago | 91% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 163 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 87% | 1d ago | 83% |  |
| 164 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 93% | 5d ago | 88% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 165 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 73% | 8d ago | 75% |  |
| 166 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 67% | 1d ago | 64% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 167 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 82% | 2d ago | 84% |  |
| 168 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | 2d ago | 85% |  |
| 169 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 84% | 1d ago | 84% |  |
| 170 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 78% | 7d ago | 81% |  |
| 171 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 100% | 4d ago | 100% |  |
| 172 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | 67% | today | 72% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 173 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 79% | 4d ago | 80% |  |
| 174 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 79% | 2d ago | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 175 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (56%) | 88% | 3d ago | 94% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 176 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 75% | 14d ago | 73% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 177 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 95% | 6d ago | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 178 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 78% | 9d ago | 79% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 179 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 76% | 8d ago | 73% |  |
| 180 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 92% | 13d ago | 90% |  |
| 181 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 11 | 20 | 55% (last 20) | Does not open (71%) | 86% | 1d ago | 83% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 182 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 76% | 3d ago | 69% |  |
| 183 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 84% | 3d ago | 83% |  |
| 184 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 72% | 1d ago | 67% |  |
| 185 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 8d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 186 | [ ] | Darksiders (STEAM) | 13 | 20 | 65% (last 20) | Does not open (45%) | 73% | 3d ago | 75% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 187 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 5d ago | 70% |  |
| 188 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (82%) | 75% | today | 79% |  |
| 189 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 65% | 1d ago | 73% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 190 | [ ] | Human Fall Flat (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 69% | 3d ago | 76% |  |
| 191 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 100% | today | 96% |  |
| 192 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 67% | 3d ago | 63% |  |
| 193 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 88% | 3d ago | 87% |  |
| 194 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 89% | today | 89% |  |
| 195 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 65% | 5d ago | 72% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 196 | [ ] | Assault Android Cactus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 78% | 3d ago | 79% |  |
| 197 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 75% | 1d ago | 71% |  |
| 198 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 64% | 5d ago | 60% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 199 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 85% | 17d ago | 87% |  |
| 200 | [ ] | Capcom Arcade Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 96% | today | 94% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 201 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 92% | 4d ago | 88% |  |
| 202 | [ ] | Subnautica 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 89% | today | 88% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 203 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 76% | 3d ago | 70% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 204 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 73% | 13d ago | n/a |  |
| 205 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 11 | 20 | 55% (last 20) | Does not open (45%) | 79% | 3d ago | 81% |  |
| 206 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (69%) | 79% | 2d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 207 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 91% | 4d ago | 91% |  |
| 208 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (75%) | 82% | today | 80% |  |
| 209 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 80% | 5d ago | 77% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 210 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 82% | 15d ago | 82% |  |
| 211 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 81% | 7d ago | 81% |  |
| 212 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 62% | 1d ago | 58% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 213 | [ ] | Far Far West (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 74% | 2d ago | 71% |  |
| 214 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 80% | 4d ago | 82% |  |
| 215 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 94% | 7d ago | 86% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 216 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 85% | 3d ago | 83% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 217 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 67% | today | 60% |  |
| 218 | [ ] | CRUEL (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 83% | today | 82% | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |

## Recently recovered (165)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 705 | 2026-12-04 | 969 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 264 | 2026-12-17 | 460 | 67% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 175 | 2026-12-10 | 257 | 64% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 171 | 2026-12-04 | 409 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 159 | 74% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 130 | 2026-12-09 | 241 | 73% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 125 | 2026-12-06 | 166 | 58% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Hogwarts Legacy (STEAM) | 121 | 2026-12-27 | 187 | 60% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 9 | [x] | Catherine Classic (STEAM) | 114 | 2026-12-04 | 181 | 90% |  |
| 10 | [x] | Borderlands 2 (EPIC) | 113 | 2026-12-25 | 139 | 62% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 11 | [x] | Garry's Mod (STEAM) | 99 | 2026-12-14 | 176 | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 12 | [x] | Welcome to Elderfield (STEAM) | 96 | 2026-12-08 | 148 | 59% |  |
| 13 | [x] | Just Cause 2 (STEAM) | 88 | 2026-12-24 | 128 | 62% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 14 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 81 | 2026-12-23 | 125 | 70% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 15 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 78 | 2026-11-29 | 173 | 75% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 16 | [x] | Bully: Scholarship Edition (STEAM) | 75 | 2026-12-11 | 212 | 77% |  |
| 17 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 75 | 2026-12-23 | 92 | 64% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 18 | [x] | Pathogenic (STEAM) | 69 | 2026-12-07 | 199 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | OMORI (STEAM) | 68 | 2026-12-07 | 107 | 42% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 20 | [x] | Cry of Fear (STEAM) | 67 | 2026-12-16 | 99 | 68% |  |
| 21 | [x] | Sonic Adventure™ 2  (STEAM) | 63 | 2026-12-18 | 118 | 37% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 22 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 60 | 2026-12-09 | 79 | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 23 | [x] | Happy Wheels (STEAM) | 56 | 2026-12-26 | 78 | 66% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 24 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 62 | 80% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 25 | [x] | Last Epoch (STEAM) | 49 | 2026-12-18 | 78 | 78% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 26 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 48 | 2026-12-06 | 116 | 79% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 27 | [x] | Prototype (STEAM) | 47 | 2026-12-27 | 81 | 61% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 28 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 47 | 2026-12-03 | 77 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 29 | [x] | Transistor (STEAM) | 46 | 2026-12-03 | 58 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 30 | [x] | POSTAL 2 (STEAM) | 45 | 2026-12-13 | 97 | 65% |  |
| 31 | [x] | Far Cry® 3 (STEAM) | 45 | 2026-12-19 | 66 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 32 | [x] | Until Then (STEAM) | 43 | 2026-12-10 | 73 | 85% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 33 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 43 | 2026-12-08 | 70 | 79% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 34 | [x] | Peggle Deluxe (STEAM) | 42 | 2026-12-21 | 68 | 73% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 35 | [x] | Detroit: Become Human (STEAM) | 42 | 2026-12-24 | 44 | 67% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 36 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 81 | 65% |  |
| 37 | [x] | Moonstone Island (STEAM) | 40 | 2026-12-21 | 71 | 49% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 38 | [x] | Absolute Drift (EPIC) | 39 | 2026-12-05 | 171 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Mark of the Deep (EPIC) | 37 | 2026-12-13 | 61 | 50% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 40 | [x] | Hello Kitty Island Adventure (STEAM) | 35 | 2026-12-25 | 111 | 61% |  |
| 41 | [x] | Call of Duty: World at War (STEAM) | 34 | 2026-12-22 | 56 | 75% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 42 | [x] | Hi-Fi RUSH (STEAM) | 33 | 2026-12-12 | 71 | 71% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 43 | [x] | Art of Rally (EPIC) | 33 | 2026-12-10 | 70 | 82% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 44 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 81% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 45 | [x] | River City Girls (EPIC) | 30 | 2026-12-08 | 48 | 61% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 46 | [x] | One More Lawn (STEAM) | 30 | 2026-12-21 | 43 | 62% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 47 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 113 | 70% |  |
| 48 | [x] | Slow Roads (STEAM) | 29 | 2026-12-24 | 57 | 67% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 49 | [x] | Hollow Knight: Silksong (GOG) | 28 | 2026-12-04 | 73 | 81% |  |
| 50 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 69 | 84% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 51 | [x] | Watch_Dogs (STEAM) | 28 | 2026-12-13 | 53 | 76% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 52 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 48 | 87% |  |
| 53 | [x] | Black Mesa (STEAM) | 28 | 2026-12-20 | 41 | 79% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 54 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 49 | 66% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 55 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 38 | 69% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 56 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 27 | 2026-12-27 | 37 | 61% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 57 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 26 | 2026-11-29 | 48 | 73% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 58 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 43 | 65% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 59 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 68% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 60 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 93% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 61 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 77% |  |
| 62 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 100 | 55% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 63 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 39 | 75% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 64 | [x] | A Plague Tale: Innocence (STEAM) | 24 | 2026-12-05 | 26 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 65 | [x] | Watch_Dogs 2 (STEAM) | 23 | 2026-11-30 | 68 | 83% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 66 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 52 | 67% |  |
| 67 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 29 | 88% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 68 | [x] | BioShock (2007) (STEAM) | 22 | 2026-12-25 | 52 | 60% |  |
| 69 | [x] | Deliver At All Costs (EPIC) | 22 | 2026-12-16 | 38 | 88% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 70 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 22 | 2026-12-24 | 34 | 65% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 71 | [x] | Borderlands GOTY (STEAM) | 22 | 2026-12-23 | 33 | 67% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 72 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 97% |  |
| 73 | [x] | Overcooked! 2 (EPIC) | 21 | 2026-12-04 | 39 | 75% |  |
| 74 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-21 | 36 | 62% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 75 | [x] | Ultimate Custom Night (STEAM) | 21 | 2026-11-29 | 32 | 67% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 76 | [x] | One-armed robber (STEAM) | 21 | 2026-12-27 | 31 | 61% |  |
| 77 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 60% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 78 | [x] | Dungeon Rampage Remastered (STEAM) | 21 | 2026-12-23 | 22 | 64% |  |
| 79 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 20 | 2026-12-11 | 50 | 50% |  |
| 80 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 20 | 2026-12-27 | 34 | 60% |  |
| 81 | [x] | Beyond: Two Souls (STEAM) | 20 | 2026-11-30 | 30 | 71% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 82 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 83 | [x] | Alien: Isolation (EPIC) | 19 | 2026-12-06 | 52 | 64% |  |
| 84 | [x] | Rivals of Aether II (STEAM) | 19 | 2026-12-19 | 35 | 71% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 85 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 34 | 86% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 86 | [x] | Changed (STEAM) | 19 | 2026-12-21 | 24 | 68% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 87 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 52 | 87% |  |
| 88 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 46 | 72% |  |
| 89 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 26 | 68% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 90 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 25 | 77% |  |
| 91 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 71% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 92 | [x] | STAR WARS™ Republic Commando (STEAM) | 18 | 2026-12-16 | 21 | 73% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 93 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 77% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 94 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 41 | 85% |  |
| 95 | [x] | Chained Echoes (GOG) | 17 | 2026-12-17 | 33 | 43% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 96 | [x] | Grim Dawn (GOG) | 17 | 2026-12-26 | 32 | 64% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 97 | [x] | Metro: Last Light Complete Edition (STEAM) | 17 | 2026-12-16 | 26 | 78% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 98 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 78% |  |
| 99 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 75% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 100 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 49 | 71% |  |
| 101 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 71% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 102 | [x] | PAYDAY 2 (STEAM) | 16 | 2026-12-19 | 29 | 83% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 103 | [x] | DAEMON X MACHINA (EPIC) | 16 | 2026-12-25 | 27 | 65% |  |
| 104 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 27 | 85% |  |
| 105 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 106 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 88% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 107 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 47 | 82% |  |
| 108 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 36 | 44% |  |
| 109 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 34 | 61% |  |
| 110 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 56% |  |
| 111 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 15 | 2026-12-11 | 28 | 57% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 112 | [x] | Romestead (STEAM) | 15 | 2026-12-20 | 26 | 80% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 113 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 82% |  |
| 114 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 60% |  |
| 115 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 23 | 87% |  |
| 116 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 117 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 118 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 119 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 2026-12-20 | 20 | 64% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 120 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-20 | 33 | 62% |  |
| 121 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 27 | 76% |  |
| 122 | [x] | Faster Than Light (EPIC) | 14 | 2026-12-17 | 26 | 91% |  |
| 123 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 124 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 73% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 125 | [x] | Russian Fishing 4 (STEAM) | 14 | 2026-12-01 | 21 | 95% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 126 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 127 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 128 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 129 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 130 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 40 | 81% |  |
| 131 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 30 | 25% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 132 | [x] | Sol Cesto (STEAM) | 13 | 2026-12-08 | 29 | 53% |  |
| 133 | [x] | STAR WARS™ Episode I: Racer (GOG) | 13 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 134 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 77% |  |
| 135 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 2026-12-24 | 23 | 85% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 136 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 95% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 137 | [x] | Darksiders (STEAM) | 13 | 2026-12-16 | 20 | 73% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 138 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 27 | 91% |  |
| 139 | [x] | No Socks RPG (STEAM) | 12 | 2026-12-22 | 27 | 83% |  |
| 140 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-25 | 26 | 65% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 141 | [x] | Human Fall Flat (STEAM) | 12 | 2026-12-25 | 23 | 69% |  |
| 142 | [x] | Lost Planet: Extreme Condition (STEAM) | 12 | 2026-12-26 | 23 | 62% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 143 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 21 | 75% |  |
| 144 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 145 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 146 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 147 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 148 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 28 | 79% |  |
| 149 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 25 | 82% |  |
| 150 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 151 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 73% |  |
| 152 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 153 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 28 | 73% |  |
| 154 | [x] | Asphalt Legends  (STEAM) | 10 | 2026-12-22 | 26 | 41% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 155 | [x] | CrossCode (GOG) | 10 | 2026-12-16 | 21 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 156 | [x] | Antichamber (STEAM) | 10 | 2026-12-26 | 21 | 64% |  |
| 157 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 158 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 159 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 160 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 26 | 94% |  |
| 161 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 162 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 163 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 22 | 93% |  |
| 164 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 165 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 25 | 80% | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
