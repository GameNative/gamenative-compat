# GameNative compatibility worklist

Generated: `2026-12-20T04:15:11.732Z` · Ratings since: `2026-09-21T04:15:11.732Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 88 |
| Probably does not work | 106 |
| Fix shipped, waiting for ratings | 10 |
| First launch fails | 227 |
| Mixed | 409 |
| Works | 976 |
| Total | 1816 |

## Does not work (88)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 391 | 507 | 77% (since fix) | Does not open (89%) | 58% | today | 57% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 65 | 86 | 76% (14d) | Does not open (57%) | 47% | 1d ago | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 3 | [ ] | RimWorld (STEAM) | 44 | 44 | 100% (14d) | Does not open (68%) | 34% | today | 21% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | Silver Palace (EPIC) | 42 | 43 | 98% (14d) | Does not open (98%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 5 | [ ] | Path of Exile 2 (STEAM) | 37 | 45 | 82% (14d) | Does not open (75%) | 54% | today | 55% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 6 | [ ] | ELDEN RING (STEAM) | 44 | 47 | 94% (since fix) | Does not open (87%) | 51% | 5d ago | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 7 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (80%) | 52% | 4d ago | 52% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 24 | 30 | 80% (14d) | Does not open (86%) | 52% | today | 56% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [x] 2026-10-18 | Project Zomboid (STEAM) | 104 | 124 | 84% (since fix) | Does not open (71%) | 32% | today | 34% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 10 | [ ] | The Witcher: Enhanced Edition (GOG) | 22 | 22 | 100% (14d) | Does not open (74%) | 11% | 1d ago | 17% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 11 | [ ] | VRChat (STEAM) | 22 | 26 | 85% (since fix) | Does not open (84%) | 29% | today | 30% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 12 | [ ] | Order of the Sinking Star (STEAM) | 17 | 20 | 85% (last 20) | Does not open (71%) | 55% | 1d ago | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 13 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 15 | 21 | 71% (14d) | Does not open (74%) | 58% | today | 42% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 14 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 19 | 26 | 73% (since fix) | Controller issues (54%) | 53% | today | 57% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 15 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 11 | 15 | 73% (since fix) | Does not open (75%) | 55% | 2d ago | 52% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 16 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 38% | 1d ago | 43% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 17 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 46% | 4d ago | 62% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 18 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | 34% | today | 31% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 19 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 41% | today | 34% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 20 | [ ] | Hogwarts Legacy (EPIC) | 16 | 20 | 80% (last 20) | Does not open (85%) | 40% | 2d ago | 19% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 21 | [ ] | Castlevania Anniversary Collection (EPIC) | 14 | 20 | 70% (last 20) | Does not open (73%) | 56% | today | 31% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 22 | [ ] | Saints Row 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 43% | 3d ago | 45% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 23 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 55% | today | 58% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 24 | [ ] | Borderlands 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (74%) | 59% | today | 64% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 25 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 39% | 2d ago | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 26 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 6% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 27 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (69%) | 50% | 1d ago | 53% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 28 | [ ] | Rayman Legends (STEAM) | 9 | 10 | 90% (since fix) | Does not open (95%) | 26% | today | 33% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 29 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 41% | 1d ago | 35% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 30 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 5% | today | 8% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 31 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 27% | 7d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 32 | [ ] | Mafia II (Classic) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (76%) | 27% | 4d ago | 24% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 33 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 24% | 14d ago | 25% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 34 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 28% | 2d ago | 18% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 35 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 21% | 13d ago | 15% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 36 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 57% | 1d ago | 58% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 37 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 53% | 1d ago | 60% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 38 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 58% | today | 36% (drop) | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 39 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 26% | today | 18% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 40 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 58% | today | 42% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 41 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 55% | 6d ago | 82% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 42 | [ ] | Super Meat Boy Forever (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 48% | 1d ago | 29% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 43 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 12% | 10d ago | 18% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 44 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 10% | 3d ago | 12% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 45 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 27% | 1d ago | 31% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 46 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (83%) | 0% | 16d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 47 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 40% | today | 31% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 48 | [ ] | [REDACTED] (EPIC) | 15 | 20 | 75% (last 20) | Does not open (64%) | 48% | 2d ago | 26% (drop) | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 49 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 11% | 9d ago | 10% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 50 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 0% | 6d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 51 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 0% | 36d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 52 | [ ] | Blood West (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 53% | today | 41% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 53 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 50% | 2d ago | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 54 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 8% | 1d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 55 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 21% | 4d ago | 23% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 56 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (59%) | 0% | 53d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 57 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 7% | 4d ago | 8% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 58 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 42% | 10d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 59 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 2d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 60 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 15% | 2d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 61 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 16% | 20d ago | 20% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 62 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 31% | 4d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 63 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 43% | today | 33% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 64 | [ ] | Metro Last Light Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 26% | today | 31% |  |
| 65 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | 11% | today | n/a | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 66 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (95%) | 15% | 32d ago | 13% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 67 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (57%) | 12% | 7d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 68 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | No graphics (56%) | 8% | 1d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 69 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 8% | 3d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 70 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 59% | 10d ago | 58% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 71 | [ ] | Mafia: Definitive Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 54% | today | 57% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 72 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (89%) | 17% | 12d ago | 15% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 73 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (92%) | 21% | 10d ago | 9% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 74 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (69%) | 12% | 9d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 75 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 0% | 35d ago | 0% | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 76 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 43% | 7d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 77 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 57% | 22d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 78 | [ ] | DNF Duel (EPIC) | 16 | 20 | 80% (last 20) | Does not open (71%) | 35% | today | 20% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 79 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 1d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 80 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (89%) | 10% | today | 0% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 81 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | 12% | 4d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 82 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 9% | 23d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 83 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 36% | 6d ago | 43% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 84 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | 55% | 8d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 85 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 25% | 13d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 86 | [ ] | Resident Evil (GOG) | 16 | 20 | 80% (last 20) | Does not open (78%) | 25% | 1d ago | 15% | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 87 | [ ] | Maneater (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 48% | today | 20% (drop) | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 88 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 58% | today | 53% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (106)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 23 | 100% (14d) | Does not open (100%) | n/a | 11d ago | n/a |  |
| 2 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 29 | 66% (14d) | Does not open (79%) | 48% | 1d ago | 49% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 3 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 16 | 25 | 64% (14d) | Does not open (86%) | 59% | today | 47% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 4 | [ ] | The Sims™ 4 (STEAM) | 48 | 70 | 69% (since fix) | Does not open (88%) | 54% | 3d ago | 63% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 5 | [ ] | BeamNG.drive (STEAM) | 15 | 26 | 58% (14d) | Does not open (78%) | 57% | today | 54% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 6 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 21d ago | n/a |  |
| 7 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (14d) | Does not open (100%) | 13% | today | 18% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 8 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 3d ago | n/a |  |
| 9 | [ ] | Bloons TD 6 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 43% | today | 38% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 10 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 59 | 51% (since fix) | Does not open (69%) | 57% | today | 72% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 11 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 52% | 2d ago | 58% |  |
| 12 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 48% | 1d ago | 46% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 13 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 45% | 4d ago | 39% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 14 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 50% | 8d ago | 41% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 40 | 60% (since fix) | Does not open (72%) | 50% | today | 71% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 16 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 13d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 17 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 49% | 1d ago | 46% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 18 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 57% | today | 51% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 19 | [ ] | Moonstone Island (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (57%) | 48% | 1d ago | 47% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 20 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (68%) | 55% | 1d ago | 32% (drop) |  |
| 21 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (57%) | 58% | 1d ago | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 22 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 47d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 23 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 42% | today | 42% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 24 | [ ] | L.A. Noire (STEAM) | 13 | 22 | 59% (since fix) | Does not open (96%) | 43% | today | 44% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 25 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 26 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | 1d ago | n/a |  |
| 27 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 1d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 28 | [ ] | Peggle Deluxe (STEAM) | 12 | 21 | 57% (since fix) | Does not open (86%) | 58% | today | 60% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 29 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 59% | 7d ago | 24% (drop) |  |
| 30 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (74%) | 59% | 6d ago | 42% |  |
| 31 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 29d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 32 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | n/a | 31d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 33 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (69%) | 43% | 1d ago | 42% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 34 | [ ] | Max Payne 3 (STEAM) | 12 | 19 | 63% (since fix) | Does not open (87%) | 50% | 4d ago | 39% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 35 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 36d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 36 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 2d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 37 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 27d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 38 | [ ] | Sol Cesto (EPIC) | 18 | 20 | 90% (last 20) | Does not open (64%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 39 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 19d ago | n/a |  |
| 40 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 42% | today | 39% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 41 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 50% | 4d ago | 43% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 42 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 54d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 43 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | n/a | today | n/a | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 44 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 5d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 45 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 23d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 46 | [ ] | PAYDAY: The Heist (STEAM) | 15 | 20 | 75% (last 20) | Does not open (81%) | n/a | today | n/a |  |
| 47 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (72%) | n/a | today | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 48 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 3d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 49 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (100%) | n/a | 1d ago | n/a |  |
| 50 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (94%) | n/a | 51d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 51 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 7d ago | n/a |  |
| 52 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 16d ago | n/a |  |
| 53 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (60%) | 52% | 3d ago | 56% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 54 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | today | n/a |  |
| 55 | [ ] | LEGO® Worlds (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 36% | today | n/a |  |
| 56 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 21d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 57 | [ ] | Counter-Strike:Global Offensive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 49% | today | 40% |  |
| 58 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 24d ago | n/a |  |
| 59 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 11d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 60 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 5d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 61 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 5d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 62 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 16d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 63 | [ ] | Happy Wheels (STEAM) | 13 | 20 | 65% (last 20) | No graphics (51%) | 59% | 2d ago | 45% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 64 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 39d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 65 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 15% | 14d ago | 20% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 66 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 21d ago | n/a |  |
| 67 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 18d ago | n/a |  |
| 68 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 15 | 20 | 75% (last 20) | Does not open (74%) | n/a | today | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 69 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 13d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 70 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 51% | 3d ago | 44% |  |
| 71 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 27% | 2d ago | 18% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 72 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Does not open (30%) | n/a | 2d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 73 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 58% | 8d ago | 47% |  |
| 74 | [ ] | Counter-Strike: Condition Zero (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 53% | 3d ago | 47% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 75 | [ ] | Overwatch® (STEAM) | 10 | 15 | 67% (since fix) | Does not open (68%) | 57% | 2d ago | 56% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 76 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 22d ago | n/a |  |
| 77 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 12d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 78 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 13d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 79 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | n/a | 1d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 80 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 41% | 1d ago | 50% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 81 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 15d ago | n/a |  |
| 82 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 53% | today | 70% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 83 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | n/a | today | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 84 | [ ] | Plague Inc: Evolved (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 56% | today | 59% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 85 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | n/a | today | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 86 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 55% | 18d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 87 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 88 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 10d ago | n/a |  |
| 89 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 13 | 20 | 65% (last 20) | No graphics (71%) | n/a | 1d ago | n/a |  |
| 90 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (50%) | n/a | 13d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 91 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 92 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 14d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 93 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 94 | [ ] | Eastern Exorcist (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | 1d ago | n/a |  |
| 95 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 55% | 3d ago | 56% |  |
| 96 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 53% | today | 54% |  |
| 97 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 11d ago | n/a |  |
| 98 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 58% | 2d ago | 54% |  |
| 99 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 54% | 13d ago | n/a |  |
| 100 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 1d ago | n/a |  |
| 101 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 18d ago | n/a |  |
| 102 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 15d ago | n/a |  |
| 103 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | 55% | 8d ago | n/a |  |
| 104 | [ ] | Outbound (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (56%) | n/a | 1d ago | n/a |  |
| 105 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 55% | 30d ago | n/a |  |
| 106 | [ ] | Shadow of the Tomb Raider: Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (67%) | 54% | 4d ago | 41% |  |

## Fix shipped, waiting for ratings (10)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | today | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 6 | 5 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 15d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 6d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | 3d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 33d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 8 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 18d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 9 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | 3d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 10 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 10d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (227)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 58 | 87 | 67% (14d) | Does not open (72%) | 87% | today | 86% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 174 | 234 | 74% (since fix) | Does not open (86%) | 86% | today | 85% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 70 | 119 | 59% (since fix) | Does not open (44%) | 77% | today | 68% |  |
| 4 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 49 | 72 | 68% (14d) | Does not open (60%) | 94% | today | 93% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 43 | 62 | 69% (14d) | Does not open (58%) | 84% | today | 79% |  |
| 6 | [ ] | Terraria (STEAM) | 40 | 69 | 58% (14d) | Does not open (51%) | 63% | today | 68% |  |
| 7 | [ ] | Baldur's Gate 3 (STEAM) | 39 | 60 | 65% (14d) | Does not open (71%) | 81% | today | 81% |  |
| 8 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 38 | 56 | 68% (14d) | Does not open (51%) | 73% | today | 76% |  |
| 9 | [ ] | Batman: Arkham City GOTY (STEAM) | 36 | 61 | 59% (14d) | Does not open (71%) | 69% | today | 59% |  |
| 10 | [ ] | Valheim (STEAM) | 109 | 186 | 59% (since fix) | Does not open (51%) | 78% | today | 79% |  |
| 11 | [ ] | Resident Evil 2 (STEAM) | 32 | 57 | 56% (14d) | Does not open (56%) | 81% | today | 78% |  |
| 12 | [ ] | Call of Duty: Black Ops III (STEAM) | 31 | 47 | 66% (14d) | Does not open (81%) | 73% | today | 68% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 26 | 30 | 87% (14d) | Does not open (52%) | 90% | today | 92% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 21 | 100% (14d) | Does not open (90%) | 81% | today | 78% |  |
| 15 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (14d) | Does not open (66%) | 82% | 1d ago | 81% |  |
| 16 | [ ] | Counter-Strike 2 (STEAM) | 79 | 128 | 62% (since fix) | Does not open (68%) | 67% | today | 69% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 17 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (78%) | 95% | 1d ago | 91% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 18 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 17 | 30 | 57% (14d) | Does not open (47%) | 79% | today | 72% |  |
| 19 | [ ] | Lethal Company (STEAM) | 17 | 25 | 68% (14d) | Does not open (58%) | 80% | today | 76% |  |
| 20 | [ ] | War Thunder (STEAM) | 17 | 21 | 81% (14d) | Does not open (93%) | 62% | 2d ago | 63% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 21 | [ ] | Red Dead Redemption 2 (STEAM) | 53 | 106 | 50% (since fix) | Does not open (93%) | 83% | today | 80% |  |
| 22 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 16 | 30 | 53% (14d) | Does not open (81%) | 73% | today | 58% |  |
| 23 | [ ] | The Forest (STEAM) | 16 | 21 | 76% (14d) | Does not open (61%) | 86% | today | 86% |  |
| 24 | [ ] | ROB RUN (STEAM) | 16 | 27 | 59% (14d) | Does not open (77%) | 76% | 1d ago | 73% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 25 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 16 | 24 | 67% (14d) | Does not open (73%) | 68% | today | 70% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 26 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 16 | 24 | 67% (14d) | Does not open (67%) | 80% | today | 88% |  |
| 27 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 80% | today | 77% |  |
| 28 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (87%) | 86% | 1d ago | 84% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 29 | [ ] | Devil May Cry 5 (STEAM) | 13 | 24 | 54% (14d) | Does not open (88%) | 67% | today | 65% |  |
| 30 | [ ] | MONOMOON (STEAM) | 13 | 26 | 50% (14d) | Graphics glitches (57%) | 91% | today | 92% |  |
| 31 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (55%) | 94% | 2d ago | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 32 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 12 | 23 | 52% (14d) | Does not open (45%) | 92% | today | 94% |  |
| 33 | [ ] | Garry's Mod (STEAM) | 38 | 63 | 60% (since fix) | Does not open (81%) | 66% | today | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 34 | [ ] | Hello Kitty Island Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 62% | 1d ago | 57% |  |
| 35 | [ ] | Catherine Classic (STEAM) | 16 | 20 | 80% (last 20) | No graphics (38%) | 86% | today | 88% |  |
| 36 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 75% | 2d ago | 69% |  |
| 37 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 76% | today | 75% |  |
| 38 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (87%) | 82% | 2d ago | 56% (drop) |  |
| 39 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 86% | 1d ago | 84% |  |
| 40 | [ ] | 7 Days to Die (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 85% | 3d ago | 86% |  |
| 41 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 31 | 61 | 51% (since fix) | Does not open (67%) | 88% | today | 90% |  |
| 42 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 74% | 2d ago | 80% |  |
| 43 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (61%) | 71% | today | 69% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 44 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 75% | today | 71% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 45 | [ ] | Control Ultimate Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 81% | today | 77% |  |
| 46 | [ ] | How to Fish (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 81% | 1d ago | 80% |  |
| 47 | [ ] | Bread and Fred (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 62% | 1d ago | 39% (drop) |  |
| 48 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (72%) | 64% | 1d ago | 71% |  |
| 49 | [ ] | Ultra Street Fighter IV (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 87% | today | 87% |  |
| 50 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 94% | today | 98% |  |
| 51 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 97% | 5d ago | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 52 | [ ] | Quake (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 77% | today | 76% |  |
| 53 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (61%) | 83% | today | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 54 | [ ] | Door Kickers: Action Squad (STEAM) | 11 | 20 | 55% (last 20) | No graphics (50%) | 97% | today | 94% |  |
| 55 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 85% | 10d ago | 75% |  |
| 56 | [ ] | DiRT Rally (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 93% | today | 94% |  |
| 57 | [ ] | SurrounDead (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (73%) | 84% | today | 93% |  |
| 58 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 6d ago | n/a |  |
| 59 | [ ] | Last Epoch (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 66% | today | 63% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 60 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 85% | 5d ago | 87% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 61 | [ ] | Resident Evil 4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 78% | 1d ago | 79% |  |
| 62 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (47%) | 64% | 5d ago | 66% |  |
| 63 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (85%) | 82% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 64 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (40%) | 71% | 2d ago | 65% |  |
| 65 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 79% | 4d ago | 88% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 66 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 87% | today | 84% |  |
| 67 | [ ] | Crypt of the NecroDancer (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 86% | 2d ago | 80% |  |
| 68 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | 93% | 3d ago | 93% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 69 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (46%) | 65% | 2d ago | 50% |  |
| 70 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 67% | 11d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 71 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 62% | 5d ago | 76% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 72 | [ ] | Rune Factory 3 Special (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 95% | 1d ago | 90% |  |
| 73 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 64% | 5d ago | 40% (drop) | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 74 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 83% | 6d ago | 67% |  |
| 75 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 17 | 31 | 55% (since fix) | Controller issues (75%) | 89% | 1d ago | 100% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 76 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | 74% | today | 63% |  |
| 77 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (66%) | 76% | today | 80% |  |
| 78 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 87% | 1d ago | 83% |  |
| 79 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 90% | 4d ago | 95% |  |
| 80 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (92%) | 87% | today | 75% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 81 | [ ] | BATTLETECH (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | 71% | today | 64% |  |
| 82 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 88% | 1d ago | n/a |  |
| 83 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 78% | today | 74% |  |
| 84 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 75% | 17d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 85 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 85% | 2d ago | n/a |  |
| 86 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 62% | today | 62% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 87 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (78%) | 88% | 8d ago | 85% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 88 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 82% | 1d ago | 76% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 89 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 83% | 1d ago | 86% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 90 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 82% | 1d ago | 83% |  |
| 91 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | 74% | 1d ago | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 92 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 80% | 1d ago | 79% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 93 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (63%) | 80% | today | 65% |  |
| 94 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (89%) | 78% | 1d ago | 71% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 95 | [ ] | Delver (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 90% | 3d ago | n/a |  |
| 96 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (64%) | 95% | 3d ago | 96% |  |
| 97 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (58%) | 77% | 7d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 98 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 70% | 4d ago | n/a |  |
| 99 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (46%) | 81% | 1d ago | 67% |  |
| 100 | [ ] | Palia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 75% | today | 75% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 101 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 88% | 1d ago | 96% |  |
| 102 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 86% | today | 88% |  |
| 103 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 92% | 2d ago | 94% |  |
| 104 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 61% | 2d ago | 71% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 105 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 69% | 26d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 106 | [ ] | MapleStory (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 75% | 2d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 107 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 91% | 1d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 108 | [ ] | SnowRunner (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 85% | today | 88% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 109 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 71% | 12d ago | 69% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 110 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 82% | 1d ago | 86% |  |
| 111 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 70% | 1d ago | 59% |  |
| 112 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 82% | 6d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 113 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 20 | 70% (last 20) | Does not open (50%) | 84% | today | 78% |  |
| 114 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 72% | 2d ago | 84% |  |
| 115 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | today | n/a |  |
| 116 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (61%) | 78% | 3d ago | 83% |  |
| 117 | [ ] | Darksiders Warmastered Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 95% | 4d ago | 96% |  |
| 118 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 64% | 8d ago | 67% |  |
| 119 | [ ] | Gambonanza (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 95% | today | 100% |  |
| 120 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 83% | 4d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 121 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (64%) | 86% | 3d ago | 86% |  |
| 122 | [ ] | Return to Monkey Island (STEAM) | 14 | 20 | 70% (last 20) | No graphics (65%) | 71% | today | n/a |  |
| 123 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 62% | 9d ago | 52% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 124 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 86% | 7d ago | 86% |  |
| 125 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 91% | 4d ago | 88% |  |
| 126 | [ ] | HuniePop (STEAM) | 11 | 20 | 55% (last 20) | Does not open (76%) | 87% | today | 88% |  |
| 127 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 65% | 4d ago | 56% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 128 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (87%) | 67% | 18d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 129 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 71% | today | 60% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 130 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 91% | 11d ago | 88% |  |
| 131 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (88%) | 92% | 4d ago | 93% |  |
| 132 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 79% | 2d ago | 77% |  |
| 133 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 90% | 10d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 134 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (33%) | 89% | 2d ago | 92% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 135 | [ ] | DAEMON X MACHINA (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 61% | today | 53% |  |
| 136 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 68% | 6d ago | 87% |  |
| 137 | [ ] | Cat Quest II (EPIC) | 12 | 20 | 60% (last 20) | Does not open (38%) | 64% | today | 50% |  |
| 138 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 70% | 4d ago | 67% |  |
| 139 | [ ] | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 95% | today | 94% |  |
| 140 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 91% | 7d ago | 92% |  |
| 141 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 67% | 5d ago | 88% |  |
| 142 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 69% | 4d ago | 75% |  |
| 143 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 67% | 7d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 144 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 69% | 15d ago | 59% |  |
| 145 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 91% | 1d ago | 94% |  |
| 146 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (73%) | 94% | 1d ago | 93% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 147 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 95% | 1d ago | 93% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 148 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 61% | 29d ago | 58% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 149 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 74% | 7d ago | n/a |  |
| 150 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 78% | 6d ago | 75% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 151 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 97% | today | 95% |  |
| 152 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (82%) | 91% | 1d ago | 79% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 153 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 73% | 7d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 154 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 76% | 1d ago | 75% |  |
| 155 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 89% | today | 87% |  |
| 156 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 83% | 1d ago | 84% |  |
| 157 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 16 | 20 | 80% (last 20) | Does not open (71%) | 71% | today | 91% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 158 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 87% | 4d ago | 92% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 159 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 82% | today | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 160 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 91% | 8d ago | n/a |  |
| 161 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 94% | 2d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 162 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 73% | 6d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 163 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 69% | today | n/a |  |
| 164 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (44%) | 64% | today | n/a |  |
| 165 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 81% | today | 79% |  |
| 166 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (51%) | 83% | 7d ago | 80% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 167 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 71% | 2d ago | 65% |  |
| 168 | [ ] | Trailmakers (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (46%) | 94% | 5d ago | 94% |  |
| 169 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 82% | today | 88% |  |
| 170 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (62%) | 89% | 14d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 171 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 80% | 1d ago | 84% |  |
| 172 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 60% | 1d ago | 89% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 173 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 26d ago | n/a |  |
| 174 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 76% | 7d ago | n/a |  |
| 175 | [ ] | Ratatan (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 84% | 1d ago | 89% |  |
| 176 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (62%) | 67% | 1d ago | 71% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 177 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (43%) | 65% | 2d ago | 75% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 178 | [ ] | Sonic Generations (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 60% | 1d ago | 57% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 179 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 74% | 7d ago | 68% |  |
| 180 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 11 | 20 | 55% (last 20) | No graphics (62%) | 79% | today | 68% |  |
| 181 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 76% | 4d ago | 77% |  |
| 182 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (69%) | 76% | 1d ago | n/a |  |
| 183 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 67% | 4d ago | 80% |  |
| 184 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 67% | 13d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 185 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 85% | 6d ago | n/a |  |
| 186 | [ ] | Injustice™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 62% | 1d ago | 53% |  |
| 187 | [ ] | Rivals of Aether II (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 63% | today | 71% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 188 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 91% | today | 94% |  |
| 189 | [ ] | GRID Autosport (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 100% | today | 100% |  |
| 190 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 63% | 5d ago | 71% |  |
| 191 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 88% | 13d ago | 84% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 192 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 64% | 1d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 193 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 91% | 10d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 194 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 61% | 9d ago | 67% |  |
| 195 | [ ] | Sonic Superstars (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 75% | today | 73% |  |
| 196 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 88% | 1d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 197 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (46%) | 96% | 8d ago | 100% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 198 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 82% | 11d ago | 80% |  |
| 199 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 74% | 10d ago | n/a |  |
| 200 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 90% | today | 92% |  |
| 201 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 77% | 6d ago | n/a |  |
| 202 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 90% | 1d ago | 90% |  |
| 203 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 92% | 6d ago | 89% |  |
| 204 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 71% | 2d ago | 83% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 205 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 65% | 1d ago | 50% |  |
| 206 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 95% | 1d ago | 94% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 207 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 69% | 4d ago | n/a |  |
| 208 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 67% | 5d ago | n/a |  |
| 209 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 80% | 14d ago | n/a |  |
| 210 | [ ] | Assault Android Cactus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 78% | 1d ago | 82% |  |
| 211 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 78% | 5d ago | 62% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 212 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 90% | today | n/a |  |
| 213 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 73% | 8d ago | n/a |  |
| 214 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 65% | today | 80% |  |
| 215 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 86% | 11d ago | 90% |  |
| 216 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 68% | 6d ago | 69% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 217 | [ ] | Lost Planet: Extreme Condition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 64% | today | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 218 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (58%) | 80% | 3d ago | n/a |  |
| 219 | [ ] | Moonlight Peaks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 85% | today | 88% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 220 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (82%) | 76% | today | 92% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 221 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 78% | 3d ago | 72% |  |
| 222 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 77% | 1d ago | n/a |  |
| 223 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 64% | today | n/a |  |
| 224 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 93% | 3d ago | 90% |  |
| 225 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 92% | 11d ago | n/a |  |
| 226 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 67% | 1d ago | 65% |  |
| 227 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 92% | 4d ago | 88% |  |

## Recently recovered (171)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 769 | 2026-12-04 | 1025 | 78% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 269 | 2026-12-17 | 465 | 63% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 178 | 2026-12-10 | 258 | 67% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 172 | 2026-12-04 | 393 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Minecraft Dungeons II (STEAM) | 135 | 2026-12-20 | 156 | 61% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 6 | [x] | DREDGE (EPIC) | 133 | 2026-12-06 | 175 | 69% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] | Metro 2033 Redux (STEAM) | 132 | 2026-12-09 | 249 | 66% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [x] | Welcome to Elderfield (STEAM) | 131 | 2026-12-08 | 186 | 55% |  |
| 9 | [x] | Garry's Mod (STEAM) | 114 | 2026-12-14 | 177 | 66% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 10 | [x] | Hogwarts Legacy (STEAM) | 114 | 2026-12-03 | 174 | 55% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 11 | [x] | Euro Truck Simulator 2 (STEAM) | 93 | 2026-11-23 | 180 | 64% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 84 | 2026-11-29 | 168 | 80% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Catherine Classic (STEAM) | 83 | 2026-12-04 | 146 | 86% |  |
| 14 | [x] | OMORI (STEAM) | 76 | 2026-12-07 | 113 | 37% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 15 | [x] | Horizon Chase Turbo (EPIC) | 73 | 2026-12-03 | 197 | 60% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 16 | [x] | Bully: Scholarship Edition (STEAM) | 71 | 2026-12-11 | 202 | 60% |  |
| 17 | [x] | Sonic Adventure™ 2  (STEAM) | 71 | 2026-12-18 | 124 | 30% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 18 | [x] | Pathogenic (STEAM) | 67 | 2026-12-07 | 191 | 73% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | Counter-Strike (STEAM) | 66 | 2026-12-13 | 143 | 49% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 20 | [x] | Cry of Fear (STEAM) | 65 | 2026-12-16 | 105 | 64% |  |
| 21 | [x] | BioShock Remastered (EPIC) | 64 | 2026-12-14 | 105 | 67% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 22 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 64 | 2026-11-23 | 86 | 78% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 23 | [x] | Last Epoch (STEAM) | 55 | 2026-12-18 | 83 | 66% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 24 | [x] | Far Cry® 3 (STEAM) | 55 | 2026-12-19 | 72 | 63% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 25 | [x] | Transistor (STEAM) | 55 | 2026-12-03 | 65 | 50% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 26 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 67 | 82% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 27 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 60 | 75% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 28 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 53 | 2026-12-06 | 117 | 83% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 29 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 51 | 2026-12-08 | 80 | 79% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 30 | [x] | FINAL FANTASY XIII (STEAM) | 50 | 2026-11-22 | 317 | 71% |  |
| 31 | [x] | Fallout: New Vegas PCR (STEAM) | 50 | 2026-11-20 | 81 | 76% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 32 | [x] | GRID (STEAM) | 50 | 2026-11-21 | 77 | 56% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 33 | [x] | POSTAL 2 (STEAM) | 49 | 2026-12-13 | 98 | 62% |  |
| 34 | [x] | Until Then (STEAM) | 45 | 2026-12-10 | 74 | 79% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 35 | [x] | Sifu (EPIC) | 42 | 2026-12-11 | 93 | 65% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 36 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 79 | 63% |  |
| 37 | [x] | Watch_Dogs 2 (STEAM) | 41 | 2026-11-30 | 72 | 88% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 38 | [x] | Absolute Drift (EPIC) | 39 | 2026-12-05 | 174 | 94% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Hi-Fi RUSH (STEAM) | 39 | 2026-12-12 | 74 | 62% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 40 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 39 | 2026-12-03 | 72 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 41 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 39 | 2026-11-25 | 52 | 83% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 42 | [x] | Necesse (STEAM) | 38 | 2026-11-22 | 48 | 71% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 43 | [x] | Watch_Dogs (STEAM) | 36 | 2026-12-13 | 62 | 62% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 44 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 74 | 78% |  |
| 45 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 35 | 2026-11-29 | 56 | 66% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 46 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 55 | 61% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 47 | [x] | Saints Row: The Third (STEAM) | 34 | 2026-12-16 | 34 | 69% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 48 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 73 | 85% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 49 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 58 | 67% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 50 | [x] | Black Mesa (STEAM) | 32 | 2026-12-20 | 44 | 60% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 51 | [x] | Control (EPIC) | 31 | 2026-12-20 | 105 | 54% |  |
| 52 | [x] | Rivals of Aether II (STEAM) | 31 | 2026-12-19 | 47 | 63% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 53 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 30 | 2026-12-12 | 116 | 57% |  |
| 54 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 74 | 77% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 55 | [x] | Alex Kidd in Miracle World DX (EPIC) | 30 | 2026-12-06 | 41 | 91% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 56 | [x] | Sonic Generations (STEAM) | 30 | 2026-12-19 | 40 | 60% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 57 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 48 | 65% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 58 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 75 | 71% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 59 | [x] | Cat Quest (EPIC) | 28 | 2026-12-19 | 64 | 39% |  |
| 60 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 54 | 88% |  |
| 61 | [x] | Trackmania (STEAM) | 28 | 2026-12-17 | 50 | 52% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 62 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 34 | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 63 | [x] | HELLDIVERS™ (STEAM) | 27 | 2026-12-16 | 40 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 64 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-20 | 40 | 62% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 65 | [x] | Loftia (STEAM) | 24 | 2026-12-12 | 39 | 59% |  |
| 66 | [x] | Dead Island 2 (EPIC) | 24 | 2026-12-16 | 38 | 64% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 67 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 96 | 62% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 68 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 83% |  |
| 69 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 54 | 64% |  |
| 70 | [x] | Breathedge (STEAM) | 23 | 2026-11-23 | 43 | 90% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 71 | [x] | Deliver At All Costs (EPIC) | 23 | 2026-12-16 | 39 | 67% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 72 | [x] | Flotsam (EPIC) | 22 | 2026-11-20 | 48 | 58% |  |
| 73 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 73% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 74 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 38 | 46% |  |
| 75 | [x] | METAL SLUG 3 (STEAM) | 22 | 2026-11-24 | 37 | 70% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 76 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 33 | 71% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 77 | [x] | A Plague Tale: Innocence (STEAM) | 22 | 2026-12-05 | 25 | 82% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 78 | [x] | Darksiders Warmastered Edition (STEAM) | 21 | 2026-12-07 | 69 | 95% |  |
| 79 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 52 | 48% |  |
| 80 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 42 | 44% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 81 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 21 | 2026-12-10 | 27 | 83% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 82 | [x] | Beat Saber (STEAM) | 21 | 2026-12-20 | 24 | 61% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 83 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 75% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 84 | [x] | Dying Light (EPIC) | 20 | 2026-12-06 | 39 | 65% |  |
| 85 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 37 | 90% |  |
| 86 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 21 | 67% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 87 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 88 | [x] | Saints Row IV Re-Elected (EPIC) | 19 | 2026-12-08 | 54 | 92% |  |
| 89 | [x] | DAEMON X MACHINA (EPIC) | 19 | 2026-12-05 | 32 | 61% |  |
| 90 | [x] | Opus Magnum (STEAM) | 19 | 2026-12-05 | 29 | 91% |  |
| 91 | [x] | Metro: Last Light Complete Edition (STEAM) | 19 | 2026-12-16 | 28 | 65% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 92 | [x] | STAR WARS™ Republic Commando (STEAM) | 19 | 2026-12-16 | 20 | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 93 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 43 | 76% |  |
| 94 | [x] | Ultimate Custom Night (STEAM) | 18 | 2026-11-29 | 31 | 67% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 95 | [x] | CrossCode (GOG) | 18 | 2026-12-16 | 29 | 100% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 96 | [x] | Romestead (STEAM) | 18 | 2026-12-20 | 27 | 67% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 97 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 25 | 83% |  |
| 98 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 56% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 99 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 71% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 100 | [x] | Assassin's Creed Odyssey (STEAM) | 17 | 2026-12-13 | 37 | 32% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 101 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 31 | 50% |  |
| 102 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 17 | 2026-12-11 | 29 | 60% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 103 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 104 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 69% |  |
| 105 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 24 | 91% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 106 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 50 | 71% |  |
| 107 | [x] | Faster Than Light (EPIC) | 16 | 2026-12-17 | 29 | n/a |  |
| 108 | [x] | Delver (STEAM) | 16 | 2026-12-05 | 29 | 90% |  |
| 109 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 74% |  |
| 110 | [x] | My Summer Car (STEAM) | 16 | 2026-12-16 | 28 | 61% |  |
| 111 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 112 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 87% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 113 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 20 | 82% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 114 | [x] | DEAD OR ALIVE 6 (STEAM) | 15 | 2026-12-20 | 33 | 70% |  |
| 115 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 32 | 56% |  |
| 116 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 15 | 2026-12-09 | 30 | 58% |  |
| 117 | [x] | Metro 2033 (STEAM) | 15 | 2026-11-29 | 30 | 65% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 118 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 25 | 84% |  |
| 119 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 70% |  |
| 120 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-14 | 24 | 71% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 121 | [x] | PAYDAY 2 (STEAM) | 15 | 2026-12-19 | 23 | 67% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 122 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 123 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 124 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 74% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 125 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 126 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 36 | 44% |  |
| 127 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 128 | [x] | Darksiders (STEAM) | 14 | 2026-12-16 | 23 | 68% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 129 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 130 | [x] | STEINS;GATE RE:BOOT (STEAM) | 14 | 2026-12-20 | 22 | 64% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 131 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 88% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 132 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 133 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 134 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 135 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 13 | 2026-12-12 | 43 | 75% |  |
| 136 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 35 | 83% |  |
| 137 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 34 | 74% |  |
| 138 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 88% |  |
| 139 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 24 | 64% |  |
| 140 | [x] | The Outer Worlds (EPIC) | 13 | 2026-12-20 | 23 | 90% |  |
| 141 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 142 | [x] | Lost Planet: Extreme Condition (STEAM) | 13 | 2026-12-20 | 22 | 64% | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 143 | [x] | Sid Meier's Civilization III: Complete (STEAM) | 13 | 2026-12-20 | 22 | 67% |  |
| 144 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 21 | 75% |  |
| 145 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 91% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 146 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 147 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 148 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-20 | 29 | 73% |  |
| 149 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 22 | 69% |  |
| 150 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 151 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 152 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 153 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | n/a |  |
| 154 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 24 | 63% |  |
| 155 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 156 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 77% |  |
| 157 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 158 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 60% |  |
| 159 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 33 | n/a |  |
| 160 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 161 | [x] | Akane (STEAM) | 10 | 2026-11-29 | 24 | 100% |  |
| 162 | [x] | Football Manager 2024 (EPIC) | 10 | 2026-12-10 | 23 | 42% |  |
| 163 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 21 | n/a |  |
| 164 | [x] | Hitman: Absolution (GOG) | 9 | 2026-12-14 | 21 | 92% |  |
| 165 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 166 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 167 | [x] | Strider (STEAM) | 8 | 2026-11-20 | 21 | 71% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 168 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 20 | n/a |  |
| 169 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 170 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
| 171 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 20 | 82% |  |
