# GameNative compatibility worklist

Generated: `2026-12-21T04:15:11.817Z` · Ratings since: `2026-09-22T04:15:11.817Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 84 |
| Probably does not work | 103 |
| Fix shipped, waiting for ratings | 10 |
| First launch fails | 240 |
| Mixed | 403 |
| Works | 982 |
| Total | 1822 |

## Does not work (84)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 406 | 522 | 78% (since fix) | Does not open (88%) | 56% | today | 55% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 63 | 84 | 75% (14d) | Does not open (55%) | 47% | 2d ago | 42% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 3 | [ ] | Silver Palace (EPIC) | 50 | 52 | 96% (14d) | Does not open (94%) | 25% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | RimWorld (STEAM) | 46 | 46 | 100% (14d) | Does not open (70%) | 30% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 5 | [ ] | Path of Exile 2 (STEAM) | 39 | 49 | 80% (14d) | Does not open (73%) | 56% | today | 57% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 6 | [ ] | ELDEN RING (STEAM) | 47 | 50 | 94% (since fix) | Does not open (87%) | 51% | today | 53% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 7 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 25 | 31 | 81% (14d) | Does not open (87%) | 51% | today | 53% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 8 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (80%) | 51% | 5d ago | 51% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 9 | [x] 2026-10-18 | Project Zomboid (STEAM) | 107 | 129 | 83% (since fix) | Does not open (71%) | 32% | today | 33% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 10 | [ ] | The Witcher: Enhanced Edition (GOG) | 22 | 22 | 100% (14d) | Does not open (73%) | 12% | 2d ago | 17% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 11 | [ ] | VRChat (STEAM) | 24 | 28 | 86% (since fix) | Does not open (84%) | 27% | today | 29% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 12 | [ ] | Bloons TD 6 (EPIC) | 16 | 20 | 80% (14d) | Does not open (87%) | 40% | today | 34% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 13 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 15 | 20 | 75% (14d) | Does not open (74%) | 55% | 1d ago | 42% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 14 | [ ] | Order of the Sinking Star (STEAM) | 17 | 20 | 85% (last 20) | Does not open (71%) | 54% | 2d ago | 52% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 15 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 12 | 16 | 75% (since fix) | Does not open (76%) | 54% | today | 52% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 16 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 19 | 26 | 73% (since fix) | Controller issues (52%) | 54% | 1d ago | 57% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 17 | [ ] | Super Animal Royale (STEAM) | 17 | 20 | 85% (last 20) | Does not open (83%) | 42% | today | 47% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 18 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 45% | 5d ago | 60% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 19 | [ ] | Castlevania Anniversary Collection (EPIC) | 15 | 20 | 75% (last 20) | Does not open (73%) | 52% | today | 29% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 20 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | 34% | 1d ago | 31% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 21 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 42% | 1d ago | 37% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 22 | [ ] | Hogwarts Legacy (EPIC) | 16 | 20 | 80% (last 20) | Does not open (85%) | 36% | 3d ago | 18% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 23 | [ ] | Saints Row 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 40% | 4d ago | 41% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 24 | [ ] | [REDACTED] (EPIC) | 18 | 20 | 90% (last 20) | Does not open (63%) | 44% | today | 27% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 25 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 5% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 26 | [ ] | Borderlands 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (74%) | 57% | 1d ago | 63% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 27 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 42% | 3d ago | 48% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 28 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (68%) | 50% | 2d ago | 50% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 29 | [ ] | Rayman Legends (STEAM) | 9 | 10 | 90% (since fix) | Does not open (95%) | 26% | 1d ago | 33% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 30 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 42% | today | 39% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 31 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 5% | 1d ago | 8% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 32 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 30% | 8d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 33 | [ ] | Mafia II (Classic) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (76%) | 25% | 5d ago | 24% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 34 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 27% | 15d ago | 25% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 35 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 21% | 14d ago | 15% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 36 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 28% | 3d ago | 17% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 37 | [ ] | Dead Space 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (70%) | 28% | today | 32% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 38 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 58% | 6d ago | 33% (drop) | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 39 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 54% | today | 59% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 40 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 17 | 20 | 85% (last 20) | Does not open (95%) | 56% | today | 42% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 41 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 55% | today | 83% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 42 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 23% | 1d ago | 14% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 43 | [ ] | Super Meat Boy Forever (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | 2d ago | 28% (drop) | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 44 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 15% | 11d ago | 25% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 45 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 12% | today | 15% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 46 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (83%) | 0% | 17d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 47 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (66%) | 11% | today | 9% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 48 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 0% | 7d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 49 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (84%) | 0% | 37d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 50 | [ ] | Blood West (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 53% | 1d ago | 40% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 51 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 57% | today | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 52 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 8% | 2d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 53 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 39% | today | 29% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 54 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 20% | 5d ago | 23% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 55 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (62%) | 0% | 54d ago | 0% | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 56 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 5d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 57 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 3d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 58 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 26% | today | 29% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 59 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | 15% | 21d ago | 17% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 60 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 50% | 11d ago | 60% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 61 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 18% | 5d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 62 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 47% | 1d ago | 41% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 63 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 11% | 1d ago | n/a | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 64 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 17% | 3d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 65 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (95%) | 15% | 33d ago | 12% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 66 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (57%) | 12% | 8d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 67 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (72%) | 33% | today | 25% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 68 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (55%) | 8% | 2d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 69 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 8% | 4d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 70 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (92%) | 18% | 11d ago | 8% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 71 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (69%) | 12% | 10d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 72 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 0% | today | 0% | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 73 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 50% | today | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 74 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 10% | 1d ago | 0% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 75 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 2d ago | 0% | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 76 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 36% | today | 33% | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 77 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | 12% | 5d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 78 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 4% | 24d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 79 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 33% | 7d ago | 43% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 80 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 25% | 14d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 81 | [ ] | Resident Evil (GOG) | 16 | 20 | 80% (last 20) | Does not open (75%) | 30% | 2d ago | 21% | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 82 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (74%) | 30% | 1d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 83 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 52% | today | 47% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 84 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 44% | today | 31% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |

## Probably does not work (103)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 23 | 100% (14d) | Does not open (100%) | n/a | 12d ago | n/a |  |
| 2 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 21 | 32 | 66% (14d) | Does not open (80%) | 46% | today | 47% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 3 | [ ] | The Sims™ 4 (STEAM) | 48 | 70 | 69% (since fix) | Does not open (88%) | 56% | 4d ago | 62% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 4 | [ ] | BeamNG.drive (STEAM) | 15 | 26 | 58% (14d) | Does not open (78%) | 56% | today | 53% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 22d ago | n/a |  |
| 6 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 12% | 1d ago | 17% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 7 | [ ] | BioShock (2007) (STEAM) | 12 | 21 | 57% (14d) | Does not open (100%) | 43% | today | 43% |  |
| 8 | [ ] | eFootball™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 51% | today | 55% |  |
| 9 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 4d ago | n/a |  |
| 10 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 59 | 51% (since fix) | Does not open (68%) | 57% | 1d ago | 68% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 11 | [ ] | DOOM 3: BFG Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 59% | today | 56% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 12 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 48% | today | 45% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 13 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 21 | 37 | 57% (since fix) | Does not open (80%) | 53% | today | 43% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 14 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 14d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 15 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 40% | 5d ago | 37% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 16 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 40 | 60% (since fix) | Does not open (75%) | 51% | 1d ago | 71% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 17 | [ ] | Cyberpunk 2077 (GOG) | 12 | 20 | 60% (last 20) | Does not open (59%) | 57% | today | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 18 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 46% | 2d ago | 46% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 19 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 50% | today | 53% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 20 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (68%) | 52% | 2d ago | 31% (drop) |  |
| 21 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 48d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 22 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 46% | 1d ago | 44% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 23 | [ ] | L.A. Noire (STEAM) | 13 | 22 | 59% (since fix) | Does not open (96%) | 48% | 1d ago | 56% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 24 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 2d ago | n/a |  |
| 25 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | today | n/a |  |
| 26 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 2d ago | n/a |  |
| 27 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 2d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 28 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 40% | today | 40% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 29 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 53% | 8d ago | 21% (drop) |  |
| 30 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 38% | today | 36% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 31 | [ ] | Max Payne 3 (STEAM) | 13 | 21 | 62% (since fix) | Does not open (84%) | 50% | today | 37% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 32 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 30d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 33 | [ ] | Delver (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | n/a | today | n/a |  |
| 34 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 56% | today | 45% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 35 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | n/a | 32d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 36 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 37d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 37 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 3d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 38 | [ ] | Cassette Beasts (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 59% | today | 41% |  |
| 39 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 28d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 40 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 55d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 41 | [ ] | Sol Cesto (EPIC) | 18 | 20 | 90% (last 20) | Does not open (64%) | n/a | 2d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 42 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 20d ago | n/a |  |
| 43 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 23% | today | n/a |  |
| 44 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | 1d ago | n/a | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 45 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 24d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 46 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | 1d ago | n/a |  |
| 47 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 6d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 48 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 4d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 49 | [ ] | Call of Duty: World at War (STEAM) | 12 | 20 | 60% (last 20) | Does not open (48%) | 59% | today | 51% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 50 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (100%) | n/a | 2d ago | n/a |  |
| 51 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | n/a | today | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 52 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (63%) | 50% | 4d ago | 53% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 53 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 8d ago | n/a |  |
| 54 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 1d ago | n/a |  |
| 55 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 22d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 56 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 6d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 57 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 17d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 58 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (89%) | 18% | today | 20% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 59 | [ ] | Counter-Strike:Global Offensive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 48% | 1d ago | 38% |  |
| 60 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 40d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 61 | [ ] | Sorry We're Closed (EPIC) | 10 | 20 | 50% (last 20) | Does not open (81%) | 43% | today | 20% (drop) |  |
| 62 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 25d ago | n/a |  |
| 63 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 12d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 64 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 6d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 65 | [ ] | Happy Wheels (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | 56% | 3d ago | 43% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 66 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 21% | 15d ago | 29% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 67 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 22d ago | n/a |  |
| 68 | [ ] | A Plague Tale: Innocence (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 58% | today | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 69 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 14d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 70 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 21% | today | 14% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 71 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 19d ago | n/a |  |
| 72 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 47% | 4d ago | 43% |  |
| 73 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 58% | 9d ago | 50% |  |
| 74 | [ ] | Injustice™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 59% | 2d ago | 49% |  |
| 75 | [ ] | Counter-Strike: Condition Zero (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 48% | 4d ago | 39% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 76 | [ ] | Overwatch® (STEAM) | 10 | 15 | 67% (since fix) | Does not open (68%) | 57% | 3d ago | 56% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 77 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 23d ago | n/a |  |
| 78 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 13d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 79 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 14d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 80 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 3d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 81 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | n/a | 2d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 82 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 41% | 2d ago | 50% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 83 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 16d ago | n/a |  |
| 84 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | today | 75% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 85 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | n/a | 1d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 86 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 58% | 10d ago | 62% |  |
| 87 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | n/a | 1d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 88 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 8d ago | n/a |  |
| 89 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 11d ago | n/a |  |
| 90 | [ ] | Eastern Exorcist (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | 2d ago | n/a |  |
| 91 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 53% | 1d ago | 54% |  |
| 92 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 12d ago | n/a |  |
| 93 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 15d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 94 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 1d ago | n/a |  |
| 95 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 59% | 3d ago | 55% |  |
| 96 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 56% | 4d ago | 61% |  |
| 97 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 50% | 14d ago | n/a |  |
| 98 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 2d ago | n/a |  |
| 99 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 19d ago | n/a |  |
| 100 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | n/a | 9d ago | n/a |  |
| 101 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (64%) | n/a | today | n/a |  |
| 102 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 50% | 31d ago | n/a |  |
| 103 | [ ] | Shadow of the Tomb Raider: Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (67%) | 48% | 5d ago | 39% |  |

## Fix shipped, waiting for ratings (10)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 1d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 6 | 5 | 2d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 16d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | 4d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 6 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 7d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 7 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 19d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 8 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 34d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 9 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | 4d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 10 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 11d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (240)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Blasphemous (STEAM) | 77 | 151 | 51% (14d) | Does not open (58%) | 81% | today | 75% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 62 | 94 | 66% (14d) | Does not open (73%) | 87% | today | 86% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 79 | 131 | 60% (since fix) | Does not open (45%) | 75% | today | 68% |  |
| 4 | [ ] | Grand Theft Auto V Legacy (STEAM) | 181 | 245 | 74% (since fix) | Does not open (86%) | 86% | today | 85% |  |
| 5 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 53 | 77 | 69% (14d) | Does not open (60%) | 94% | today | 94% |  |
| 6 | [ ] | Terraria (STEAM) | 44 | 72 | 61% (14d) | Does not open (52%) | 64% | today | 68% |  |
| 7 | [ ] | Baldur's Gate 3 (STEAM) | 40 | 62 | 65% (14d) | Does not open (72%) | 79% | today | 79% |  |
| 8 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 40 | 58 | 69% (14d) | Does not open (50%) | 73% | today | 75% |  |
| 9 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 36 | 55 | 65% (14d) | Does not open (58%) | 84% | today | 79% |  |
| 10 | [ ] | Batman: Arkham City GOTY (STEAM) | 33 | 60 | 55% (14d) | Does not open (71%) | 68% | today | 60% |  |
| 11 | [ ] | Resident Evil 2 (STEAM) | 33 | 58 | 57% (14d) | Does not open (56%) | 82% | today | 79% |  |
| 12 | [ ] | Valheim (STEAM) | 110 | 187 | 59% (since fix) | Does not open (51%) | 80% | today | 81% |  |
| 13 | [ ] | Call of Duty: Black Ops III (STEAM) | 31 | 47 | 66% (14d) | Does not open (83%) | 72% | today | 69% |  |
| 14 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 27 | 31 | 87% (14d) | Does not open (52%) | 92% | today | 93% |  |
| 15 | [ ] | ASTRONEER (STEAM) | 24 | 45 | 53% (14d) | Does not open (68%) | 79% | today | 77% |  |
| 16 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 24 | 25 | 96% (14d) | Does not open (90%) | 80% | today | 79% |  |
| 17 | [ ] | Assetto Corsa (STEAM) | 19 | 37 | 51% (14d) | Controller issues (46%) | 78% | today | 76% |  |
| 18 | [ ] | Fallout: New Vegas (EPIC) | 19 | 21 | 90% (14d) | Does not open (67%) | 81% | today | 82% |  |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 82 | 131 | 63% (since fix) | Does not open (69%) | 65% | today | 67% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 18 | 28 | 64% (14d) | Does not open (47%) | 80% | today | 72% |  |
| 21 | [ ] | ROB RUN (STEAM) | 18 | 32 | 56% (14d) | Does not open (77%) | 75% | today | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 22 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 18 | 28 | 64% (14d) | Does not open (66%) | 83% | today | 89% |  |
| 23 | [ ] | Red Dead Redemption 2 (STEAM) | 58 | 111 | 52% (since fix) | Does not open (92%) | 82% | today | 80% |  |
| 24 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 17 | 25 | 68% (14d) | Does not open (73%) | 68% | today | 70% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 25 | [ ] | War Thunder (STEAM) | 17 | 21 | 81% (14d) | Does not open (93%) | 62% | 3d ago | 63% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 26 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 98% | 2d ago | 91% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 27 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 16 | 27 | 59% (14d) | Does not open (81%) | 73% | today | 62% |  |
| 28 | [ ] | Devil May Cry 5 (STEAM) | 15 | 25 | 60% (14d) | Does not open (87%) | 67% | today | 68% |  |
| 29 | [ ] | The Forest (STEAM) | 15 | 20 | 75% (14d) | Does not open (60%) | 86% | 1d ago | 87% |  |
| 30 | [ ] | MONOMOON (STEAM) | 13 | 25 | 52% (14d) | Graphics glitches (57%) | 91% | today | 91% |  |
| 31 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 78% | 1d ago | 76% |  |
| 32 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (87%) | 88% | 2d ago | 87% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 33 | [ ] | Hello Kitty Island Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 63% | today | 60% |  |
| 34 | [ ] | Resident Evil 3 (STEAM) | 12 | 20 | 60% (14d) | Does not open (78%) | 87% | today | 87% |  |
| 35 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 60% | today | 52% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 36 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (55%) | 95% | 3d ago | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 37 | [ ] | Garry's Mod (STEAM) | 38 | 64 | 59% (since fix) | Does not open (80%) | 68% | today | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 38 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 77% | today | 70% |  |
| 39 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 73% | today | 70% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 40 | [ ] | Catherine Classic (STEAM) | 16 | 20 | 80% (last 20) | No graphics (38%) | 86% | 1d ago | 86% |  |
| 41 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 78% | today | 79% |  |
| 42 | [ ] | Lethal Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 79% | today | 77% |  |
| 43 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (87%) | 78% | 3d ago | 54% (drop) |  |
| 44 | [ ] | Dumpster Gang (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 76% | today | 86% |  |
| 45 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 33 | 63 | 52% (since fix) | Does not open (66%) | 88% | today | 90% |  |
| 46 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (79%) | 62% | today | 44% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 47 | [ ] | Ultra Street Fighter IV (STEAM) | 12 | 20 | 60% (last 20) | Does not open (53%) | 86% | today | 87% |  |
| 48 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 60% | today | 38% (drop) |  |
| 49 | [ ] | 7 Days to Die (STEAM) | 13 | 20 | 65% (last 20) | Does not open (68%) | 84% | today | 85% |  |
| 50 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 73% | 3d ago | 77% |  |
| 51 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 69% | 1d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 52 | [ ] | How to Fish (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 80% | today | 81% |  |
| 53 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (72%) | 64% | 2d ago | 68% |  |
| 54 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (44%) | 63% | today | 51% |  |
| 55 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 60% | today | 63% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 56 | [ ] | Stellar Blade™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (50%) | 83% | today | 74% |  |
| 57 | [ ] | Control Ultimate Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 79% | today | 76% |  |
| 58 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 97% | today | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 59 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 94% | 1d ago | 98% |  |
| 60 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (61%) | 82% | 1d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 61 | [ ] | Alabaster Dawn (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (40%) | 67% | today | 63% |  |
| 62 | [ ] | DiRT Rally (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 93% | 1d ago | 95% |  |
| 63 | [ ] | Door Kickers: Action Squad (STEAM) | 11 | 20 | 55% (last 20) | No graphics (50%) | 97% | 1d ago | 95% |  |
| 64 | [ ] | Crypt of the NecroDancer (STEAM) | 11 | 20 | 55% (last 20) | Does not open (47%) | 85% | today | 82% |  |
| 65 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 75% | today | 73% |  |
| 66 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 88% | today | 93% |  |
| 67 | [ ] | SurrounDead (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (73%) | 85% | today | 94% |  |
| 68 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 7d ago | 80% |  |
| 69 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 83% | 6d ago | 85% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 70 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (47%) | 66% | 6d ago | 64% |  |
| 71 | [ ] | Last Epoch (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 70% | today | 67% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 72 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 82% | 1d ago | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 73 | [ ] | Resident Evil 4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 77% | 2d ago | 78% |  |
| 74 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | 93% | 4d ago | 93% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 75 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 80% | 5d ago | 89% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 76 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 90% | today | 85% |  |
| 77 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 68% | 6d ago | 82% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 78 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 61% | today | 57% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 79 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 64% | 12d ago | 25% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 80 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Controller issues (50%) | 67% | today | n/a |  |
| 81 | [ ] | Rune Factory 3 Special (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 94% | 2d ago | 100% |  |
| 82 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (64%) | 98% | today | 97% |  |
| 83 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (50%) | 82% | today | 75% |  |
| 84 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 17 | 31 | 55% (since fix) | Controller issues (75%) | 89% | 2d ago | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 85 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | 74% | 1d ago | 65% |  |
| 86 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 79% | 7d ago | 67% |  |
| 87 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 94% | today | 93% |  |
| 88 | [ ] | Mafia: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 62% | today | 61% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 89 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (66%) | 71% | 1d ago | 72% |  |
| 90 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 60% | today | 40% (drop) | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 91 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (92%) | 87% | 1d ago | 76% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 92 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 71% | today | 56% |  |
| 93 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 94% | 2d ago | n/a |  |
| 94 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 89% | 5d ago | 96% |  |
| 95 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 73% | 18d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 96 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 80% | 1d ago | 79% |  |
| 97 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 79% | 3d ago | 64% |  |
| 98 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 84% | 2d ago | 78% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 99 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 89% | 2d ago | 86% |  |
| 100 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (80%) | 86% | 9d ago | 83% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 101 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | 71% | 2d ago | 71% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 102 | [ ] | Peggle Deluxe (STEAM) | 12 | 21 | 57% (since fix) | Does not open (86%) | 60% | 1d ago | 60% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 103 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 82% | 2d ago | 85% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 104 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 80% | 2d ago | 80% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 105 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (88%) | 79% | 2d ago | 74% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 106 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (46%) | 82% | today | 73% |  |
| 107 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 81% | 8d ago | 70% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 108 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 83% | 1d ago | 76% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 109 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 86% | today | 91% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 110 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 88% | 2d ago | 96% |  |
| 111 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 73% | 5d ago | n/a |  |
| 112 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (54%) | 73% | today | 70% |  |
| 113 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (63%) | 76% | today | 63% |  |
| 114 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 66% | 3d ago | 76% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 115 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 88% | 3d ago | 89% |  |
| 116 | [ ] | MapleStory (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 81% | 3d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 117 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 11 | 20 | 55% (last 20) | No graphics (62%) | 78% | today | 70% |  |
| 118 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 71% | 27d ago | 70% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 119 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 67% | 13d ago | 64% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 120 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 90% | 2d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 121 | [ ] | SnowRunner (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 84% | 1d ago | 89% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 122 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 85% | today | 79% |  |
| 123 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 83% | 2d ago | 86% |  |
| 124 | [ ] | Dota 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (72%) | 80% | today | 80% |  |
| 125 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 88% | today | 100% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 126 | [ ] | Age of Empires II (2013) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 88% | today | 88% |  |
| 127 | [ ] | Unturned (STEAM) | 12 | 20 | 60% (last 20) | Does not open (54%) | 78% | today | 78% |  |
| 128 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | 1d ago | n/a |  |
| 129 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (62%) | 77% | today | 81% |  |
| 130 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 71% | 2d ago | 62% |  |
| 131 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 62% | 9d ago | 67% |  |
| 132 | [ ] | Gambonanza (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 95% | 1d ago | 100% |  |
| 133 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (64%) | 87% | 4d ago | 88% |  |
| 134 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 69% | 3d ago | 76% |  |
| 135 | [ ] | HuniePop (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 87% | 1d ago | 88% |  |
| 136 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 61% | 5d ago | 54% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 137 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 74% | today | 67% |  |
| 138 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (87%) | 73% | today | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 139 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 69% | 1d ago | 57% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 140 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (65%) | 71% | 1d ago | n/a |  |
| 141 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 94% | today | 95% |  |
| 142 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 91% | 5d ago | 88% |  |
| 143 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 90% | 11d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 144 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 68% | 7d ago | 87% |  |
| 145 | [ ] | Cat Quest II (EPIC) | 12 | 20 | 60% (last 20) | Does not open (38%) | 62% | 1d ago | 48% |  |
| 146 | [ ] | Digimon Survive (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (88%) | 92% | today | 94% |  |
| 147 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 91% | 8d ago | 92% |  |
| 148 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 64% | today | 68% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 149 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (52%) | 62% | today | 55% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 150 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (33%) | 85% | 3d ago | 85% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 151 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 64% | 23d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 152 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 60% | 11d ago | 62% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 153 | [ ] | DAEMON X MACHINA (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 64% | 1d ago | 59% |  |
| 154 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 73% | 8d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 155 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (50%) | 69% | 5d ago | 75% |  |
| 156 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 70% | 5d ago | 67% |  |
| 157 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 95% | 1d ago | 94% |  |
| 158 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (73%) | 97% | 2d ago | 94% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 159 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 66% | 6d ago | 88% |  |
| 160 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 95% | 2d ago | 93% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 161 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 80% | today | 86% |  |
| 162 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 74% | 8d ago | 60% |  |
| 163 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 79% | 7d ago | 77% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 164 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (80%) | 91% | 2d ago | 79% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 165 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 70% | 8d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 166 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 75% | 2d ago | 77% |  |
| 167 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 90% | 2d ago | 92% |  |
| 168 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (70%) | 69% | today | 61% |  |
| 169 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 75% | 1d ago | 91% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 170 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | 80% | today | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 171 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 91% | 9d ago | n/a |  |
| 172 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 97% | 1d ago | 96% |  |
| 173 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 94% | 3d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 174 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 67% | 1d ago | n/a |  |
| 175 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 71% | 7d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 176 | [ ] | GRID Autosport (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 100% | today | 100% |  |
| 177 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (49%) | 83% | 8d ago | 80% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 178 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 86% | 1d ago | 90% |  |
| 179 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 87% | 5d ago | 92% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 180 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (60%) | 89% | 15d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 181 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 82% | 2d ago | 84% |  |
| 182 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | today | n/a |  |
| 183 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (81%) | 76% | 8d ago | n/a |  |
| 184 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 67% | today | 71% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 185 | [ ] | Sonic Generations (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 64% | today | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 186 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 86% | today | 86% |  |
| 187 | [ ] | Freedom Planet (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (71%) | 92% | today | 100% |  |
| 188 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 73% | 3d ago | 69% |  |
| 189 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 94% | today | 91% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 190 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (69%) | 81% | 2d ago | 80% |  |
| 191 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 66% | 5d ago | 75% |  |
| 192 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (46%) | 67% | 3d ago | 75% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 193 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 81% | 7d ago | n/a |  |
| 194 | [ ] | Black Mesa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (83%) | 64% | today | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 195 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 71% | 8d ago | 66% |  |
| 196 | [ ] | Ratatan (STEAM) | 11 | 20 | 55% (last 20) | Does not open (47%) | 84% | today | 89% |  |
| 197 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 66% | 1d ago | 70% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 198 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (67%) | 90% | 1d ago | 94% |  |
| 199 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 69% | today | 71% |  |
| 200 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 88% | 14d ago | 85% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 201 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 77% | 2d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 202 | [ ] | Romestead (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 65% | today | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 203 | [ ] | Prince of Persia: Warrior Within (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | 73% | today | n/a |  |
| 204 | [ ] | Sonic Superstars (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 74% | 1d ago | 73% |  |
| 205 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 83% | 2d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 206 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 92% | 11d ago | 91% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 207 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 60% | 19d ago | 80% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 208 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 70% | 7d ago | n/a |  |
| 209 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (46%) | 96% | 9d ago | 100% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 210 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 83% | 12d ago | 82% |  |
| 211 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 74% | 11d ago | 73% |  |
| 212 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 80% | 8d ago | n/a |  |
| 213 | [ ] | HITMAN World of Assassination (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 93% | today | 91% |  |
| 214 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 88% | 1d ago | 87% |  |
| 215 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 77% | 7d ago | n/a |  |
| 216 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 90% | today | 91% |  |
| 217 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 92% | 7d ago | 90% |  |
| 218 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 69% | 3d ago | 83% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 219 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 64% | 2d ago | 50% |  |
| 220 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 95% | 2d ago | 94% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 221 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 69% | 6d ago | n/a |  |
| 222 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 80% | 15d ago | n/a |  |
| 223 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 77% | 5d ago | n/a |  |
| 224 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 77% | 6d ago | 67% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 225 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 73% | 9d ago | n/a |  |
| 226 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 65% | 1d ago | 80% |  |
| 227 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 87% | 12d ago | 91% |  |
| 228 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 70% | 7d ago | 71% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 229 | [ ] | Lost Planet: Extreme Condition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 64% | 1d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 230 | [ ] | Assault Android Cactus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 76% | 2d ago | 82% |  |
| 231 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (82%) | 77% | 1d ago | 92% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 232 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 81% | 4d ago | 74% |  |
| 233 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 82% | 1d ago | 89% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 234 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 75% | 2d ago | n/a |  |
| 235 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 90% | 12d ago | n/a |  |
| 236 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 82% | today | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 237 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 67% | 1d ago | n/a |  |
| 238 | [ ] | Five Nights at Freddy's (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 71% | today | 73% |  |
| 239 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 65% | 2d ago | 65% |  |
| 240 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 88% | 5d ago | 84% |  |

## Recently recovered (177)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 761 | 2026-12-04 | 1011 | 79% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 269 | 2026-12-17 | 462 | 64% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 181 | 2026-12-10 | 261 | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 170 | 2026-12-04 | 395 | 80% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 66% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 132 | 2026-12-09 | 248 | 67% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | DREDGE (EPIC) | 132 | 2026-12-06 | 174 | 64% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Welcome to Elderfield (STEAM) | 126 | 2026-12-08 | 182 | 59% |  |
| 9 | [x] | Hogwarts Legacy (STEAM) | 114 | 2026-12-03 | 174 | 56% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 10 | [x] | Garry's Mod (STEAM) | 111 | 2026-12-14 | 175 | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | Euro Truck Simulator 2 (STEAM) | 92 | 2026-11-23 | 179 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 85 | 2026-11-29 | 172 | 81% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Catherine Classic (STEAM) | 83 | 2026-12-04 | 145 | 86% |  |
| 14 | [x] | OMORI (STEAM) | 76 | 2026-12-07 | 113 | 39% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 15 | [x] | Bully: Scholarship Edition (STEAM) | 73 | 2026-12-11 | 205 | 63% |  |
| 16 | [x] | Sonic Adventure™ 2  (STEAM) | 71 | 2026-12-18 | 122 | 30% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 17 | [x] | Pathogenic (STEAM) | 67 | 2026-12-07 | 194 | 76% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 18 | [x] | Horizon Chase Turbo (EPIC) | 67 | 2026-12-03 | 191 | 58% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 19 | [x] | Cry of Fear (STEAM) | 65 | 2026-12-16 | 103 | 66% |  |
| 20 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 63 | 2026-11-23 | 85 | 79% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 21 | [x] | BioShock Remastered (EPIC) | 61 | 2026-12-14 | 102 | 64% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 22 | [x] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 56 | 2026-12-21 | 94 | 60% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 23 | [x] | Last Epoch (STEAM) | 55 | 2026-12-18 | 85 | 70% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 24 | [x] | Transistor (STEAM) | 55 | 2026-12-03 | 66 | 52% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 25 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 119 | 82% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 26 | [x] | Peggle Deluxe (STEAM) | 54 | 2026-12-21 | 83 | 60% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 27 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 67 | 82% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 28 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 60 | 81% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 29 | [x] | Far Cry® 3 (STEAM) | 52 | 2026-12-19 | 70 | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 30 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 50 | 2026-12-08 | 79 | 80% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 31 | [x] | GRID (STEAM) | 50 | 2026-11-21 | 76 | 56% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 32 | [x] | FINAL FANTASY XIII (STEAM) | 49 | 2026-11-22 | 273 | 71% |  |
| 33 | [x] | POSTAL 2 (STEAM) | 48 | 2026-12-13 | 97 | 63% |  |
| 34 | [x] | Moonstone Island (STEAM) | 45 | 2026-12-21 | 76 | 36% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 35 | [x] | Until Then (STEAM) | 44 | 2026-12-10 | 72 | 81% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 36 | [x] | Sifu (EPIC) | 42 | 2026-12-11 | 92 | 62% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 37 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 79 | 66% |  |
| 38 | [x] | Hi-Fi RUSH (STEAM) | 39 | 2026-12-12 | 74 | 62% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 39 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 39 | 2026-12-03 | 70 | 95% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 40 | [x] | Necesse (STEAM) | 39 | 2026-11-22 | 49 | 71% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 41 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 173 | 95% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 42 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 37 | 2026-11-25 | 49 | 83% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 43 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 74 | 81% |  |
| 44 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 35 | 2026-11-29 | 56 | 70% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 45 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 55 | 62% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 46 | [x] | Watch_Dogs (STEAM) | 34 | 2026-12-13 | 60 | 63% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 47 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 72 | 84% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 48 | [x] | Black Mesa (STEAM) | 32 | 2026-12-20 | 45 | 64% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 49 | [x] | Control (EPIC) | 31 | 2026-12-20 | 105 | 52% |  |
| 50 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 77 | 76% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 51 | [x] | Watch_Dogs 2 (STEAM) | 31 | 2026-11-30 | 65 | 84% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 52 | [x] | Saints Row: The Third (STEAM) | 31 | 2026-12-16 | 31 | 71% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 53 | [x] | Rivals of Aether II (STEAM) | 30 | 2026-12-19 | 46 | 66% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 54 | [x] | Sonic Generations (STEAM) | 30 | 2026-12-19 | 41 | 64% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 55 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 115 | 61% |  |
| 56 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 48 | 61% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 57 | [x] | HELLDIVERS™ (STEAM) | 29 | 2026-12-16 | 43 | 64% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 58 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 76 | 74% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 59 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 54 | 88% |  |
| 60 | [x] | Trackmania (STEAM) | 28 | 2026-12-17 | 50 | 50% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 61 | [x] | Alex Kidd in Miracle World DX (EPIC) | 28 | 2026-12-06 | 39 | 91% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 62 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 34 | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 63 | [x] | Cat Quest (EPIC) | 27 | 2026-12-19 | 63 | 39% |  |
| 64 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 26 | 2026-12-21 | 41 | 60% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 65 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 68% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 66 | [x] | Mortal Kombat 11 (STEAM) | 26 | 2026-12-21 | 37 | 61% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 67 | [x] | One More Lawn (STEAM) | 26 | 2026-12-21 | 37 | 60% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 68 | [x] | Loftia (STEAM) | 24 | 2026-12-12 | 39 | 59% |  |
| 69 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 97 | 64% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 70 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 79% |  |
| 71 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 54 | 62% |  |
| 72 | [x] | Breathedge (STEAM) | 23 | 2026-11-23 | 43 | 89% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 73 | [x] | Deliver At All Costs (EPIC) | 23 | 2026-12-16 | 39 | 73% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 74 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 26 | 88% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 75 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 70% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 76 | [x] | METAL SLUG 3 (STEAM) | 22 | 2026-11-24 | 38 | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 77 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 33 | 69% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 78 | [x] | Changed (STEAM) | 22 | 2026-12-21 | 28 | 60% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 79 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 86% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 80 | [x] | Beat Saber (STEAM) | 22 | 2026-12-20 | 25 | 62% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 81 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 68 | 95% |  |
| 82 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 50 | 50% |  |
| 83 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 38 | 44% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 84 | [x] | Elite Dangerous (STEAM) | 21 | 2026-12-18 | 22 | 73% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 85 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 73% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 86 | [x] | Dying Light (EPIC) | 20 | 2026-12-06 | 37 | 64% |  |
| 87 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 37 | 90% |  |
| 88 | [x] | Plague Inc: Evolved (STEAM) | 20 | 2026-12-21 | 36 | 60% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 89 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 90 | [x] | Saints Row IV Re-Elected (EPIC) | 19 | 2026-12-08 | 54 | 88% |  |
| 91 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 31 | 67% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 92 | [x] | Opus Magnum (STEAM) | 19 | 2026-12-05 | 28 | 91% |  |
| 93 | [x] | Big Walk (STEAM) | 19 | 2026-11-29 | 27 | 80% |  |
| 94 | [x] | STAR WARS™ Republic Commando (STEAM) | 19 | 2026-12-16 | 20 | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 95 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 75% |  |
| 96 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-05 | 30 | 64% |  |
| 97 | [x] | CrossCode (GOG) | 18 | 2026-12-16 | 29 | 100% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 98 | [x] | Mafia: Definitive Edition (STEAM) | 18 | 2026-12-21 | 28 | 62% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 99 | [x] | Metro: Last Light Complete Edition (STEAM) | 18 | 2026-12-16 | 27 | 67% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 100 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 53% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 101 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-21 | 21 | 64% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 102 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 67% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 103 | [x] | Assassin's Creed Odyssey (STEAM) | 17 | 2026-12-13 | 37 | 32% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 104 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 17 | 2026-12-11 | 29 | 58% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 105 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 106 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 67% |  |
| 107 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 24 | 90% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 108 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 50 | 67% |  |
| 109 | [x] | Sol Cesto (STEAM) | 16 | 2026-12-08 | 31 | 53% |  |
| 110 | [x] | Faster Than Light (EPIC) | 16 | 2026-12-17 | 29 | n/a |  |
| 111 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 74% |  |
| 112 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 26 | 65% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 113 | [x] | Look Outside (GOG) | 16 | 2026-12-21 | 24 | 70% |  |
| 114 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 80% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 115 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 116 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 87% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 117 | [x] | DEAD OR ALIVE 6 (STEAM) | 15 | 2026-12-20 | 33 | 73% |  |
| 118 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 32 | 53% |  |
| 119 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 31 | 62% |  |
| 120 | [x] | Metro 2033 (STEAM) | 15 | 2026-11-29 | 30 | 67% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 121 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 26 | 85% |  |
| 122 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 70% |  |
| 123 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-14 | 24 | 69% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 124 | [x] | PAYDAY 2 (STEAM) | 15 | 2026-12-19 | 23 | 69% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 125 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 126 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 127 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 22 | 94% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 128 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 129 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 43 | 73% |  |
| 130 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 36 | 43% |  |
| 131 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 26 | 80% |  |
| 132 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 133 | [x] | Darksiders (STEAM) | 14 | 2026-12-16 | 23 | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 134 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 135 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 77% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 136 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 137 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 138 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 139 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 140 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 35 | 85% |  |
| 141 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 35 | 75% |  |
| 142 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 94% |  |
| 143 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 67% |  |
| 144 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 90% |  |
| 145 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 146 | [x] | Lost Planet: Extreme Condition (STEAM) | 13 | 2026-12-20 | 22 | 64% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 147 | [x] | Sid Meier's Civilization III: Complete (STEAM) | 13 | 2026-12-20 | 22 | 69% |  |
| 148 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 21 | 74% |  |
| 149 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 92% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 150 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 151 | [x] | Fishing Planet (STEAM) | 13 | 2026-12-21 | 20 | 60% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 152 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 153 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 27 | 73% |  |
| 154 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 21 | 77% |  |
| 155 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 156 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 157 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 158 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 26 | 92% |  |
| 159 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 25 | 69% |  |
| 160 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 50% |  |
| 161 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 162 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 77% |  |
| 163 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 164 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 60% |  |
| 165 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 33 | n/a |  |
| 166 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 167 | [x] | Football Manager 2024 (EPIC) | 10 | 2026-12-10 | 23 | 48% |  |
| 168 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | n/a |  |
| 169 | [x] | Outbound (STEAM) | 10 | 2026-12-21 | 21 | n/a |  |
| 170 | [x] | Hitman: Absolution (GOG) | 9 | 2026-12-14 | 21 | 87% |  |
| 171 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 172 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 173 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 21 | n/a |  |
| 174 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 175 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 21 | 83% |  |
| 176 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
| 177 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 21 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
