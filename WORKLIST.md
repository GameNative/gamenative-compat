# GameNative compatibility worklist

Generated: `2026-12-23T04:15:11.747Z` · Ratings since: `2026-09-24T04:15:11.747Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 98 |
| Fix shipped, waiting for ratings | 10 |
| First launch fails | 239 |
| Mixed | 393 |
| Works | 993 |
| Total | 1816 |

## Does not work (83)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 418 | 538 | 78% (since fix) | Does not open (88%) | 55% | today | 54% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 63 | 82 | 77% (14d) | Does not open (55%) | 47% | 4d ago | 42% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 3 | [ ] | Silver Palace (EPIC) | 62 | 65 | 95% (14d) | Does not open (90%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | RimWorld (STEAM) | 57 | 57 | 100% (14d) | Does not open (73%) | 26% | today | 19% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 5 | [ ] | Path of Exile 2 (STEAM) | 39 | 51 | 76% (14d) | Does not open (71%) | 57% | today | 58% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 6 | [ ] | ELDEN RING (STEAM) | 50 | 55 | 91% (since fix) | Does not open (87%) | 50% | today | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 7 | [ ] | The Witcher: Enhanced Edition (GOG) | 27 | 27 | 100% (14d) | Does not open (73%) | 11% | today | 15% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 25 | 31 | 81% (14d) | Does not open (87%) | 52% | today | 52% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [x] 2026-10-18 | Project Zomboid (STEAM) | 112 | 134 | 84% (since fix) | Does not open (72%) | 31% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 10 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (84%) | 51% | 7d ago | 52% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [ ] | Bloons TD 6 (EPIC) | 19 | 23 | 83% (14d) | Does not open (89%) | 41% | today | 35% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 12 | [ ] | Dungeon Clawler (EPIC) | 18 | 21 | 86% (14d) | Does not open (93%) | 26% | today | 23% |  |
| 13 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (72%) | 56% | 1d ago | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 14 | [ ] | VRChat (STEAM) | 24 | 29 | 83% (since fix) | Does not open (83%) | 26% | 1d ago | 27% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 15 | [ ] | The Sims™ 4 (STEAM) | 51 | 73 | 70% (since fix) | Does not open (86%) | 59% | today | 61% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 16 | [ ] | Phasmophobia (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 40% | today | 37% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 17 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (14d) | Does not open (74%) | 52% | 1d ago | 40% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 18 | [ ] | Bread and Fred (EPIC) | 14 | 20 | 70% (last 20) | Does not open (61%) | 58% | today | 39% |  |
| 19 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 19 | 26 | 73% (since fix) | Controller issues (52%) | 54% | 3d ago | 54% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 20 | [ ] | [REDACTED] (EPIC) | 18 | 20 | 90% (last 20) | Does not open (65%) | 36% | today | 24% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 21 | [ ] | Castlevania Anniversary Collection (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 47% | 1d ago | 30% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 22 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 48% | 1d ago | 45% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 23 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 48% | 7d ago | 62% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 24 | [ ] | Super Animal Royale (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 32% | 1d ago | 38% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 25 | [ ] | Saints Row 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (97%) | 35% | today | 38% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 26 | [ ] | Hogwarts Legacy (EPIC) | 16 | 20 | 80% (last 20) | Does not open (85%) | 35% | 5d ago | 20% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 27 | [ ] | DOOM 3: BFG Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 59% | today | 56% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 28 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 3% | 2d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 29 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 31% | today | 37% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 30 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 37% | 5d ago | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 31 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 14% | today | 16% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 32 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 54% | 1d ago | 61% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 33 | [ ] | Path of Exile (STEAM) | 17 | 20 | 85% (last 20) | Does not open (82%) | 28% | 1d ago | 16% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 34 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (63%) | 46% | 4d ago | 47% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 35 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 28% | today | 27% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 36 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (88%) | 0% | today | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 37 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 46% | 2d ago | 43% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 38 | [ ] | Rayman Legends (STEAM) | 9 | 10 | 90% (since fix) | Does not open (95%) | 23% | 3d ago | 25% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 39 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 11% | 3d ago | 15% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 40 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 30% | 10d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 41 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 19% | 16d ago | 13% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 42 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 18 | 20 | 90% (last 20) | Does not open (100%) | 47% | 1d ago | 40% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 43 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 56% | 14d ago | 25% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 44 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 57% | 8d ago | 31% (drop) | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 16 | 20 | 80% (last 20) | Does not open (74%) | 29% | today | 28% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 24% | 3d ago | 13% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 47 | [ ] | Super Meat Boy Forever (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 46% | 4d ago | 26% (drop) | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 48 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 18% | 13d ago | 23% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 49 | [ ] | Slow Roads (STEAM) | 15 | 20 | 75% (last 20) | Does not open (36%) | 57% | today | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 50 | [ ] | Blood West (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 50% | 1d ago | 40% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 51 | [ ] | Need for Speed™ Heat  (STEAM) | 9 | 10 | 90% (since fix) | Does not open (79%) | 15% | today | 17% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 52 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (79%) | 0% | 9d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 53 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 0% | today | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 54 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 0% | 39d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 55 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 10% | 2d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 56 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 38% | 2d ago | 32% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 57 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 22% | 7d ago | 25% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 58 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | today | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 59 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 7d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 60 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (52%) | 58% | 1d ago | 50% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 61 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 54% | today | 55% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 62 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 5d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 63 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (75%) | 25% | 1d ago | 17% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 64 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 31% | 2d ago | 32% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 65 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 15% | today | 20% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 66 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 17% | 5d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 67 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | 17% | 23d ago | 15% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 68 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (67%) | 13% | today | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 69 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (95%) | 14% | 1d ago | 11% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 70 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 47% | 3d ago | 46% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 71 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 6% | 10d ago | 9% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 72 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (79%) | 9% | 6d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 73 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (71%) | 13% | 4d ago | 10% | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 74 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (92%) | 16% | 13d ago | 7% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 75 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 0% | 2d ago | 0% | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 76 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 47% | 2d ago | 36% | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 77 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 4d ago | 0% | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 78 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 10% | 3d ago | 0% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 79 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 0% | today | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 80 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 38% | 9d ago | 43% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 81 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 33% | 16d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 82 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 50% | 2d ago | 47% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 83 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 45% | 2d ago | 38% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |

## Probably does not work (98)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 28 | 68% (14d) | Does not open (80%) | 48% | 1d ago | 47% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 2 | [ ] | Terra Memoria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 14d ago | n/a |  |
| 3 | [ ] | BioShock (2007) (STEAM) | 14 | 26 | 54% (14d) | Does not open (92%) | 49% | today | 49% |  |
| 4 | [ ] | BeamNG.drive (STEAM) | 13 | 24 | 54% (14d) | Does not open (78%) | 56% | 2d ago | 53% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 5 | [ ] | Hogwarts Legacy (STEAM) | 23 | 45 | 51% (since fix) | Does not open (76%) | 58% | today | 63% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 6 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 24d ago | n/a |  |
| 7 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 14% | 3d ago | 17% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 8 | [ ] | Control (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 55% | 1d ago | 55% |  |
| 9 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 6d ago | n/a |  |
| 10 | [ ] | eFootball™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (68%) | 55% | today | 58% |  |
| 11 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (79%) | 59% | today | 46% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 12 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 48% | 1d ago | 45% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 13 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 48% | today | 51% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 21 | 37 | 57% (since fix) | Does not open (79%) | 53% | 2d ago | 46% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 25 | 43 | 58% (since fix) | Does not open (74%) | 49% | today | 59% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 16 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | today | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 17 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 43% | 7d ago | 43% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 18 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 38% | 4d ago | 36% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 19 | [ ] | L.A. Noire (STEAM) | 14 | 23 | 61% (since fix) | Does not open (96%) | 45% | 1d ago | 52% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 20 | [ ] | Mafia II (Classic) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 27% | 1d ago | 26% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 21 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 50d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 22 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (68%) | 46% | 4d ago | 29% |  |
| 23 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 51% | 3d ago | 49% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 24 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 2d ago | n/a |  |
| 25 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 26 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 4d ago | n/a |  |
| 27 | [ ] | Max Payne 3 (STEAM) | 14 | 23 | 61% (since fix) | Does not open (83%) | 45% | 1d ago | 38% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 28 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 4d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 29 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (58%) | 38% | 2d ago | 36% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 30 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 47% | 10d ago | 20% (drop) |  |
| 31 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 32d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 32 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | n/a | 34d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 33 | [ ] | Delver (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | 2d ago | n/a |  |
| 34 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (84%) | 52% | 2d ago | 47% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 35 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 39d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 36 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 5d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 37 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | n/a | 4d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 38 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 30d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 39 | [ ] | Sol Cesto (EPIC) | 18 | 20 | 90% (last 20) | Does not open (61%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 40 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 22d ago | n/a |  |
| 41 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 57d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 42 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 3d ago | n/a | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 43 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 29% | 2d ago | n/a |  |
| 44 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 8d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 45 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 26d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 46 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | n/a | 7d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 47 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 3d ago | n/a |  |
| 48 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 6d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 49 | [ ] | EA SPORTS FC™ 26 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | n/a | 21d ago | n/a | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 50 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (61%) | 45% | 6d ago | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 51 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 3d ago | n/a |  |
| 52 | [ ] | Counter-Strike:Global Offensive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 43% | today | 39% |  |
| 53 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (88%) | 24% | 2d ago | 27% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 54 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 27d ago | n/a |  |
| 55 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 14d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 56 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 8d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 57 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 8d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 58 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 19d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 59 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 26% | 1d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 60 | [ ] | Happy Wheels (STEAM) | 12 | 20 | 60% (last 20) | No graphics (49%) | 56% | today | 48% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 61 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 42d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 62 | [ ] | Sorry We're Closed (EPIC) | 10 | 20 | 50% (last 20) | Does not open (81%) | 43% | 2d ago | 27% |  |
| 63 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (70%) | 55% | 1d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 64 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 24d ago | n/a |  |
| 65 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 21d ago | n/a |  |
| 66 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 46% | today | 39% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 67 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (82%) | n/a | 3d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 68 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 16d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 69 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 22% | 2d ago | 20% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 70 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 57% | 11d ago | 52% |  |
| 71 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (50%) | 42% | 6d ago | 43% |  |
| 72 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 16d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 73 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 5d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 74 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | 2d ago | 75% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 75 | [ ] | Overwatch® (STEAM) | 10 | 15 | 67% (since fix) | Does not open (68%) | 50% | 5d ago | 50% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 76 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | n/a | 15d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 77 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | n/a | 3d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 78 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 13d ago | n/a |  |
| 79 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 4d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 80 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 50% | 4d ago | 62% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 81 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 59% | 12d ago | 62% |  |
| 82 | [ ] | FINAL FANTASY VII (2013) (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 53% | 1d ago | 69% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 83 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 9d ago | n/a |  |
| 84 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 57% | today | n/a |  |
| 85 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 49% | 3d ago | 48% |  |
| 86 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 14d ago | n/a |  |
| 87 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 1d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 88 | [ ] | Tower and Sword of Succubus (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | n/a | today | n/a |  |
| 89 | [ ] | Eastern Exorcist (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | 4d ago | n/a |  |
| 90 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | today | n/a |  |
| 91 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 31% | 16d ago | 18% |  |
| 92 | [ ] | Football Manager 2024 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (91%) | 37% | 1d ago | 32% |  |
| 93 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | today | n/a |  |
| 94 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 4d ago | n/a |  |
| 95 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 59% | 1d ago | n/a |  |
| 96 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | n/a | 14d ago | n/a |  |
| 97 | [ ] | Barotrauma (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 45% | 1d ago | 50% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 98 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (33%) | n/a | today | n/a |  |

## Fix shipped, waiting for ratings (10)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 2026-12-21 | 3 | 1 | 1d ago | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 3 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 3d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 4 | Detroit: Become Human (STEAM) | 2026-12-21 | 0 | 0 | 2d ago | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 5 | Assassin's Creed II (STEAM) | n/a | 7 | 6 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 6 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 18d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 7 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 9d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 8 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | 6d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 9 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 0 | 0 | 7d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 10 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | 6d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |

## Works, but the first launch usually fails (239)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Blasphemous (STEAM) | 85 | 149 | 57% (14d) | Does not open (56%) | 81% | today | 77% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 70 | 109 | 64% (14d) | Does not open (75%) | 88% | today | 88% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 86 | 143 | 60% (since fix) | Does not open (47%) | 74% | today | 69% |  |
| 4 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 55 | 79 | 70% (14d) | Does not open (60%) | 94% | today | 94% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 191 | 256 | 75% (since fix) | Does not open (86%) | 86% | today | 84% |  |
| 6 | [ ] | Terraria (STEAM) | 51 | 80 | 64% (14d) | Does not open (51%) | 64% | today | 68% |  |
| 7 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 49 | 71 | 69% (14d) | Does not open (56%) | 85% | today | 81% |  |
| 8 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 39 | 56 | 70% (14d) | Does not open (49%) | 72% | today | 76% |  |
| 9 | [ ] | Call of Duty: Black Ops III (STEAM) | 38 | 50 | 76% (14d) | Does not open (83%) | 72% | today | 70% |  |
| 10 | [ ] | Baldur's Gate 3 (STEAM) | 35 | 55 | 64% (14d) | Does not open (74%) | 78% | 2d ago | 79% |  |
| 11 | [ ] | Valheim (STEAM) | 114 | 195 | 58% (since fix) | Does not open (52%) | 80% | today | 81% |  |
| 12 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 28 | 34 | 82% (14d) | Does not open (53%) | 91% | today | 93% |  |
| 13 | [ ] | Half-Life (STEAM) | 26 | 50 | 52% (14d) | Does not open (60%) | 76% | today | 76% |  |
| 14 | [ ] | ASTRONEER (STEAM) | 25 | 49 | 51% (14d) | Does not open (70%) | 79% | today | 77% |  |
| 15 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 23 | 24 | 96% (14d) | Does not open (89%) | 81% | today | 81% |  |
| 16 | [ ] | Assetto Corsa (STEAM) | 20 | 35 | 57% (14d) | Does not open (44%) | 76% | today | 75% |  |
| 17 | [ ] | Red Dead Redemption 2 (STEAM) | 67 | 120 | 56% (since fix) | Does not open (92%) | 81% | today | 81% |  |
| 18 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 19 | 30 | 63% (14d) | Does not open (46%) | 79% | today | 73% |  |
| 19 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 19 | 29 | 66% (14d) | Does not open (67%) | 84% | today | 88% |  |
| 20 | [ ] | Fallout: New Vegas (EPIC) | 19 | 21 | 90% (14d) | Does not open (69%) | 79% | today | 78% |  |
| 21 | [ ] | Rocket League (STEAM) | 19 | 22 | 86% (14d) | Does not open (80%) | 74% | today | 73% |  |
| 22 | [ ] | Counter-Strike 2 (STEAM) | 83 | 134 | 62% (since fix) | Does not open (69%) | 63% | 1d ago | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 23 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 18 | 21 | 86% (14d) | Controller issues (36%) | 64% | today | 55% |  |
| 24 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 17 | 29 | 59% (14d) | Does not open (82%) | 71% | today | 62% |  |
| 25 | [ ] | ROB RUN (STEAM) | 17 | 34 | 50% (14d) | Does not open (75%) | 76% | today | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 26 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 17 | 25 | 68% (14d) | Does not open (73%) | 70% | today | 75% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 27 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (14d) | Does not open (93%) | 60% | 5d ago | 61% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 28 | [ ] | Devil May Cry 5 (STEAM) | 16 | 27 | 59% (14d) | Does not open (86%) | 67% | today | 70% |  |
| 29 | [ ] | The Forest (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 86% | today | 86% |  |
| 30 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 98% | 1d ago | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 31 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 85% | today | 86% |  |
| 32 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (89%) | 72% | today | 52% (drop) |  |
| 33 | [ ] | Garry's Mod (STEAM) | 39 | 69 | 57% (since fix) | Does not open (77%) | 67% | today | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 34 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (51%) | 94% | 1d ago | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 35 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (86%) | 89% | 4d ago | 88% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 36 | [ ] | Hello Kitty Island Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (81%) | 61% | today | 61% |  |
| 37 | [ ] | Ultra Street Fighter IV (STEAM) | 13 | 20 | 65% (last 20) | Does not open (52%) | 87% | today | 88% |  |
| 38 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 60% | today | 51% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 39 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 35 | 66 | 53% (since fix) | Does not open (61%) | 90% | today | 92% |  |
| 40 | [ ] | How to Fish (STEAM) | 10 | 20 | 50% (14d) | Does not open (45%) | 80% | today | 81% |  |
| 41 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 62% | today | 59% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 42 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 80% | 1d ago | 72% |  |
| 43 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 73% | 2d ago | 72% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 44 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (63%) | 94% | today | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 45 | [ ] | Dumpster Gang (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 77% | 1d ago | 88% |  |
| 46 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 77% | today | 78% |  |
| 47 | [ ] | Lethal Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 81% | 2d ago | 81% |  |
| 48 | [ ] | 7 Days to Die (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 86% | 1d ago | 88% |  |
| 49 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 69% | 3d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 50 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 73% | 5d ago | 73% |  |
| 51 | [ ] | Control Ultimate Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 80% | today | 77% |  |
| 52 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (72%) | 65% | today | 69% |  |
| 53 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (52%) | 80% | 2d ago | 75% |  |
| 54 | [ ] | SurrounDead (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (74%) | 87% | today | 95% |  |
| 55 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | today | 95% |  |
| 56 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 60 | 50% (since fix) | Does not open (67%) | 64% | 1d ago | 69% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 57 | [ ] | Door Kickers: Action Squad (STEAM) | 12 | 20 | 60% (last 20) | No graphics (58%) | 97% | today | 96% |  |
| 58 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 97% | 2d ago | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 59 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 95% | today | 96% |  |
| 60 | [ ] | Darkest Dungeon® (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 73% | 1d ago | 53% (drop) | [#510](https://github.com/GameNative/gamenative-compat/issues/510) |
| 61 | [ ] | Alabaster Dawn (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (38%) | 63% | 2d ago | 63% |  |
| 62 | [ ] | Last Epoch (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 73% | today | 71% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 63 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (46%) | 69% | 1d ago | 68% |  |
| 64 | [ ] | Grand Theft Auto: Vice City (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | 68% | today | 56% |  |
| 65 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 9d ago | 85% |  |
| 66 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 85% | 2d ago | 93% |  |
| 67 | [ ] | Crypt of the NecroDancer (STEAM) | 11 | 20 | 55% (last 20) | Does not open (47%) | 86% | 2d ago | 84% |  |
| 68 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 81% | 1d ago | 84% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 69 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 100% | today | 100% |  |
| 70 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 60% | 1d ago | 64% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 71 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (47%) | 60% | today | n/a |  |
| 72 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 68% | 8d ago | 78% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 73 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 67% | 2d ago | 65% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 74 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (68%) | 81% | 7d ago | 88% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 75 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 93% | today | 94% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 76 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 32 | 56% (since fix) | Controller issues (73%) | 88% | today | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 77 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 70% | today | 58% |  |
| 78 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 89% | today | 86% |  |
| 79 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 81% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 80 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 83% | 2d ago | 76% |  |
| 81 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (55%) | 76% | 3d ago | 65% |  |
| 82 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (59%) | 62% | today | 56% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 83 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 74% | 9d ago | 69% |  |
| 84 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 97% | 2d ago | 94% |  |
| 85 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 67% | today | 56% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 86 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 61% | 2d ago | 62% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 87 | [ ] | Rune Factory 3 Special (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 95% | 1d ago | 100% |  |
| 88 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (48%) | 78% | today | 72% |  |
| 89 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (67%) | 68% | 3d ago | 68% |  |
| 90 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (92%) | 84% | 1d ago | 79% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 91 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 89% | 1d ago | 88% |  |
| 92 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 71% | 20d ago | 60% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 93 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 93% | 4d ago | n/a |  |
| 94 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 93% | 7d ago | 97% |  |
| 95 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 20 | 34 | 59% (since fix) | Does not open (77%) | 70% | today | 70% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 96 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 70% | 5d ago | 53% |  |
| 97 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (74%) | 62% | today | 73% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 98 | [ ] | Fallout 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 65% | today | 58% |  |
| 99 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 81% | today | 82% |  |
| 100 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (80%) | 85% | 11d ago | 85% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 101 | [ ] | Injustice™ 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 62% | 1d ago | 53% |  |
| 102 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 87% | 4d ago | 89% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 103 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 74% | today | 75% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 104 | [ ] | Peggle Deluxe (STEAM) | 12 | 21 | 57% (since fix) | Does not open (88%) | 66% | 3d ago | 62% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 105 | [ ] | Dishonored 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (95%) | 76% | today | 71% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 106 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 79% | 1d ago | 79% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 107 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (88%) | 77% | 4d ago | 72% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 108 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 75% | 10d ago | 64% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 109 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 83% | 3d ago | 75% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 110 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 86% | 2d ago | 92% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 111 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 7d ago | n/a |  |
| 112 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 75% | 2d ago | 73% |  |
| 113 | [ ] | Being a DIK (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 77% | today | 74% |  |
| 114 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 65% | 5d ago | 71% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 115 | [ ] | SnowRunner (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 81% | today | 83% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 116 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (57%) | 92% | today | 89% |  |
| 117 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (53%) | 88% | 4d ago | 93% |  |
| 118 | [ ] | Caravan SandWitch (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 77% | today | 81% |  |
| 119 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 77% | today | 78% |  |
| 120 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 62% | 1d ago | 58% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 121 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 82% | today | 92% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 122 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (76%) | 91% | 1d ago | 91% |  |
| 123 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 11 | 20 | 55% (last 20) | No graphics (62%) | 79% | 2d ago | 74% |  |
| 124 | [ ] | No Socks RPG (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (100%) | 82% | 1d ago | n/a |  |
| 125 | [ ] | Cassette Beasts (EPIC) | 10 | 20 | 50% (last 20) | Does not open (73%) | 61% | 1d ago | 48% |  |
| 126 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 72% | 15d ago | 71% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 127 | [ ] | DAEMON X MACHINA (EPIC) | 15 | 20 | 75% (last 20) | Does not open (100%) | 63% | today | 58% |  |
| 128 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 84% | 1d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 129 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 82% | 2d ago | 80% |  |
| 130 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 82% | 4d ago | 83% |  |
| 131 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 77% | 2d ago | 78% |  |
| 132 | [ ] | Unturned (STEAM) | 12 | 20 | 60% (last 20) | Does not open (54%) | 77% | 2d ago | 78% |  |
| 133 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | 3d ago | n/a |  |
| 134 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 63% | 11d ago | 69% |  |
| 135 | [ ] | Gambonanza (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 94% | 3d ago | 100% |  |
| 136 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (69%) | 68% | 3d ago | n/a |  |
| 137 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 83% | today | 84% |  |
| 138 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 95% | today | 96% |  |
| 139 | [ ] | Yakuza: Like a Dragon (STEAM) | 12 | 20 | 60% (last 20) | Does not open (57%) | 66% | 1d ago | 75% |  |
| 140 | [ ] | MX Bikes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (44%) | 73% | today | 89% |  |
| 141 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 64% | 7d ago | 54% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 142 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 70% | today | 67% |  |
| 143 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 72% | today | 68% |  |
| 144 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 71% | 3d ago | 62% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 145 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | 1d ago | 86% |  |
| 146 | [ ] | Call of Duty: World at War (STEAM) | 11 | 20 | 55% (last 20) | Does not open (48%) | 67% | today | 63% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 147 | [ ] | Elite Dangerous (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 77% | 1d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 148 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (33%) | 86% | 5d ago | 87% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 149 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 74% | today | 79% |  |
| 150 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 64% | 13d ago | 64% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 151 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 71% | 9d ago | 88% |  |
| 152 | [ ] | Cat Quest II (EPIC) | 12 | 20 | 60% (last 20) | Does not open (38%) | 61% | 3d ago | 50% |  |
| 153 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 1d ago | 100% |  |
| 154 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (88%) | 93% | 2d ago | 95% |  |
| 155 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 66% | 7d ago | 62% |  |
| 156 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 79% | 10d ago | 81% |  |
| 157 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 71% | today | 67% |  |
| 158 | [ ] | STAR WARS™ Republic Commando (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 90% | 1d ago | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 159 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 17 | 20 | 85% (last 20) | Does not open (81%) | 84% | today | 92% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 160 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 64% | 25d ago | 80% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 161 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (50%) | 71% | 1d ago | 76% |  |
| 162 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (56%) | 80% | 10d ago | 100% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 163 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 91% | 3d ago | 88% |  |
| 164 | [ ] | Sonic Generations (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 60% | today | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 165 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (73%) | 97% | 4d ago | 95% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 166 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 96% | 4d ago | 94% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 167 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 71% | 10d ago | 60% |  |
| 168 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 79% | 9d ago | 77% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 169 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 82% | 2d ago | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 170 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 93% | 1d ago | 84% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 171 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 73% | 10d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 172 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 76% | 4d ago | 78% |  |
| 173 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 87% | today | 87% |  |
| 174 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 85% | 1d ago | 86% |  |
| 175 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (65%) | 67% | 2d ago | 65% |  |
| 176 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 83% | 1d ago | 83% |  |
| 177 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 88% | 7d ago | 92% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 178 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (60%) | 88% | 17d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 179 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 90% | 11d ago | n/a |  |
| 180 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 2d ago | n/a |  |
| 181 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (81%) | 71% | 10d ago | 70% |  |
| 182 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 97% | today | 97% |  |
| 183 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 71% | 3d ago | 92% |  |
| 184 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 60% | 9d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 185 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 70% | 2d ago | 73% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 186 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 83% | today | 82% |  |
| 187 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 86% | 10d ago | 83% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 188 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 80% | today | 77% |  |
| 189 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 83% | 3d ago | 86% |  |
| 190 | [ ] | Capcom Arcade Stadium (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 94% | 1d ago | 91% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 191 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 94% | 2d ago | 92% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 192 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 64% | 7d ago | 75% |  |
| 193 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (42%) | 63% | 5d ago | 75% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 194 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 87% | 9d ago | n/a |  |
| 195 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 64% | today | 88% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 196 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 76% | today | 77% |  |
| 197 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 83% | 4d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 198 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 70% | 1d ago | n/a |  |
| 199 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (69%) | 81% | 4d ago | 80% |  |
| 200 | [ ] | HITMAN World of Assassination (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 96% | today | 95% |  |
| 201 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 61% | 3d ago | 65% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 202 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (67%) | 94% | 3d ago | 96% |  |
| 203 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 68% | 1d ago | 63% |  |
| 204 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 92% | 13d ago | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 205 | [ ] | Sonic Superstars (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 75% | 1d ago | 75% |  |
| 206 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (69%) | 82% | 1d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 207 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 64% | 3d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 208 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 78% | 13d ago | 77% |  |
| 209 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 91% | today | 85% |  |
| 210 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 73% | 9d ago | n/a |  |
| 211 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 89% | 2d ago | 88% |  |
| 212 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 88% | 9d ago | 88% |  |
| 213 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 88% | 1d ago | 93% |  |
| 214 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 75% | 5d ago | 85% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 215 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 62% | 4d ago | 50% |  |
| 216 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 85% | 10d ago | n/a |  |
| 217 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 96% | 3d ago | 89% |  |
| 218 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 75% | 7d ago | n/a |  |
| 219 | [ ] | Subnautica 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 1d ago | 100% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 220 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (64%) | 61% | 5d ago | 58% |  |
| 221 | [ ] | Romestead (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 71% | 1d ago | 64% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 222 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 60% | 6d ago | 68% |  |
| 223 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 79% | today | n/a |  |
| 224 | [ ] | Fishing Planet (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 61% | today | 75% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 225 | [ ] | Lost Planet: Extreme Condition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 67% | 3d ago | 60% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 226 | [ ] | Assault Android Cactus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 80% | 4d ago | 82% |  |
| 227 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 74% | 8d ago | 65% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 228 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 91% | 3d ago | 90% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 229 | [ ] | Akane (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 94% | today | 93% |  |
| 230 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 77% | 11d ago | 82% |  |
| 231 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 75% | 3d ago | 77% |  |
| 232 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | 70% | 9d ago | 72% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 233 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 82% | 6d ago | 74% |  |
| 234 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 70% | 4d ago | n/a |  |
| 235 | [ ] | Secrets of Grindea (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 95% | today | 95% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 236 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 71% | 3d ago | n/a |  |
| 237 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (90%) | 80% | today | n/a |  |
| 238 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 68% | 1d ago | 65% |  |
| 239 | [ ] | SKALD: Against the Black Priory (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (60%) | 92% | 1d ago | 90% |  |

## Recently recovered (174)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 746 | 2026-12-04 | 995 | 79% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 267 | 2026-12-17 | 461 | 64% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 179 | 2026-12-10 | 259 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 173 | 2026-12-04 | 401 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 65% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 129 | 2026-12-09 | 240 | 70% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 126 | 2026-12-06 | 167 | 62% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Welcome to Elderfield (STEAM) | 113 | 2026-12-08 | 168 | 55% |  |
| 9 | [x] | Garry's Mod (STEAM) | 101 | 2026-12-14 | 168 | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 10 | [x] | Euro Truck Simulator 2 (STEAM) | 92 | 2026-11-23 | 179 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 11 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 87 | 2026-12-23 | 132 | 64% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 12 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 152 | 86% |  |
| 13 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 82 | 2026-11-29 | 175 | 77% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 14 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 80 | 2026-12-23 | 90 | 60% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 15 | [x] | Bully: Scholarship Edition (STEAM) | 73 | 2026-12-11 | 208 | 67% |  |
| 16 | [x] | OMORI (STEAM) | 71 | 2026-12-07 | 108 | 41% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 17 | [x] | Horizon Chase Turbo (EPIC) | 70 | 2026-12-03 | 191 | 56% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 18 | [x] | Sonic Adventure™ 2  (STEAM) | 69 | 2026-12-18 | 118 | 32% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 19 | [x] | Pathogenic (STEAM) | 68 | 2026-12-07 | 196 | 76% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 20 | [x] | Cry of Fear (STEAM) | 64 | 2026-12-16 | 100 | 69% |  |
| 21 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 63 | 2026-11-23 | 85 | 77% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 22 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 56 | 2026-12-09 | 70 | 81% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 23 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 120 | 84% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 24 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 61 | 84% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 25 | [x] | Last Epoch (STEAM) | 53 | 2026-12-18 | 84 | 73% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 26 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 52 | 2026-12-21 | 89 | 60% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 27 | [x] | Peggle Deluxe (STEAM) | 52 | 2026-12-21 | 78 | 66% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 28 | [x] | Transistor (STEAM) | 52 | 2026-12-03 | 63 | 53% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 29 | [x] | Far Cry® 3 (STEAM) | 51 | 2026-12-19 | 72 | 59% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 30 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 48 | 2026-12-08 | 77 | 81% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 31 | [x] | POSTAL 2 (STEAM) | 46 | 2026-12-13 | 97 | 64% |  |
| 32 | [x] | Moonstone Island (STEAM) | 45 | 2026-12-21 | 75 | 43% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 33 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 74 | 84% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 34 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 79 | 65% |  |
| 35 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 41 | 2026-12-03 | 70 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 36 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 171 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 37 | [x] | Call of Duty: World at War (STEAM) | 36 | 2026-12-22 | 54 | 67% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 38 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 36 | 2026-11-25 | 48 | 86% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 39 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 74 | 79% |  |
| 40 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 57 | 61% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 41 | [x] | Hi-Fi RUSH (STEAM) | 34 | 2026-12-12 | 69 | 61% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 42 | [x] | Watch_Dogs (STEAM) | 34 | 2026-12-13 | 56 | 67% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 43 | [x] | Art of Rally (EPIC) | 33 | 2026-12-10 | 72 | 84% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 44 | [x] | Cyberpunk 2077 (GOG) | 33 | 2026-12-23 | 61 | 62% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 45 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 32 | 2026-11-29 | 53 | 66% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 46 | [x] | Saints Row: The Third (STEAM) | 32 | 2026-12-16 | 32 | 62% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 47 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 77 | 75% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 48 | [x] | Black Mesa (STEAM) | 31 | 2026-12-20 | 44 | 64% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 49 | [x] | Sonic Generations (STEAM) | 30 | 2026-12-19 | 43 | 60% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 50 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 114 | 63% |  |
| 51 | [x] | Mortal Kombat Komplete Edition (STEAM) | 29 | 2026-12-16 | 78 | 76% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 52 | [x] | Rivals of Aether II (STEAM) | 29 | 2026-12-19 | 45 | 61% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 53 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 40 | 93% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 54 | [x] | Watch_Dogs 2 (STEAM) | 28 | 2026-11-30 | 69 | 81% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 55 | [x] | Cat Quest (EPIC) | 28 | 2026-12-19 | 63 | 34% |  |
| 56 | [x] | Trackmania (STEAM) | 28 | 2026-12-17 | 48 | 53% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 57 | [x] | River City Girls (EPIC) | 28 | 2026-12-08 | 46 | 64% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 58 | [x] | One More Lawn (STEAM) | 28 | 2026-12-21 | 39 | 62% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 59 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 34 | 60% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 60 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 48 | 88% |  |
| 61 | [x] | Borderlands GOTY (STEAM) | 27 | 2026-12-23 | 37 | 64% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 62 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 42 | 67% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 63 | [x] | HELLDIVERS™ (STEAM) | 26 | 2026-12-16 | 41 | 62% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 64 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 68% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 65 | [x] | Mortal Kombat 11 (STEAM) | 26 | 2026-12-23 | 37 | 67% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 66 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 41 | 69% |  |
| 67 | [x] | A Plague Tale: Innocence (STEAM) | 24 | 2026-12-05 | 27 | 82% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 68 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 98 | 60% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 69 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 74% |  |
| 70 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 54 | 63% |  |
| 71 | [x] | Breathedge (STEAM) | 23 | 2026-11-23 | 43 | 94% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 72 | [x] | Cassette Beasts (EPIC) | 22 | 2026-12-22 | 48 | 61% |  |
| 73 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 73% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 74 | [x] | METAL SLUG 3 (STEAM) | 22 | 2026-11-24 | 38 | 71% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 75 | [x] | Deliver At All Costs (EPIC) | 22 | 2026-12-16 | 37 | 80% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 76 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 33 | 71% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 77 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 86% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 78 | [x] | Changed (STEAM) | 22 | 2026-12-21 | 27 | 64% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 79 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 70 | 95% |  |
| 80 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 37 | 42% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 81 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 20 | 2026-12-11 | 51 | 50% |  |
| 82 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 71% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 83 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 37 | 90% |  |
| 84 | [x] | Plague Inc: Evolved (STEAM) | 20 | 2026-12-21 | 34 | 54% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 85 | [x] | Dying Light (EPIC) | 20 | 2026-12-06 | 32 | 62% |  |
| 86 | [x] | Big Walk (STEAM) | 20 | 2026-11-29 | 29 | 74% |  |
| 87 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 77% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 88 | [x] | Dungeon Rampage Remastered (STEAM) | 20 | 2026-12-23 | 21 | 60% |  |
| 89 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 31 | 70% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 90 | [x] | STAR WARS™ Republic Commando (STEAM) | 19 | 2026-12-16 | 21 | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 91 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 54 | 86% |  |
| 92 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 76% |  |
| 93 | [x] | Injustice™ 2 (STEAM) | 18 | 2026-12-22 | 33 | 62% |  |
| 94 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 28 | 61% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 95 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 64% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 96 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 72% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 97 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 17 | 2026-12-11 | 30 | 59% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 98 | [x] | CrossCode (GOG) | 17 | 2026-12-16 | 28 | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 99 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 100 | [x] | Metro: Last Light Complete Edition (STEAM) | 17 | 2026-12-16 | 26 | 63% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 101 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 71% |  |
| 102 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 52 | 71% |  |
| 103 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 33 | 52% |  |
| 104 | [x] | Metro 2033 (STEAM) | 16 | 2026-11-29 | 31 | 68% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 105 | [x] | Sol Cesto (STEAM) | 16 | 2026-12-08 | 31 | 56% |  |
| 106 | [x] | Mega Man Star Force Legacy Collection (STEAM) | 16 | 2026-12-23 | 29 | 61% |  |
| 107 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 78% |  |
| 108 | [x] | DAEMON X MACHINA (EPIC) | 16 | 2026-12-05 | 27 | 63% |  |
| 109 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 71% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 110 | [x] | Opus Magnum (STEAM) | 16 | 2026-12-05 | 23 | 90% |  |
| 111 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 82% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 112 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 113 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 88% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 114 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 15 | 2026-12-12 | 45 | 75% |  |
| 115 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 15 | 2026-12-04 | 37 | 40% |  |
| 116 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 33 | 29% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 117 | [x] | DEAD OR ALIVE 6 (STEAM) | 15 | 2026-12-20 | 33 | 73% |  |
| 118 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 62% |  |
| 119 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 82% |  |
| 120 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 66% |  |
| 121 | [x] | PAYDAY 2 (STEAM) | 15 | 2026-12-19 | 24 | 71% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 122 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 123 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 124 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 22 | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 125 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 20 | 47% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 126 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 127 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 128 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 26 | 85% |  |
| 129 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 130 | [x] | State of Decay 2 (STEAM) | 14 | 2026-12-14 | 23 | 75% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 131 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 83% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 132 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 133 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 134 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 135 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 136 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 37 | 87% |  |
| 137 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 37 | 78% |  |
| 138 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 93% |  |
| 139 | [x] | Faster Than Light (EPIC) | 13 | 2026-12-17 | 27 | 100% |  |
| 140 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 71% |  |
| 141 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 90% |  |
| 142 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 143 | [x] | Lost Planet: Extreme Condition (STEAM) | 13 | 2026-12-20 | 22 | 67% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 144 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 145 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 146 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 147 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 28 | 94% |  |
| 148 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 26 | 77% |  |
| 149 | [x] | Turbo Overkill (STEAM) | 12 | 2026-12-23 | 22 | 80% |  |
| 150 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 21 | 75% |  |
| 151 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 152 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 153 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 154 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 155 | [x] | No Socks RPG (STEAM) | 11 | 2026-12-22 | 26 | 82% |  |
| 156 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 25 | 76% |  |
| 157 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 55% |  |
| 158 | [x] | Human Fall Flat (STEAM) | 11 | 2026-12-23 | 24 | 60% |  |
| 159 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 160 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 73% |  |
| 161 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 162 | [x] | Darksiders (STEAM) | 11 | 2026-12-16 | 20 | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 163 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 32 | n/a |  |
| 164 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 165 | [x] | Asphalt Legends  (STEAM) | 10 | 2026-12-22 | 24 | 33% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 166 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 167 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 168 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 24 | 90% |  |
| 169 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 87% |  |
| 170 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 171 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 21 | 86% |  |
| 172 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
| 173 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 7 | 2026-12-10 | 20 | n/a |  |
| 174 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 21 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
