# GameNative compatibility worklist

Generated: `2026-12-19T04:15:11.797Z` · Ratings since: `2026-09-20T04:15:11.797Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 87 |
| Probably does not work | 102 |
| Fix shipped, waiting for ratings | 11 |
| First launch fails | 238 |
| Mixed | 404 |
| Works | 978 |
| Total | 1820 |

## Does not work (87)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 374 | 489 | 76% (since fix) | Does not open (89%) | 58% | today | 58% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 65 | 87 | 75% (14d) | Does not open (56%) | 48% | today | 41% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 3 | [ ] | RimWorld (STEAM) | 44 | 44 | 100% (14d) | Does not open (67%) | 36% | today | 21% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | Silver Palace (EPIC) | 40 | 41 | 98% (14d) | Does not open (97%) | 22% | today | 20% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 5 | [ ] | ELDEN RING (STEAM) | 44 | 47 | 94% (since fix) | Does not open (87%) | 52% | 4d ago | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (80%) | 51% | 3d ago | 52% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 7 | [ ] | Path of Exile 2 (STEAM) | 25 | 30 | 83% (14d) | Does not open (71%) | 53% | today | 53% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 24 | 30 | 80% (14d) | Does not open (86%) | 51% | today | 52% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [ ] | The Witcher: Enhanced Edition (GOG) | 24 | 24 | 100% (14d) | Does not open (74%) | 13% | today | 18% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 10 | [x] 2026-10-18 | Project Zomboid (STEAM) | 103 | 122 | 84% (since fix) | Does not open (71%) | 33% | today | 35% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 11 | [ ] | VRChat (STEAM) | 21 | 25 | 84% (since fix) | Does not open (84%) | 29% | 1d ago | 31% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 12 | [ ] | Order of the Sinking Star (STEAM) | 17 | 20 | 85% (last 20) | Does not open (71%) | 56% | today | 56% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 13 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 11 | 15 | 73% (since fix) | Does not open (75%) | 58% | 1d ago | 54% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 14 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 36% | today | 38% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 15 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 46% | 3d ago | 60% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 16 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (78%) | 34% | 2d ago | 35% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 17 | [ ] | Hogwarts Legacy (EPIC) | 16 | 20 | 80% (last 20) | Does not open (84%) | 43% | 1d ago | 20% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 18 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (85%) | 44% | today | 36% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 19 | [ ] | Saints Row 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 40% | 2d ago | 44% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 20 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 40% | today | 33% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 21 | [ ] | One More Lawn (STEAM) | 16 | 20 | 80% (last 20) | Does not open (61%) | 58% | today | 60% |  |
| 22 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 40% | 1d ago | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 23 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 56% | 2d ago | 62% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 24 | [ ] | Scott Pilgrim vs The World (STEAM) | 13 | 16 | 81% (since fix) | Does not open (69%) | 52% | today | 50% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 25 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 41% | today | 31% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 26 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 6% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 27 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 6% | 7d ago | 10% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 28 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 27% | 6d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 29 | [ ] | Mafia II (Classic) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (77%) | 27% | 3d ago | 25% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 30 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 22% | 13d ago | 27% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 31 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 30% | 1d ago | 20% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 32 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 16% | 12d ago | 9% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 33 | [ ] | Mortal Kombat 11 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 54% | today | 58% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 34 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 49% | today | 59% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 35 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 55% | 5d ago | 80% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 36 | [ ] | Super Meat Boy Forever (EPIC) | 15 | 20 | 75% (last 20) | Does not open (88%) | 55% | today | 33% (drop) | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 37 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 26% | 6d ago | 20% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 38 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 11% | 9d ago | 18% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 39 | [ ] | VALORANT (EPIC) | 17 | 20 | 85% (last 20) | Does not open (95%) | 43% | 1d ago | 38% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 40 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 7% | 2d ago | 7% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 41 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (83%) | 0% | 15d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 42 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 27% | today | 31% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 43 | [ ] | [REDACTED] (EPIC) | 15 | 20 | 75% (last 20) | Does not open (64%) | 54% | 1d ago | 29% (drop) | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 44 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 11% | 8d ago | 11% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 45 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 59% | 1d ago | 72% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 46 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 0% | 35d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 47 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (82%) | 0% | 5d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 48 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 15% | today | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 49 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 56% | 1d ago | 31% (drop) |  |
| 50 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 44% | 1d ago | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 51 | [ ] | Fallout (STEAM) | 14 | 20 | 70% (last 20) | Does not open (60%) | 46% | 2d ago | 44% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 52 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 8% | 3d ago | 9% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 53 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 22% | 3d ago | 24% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 54 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | 1d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 55 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (59%) | 0% | 52d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 56 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 16% | 19d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 57 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 36% | 9d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 58 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 36% | 3d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 59 | [ ] | Blood West (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 52% | 1d ago | 41% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 60 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 17% | 1d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 61 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 14% | 31d ago | 13% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 62 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 12% | 6d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 63 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 8% | today | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 64 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 7% | 2d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 65 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 42% | 1d ago | 33% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 66 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (89%) | 17% | 11d ago | 20% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 67 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (92%) | 24% | 9d ago | 11% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 68 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 5% | 7d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 69 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (71%) | 11% | 8d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 70 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 0% | 34d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 71 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 46% | 6d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 72 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 54% | 21d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 73 | [ ] | Mafia: Definitive Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 58% | today | 62% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 74 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (78%) | 48% | today | 33% |  |
| 75 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 57% | 28d ago | 53% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 76 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | today | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 77 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | 12% | 3d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 78 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | 38% | 5d ago | 46% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 79 | [ ] | DNF Duel (EPIC) | 15 | 20 | 75% (last 20) | Does not open (71%) | 35% | 3d ago | 14% (drop) | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 80 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | 57% | 7d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 81 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 11% | 13d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 82 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 30% | 11d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 83 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 9% | 22d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 84 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 28% | 12d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 85 | [ ] | Resident Evil (GOG) | 16 | 20 | 80% (last 20) | Does not open (78%) | 35% | today | 15% (drop) | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 86 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (64%) | 44% | 5d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 87 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 56% | today | 50% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (102)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 10d ago | n/a |  |
| 2 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 19 | 29 | 66% (14d) | Does not open (80%) | 50% | today | 55% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 3 | [ ] | The Sims™ 4 (STEAM) | 48 | 70 | 69% (since fix) | Does not open (88%) | 54% | 2d ago | 66% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 4 | [ ] | BeamNG.drive (STEAM) | 15 | 28 | 54% (14d) | Does not open (79%) | 56% | today | 51% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 20d ago | n/a |  |
| 6 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 21% | 1d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 7 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 15 | 22 | 68% (since fix) | Controller issues (51%) | 51% | today | 55% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 8 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | n/a | 2d ago | n/a |  |
| 9 | [ ] | Control (EPIC) | 10 | 20 | 50% (14d) | Does not open (61%) | 54% | 3d ago | 54% |  |
| 10 | [ ] | Castlevania Anniversary Collection (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 58% | 1d ago | 33% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 11 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 53% | 1d ago | 57% |  |
| 12 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 56 | 54% (since fix) | Does not open (70%) | 54% | 1d ago | 71% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 45% | today | 44% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 14 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 50% | 3d ago | 39% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 15 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 52% | 7d ago | 41% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 16 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 12d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 17 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 58% | 4d ago | 75% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 18 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 52% | today | 48% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 19 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 37 | 65% (since fix) | Does not open (73%) | 50% | 3d ago | 68% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 20 | [ ] | Moonstone Island (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (58%) | 52% | today | 42% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 21 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (68%) | 57% | today | 30% (drop) |  |
| 22 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 57% | today | 49% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 23 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 41% | today | 41% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 24 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 46d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 25 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 26 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | today | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 27 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 50% | 6d ago | 50% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 28 | [ ] | Peggle Deluxe (STEAM) | 12 | 18 | 67% (since fix) | Does not open (86%) | 59% | today | 69% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 29 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | 3d ago | n/a |  |
| 30 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (69%) | 43% | today | 42% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 31 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 28d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 32 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | n/a | 30d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 33 | [ ] | Max Payne 3 (STEAM) | 12 | 19 | 63% (since fix) | Does not open (87%) | 51% | 3d ago | 40% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 34 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 35d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 35 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 1d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 36 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 3d ago | n/a |  |
| 37 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 53d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 38 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 26d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 39 | [ ] | Sol Cesto (EPIC) | 18 | 20 | 90% (last 20) | Does not open (64%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 40 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 18d ago | n/a |  |
| 41 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 51% | 3d ago | 43% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 42 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 59% | 7d ago | 63% |  |
| 43 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 22d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 44 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 4d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 45 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (100%) | n/a | today | n/a |  |
| 46 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 50d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 47 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 2d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 48 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 15d ago | n/a |  |
| 49 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (65%) | 52% | 2d ago | 60% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 50 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 6d ago | n/a |  |
| 51 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | n/a | 20d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 52 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 23d ago | n/a |  |
| 53 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 10d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 54 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | 4d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 55 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 4d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 56 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 15d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 57 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | 12% | 13d ago | 17% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 58 | [ ] | Metro Last Light Redux (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 28% | 3d ago | 38% |  |
| 59 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 38d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 60 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 55% | today | 87% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 61 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 20d ago | n/a |  |
| 62 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 49% | 3d ago | 41% |  |
| 63 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 12d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 64 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 50% | 23d ago | 70% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 65 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 54% | 1d ago | 56% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 66 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 51% | 2d ago | 38% |  |
| 67 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 59d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 68 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | n/a | 2d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 69 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 12d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 70 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 30% | 1d ago | 18% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 71 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (36%) | n/a | 1d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 72 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 57% | today | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 73 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 59% | 12d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 74 | [ ] | Counter-Strike: Condition Zero (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 54% | 2d ago | 46% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 75 | [ ] | Overwatch® (STEAM) | 10 | 15 | 67% (since fix) | Does not open (68%) | 50% | 1d ago | 50% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 76 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 21d ago | n/a |  |
| 77 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 11d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 78 | [ ] | Hitman 2: Silent Assassin (STEAM) | 13 | 20 | 65% (last 20) | Does not open (55%) | 38% | today | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 79 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | n/a | today | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 80 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 9d ago | n/a |  |
| 81 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 14d ago | n/a |  |
| 82 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 40% | 17d ago | n/a |  |
| 83 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 57% | 17d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 84 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 13 | 20 | 65% (last 20) | No graphics (75%) | n/a | today | n/a |  |
| 85 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 86 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 12d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 87 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 10d ago | n/a |  |
| 88 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 13d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 89 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 90 | [ ] | Eastern Exorcist (EPIC) | 11 | 20 | 55% (last 20) | Does not open (44%) | n/a | today | n/a |  |
| 91 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 47% | 4d ago | n/a |  |
| 92 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 52% | 2d ago | 53% |  |
| 93 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | n/a | 10d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 94 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 17d ago | n/a |  |
| 95 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | n/a | 7d ago | n/a |  |
| 96 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 58% | 12d ago | n/a |  |
| 97 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | today | n/a |  |
| 98 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 14d ago | n/a |  |
| 99 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | 55% | 7d ago | n/a |  |
| 100 | [ ] | Outbound (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (56%) | n/a | today | n/a |  |
| 101 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 55% | 29d ago | n/a |  |
| 102 | [ ] | Shadow of the Tomb Raider: Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (67%) | 56% | 3d ago | 44% |  |

## Fix shipped, waiting for ratings (11)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 2d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 6 | 5 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 14d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | 2d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 6 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 5d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 7 | Rayman Legends (STEAM) | n/a | 9 | 9 | 6d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 8 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 32d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 17d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | 2d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 11 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 9d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (238)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto V Legacy (STEAM) | 173 | 233 | 74% (since fix) | Does not open (86%) | 86% | today | 85% |  |
| 2 | [ ] | Halo: The Master Chief Collection (STEAM) | 59 | 105 | 56% (since fix) | Does not open (43%) | 78% | today | 68% |  |
| 3 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 45 | 68 | 66% (14d) | Does not open (59%) | 94% | today | 93% |  |
| 4 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 44 | 70 | 63% (14d) | Does not open (78%) | 86% | today | 85% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 42 | 59 | 71% (14d) | Does not open (57%) | 84% | today | 79% |  |
| 6 | [ ] | Terraria (STEAM) | 42 | 71 | 59% (14d) | Does not open (53%) | 64% | today | 70% |  |
| 7 | [ ] | Baldur's Gate 3 (STEAM) | 40 | 61 | 66% (14d) | Does not open (71%) | 81% | today | 82% |  |
| 8 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 38 | 58 | 66% (14d) | Does not open (50%) | 74% | today | 77% |  |
| 9 | [ ] | Batman: Arkham City GOTY (STEAM) | 36 | 67 | 54% (14d) | Does not open (69%) | 71% | 1d ago | 59% |  |
| 10 | [ ] | Valheim (STEAM) | 103 | 179 | 58% (since fix) | Does not open (50%) | 78% | today | 79% |  |
| 11 | [ ] | Resident Evil 2 (STEAM) | 32 | 56 | 57% (14d) | Does not open (56%) | 82% | today | 79% |  |
| 12 | [ ] | Call of Duty: Black Ops III (STEAM) | 28 | 43 | 65% (14d) | Does not open (81%) | 74% | today | 69% |  |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 26 | 29 | 90% (14d) | Does not open (51%) | 91% | today | 93% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 22 | 22 | 100% (14d) | Does not open (90%) | 81% | today | 81% |  |
| 15 | [ ] | ASTRONEER (STEAM) | 21 | 39 | 54% (14d) | Does not open (65%) | 80% | today | 76% |  |
| 16 | [ ] | Fallout: New Vegas (EPIC) | 21 | 22 | 95% (14d) | Does not open (66%) | 83% | today | 80% |  |
| 17 | [ ] | ROB RUN (STEAM) | 19 | 33 | 58% (14d) | Does not open (77%) | 76% | today | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 18 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 95% | today | 90% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 77 | 126 | 61% (since fix) | Does not open (69%) | 68% | today | 70% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | Assassin's Creed (STEAM) | 18 | 36 | 50% (14d) | Controller issues (66%) | 85% | today | 89% |  |
| 21 | [ ] | Devil May Cry 5 (STEAM) | 18 | 29 | 62% (14d) | Does not open (87%) | 66% | 1d ago | 65% |  |
| 22 | [ ] | Lethal Company (STEAM) | 18 | 27 | 67% (14d) | Does not open (60%) | 80% | 1d ago | 75% |  |
| 23 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 17 | 30 | 57% (14d) | Does not open (47%) | 80% | today | 71% |  |
| 24 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 17 | 24 | 71% (14d) | Does not open (73%) | 69% | today | 71% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 25 | [ ] | War Thunder (STEAM) | 17 | 22 | 77% (14d) | Does not open (93%) | 64% | 1d ago | 65% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 26 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 15 | 24 | 63% (14d) | Does not open (86%) | 64% | today | 48% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 27 | [ ] | Dead Island Definitive Edition (STEAM) | 14 | 22 | 64% (14d) | Does not open (59%) | 89% | today | 94% |  |
| 28 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (14d) | Does not open (73%) | 62% | 3d ago | 45% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 29 | [ ] | Grand Theft Auto V (EPIC) | 14 | 20 | 70% (last 20) | Does not open (87%) | 85% | today | 86% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 30 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (54%) | 94% | 1d ago | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 31 | [ ] | The Forest (STEAM) | 13 | 20 | 65% (14d) | Does not open (61%) | 85% | today | 87% |  |
| 32 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 13 | 22 | 59% (14d) | Does not open (72%) | 77% | 1d ago | 86% |  |
| 33 | [ ] | MONOMOON (STEAM) | 13 | 25 | 52% (14d) | Graphics glitches (59%) | 90% | today | 91% |  |
| 34 | [ ] | Terror of Hemasaurus (STEAM) | 13 | 24 | 54% (14d) | Does not open (100%) | 68% | today | 71% |  |
| 35 | [ ] | Hello Kitty Island Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 66% | today | 61% |  |
| 36 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 74% | 1d ago | 66% |  |
| 37 | [ ] | Garry's Mod (STEAM) | 36 | 61 | 59% (since fix) | Does not open (83%) | 67% | today | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 38 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 84% | 1d ago | 57% (drop) |  |
| 39 | [ ] | Resident Evil 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 87% | today | 83% |  |
| 40 | [ ] | 7 Days to Die (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 86% | 2d ago | 87% |  |
| 41 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 80% | 3d ago | 75% |  |
| 42 | [ ] | Catherine Classic (STEAM) | 17 | 20 | 85% (last 20) | No graphics (38%) | 85% | 1d ago | 87% |  |
| 43 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 73% | 1d ago | 78% |  |
| 44 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 31 | 59 | 53% (since fix) | Does not open (69%) | 86% | 3d ago | 87% |  |
| 45 | [ ] | Resident Evil 7 Biohazard (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | 78% | today | 76% |  |
| 46 | [ ] | How to Fish (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 82% | today | 78% |  |
| 47 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (61%) | 72% | today | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 48 | [ ] | Bread and Fred (EPIC) | 11 | 20 | 55% (last 20) | Does not open (58%) | 62% | today | 35% (drop) |  |
| 49 | [ ] | DREDGE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (84%) | 71% | 3d ago | 53% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 50 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (72%) | 69% | today | 79% |  |
| 51 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 97% | 4d ago | 97% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 52 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 93% | 1d ago | 98% |  |
| 53 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 12 | 20 | 60% (last 20) | Does not open (94%) | 74% | today | 75% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 54 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 80% | 1d ago | 81% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 55 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 85% | 9d ago | 72% |  |
| 56 | [ ] | Control Ultimate Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 84% | today | 78% |  |
| 57 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (60%) | 83% | 6d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 58 | [ ] | SurrounDead (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (72%) | 85% | 4d ago | 92% |  |
| 59 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 5d ago | n/a |  |
| 60 | [ ] | Last Epoch (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 65% | today | 63% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 61 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 86% | 4d ago | 85% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 62 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 77% | today | 74% |  |
| 63 | [ ] | Resident Evil 4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 81% | today | 84% |  |
| 64 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (47%) | 67% | 4d ago | 65% |  |
| 65 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (40%) | 68% | 1d ago | 63% |  |
| 66 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 80% | 3d ago | 88% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 67 | [ ] | Crypt of the NecroDancer (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 84% | 1d ago | 79% |  |
| 68 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | 91% | 2d ago | 92% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 69 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (45%) | 64% | 1d ago | 48% |  |
| 70 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (76%) | 67% | 10d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 71 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 90% | 1d ago | 89% |  |
| 72 | [ ] | Rune Factory 3 Special (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 94% | today | n/a |  |
| 73 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (93%) | 87% | today | 73% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 74 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 62% | 4d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 75 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 81% | 5d ago | 67% |  |
| 76 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 17 | 31 | 55% (since fix) | Controller issues (75%) | 88% | today | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 77 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (57%) | 60% | today | 51% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 78 | [ ] | Milki Delivery (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 90% | today | 91% |  |
| 79 | [ ] | Until Then (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 77% | 2d ago | 88% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 80 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 91% | 3d ago | 95% |  |
| 81 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 93% | today | n/a |  |
| 82 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (89%) | 64% | today | 64% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 83 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 80% | 16d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 84 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 12 | 20 | 60% (last 20) | Does not open (57%) | 76% | 3d ago | 61% |  |
| 85 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 85% | 1d ago | n/a |  |
| 86 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | 100% | today | n/a |  |
| 87 | [ ] | Stardew Valley (GOG) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 79% | today | 91% |  |
| 88 | [ ] | Far Cry® 3 (STEAM) | 8 | 16 | 50% (since fix) | Does not open (86%) | 61% | 1d ago | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 89 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (76%) | 91% | 7d ago | 89% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 90 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 75% | 7d ago | 75% |  |
| 91 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 88% | today | 87% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 92 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 83% | today | 83% |  |
| 93 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | 74% | today | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 94 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 80% | today | 79% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 95 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (85%) | 77% | today | 69% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 96 | [ ] | Disgaea 5 Complete (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 83% | today | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 97 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 62% | 6d ago | 19% (drop) |  |
| 98 | [ ] | Delver (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 91% | 2d ago | n/a |  |
| 99 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (65%) | 95% | 2d ago | 95% |  |
| 100 | [ ] | Deadlock (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | 78% | today | 65% |  |
| 101 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 78% | today | 72% |  |
| 102 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 79% | 6d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 103 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 74% | 11d ago | 74% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 104 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 60% | 20d ago | 45% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 105 | [ ] | Sable (EPIC) | 13 | 20 | 65% (last 20) | No graphics (50%) | 87% | today | 95% |  |
| 106 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 92% | 1d ago | 94% |  |
| 107 | [ ] | Door Kickers: Action Squad (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 97% | today | 93% |  |
| 108 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (74%) | 64% | 5d ago | 47% |  |
| 109 | [ ] | Gambonanza (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 95% | today | 100% |  |
| 110 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 79% | 1d ago | 80% |  |
| 111 | [ ] | MapleStory (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 74% | 1d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 112 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 70% | 2d ago | 87% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 113 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (61%) | 81% | 4d ago | 69% |  |
| 114 | [ ] | Fate/stay night REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 96% | today | 91% |  |
| 115 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 75% | 25d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 116 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 20 | 75% (last 20) | Does not open (50%) | 84% | today | 75% |  |
| 117 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 92% | today | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 118 | [ ] | Street Fighter™ 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (79%) | 82% | today | 85% |  |
| 119 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 83% | 10d ago | 87% |  |
| 120 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 67% | 11d ago | 73% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 121 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 24d ago | n/a |  |
| 122 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 72% | today | 65% |  |
| 123 | [ ] | Darksiders Warmastered Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 94% | 3d ago | 96% |  |
| 124 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 81% | 5d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 125 | [ ] | Beyond: Two Souls (STEAM) | 15 | 20 | 75% (last 20) | Does not open (65%) | 67% | today | 58% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 126 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 75% | 3d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 127 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (67%) | 86% | 2d ago | 86% |  |
| 128 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 69% | 1d ago | 81% |  |
| 129 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 88% | 2d ago | 94% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 130 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (61%) | 78% | 2d ago | 86% |  |
| 131 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 67% | 3d ago | 52% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 132 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 62% | 8d ago | 52% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 133 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 87% | 6d ago | 85% |  |
| 134 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (88%) | 91% | 3d ago | 92% |  |
| 135 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | 3d ago | 88% |  |
| 136 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 67% | 17d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 137 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 94% | 10d ago | 94% |  |
| 138 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 80% | 1d ago | 79% |  |
| 139 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 95% | 6d ago | 100% |  |
| 140 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 90% | 9d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 141 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 69% | 35d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 142 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (38%) | 94% | 1d ago | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 143 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 61% | 9d ago | 55% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 144 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 68% | 5d ago | 87% |  |
| 145 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 87% | 2d ago | 86% |  |
| 146 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 73% | 3d ago | 71% |  |
| 147 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 72% | 14d ago | 62% |  |
| 148 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (74%) | 94% | today | 92% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 149 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 86% | 1d ago | 86% |  |
| 150 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 66% | 4d ago | 88% |  |
| 151 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 64% | 4d ago | n/a |  |
| 152 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 67% | 6d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 153 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 68% | 3d ago | 69% |  |
| 154 | [ ] | Cat Quest II (EPIC) | 11 | 20 | 55% (last 20) | No graphics (42%) | 67% | 2d ago | 50% |  |
| 155 | [ ] | Resident Evil Village (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 92% | today | 96% |  |
| 156 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 96% | today | 92% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 157 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 76% | 6d ago | n/a |  |
| 158 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 75% | 5d ago | 75% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 159 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (73%) | 94% | 11d ago | 95% |  |
| 160 | [ ] | Happy Wheels (STEAM) | 13 | 20 | 65% (last 20) | No graphics (51%) | 62% | 1d ago | 53% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 161 | [ ] | DAEMON X MACHINA (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 65% | 3d ago | 57% |  |
| 162 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (82%) | 90% | today | 77% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 163 | [ ] | Gothic 1 Classic (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 75% | today | 76% |  |
| 164 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 75% | 6d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 165 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 81% | 6d ago | 80% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 166 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 78% | today | 82% |  |
| 167 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 87% | 3d ago | 91% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 168 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 91% | 7d ago | n/a |  |
| 169 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 93% | 1d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 170 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 25d ago | n/a |  |
| 171 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 78% | 6d ago | n/a |  |
| 172 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 71% | 8d ago | n/a |  |
| 173 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 75% | 5d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 174 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 69% | 22d ago | n/a |  |
| 175 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (62%) | 64% | today | 64% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 176 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 60% | 17d ago | n/a |  |
| 177 | [ ] | Rivals of Aether II (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 61% | today | 67% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 178 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 82% | 1d ago | 80% |  |
| 179 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 73% | 1d ago | 68% |  |
| 180 | [ ] | Trailmakers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (43%) | 93% | 4d ago | 94% |  |
| 181 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (62%) | 100% | 13d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 182 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 76% | today | 81% |  |
| 183 | [ ] | PAYDAY 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 70% | today | n/a | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 184 | [ ] | Ratatan (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 90% | today | 94% |  |
| 185 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 69% | 3d ago | 85% |  |
| 186 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (43%) | 60% | 1d ago | 73% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 187 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 87% | 5d ago | n/a |  |
| 188 | [ ] | Sonic Generations (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 62% | today | 63% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 189 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 73% | 6d ago | 67% |  |
| 190 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 61% | 7d ago | 50% |  |
| 191 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 74% | 3d ago | 76% |  |
| 192 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 87% | 4d ago | 79% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 193 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (69%) | 79% | today | n/a |  |
| 194 | [ ] | Injustice™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 63% | today | 53% |  |
| 195 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (67%) | 91% | 6d ago | 93% |  |
| 196 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 64% | 4d ago | 74% |  |
| 197 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 12d ago | 81% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 198 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 62% | 11d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 199 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 91% | 9d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 200 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (46%) | 96% | 7d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 201 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (91%) | 60% | 10d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 202 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 88% | 10d ago | 86% |  |
| 203 | [ ] | CLANNAD (STEAM) | 11 | 20 | 55% (last 20) | No graphics (54%) | 80% | today | 86% |  |
| 204 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | 9d ago | n/a |  |
| 205 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 61% | 8d ago | 64% |  |
| 206 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 75% | 5d ago | n/a |  |
| 207 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 91% | today | 92% |  |
| 208 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (57%) | 77% | 1d ago | 71% |  |
| 209 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 92% | 5d ago | 89% |  |
| 210 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (83%) | 68% | 11d ago | 75% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 211 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 89% | today | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 212 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 70% | 5d ago | n/a |  |
| 213 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 61% | 7d ago | 60% |  |
| 214 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 62% | 1d ago | 58% |  |
| 215 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 13 | 20 | 65% (last 20) | No graphics (46%) | 76% | 1d ago | 75% |  |
| 216 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 71% | 1d ago | 90% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 217 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 79% | 5d ago | 77% |  |
| 218 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | 66% | today | 50% |  |
| 219 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 91% | today | 94% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 220 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (55%) | 60% | 12d ago | n/a |  |
| 221 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 71% | 3d ago | n/a |  |
| 222 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 81% | 4d ago | 62% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 223 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 83% | 13d ago | n/a |  |
| 224 | [ ] | Assault Android Cactus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 73% | today | n/a |  |
| 225 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (76%) | 93% | 12d ago | 100% |  |
| 226 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 86% | 10d ago | n/a |  |
| 227 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 83% | 9d ago | 81% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 228 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (57%) | 68% | 5d ago | 67% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 229 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (58%) | 80% | 2d ago | n/a |  |
| 230 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 80% | today | n/a |  |
| 231 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 78% | 2d ago | 72% |  |
| 232 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 90% | 2d ago | 88% |  |
| 233 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 92% | 10d ago | n/a |  |
| 234 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 91% | today | n/a |  |
| 235 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 83% | 5d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 236 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 60% | 2d ago | n/a |  |
| 237 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 95% | 3d ago | 93% |  |
| 238 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 65% | today | 61% |  |

## Recently recovered (170)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 786 | 2026-12-04 | 1041 | 77% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 277 | 2026-12-17 | 474 | 64% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 260 | 68% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 170 | 2026-12-04 | 389 | 80% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Welcome to Elderfield (STEAM) | 140 | 2026-12-08 | 195 | 55% |  |
| 6 | [x] | DREDGE (EPIC) | 135 | 2026-12-06 | 175 | 71% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] | Metro 2033 Redux (STEAM) | 133 | 2026-12-09 | 252 | 65% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [x] | Garry's Mod (STEAM) | 121 | 2026-12-14 | 185 | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Hogwarts Legacy (STEAM) | 114 | 2026-12-03 | 173 | 55% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 10 | [x] | Happy Wheels (STEAM) | 102 | 2026-12-19 | 128 | 62% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 11 | [x] | Euro Truck Simulator 2 (STEAM) | 93 | 2026-11-23 | 180 | 64% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 86 | 2026-11-29 | 170 | 80% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 146 | 85% |  |
| 14 | [x] | OMORI (STEAM) | 77 | 2026-12-07 | 114 | 38% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 15 | [x] | Sonic Adventure™ 2  (STEAM) | 73 | 2026-12-18 | 124 | 29% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 16 | [x] | Bully: Scholarship Edition (STEAM) | 72 | 2026-12-11 | 204 | 58% |  |
| 17 | [x] | Horizon Chase Turbo (EPIC) | 72 | 2026-12-03 | 198 | 62% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 18 | [x] | Pathogenic (STEAM) | 67 | 2026-12-07 | 185 | 73% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 67 | 2026-11-23 | 89 | 77% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 20 | [x] | Counter-Strike (STEAM) | 66 | 2026-12-13 | 142 | 47% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 21 | [x] | BioShock Remastered (EPIC) | 65 | 2026-12-14 | 106 | 67% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 22 | [x] | Cry of Fear (STEAM) | 65 | 2026-12-16 | 105 | 67% |  |
| 23 | [x] | Far Cry® 3 (STEAM) | 60 | 2026-12-19 | 75 | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 24 | [x] | Last Epoch (STEAM) | 55 | 2026-12-18 | 83 | 65% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 25 | [x] | Transistor (STEAM) | 55 | 2026-12-03 | 65 | 46% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 26 | [x] | Bloodstained: Ritual of the Night (EPIC) | 54 | 2026-12-08 | 103 | 62% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 27 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 66 | 80% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 28 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 60 | 74% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 29 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 53 | 2026-12-06 | 121 | 84% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 30 | [x] | Fallout: New Vegas PCR (STEAM) | 51 | 2026-11-20 | 82 | 74% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 31 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 51 | 2026-12-08 | 80 | 80% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 32 | [x] | GRID (STEAM) | 51 | 2026-11-21 | 77 | 52% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 33 | [x] | FINAL FANTASY XIII (STEAM) | 50 | 2026-11-22 | 313 | 72% |  |
| 34 | [x] | POSTAL 2 (STEAM) | 50 | 2026-12-13 | 99 | 61% |  |
| 35 | [x] | Until Then (STEAM) | 46 | 2026-12-10 | 74 | 77% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 36 | [x] | Sifu (EPIC) | 43 | 2026-12-11 | 95 | 69% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 37 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 43 | 2026-11-25 | 57 | 81% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 38 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 79 | 62% |  |
| 39 | [x] | Hi-Fi RUSH (STEAM) | 42 | 2026-12-12 | 77 | 66% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 40 | [x] | Absolute Drift (EPIC) | 41 | 2026-12-05 | 177 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 41 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 41 | 2026-12-03 | 74 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 42 | [x] | Watch_Dogs 2 (STEAM) | 40 | 2026-11-30 | 66 | 92% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 43 | [x] | Necesse (STEAM) | 39 | 2026-11-22 | 49 | 69% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 44 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 38 | 2026-11-29 | 56 | 68% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 45 | [x] | Watch_Dogs (STEAM) | 37 | 2026-12-13 | 63 | 56% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 46 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 72 | 79% |  |
| 47 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 55 | 67% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 48 | [x] | Saints Row: The Third (STEAM) | 35 | 2026-12-16 | 35 | 75% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 49 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 73 | 87% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 50 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 57 | 67% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 51 | [x] | Rivals of Aether II (STEAM) | 32 | 2026-12-19 | 48 | 61% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 52 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 30 | 2026-12-12 | 118 | 58% |  |
| 53 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 74 | 76% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 54 | [x] | Alex Kidd in Miracle World DX (EPIC) | 30 | 2026-12-06 | 41 | 90% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 55 | [x] | Sonic Generations (STEAM) | 30 | 2026-12-19 | 40 | 62% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 56 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 49 | 67% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 57 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 74 | 70% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 58 | [x] | Cat Quest (EPIC) | 28 | 2026-12-19 | 65 | 41% |  |
| 59 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 55 | 87% |  |
| 60 | [x] | Trackmania (STEAM) | 28 | 2026-12-17 | 51 | 53% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 61 | [x] | Borderlands GOTY (STEAM) | 28 | 2026-12-07 | 38 | 60% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 62 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 34 | 64% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 63 | [x] | HELLDIVERS™ (STEAM) | 27 | 2026-12-16 | 40 | 58% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 64 | [x] | Breathedge (STEAM) | 24 | 2026-11-23 | 44 | 91% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 65 | [x] | Deliver At All Costs (EPIC) | 24 | 2026-12-16 | 40 | 67% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 66 | [x] | Dead Island 2 (EPIC) | 24 | 2026-12-16 | 38 | 62% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 67 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 95 | 64% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 68 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 81% |  |
| 69 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 37 | 55% |  |
| 70 | [x] | METAL SLUG 3 (STEAM) | 23 | 2026-11-24 | 37 | 74% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 71 | [x] | A Plague Tale: Innocence (STEAM) | 23 | 2026-12-05 | 26 | 81% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 72 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 70 | 94% |  |
| 73 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 75% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 74 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 38 | 64% |  |
| 75 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 32 | 67% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 76 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 30 | 61% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 77 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 75% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 78 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 53 | 46% |  |
| 79 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 21 | 2026-12-16 | 49 | 60% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 80 | [x] | Flotsam (EPIC) | 21 | 2026-11-20 | 47 | 64% |  |
| 81 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 44 | 42% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 82 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 21 | 2026-11-19 | 23 | 69% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 83 | [x] | Elite Dangerous (STEAM) | 21 | 2026-12-18 | 22 | 67% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 84 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 80% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 85 | [x] | Dying Light (EPIC) | 20 | 2026-12-06 | 40 | 66% |  |
| 86 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 90% |  |
| 87 | [x] | Opus Magnum (STEAM) | 20 | 2026-12-05 | 30 | 91% |  |
| 88 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 89 | [x] | STAR WARS™ Republic Commando (STEAM) | 20 | 2026-12-16 | 21 | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 90 | [x] | Saints Row IV Re-Elected (EPIC) | 19 | 2026-12-08 | 54 | 92% |  |
| 91 | [x] | MudRunner (EPIC) | 19 | 2026-12-11 | 39 | 62% |  |
| 92 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-12-19 | 33 | 100% |  |
| 93 | [x] | Metro: Last Light Complete Edition (STEAM) | 19 | 2026-12-16 | 28 | 60% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 94 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 76% |  |
| 95 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-05 | 32 | 65% |  |
| 96 | [x] | Ultimate Custom Night (STEAM) | 18 | 2026-11-29 | 31 | 64% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 97 | [x] | CrossCode (GOG) | 18 | 2026-12-16 | 29 | 100% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 98 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 25 | 78% |  |
| 99 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 55% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 100 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 67% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 101 | [x] | Assassin's Creed Odyssey (STEAM) | 17 | 2026-12-13 | 37 | 29% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 102 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 31 | 50% |  |
| 103 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 17 | 2026-12-11 | 29 | 62% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 104 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 105 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 24 | 92% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 106 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-19 | 22 | 80% |  |
| 107 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 50 | 72% |  |
| 108 | [x] | Faster Than Light (EPIC) | 16 | 2026-12-17 | 29 | n/a |  |
| 109 | [x] | Delver (STEAM) | 16 | 2026-12-05 | 29 | 91% |  |
| 110 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 77% |  |
| 111 | [x] | My Summer Car (STEAM) | 16 | 2026-12-16 | 28 | 61% |  |
| 112 | [x] | Look Outside (GOG) | 16 | 2026-11-29 | 24 | 70% |  |
| 113 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 114 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 87% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 115 | [x] | Goat Simulator (STEAM) | 15 | 2026-12-09 | 33 | 58% |  |
| 116 | [x] | Metro 2033 (STEAM) | 15 | 2026-11-29 | 30 | 62% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 117 | [x] | Darksiders (STEAM) | 15 | 2026-12-16 | 25 | 68% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 118 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 24 | 84% |  |
| 119 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 73% |  |
| 120 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-14 | 24 | 71% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 121 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 122 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 123 | [x] | Hood Warfare 2 (STEAM) | 15 | 2026-12-17 | 22 | 69% |  |
| 124 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 74% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 125 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 126 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 35 | 43% |  |
| 127 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-12-09 | 29 | 48% |  |
| 128 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 129 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 130 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 22 | 89% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 131 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 132 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 133 | [x] | Maneater (STEAM) | 14 | 2026-11-29 | 20 | 62% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 134 | [x] | PAYDAY 2 (STEAM) | 14 | 2026-12-19 | 20 | 70% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 135 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 136 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 13 | 2026-12-12 | 42 | 72% |  |
| 137 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 34 | 81% |  |
| 138 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 30 | 68% |  |
| 139 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 93% |  |
| 140 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 23 | 60% |  |
| 141 | [x] | Katana ZERO (GOG) | 13 | 2026-12-18 | 23 | 60% |  |
| 142 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 143 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 91% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 144 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 145 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 146 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 22 | 71% |  |
| 147 | [x] | MEGA MAN X DiVE Offline (STEAM) | 12 | 2026-12-16 | 21 | 61% |  |
| 148 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 149 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 150 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 79% |  |
| 151 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 152 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 40% |  |
| 153 | [x] | Football Manager 2024 (EPIC) | 11 | 2026-12-10 | 24 | 39% |  |
| 154 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 24 | 64% |  |
| 155 | [x] | Hitman: Absolution (GOG) | 11 | 2026-12-14 | 23 | 82% |  |
| 156 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 157 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 75% |  |
| 158 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 159 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 60% |  |
| 160 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 33 | 75% |  |
| 161 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 162 | [x] | Akane (STEAM) | 10 | 2026-11-29 | 24 | 100% |  |
| 163 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 21 | 90% |  |
| 164 | [x] | Strider (STEAM) | 9 | 2026-11-20 | 22 | 73% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 165 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 166 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 167 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 20 | n/a |  |
| 168 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 169 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
| 170 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 20 | 83% |  |
