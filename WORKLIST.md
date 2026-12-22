# GameNative compatibility worklist

Generated: `2026-12-22T04:15:12.043Z` · Ratings since: `2026-09-23T04:15:12.043Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 81 |
| Probably does not work | 103 |
| Fix shipped, waiting for ratings | 11 |
| First launch fails | 240 |
| Mixed | 402 |
| Works | 984 |
| Total | 1821 |

## Does not work (81)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 414 | 533 | 78% (since fix) | Does not open (88%) | 56% | today | 55% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 63 | 82 | 77% (14d) | Does not open (55%) | 47% | 3d ago | 42% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 3 | [ ] | Silver Palace (EPIC) | 58 | 61 | 95% (14d) | Does not open (89%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | RimWorld (STEAM) | 55 | 55 | 100% (14d) | Does not open (72%) | 28% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 5 | [ ] | Path of Exile 2 (STEAM) | 39 | 50 | 78% (14d) | Does not open (73%) | 56% | today | 57% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 6 | [ ] | ELDEN RING (STEAM) | 49 | 54 | 91% (since fix) | Does not open (88%) | 51% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 7 | [ ] | The Witcher: Enhanced Edition (GOG) | 26 | 26 | 100% (14d) | Does not open (73%) | 12% | today | 17% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 24 | 30 | 80% (14d) | Does not open (87%) | 52% | 1d ago | 53% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [x] 2026-10-18 | Project Zomboid (STEAM) | 111 | 133 | 83% (since fix) | Does not open (73%) | 31% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 10 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (80%) | 52% | 6d ago | 52% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (72%) | 51% | today | 50% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 12 | [ ] | VRChat (STEAM) | 24 | 29 | 83% (since fix) | Does not open (84%) | 27% | today | 28% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 13 | [ ] | Bloons TD 6 (EPIC) | 16 | 20 | 80% (14d) | Does not open (88%) | 39% | 1d ago | 34% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 14 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (14d) | Does not open (74%) | 55% | today | 42% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 15 | [ ] | Phasmophobia (STEAM) | 20 | 20 | 100% (last 20) | Does not open (80%) | 41% | today | 40% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 16 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 19 | 26 | 73% (since fix) | Controller issues (52%) | 54% | 2d ago | 55% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 17 | [ ] | Castlevania Anniversary Collection (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 54% | today | 33% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 18 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (77%) | 48% | today | 45% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 19 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 45% | 6d ago | 60% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 20 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 37% | today | 45% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 21 | [ ] | Hogwarts Legacy (EPIC) | 16 | 20 | 80% (last 20) | Does not open (85%) | 36% | 4d ago | 22% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 22 | [ ] | Saints Row 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 39% | today | 41% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 23 | [ ] | [REDACTED] (EPIC) | 18 | 20 | 90% (last 20) | Does not open (63%) | 38% | 1d ago | 24% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 24 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 3% | 1d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 25 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 36% | 4d ago | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 26 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 56% | today | 61% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 27 | [ ] | Path of Exile (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 27% | today | 16% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 28 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (63%) | 48% | 3d ago | 50% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 29 | [ ] | Rayman Legends (STEAM) | 9 | 10 | 90% (since fix) | Does not open (95%) | 23% | 2d ago | 26% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 30 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 42% | 1d ago | 41% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 31 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 11% | 2d ago | 15% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 32 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 30% | 9d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 33 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 54% | today | 63% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 34 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 27% | 16d ago | 25% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 35 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 21% | 15d ago | 15% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 36 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 18 | 20 | 90% (last 20) | Does not open (95%) | 50% | today | 38% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 37 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Controller issues (50%) | 57% | 1d ago | n/a |  |
| 38 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 59% | 1d ago | 57% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 39 | [ ] | Dead Space 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (71%) | 32% | today | 38% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 40 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 59% | 13d ago | 25% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 41 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 57% | 7d ago | 31% (drop) | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 42 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 14% | today | 17% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 43 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 24% | 2d ago | 14% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 44 | [ ] | Super Meat Boy Forever (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | 3d ago | 28% (drop) | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 36% | today | 33% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 17% | 12d ago | 25% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 47 | [ ] | Blood West (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 50% | today | 38% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 48 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 10% | 1d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 49 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (80%) | 0% | 8d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 50 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 9% | 3d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 51 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 0% | 38d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 52 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 57% | 1d ago | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 53 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 38% | 1d ago | 32% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 54 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 6d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 55 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 20% | 6d ago | 22% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 56 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (76%) | 30% | today | 20% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 57 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 4d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 58 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 27% | 1d ago | 29% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 59 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 55d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 60 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | 16% | 22d ago | 15% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 61 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 54% | 12d ago | 55% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 62 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 10% | 6d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 63 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 44% | 2d ago | 42% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 64 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 17% | 4d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 65 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (95%) | 15% | today | 12% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 66 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 12% | 9d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 67 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 16% | 2d ago | n/a | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 68 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (58%) | 14% | 3d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 69 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 5d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 70 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (92%) | 17% | 12d ago | 7% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 71 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 0% | 1d ago | 0% | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 72 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 50% | 1d ago | 40% | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 73 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 14% | 2d ago | 0% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 74 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 3d ago | 0% | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 75 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 35% | 1d ago | 30% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 76 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 6% | 25d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 77 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 33% | 8d ago | 43% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 78 | [ ] | Resident Evil (GOG) | 16 | 20 | 80% (last 20) | Does not open (73%) | 35% | 3d ago | 29% | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 79 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 30% | 15d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 80 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 52% | 1d ago | 47% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 81 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 48% | 1d ago | 33% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |

## Probably does not work (103)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 22 | 33 | 67% (14d) | Does not open (80%) | 47% | today | 47% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 2 | [ ] | Terra Memoria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 13d ago | n/a |  |
| 3 | [ ] | The Sims™ 4 (STEAM) | 49 | 71 | 69% (since fix) | Does not open (88%) | 56% | today | 62% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 4 | [ ] | BeamNG.drive (STEAM) | 15 | 26 | 58% (14d) | Does not open (78%) | 55% | 1d ago | 51% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 23d ago | n/a |  |
| 6 | [ ] | BioShock (2007) (STEAM) | 12 | 22 | 55% (14d) | Does not open (100%) | 40% | today | 40% |  |
| 7 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 13% | 2d ago | 17% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 8 | [ ] | Control (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 54% | today | 53% |  |
| 9 | [ ] | eFootball™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 53% | 1d ago | 56% |  |
| 10 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 5d ago | n/a |  |
| 11 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 59% | 1d ago | 38% (drop) |  |
| 12 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 46% | today | 44% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 13 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 60 | 50% (since fix) | Does not open (67%) | 59% | today | 67% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 21 | 37 | 57% (since fix) | Does not open (79%) | 51% | 1d ago | 41% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 15d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 16 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 42% | 6d ago | 42% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 17 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 42 | 57% (since fix) | Does not open (74%) | 49% | today | 64% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 18 | [ ] | Cyberpunk 2077 (GOG) | 12 | 20 | 60% (last 20) | Does not open (59%) | 58% | 1d ago | 51% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 19 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 41% | 3d ago | 40% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 20 | [ ] | L.A. Noire (STEAM) | 14 | 23 | 61% (since fix) | Does not open (96%) | 50% | today | 58% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 21 | [ ] | Mafia II (Classic) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 28% | today | 27% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 22 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (68%) | 51% | 3d ago | 30% (drop) |  |
| 23 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 49d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 24 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 48% | 2d ago | 47% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 25 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 1d ago | n/a |  |
| 26 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 27 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 3d ago | n/a |  |
| 28 | [ ] | Max Payne 3 (STEAM) | 14 | 23 | 61% (since fix) | Does not open (84%) | 49% | today | 41% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 29 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 3d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 30 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 39% | 1d ago | 38% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 31 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 55% | 9d ago | 21% (drop) |  |
| 32 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (83%) | n/a | 18d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 33 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 31d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 34 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | n/a | 33d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 35 | [ ] | Delver (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 1d ago | n/a |  |
| 36 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 55% | 1d ago | 48% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 37 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 38d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 38 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 4d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 39 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 56d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 40 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 29d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 41 | [ ] | Sol Cesto (EPIC) | 18 | 20 | 90% (last 20) | Does not open (64%) | n/a | 3d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 42 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 21d ago | n/a |  |
| 43 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 2d ago | n/a | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 44 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 25d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 45 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 2d ago | n/a |  |
| 46 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 23% | 1d ago | n/a |  |
| 47 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 7d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 48 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 5d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 49 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 9d ago | n/a |  |
| 50 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 20d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 51 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (63%) | 45% | 5d ago | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 52 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 2d ago | n/a |  |
| 53 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 23d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 54 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (89%) | 24% | 1d ago | 27% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 55 | [ ] | Counter-Strike:Global Offensive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 43% | 2d ago | 38% |  |
| 56 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 26d ago | n/a |  |
| 57 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 13d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 58 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 7d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 59 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 7d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 60 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 18d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 61 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 27% | today | 33% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 62 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 23d ago | n/a |  |
| 63 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 41d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 64 | [ ] | Sorry We're Closed (EPIC) | 10 | 20 | 50% (last 20) | Does not open (81%) | 43% | 1d ago | 20% (drop) |  |
| 65 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 53% | today | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 66 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 15d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 67 | [ ] | Happy Wheels (STEAM) | 12 | 20 | 60% (last 20) | No graphics (49%) | 55% | today | 48% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 68 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 20d ago | n/a |  |
| 69 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | n/a | 2d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 70 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 22% | 1d ago | 20% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 71 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 56% | 10d ago | 50% |  |
| 72 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (50%) | 44% | 5d ago | 43% |  |
| 73 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 24d ago | n/a |  |
| 74 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 15d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 75 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 4d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 76 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 17d ago | n/a |  |
| 77 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | 1d ago | 75% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 78 | [ ] | Counter-Strike: Condition Zero (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 52% | 5d ago | 42% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 79 | [ ] | Overwatch® (STEAM) | 10 | 15 | 67% (since fix) | Does not open (68%) | 54% | 4d ago | 56% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 80 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 14d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 81 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | n/a | 2d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 82 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | n/a | 3d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 83 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 12d ago | n/a |  |
| 84 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 53% | 20d ago | 73% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 85 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 50% | 3d ago | 62% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 86 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | n/a | 2d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 87 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 56% | today | 67% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 88 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 51% | 2d ago | 52% |  |
| 89 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 13d ago | n/a |  |
| 90 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 57% | today | n/a |  |
| 91 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | today | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 92 | [ ] | Eastern Exorcist (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | 3d ago | n/a |  |
| 93 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | n/a | 16d ago | n/a |  |
| 94 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 2d ago | n/a |  |
| 95 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (67%) | 57% | 4d ago | 53% |  |
| 96 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 57% | 5d ago | 63% |  |
| 97 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (92%) | 42% | today | 32% |  |
| 98 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 38% | 15d ago | n/a |  |
| 99 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 3d ago | n/a |  |
| 100 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 20d ago | n/a |  |
| 101 | [ ] | Barotrauma (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 50% | today | 55% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 102 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | n/a | 10d ago | n/a |  |
| 103 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (64%) | n/a | 1d ago | n/a |  |

## Fix shipped, waiting for ratings (11)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 2026-12-21 | 3 | 1 | today | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 3 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 2d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 4 | Detroit: Become Human (STEAM) | 2026-12-21 | 0 | 0 | 1d ago | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 5 | Assassin's Creed II (STEAM) | n/a | 6 | 5 | 3d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 6 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 17d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 7 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | 5d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 8 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 8d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 9 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 0 | 0 | 6d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 10 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | 5d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 11 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 12d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (240)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Blasphemous (STEAM) | 87 | 153 | 57% (14d) | Does not open (55%) | 81% | today | 76% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 68 | 104 | 65% (14d) | Does not open (75%) | 87% | today | 87% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 83 | 138 | 60% (since fix) | Does not open (46%) | 75% | today | 69% |  |
| 4 | [ ] | Grand Theft Auto V Legacy (STEAM) | 187 | 252 | 74% (since fix) | Does not open (86%) | 86% | today | 85% |  |
| 5 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 53 | 74 | 72% (14d) | Does not open (60%) | 94% | today | 94% |  |
| 6 | [ ] | Terraria (STEAM) | 44 | 71 | 62% (14d) | Does not open (51%) | 64% | 1d ago | 69% |  |
| 7 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 40 | 62 | 65% (14d) | Does not open (57%) | 85% | today | 80% |  |
| 8 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 39 | 56 | 70% (14d) | Does not open (51%) | 74% | 1d ago | 76% |  |
| 9 | [ ] | Baldur's Gate 3 (STEAM) | 38 | 59 | 64% (14d) | Does not open (72%) | 78% | 1d ago | 79% |  |
| 10 | [ ] | Call of Duty: Black Ops III (STEAM) | 33 | 48 | 69% (14d) | Does not open (82%) | 73% | today | 71% |  |
| 11 | [ ] | Valheim (STEAM) | 111 | 189 | 59% (since fix) | Does not open (51%) | 80% | today | 80% |  |
| 12 | [ ] | Batman: Arkham City GOTY (STEAM) | 29 | 58 | 50% (14d) | Does not open (72%) | 69% | today | 62% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 29 | 34 | 85% (14d) | Does not open (52%) | 91% | today | 94% |  |
| 14 | [ ] | Half-Life (STEAM) | 25 | 49 | 51% (14d) | Does not open (60%) | 76% | today | 77% |  |
| 15 | [ ] | ASTRONEER (STEAM) | 24 | 47 | 51% (14d) | Does not open (68%) | 81% | today | 79% |  |
| 16 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 23 | 24 | 96% (14d) | Does not open (90%) | 81% | today | 80% |  |
| 17 | [ ] | Fallout: New Vegas (EPIC) | 20 | 22 | 91% (14d) | Does not open (68%) | 80% | today | 81% |  |
| 18 | [ ] | Assetto Corsa (STEAM) | 19 | 36 | 53% (14d) | Controller issues (43%) | 77% | 1d ago | 75% |  |
| 19 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 19 | 26 | 73% (14d) | Does not open (67%) | 82% | today | 89% |  |
| 20 | [ ] | Rocket League (STEAM) | 19 | 22 | 86% (14d) | Does not open (80%) | 76% | today | 74% |  |
| 21 | [ ] | Red Dead Redemption 2 (STEAM) | 65 | 118 | 55% (since fix) | Does not open (92%) | 81% | today | 80% |  |
| 22 | [ ] | Counter-Strike 2 (STEAM) | 83 | 134 | 62% (since fix) | Does not open (69%) | 63% | today | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 23 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 18 | 29 | 62% (14d) | Does not open (47%) | 80% | today | 73% |  |
| 24 | [ ] | ROB RUN (STEAM) | 17 | 34 | 50% (14d) | Does not open (77%) | 76% | today | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 25 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 17 | 25 | 68% (14d) | Does not open (73%) | 68% | 1d ago | 72% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 26 | [ ] | War Thunder (STEAM) | 17 | 21 | 81% (14d) | Does not open (93%) | 62% | 4d ago | 63% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 27 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 16 | 29 | 55% (14d) | Does not open (81%) | 72% | today | 61% |  |
| 28 | [ ] | Devil May Cry 5 (STEAM) | 16 | 26 | 62% (14d) | Does not open (87%) | 68% | today | 70% |  |
| 29 | [ ] | The Forest (STEAM) | 16 | 21 | 76% (14d) | Does not open (63%) | 86% | today | 87% |  |
| 30 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 98% | today | 93% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 31 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (14d) | Does not open (76%) | 86% | today | 86% |  |
| 32 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (40%) | 63% | today | 54% |  |
| 33 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (87%) | 89% | 3d ago | 88% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 34 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (51%) | 93% | today | 91% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 35 | [ ] | Hello Kitty Island Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 63% | 1d ago | 64% |  |
| 36 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (87%) | 74% | today | 55% |  |
| 37 | [ ] | Garry's Mod (STEAM) | 38 | 66 | 58% (since fix) | Does not open (79%) | 66% | today | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 38 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 61% | today | 53% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 39 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 80% | today | 71% |  |
| 40 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 74% | 1d ago | 74% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 41 | [ ] | Dumpster Gang (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 76% | today | 87% |  |
| 42 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 33 | 63 | 52% (since fix) | Does not open (65%) | 90% | 1d ago | 91% |  |
| 43 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 77% | 1d ago | 78% |  |
| 44 | [ ] | Lethal Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 81% | 1d ago | 80% |  |
| 45 | [ ] | Ultra Street Fighter IV (STEAM) | 12 | 20 | 60% (last 20) | Does not open (53%) | 87% | today | 88% |  |
| 46 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (79%) | 61% | 1d ago | 46% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 47 | [ ] | 7 Days to Die (STEAM) | 13 | 20 | 65% (last 20) | Does not open (66%) | 85% | today | 87% |  |
| 48 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 74% | 4d ago | 75% |  |
| 49 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 70% | 2d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 50 | [ ] | How to Fish (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | 80% | 1d ago | 81% |  |
| 51 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (72%) | 64% | 3d ago | 70% |  |
| 52 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 61% | today | 61% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 53 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | today | 95% |  |
| 54 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (50%) | 83% | 1d ago | 75% |  |
| 55 | [ ] | Fate/stay night REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | No graphics (57%) | 96% | today | 95% |  |
| 56 | [ ] | DOOM 3: BFG Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 60% | today | 57% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 57 | [ ] | SurrounDead (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (74%) | 86% | today | 95% |  |
| 58 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 97% | 1d ago | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 59 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 74% | today | 50% (drop) | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 60 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (61%) | 83% | 2d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 61 | [ ] | Catherine Classic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (38%) | 85% | today | 86% |  |
| 62 | [ ] | Alabaster Dawn (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (38%) | 66% | 1d ago | 63% |  |
| 63 | [ ] | Door Kickers: Action Squad (STEAM) | 11 | 20 | 55% (last 20) | No graphics (50%) | 97% | today | 95% |  |
| 64 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 63% | today | 65% |  |
| 65 | [ ] | DiRT Rally (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 94% | today | 96% |  |
| 66 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (63%) | 77% | today | 67% |  |
| 67 | [ ] | Crypt of the NecroDancer (STEAM) | 11 | 20 | 55% (last 20) | Does not open (47%) | 86% | 1d ago | 83% |  |
| 68 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 76% | 1d ago | 72% |  |
| 69 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 8d ago | 82% |  |
| 70 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 83% | 1d ago | 93% |  |
| 71 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 89% | today | 85% |  |
| 72 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 81% | today | 83% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 73 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 100% | today | 100% |  |
| 74 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | 93% | 5d ago | 94% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 75 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 72% | 1d ago | 68% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 76 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (66%) | 81% | 6d ago | 90% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 77 | [ ] | Just Cause 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 98% | today | 98% |  |
| 78 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 71% | 7d ago | 82% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 79 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (65%) | 96% | today | 94% |  |
| 80 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 82% | today | 85% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 81 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 83% | 1d ago | 76% |  |
| 82 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 17 | 31 | 55% (since fix) | Controller issues (75%) | 88% | 3d ago | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 83 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | 75% | 2d ago | 65% |  |
| 84 | [ ] | Little Witch in the Woods (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 82% | today | 83% |  |
| 85 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 73% | 8d ago | 67% |  |
| 86 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 95% | 1d ago | 94% |  |
| 87 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 66% | 1d ago | 63% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 88 | [ ] | Rune Factory 3 Special (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 95% | today | 100% |  |
| 89 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (66%) | 75% | 2d ago | 74% |  |
| 90 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (46%) | 81% | today | 73% |  |
| 91 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 67% | 1d ago | 53% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 92 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (92%) | 85% | today | 78% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 93 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 68% | 1d ago | 57% |  |
| 94 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 89% | today | 88% |  |
| 95 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 93% | 3d ago | n/a |  |
| 96 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 89% | 6d ago | 96% |  |
| 97 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 71% | 19d ago | 60% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 98 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | 85% | 10d ago | 85% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 99 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 79% | 4d ago | 62% |  |
| 100 | [ ] | Injustice™ 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 60% | today | 51% |  |
| 101 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 74% | today | 74% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 102 | [ ] | Peggle Deluxe (STEAM) | 12 | 21 | 57% (since fix) | Does not open (86%) | 62% | 2d ago | 59% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 103 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 87% | 3d ago | 89% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 104 | [ ] | Dishonored 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (95%) | 81% | today | 75% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 105 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 78% | today | 81% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 106 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (88%) | 78% | 3d ago | 74% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 107 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 79% | 9d ago | 70% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 108 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 87% | 1d ago | 92% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 109 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 6d ago | n/a |  |
| 110 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (54%) | 73% | 1d ago | 70% |  |
| 111 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 80% | 2d ago | 74% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 112 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 86% | 3d ago | 92% |  |
| 113 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 69% | 4d ago | 76% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 114 | [ ] | Caravan SandWitch (EPIC) | 12 | 20 | 60% (last 20) | Does not open (65%) | 79% | today | 83% |  |
| 115 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 89% | today | 90% |  |
| 116 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 11 | 20 | 55% (last 20) | No graphics (62%) | 76% | 1d ago | 69% |  |
| 117 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 89% | 4d ago | 90% |  |
| 118 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 67% | today | 64% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 119 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 80% | 3d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 120 | [ ] | SnowRunner (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 81% | 2d ago | 86% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 121 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 80% | 1d ago | 80% |  |
| 122 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (100%) | 82% | today | n/a |  |
| 123 | [ ] | Cassette Beasts (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 61% | today | 44% |  |
| 124 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 71% | 14d ago | 68% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 125 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 80% | today | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 126 | [ ] | Age of Empires II (2013) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 83% | 1d ago | 84% |  |
| 127 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 85% | 1d ago | 79% |  |
| 128 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 82% | 3d ago | 85% |  |
| 129 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 72% | today | 64% |  |
| 130 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 88% | 1d ago | 100% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 131 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 60% | today | 52% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 132 | [ ] | Unturned (STEAM) | 12 | 20 | 60% (last 20) | Does not open (54%) | 77% | 1d ago | 77% |  |
| 133 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | 2d ago | n/a |  |
| 134 | [ ] | HELLDIVERS™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 62% | today | 71% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 135 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 64% | 10d ago | 71% |  |
| 136 | [ ] | Gambonanza (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 95% | 2d ago | 94% |  |
| 137 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 71% | 2d ago | 61% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 138 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (64%) | 88% | 5d ago | 88% |  |
| 139 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (65%) | 67% | 2d ago | n/a |  |
| 140 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 67% | today | 74% |  |
| 141 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | today | 89% |  |
| 142 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 63% | 6d ago | 54% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 143 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 71% | 1d ago | 63% |  |
| 144 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 95% | today | 95% |  |
| 145 | [ ] | Elite Dangerous (STEAM) | 18 | 20 | 90% (last 20) | Does not open (87%) | 75% | today | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 146 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (33%) | 85% | 4d ago | 85% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 147 | [ ] | STAR WARS™ Republic Commando (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 90% | today | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 148 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 79% | today | 84% |  |
| 149 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 60% | 12d ago | 64% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 150 | [ ] | DAEMON X MACHINA (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 66% | 2d ago | 61% |  |
| 151 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 70% | 8d ago | 87% |  |
| 152 | [ ] | Cat Quest II (EPIC) | 12 | 20 | 60% (last 20) | Does not open (38%) | 61% | 2d ago | 48% |  |
| 153 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (50%) | 70% | today | 72% |  |
| 154 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | today | 100% |  |
| 155 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (88%) | 93% | 1d ago | 94% |  |
| 156 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 70% | 6d ago | 63% |  |
| 157 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 93% | 2d ago | 91% |  |
| 158 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 90% | 9d ago | 92% |  |
| 159 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 66% | 7d ago | 88% |  |
| 160 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 95% | 3d ago | 94% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 161 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 69% | 24d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 162 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 79% | 8d ago | 77% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 163 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 73% | 9d ago | 100% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 164 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 85% | 3d ago | 86% |  |
| 165 | [ ] | Call of Duty: World at War (STEAM) | 10 | 20 | 50% (last 20) | Does not open (48%) | 64% | today | 60% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 166 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 67% | 1d ago | 63% |  |
| 167 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (73%) | 97% | 3d ago | 95% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 168 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 72% | 9d ago | 60% |  |
| 169 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 76% | 2d ago | 92% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 170 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 80% | 1d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 171 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 97% | 2d ago | 96% |  |
| 172 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 71% | 2d ago | 92% |  |
| 173 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 92% | today | 83% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 174 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 73% | 9d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 175 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 76% | 3d ago | 78% |  |
| 176 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 84% | today | 82% |  |
| 177 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 86% | 9d ago | 83% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 178 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 86% | 2d ago | 90% |  |
| 179 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 82% | today | 81% |  |
| 180 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 87% | 6d ago | 92% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 181 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (60%) | 89% | 16d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 182 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 84% | 3d ago | 84% |  |
| 183 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 90% | 10d ago | n/a |  |
| 184 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 1d ago | n/a |  |
| 185 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (81%) | 75% | 9d ago | n/a |  |
| 186 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 64% | 8d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 187 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 70% | 1d ago | 71% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 188 | [ ] | Sonic Generations (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 67% | 1d ago | 65% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 189 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 74% | 4d ago | 69% |  |
| 190 | [ ] | Freedom Planet (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (71%) | 92% | 1d ago | 100% |  |
| 191 | [ ] | Capcom Arcade Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 94% | today | 90% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 192 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 94% | 1d ago | 92% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 193 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (69%) | 81% | 3d ago | 80% |  |
| 194 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 63% | 6d ago | 72% |  |
| 195 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 67% | 4d ago | 75% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 196 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 87% | 8d ago | n/a |  |
| 197 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 64% | 1d ago | 91% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 198 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | today | n/a |  |
| 199 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 77% | 3d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 200 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 66% | 2d ago | 71% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 201 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 67% | today | 63% |  |
| 202 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (67%) | 91% | 2d ago | 95% |  |
| 203 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 72% | 1d ago | 74% |  |
| 204 | [ ] | Party Animals (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 88% | today | 85% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 205 | [ ] | Sonic Superstars (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 75% | today | 75% |  |
| 206 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 92% | 12d ago | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 207 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (69%) | 78% | today | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 208 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 78% | 12d ago | 77% |  |
| 209 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 88% | 13d ago | 85% |  |
| 210 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 60% | 11d ago | 62% |  |
| 211 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 83% | 9d ago | n/a |  |
| 212 | [ ] | HITMAN World of Assassination (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 94% | 1d ago | 92% |  |
| 213 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 92% | 2d ago | 89% |  |
| 214 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 75% | 8d ago | n/a |  |
| 215 | [ ] | Ratatan (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 83% | today | 89% |  |
| 216 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 91% | 1d ago | 90% |  |
| 217 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 90% | 8d ago | 87% |  |
| 218 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 88% | today | 92% |  |
| 219 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 70% | 8d ago | n/a |  |
| 220 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 69% | 4d ago | 83% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 221 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 65% | 3d ago | 52% |  |
| 222 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 95% | 3d ago | 94% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 223 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 75% | 6d ago | n/a |  |
| 224 | [ ] | Subnautica 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 96% | today | 100% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 225 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 74% | 7d ago | 65% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 226 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 67% | today | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 227 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 73% | 10d ago | n/a |  |
| 228 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 71% | 2d ago | 80% |  |
| 229 | [ ] | Lost Planet: Extreme Condition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 67% | 2d ago | 60% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 230 | [ ] | Assault Android Cactus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 75% | 3d ago | 82% |  |
| 231 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 83% | 5d ago | 74% |  |
| 232 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 88% | 2d ago | 90% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 233 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 73% | 3d ago | n/a |  |
| 234 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 65% | today | n/a |  |
| 235 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 90% | 13d ago | n/a |  |
| 236 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 70% | 8d ago | 73% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 237 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 69% | 2d ago | n/a |  |
| 238 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 67% | today | 68% |  |
| 239 | [ ] | SKALD: Against the Black Priory (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (60%) | 92% | today | 89% |  |
| 240 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 87% | 6d ago | 84% |  |

## Recently recovered (176)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 750 | 2026-12-04 | 999 | 80% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 265 | 2026-12-17 | 457 | 64% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 262 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 170 | 2026-12-04 | 400 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 69% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 131 | 2026-12-09 | 243 | 69% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 127 | 2026-12-06 | 168 | 64% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Welcome to Elderfield (STEAM) | 119 | 2026-12-08 | 174 | 59% |  |
| 9 | [x] | Hogwarts Legacy (STEAM) | 115 | 2026-12-03 | 174 | 57% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 10 | [x] | Garry's Mod (STEAM) | 105 | 2026-12-14 | 171 | 66% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | Euro Truck Simulator 2 (STEAM) | 92 | 2026-11-23 | 180 | 64% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 85 | 2026-11-29 | 174 | 78% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Catherine Classic (STEAM) | 83 | 2026-12-04 | 151 | 85% |  |
| 14 | [x] | OMORI (STEAM) | 75 | 2026-12-07 | 112 | 39% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 15 | [x] | Bully: Scholarship Edition (STEAM) | 74 | 2026-12-11 | 204 | 66% |  |
| 16 | [x] | Sonic Adventure™ 2  (STEAM) | 70 | 2026-12-18 | 122 | 30% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 17 | [x] | Counter-Strike (STEAM) | 69 | 2026-12-22 | 146 | 51% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 18 | [x] | Pathogenic (STEAM) | 68 | 2026-12-07 | 195 | 75% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | Horizon Chase Turbo (EPIC) | 67 | 2026-12-03 | 189 | 56% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 20 | [x] | Cry of Fear (STEAM) | 64 | 2026-12-16 | 102 | 63% |  |
| 21 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 63 | 2026-11-23 | 85 | 78% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 22 | [x] | DOOM 3: BFG Edition (STEAM) | 58 | 2026-12-22 | 103 | 60% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 23 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 55 | 2026-12-09 | 69 | 82% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 24 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 119 | 83% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 25 | [x] | Peggle Deluxe (STEAM) | 54 | 2026-12-21 | 83 | 62% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 26 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 61 | 80% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 27 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 53 | 2026-12-21 | 90 | 61% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 28 | [x] | Last Epoch (STEAM) | 53 | 2026-12-18 | 83 | 72% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 29 | [x] | Transistor (STEAM) | 52 | 2026-12-03 | 63 | 53% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 30 | [x] | Far Cry® 3 (STEAM) | 51 | 2026-12-19 | 70 | 59% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 31 | [x] | FINAL FANTASY XIII (STEAM) | 49 | 2026-11-22 | 273 | 69% |  |
| 32 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 49 | 2026-12-08 | 78 | 81% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 33 | [x] | POSTAL 2 (STEAM) | 46 | 2026-12-13 | 96 | 65% |  |
| 34 | [x] | Moonstone Island (STEAM) | 46 | 2026-12-21 | 77 | 38% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 35 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 72 | 85% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 36 | [x] | Sifu (EPIC) | 42 | 2026-12-11 | 91 | 61% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 37 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 80 | 65% |  |
| 38 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 41 | 2026-12-03 | 71 | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 39 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 173 | 94% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 40 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 37 | 2026-11-25 | 49 | 86% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 41 | [x] | Hi-Fi RUSH (STEAM) | 36 | 2026-12-12 | 72 | 59% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 42 | [x] | Necesse (STEAM) | 36 | 2026-11-22 | 46 | 70% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 43 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 74 | 80% |  |
| 44 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 56 | 62% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 45 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 35 | 2026-11-29 | 56 | 69% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 46 | [x] | Call of Duty: World at War (STEAM) | 35 | 2026-12-22 | 53 | 64% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 47 | [x] | Watch_Dogs (STEAM) | 34 | 2026-12-13 | 56 | 68% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 48 | [x] | Art of Rally (EPIC) | 33 | 2026-12-10 | 72 | 85% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 49 | [x] | Saints Row: The Third (STEAM) | 32 | 2026-12-16 | 32 | 67% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 50 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 77 | 75% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 51 | [x] | Rivals of Aether II (STEAM) | 30 | 2026-12-19 | 46 | 66% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 52 | [x] | Black Mesa (STEAM) | 30 | 2026-12-20 | 43 | 64% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 53 | [x] | Sonic Generations (STEAM) | 30 | 2026-12-19 | 41 | 67% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 54 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 115 | 61% |  |
| 55 | [x] | Mortal Kombat Komplete Edition (STEAM) | 29 | 2026-12-16 | 77 | 76% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 56 | [x] | Trackmania (STEAM) | 29 | 2026-12-17 | 51 | 53% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 57 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 47 | 63% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 58 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 40 | 92% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 59 | [x] | Watch_Dogs 2 (STEAM) | 28 | 2026-11-30 | 69 | 85% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 60 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 50 | 86% |  |
| 61 | [x] | HELLDIVERS™ (STEAM) | 28 | 2026-12-16 | 42 | 62% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 62 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 34 | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 63 | [x] | Cat Quest (EPIC) | 27 | 2026-12-19 | 62 | 37% |  |
| 64 | [x] | One More Lawn (STEAM) | 27 | 2026-12-21 | 38 | 61% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 65 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 41 | 67% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 66 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 71% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 67 | [x] | Loftia (STEAM) | 24 | 2026-12-12 | 39 | 60% |  |
| 68 | [x] | Beat Saber (STEAM) | 24 | 2026-12-20 | 27 | 60% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 69 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 98 | 61% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 70 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 73% |  |
| 71 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 54 | 64% |  |
| 72 | [x] | Cassette Beasts (EPIC) | 23 | 2026-12-22 | 50 | 61% |  |
| 73 | [x] | Breathedge (STEAM) | 23 | 2026-11-23 | 43 | 94% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 74 | [x] | Deliver At All Costs (EPIC) | 23 | 2026-12-16 | 38 | 73% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 75 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 26 | 88% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 76 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 73% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 77 | [x] | METAL SLUG 3 (STEAM) | 22 | 2026-11-24 | 38 | 74% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 78 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 33 | 71% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 79 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 87% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 80 | [x] | Changed (STEAM) | 22 | 2026-12-21 | 27 | 60% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 81 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 95% |  |
| 82 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 49 | 52% |  |
| 83 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 37 | 42% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 84 | [x] | Elite Dangerous (STEAM) | 21 | 2026-12-18 | 23 | 75% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 85 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 71% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 86 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 37 | 90% |  |
| 87 | [x] | Dying Light (EPIC) | 20 | 2026-12-06 | 36 | 65% |  |
| 88 | [x] | Plague Inc: Evolved (STEAM) | 20 | 2026-12-21 | 35 | 58% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 89 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 90 | [x] | Saints Row IV Re-Elected (EPIC) | 19 | 2026-12-08 | 54 | 89% |  |
| 91 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 31 | 70% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 92 | [x] | Big Walk (STEAM) | 19 | 2026-11-29 | 28 | 79% |  |
| 93 | [x] | STAR WARS™ Republic Commando (STEAM) | 19 | 2026-12-16 | 21 | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 94 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 71% |  |
| 95 | [x] | Injustice™ 2 (STEAM) | 18 | 2026-12-22 | 33 | 60% |  |
| 96 | [x] | CrossCode (GOG) | 18 | 2026-12-16 | 29 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 97 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 28 | 66% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 98 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 69% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 99 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 71% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 100 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 17 | 2026-12-11 | 30 | 58% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 101 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 102 | [x] | Metro: Last Light Complete Edition (STEAM) | 17 | 2026-12-16 | 26 | 67% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 103 | [x] | Opus Magnum (STEAM) | 17 | 2026-12-05 | 25 | 90% |  |
| 104 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 71% |  |
| 105 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 24 | 80% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 106 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 50 | 66% |  |
| 107 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 67% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 108 | [x] | Sol Cesto (STEAM) | 16 | 2026-12-08 | 31 | 53% |  |
| 109 | [x] | Faster Than Light (EPIC) | 16 | 2026-12-17 | 29 | n/a |  |
| 110 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 78% |  |
| 111 | [x] | My Summer Car (STEAM) | 16 | 2026-12-22 | 28 | 60% |  |
| 112 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 67% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 113 | [x] | Look Outside (GOG) | 16 | 2026-12-21 | 24 | 70% |  |
| 114 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 16 | 2026-12-03 | 22 | 47% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 115 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 80% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 116 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 117 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 87% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 118 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 45 | 74% |  |
| 119 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 35 | 29% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 120 | [x] | DEAD OR ALIVE 6 (STEAM) | 15 | 2026-12-20 | 33 | 73% |  |
| 121 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 32 | 55% |  |
| 122 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 60% |  |
| 123 | [x] | DAEMON X MACHINA (EPIC) | 15 | 2026-12-05 | 27 | 66% |  |
| 124 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 85% |  |
| 125 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 70% |  |
| 126 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-14 | 24 | 69% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 127 | [x] | PAYDAY 2 (STEAM) | 15 | 2026-12-19 | 23 | 72% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 128 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 129 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 130 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 22 | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 131 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 132 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 36 | 43% |  |
| 133 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 26 | 83% |  |
| 134 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 135 | [x] | Darksiders (STEAM) | 14 | 2026-12-16 | 23 | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 136 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 137 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 77% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 138 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 139 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 140 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 141 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 142 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 37 | 88% |  |
| 143 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 37 | 78% |  |
| 144 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 93% |  |
| 145 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 69% |  |
| 146 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 90% |  |
| 147 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 148 | [x] | Sid Meier's Civilization III: Complete (STEAM) | 13 | 2026-12-20 | 23 | 65% |  |
| 149 | [x] | Lost Planet: Extreme Condition (STEAM) | 13 | 2026-12-20 | 22 | 67% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 150 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 151 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 152 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 153 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 26 | 73% |  |
| 154 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 21 | 75% |  |
| 155 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 156 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 157 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 158 | [x] | No Socks RPG (STEAM) | 11 | 2026-12-22 | 26 | 82% |  |
| 159 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 25 | 72% |  |
| 160 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 55% |  |
| 161 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 162 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 75% |  |
| 163 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 164 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 32 | n/a |  |
| 165 | [x] | Akane (STEAM) | 10 | 2026-11-29 | 26 | 93% |  |
| 166 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 167 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | n/a |  |
| 168 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 169 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 170 | [x] | Asphalt Legends  (STEAM) | 9 | 2026-12-22 | 20 | 35% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 171 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 22 | n/a |  |
| 172 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 87% |  |
| 173 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 174 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 21 | 85% |  |
| 175 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
| 176 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 21 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
