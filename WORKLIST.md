# GameNative compatibility worklist

Generated: `2026-12-18T04:15:11.754Z` · Ratings since: `2026-09-19T04:15:11.754Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 95 |
| Fix shipped, waiting for ratings | 13 |
| First launch fails | 246 |
| Mixed | 406 |
| Works | 979 |
| Total | 1827 |

## Does not work (88)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 367 | 481 | 76% (since fix) | Does not open (89%) | 58% | today | 61% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | BioShock (STEAM) | 66 | 88 | 75% (14d) | Does not open (55%) | 48% | today | 42% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 3 | [ ] | RimWorld (STEAM) | 45 | 45 | 100% (14d) | Does not open (66%) | 41% | today | 23% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | ELDEN RING (STEAM) | 44 | 47 | 94% (since fix) | Does not open (87%) | 53% | 3d ago | 53% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 5 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (80%) | 53% | 2d ago | 54% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 6 | [ ] | Silver Palace (EPIC) | 27 | 28 | 96% (14d) | Does not open (96%) | 21% | today | 18% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 7 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 23 | 28 | 82% (14d) | Does not open (84%) | 51% | today | 51% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 8 | [ ] | Path of Exile 2 (STEAM) | 23 | 27 | 85% (14d) | Does not open (71%) | 53% | today | 52% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 9 | [x] 2026-10-18 | Project Zomboid (STEAM) | 100 | 116 | 86% (since fix) | Does not open (71%) | 30% | today | 32% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 10 | [ ] | The Witcher: Enhanced Edition (GOG) | 20 | 20 | 100% (last 20) | Does not open (73%) | 14% | today | 21% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 11 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 18 | 25 | 72% (14d) | Does not open (80%) | 48% | today | 54% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 12 | [ ] | VRChat (STEAM) | 21 | 25 | 84% (since fix) | Does not open (84%) | 29% | today | 32% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 13 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 11 | 15 | 73% (since fix) | Does not open (75%) | 58% | today | 53% |  |
| 14 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 54% | today | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 15 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 31% | today | 30% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 16 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 46% | 2d ago | 61% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 17 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 34% | 1d ago | 36% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 18 | [ ] | Hogwarts Legacy (EPIC) | 16 | 20 | 80% (last 20) | Does not open (84%) | 44% | today | 20% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 19 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 14 | 20 | 70% (since fix) | Controller issues (50%) | 50% | today | 53% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 20 | [ ] | Saints Row 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (97%) | 38% | 1d ago | 41% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 21 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 41% | today | 33% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 22 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 39% | today | 47% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 23 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 55% | 1d ago | 62% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 24 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 41% | today | 32% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 25 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 6% | 6d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 26 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 6% | 1d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 27 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 33% | 5d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 28 | [ ] | Scott Pilgrim vs The World (STEAM) | 11 | 14 | 79% (since fix) | Does not open (71%) | 46% | 1d ago | 46% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 29 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 58% | 1d ago | 55% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 30 | [ ] | Mafia II (Classic) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (77%) | 25% | 2d ago | 21% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 31 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 51% | 5d ago | 50% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 32 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 26% | 12d ago | 30% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 33 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 31% | today | 20% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 34 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 11% | 11d ago | 9% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 35 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 52% | today | 63% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 36 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 56% | 4d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 37 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 24% | 5d ago | 20% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 38 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 11% | 8d ago | 20% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 39 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 7% | 1d ago | 8% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 40 | [ ] | VALORANT (EPIC) | 17 | 20 | 85% (last 20) | Does not open (95%) | 46% | today | 42% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 41 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (72%) | 23% | 5d ago | 27% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 42 | [ ] | [REDACTED] (EPIC) | 15 | 20 | 75% (last 20) | Does not open (64%) | 56% | today | 29% (drop) | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 43 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (83%) | 0% | 14d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 44 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 11% | 7d ago | 11% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 45 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 0% | 4d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 46 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 50% | 29d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 47 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 58% | today | 72% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 48 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 0% | 34d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 49 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 37% | today | n/a | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 50 | [ ] | Fallout (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 47% | 1d ago | 43% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 51 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | 21% | 2d ago | 24% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 52 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (80%) | 7% | 2d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 53 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (59%) | 0% | today | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 54 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (59%) | 0% | 51d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 55 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 6% | 18d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 56 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 36% | 8d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 57 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 31% | 2d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 58 | [ ] | Super Meat Boy Forever (EPIC) | 14 | 20 | 70% (last 20) | Does not open (88%) | 57% | today | 38% |  |
| 59 | [ ] | Blood West (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 55% | today | 44% |  |
| 60 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 15% | today | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 61 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 15% | 30d ago | 14% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 62 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (56%) | 12% | 5d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 63 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 42% | today | 31% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 64 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 18% | 6d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 65 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 8% | 16d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 66 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 7% | 1d ago | 0% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 67 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (89%) | 22% | 10d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 68 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (93%) | 21% | 8d ago | 11% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 69 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (76%) | 5% | 6d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 70 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (71%) | 11% | 7d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 71 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 0% | 33d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 72 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 43% | 5d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 73 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | 55% | 3d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 74 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 54% | 27d ago | 47% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 75 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | 5d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 76 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 11% | 2d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 77 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 30% | 9d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 78 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 35% | 4d ago | 42% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 79 | [ ] | DNF Duel (EPIC) | 15 | 20 | 75% (last 20) | Does not open (67%) | 37% | 2d ago | 14% (drop) | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 80 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 12% | 12d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 81 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 21d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 82 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 29% | 11d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 83 | [ ] | Resident Evil (GOG) | 16 | 20 | 80% (last 20) | Does not open (87%) | 33% | 1d ago | 9% (drop) | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 84 | [ ] | Mafia: Definitive Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (93%) | 53% | 1d ago | 65% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 85 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 54% | 5d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 86 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 44% | 4d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 87 | [ ] | Arcade Paradise (EPIC) | 15 | 20 | 75% (last 20) | Does not open (85%) | 43% | today | n/a | [#577](https://github.com/GameNative/gamenative-compat/issues/577) |
| 88 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 58% | 5d ago | 57% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |

## Probably does not work (95)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 9d ago | n/a |  |
| 2 | [ ] | The Sims™ 4 (STEAM) | 48 | 70 | 69% (since fix) | Does not open (86%) | 55% | 1d ago | 70% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 3 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 19d ago | n/a |  |
| 4 | [ ] | BeamNG.drive (STEAM) | 13 | 25 | 52% (14d) | Does not open (79%) | 57% | today | 51% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 5 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 17% | today | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 6 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | n/a | 1d ago | n/a |  |
| 7 | [ ] | Bloons TD 6 (EPIC) | 13 | 20 | 65% (last 20) | Does not open (82%) | 41% | today | 32% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 8 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 51% | today | 50% |  |
| 9 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 30 | 56 | 54% (since fix) | Does not open (69%) | 54% | today | 72% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 10 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 48% | 2d ago | 35% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 11 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (75%) | 45% | 2d ago | 45% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 12 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 58% | 6d ago | 43% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 13 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 11d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 14 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (58%) | 48% | 7d ago | 36% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 15 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 37 | 65% (since fix) | Does not open (73%) | 51% | 2d ago | 71% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 16 | [ ] | Terror of Hemasaurus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 59% | today | 62% |  |
| 17 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 54% | today | 42% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 18 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 45d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 19 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 20 | [ ] | Far Cry® 3 (STEAM) | 8 | 16 | 50% (since fix) | Does not open (86%) | 59% | today | 59% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 21 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 54% | 5d ago | 58% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 22 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 45% | 1d ago | 25% (drop) |  |
| 23 | [ ] | Call of Duty: Black Ops II (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 43% | today | 41% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 24 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (48%) | n/a | 27d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 25 | [ ] | Max Payne 3 (STEAM) | 12 | 19 | 63% (since fix) | Does not open (87%) | 50% | 2d ago | 40% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 26 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 34d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 27 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | today | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 28 | [ ] | Metro 2033 Redux (EPIC) | 13 | 20 | 65% (last 20) | Does not open (69%) | 41% | today | 42% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 29 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 2d ago | n/a |  |
| 30 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (64%) | n/a | 2d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 31 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 25d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 32 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 17d ago | n/a |  |
| 33 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 23d ago | n/a |  |
| 34 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | n/a | 12d ago | n/a |  |
| 35 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 50% | 2d ago | 42% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 36 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 58% | 6d ago | 53% |  |
| 37 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 52d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 38 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 21d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 39 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 3d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 40 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 49d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 41 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 1d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 42 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 14d ago | n/a |  |
| 43 | [ ] | Diablo® IV (STEAM) | 13 | 22 | 59% (since fix) | Does not open (63%) | 50% | 1d ago | 54% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 44 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 5d ago | n/a |  |
| 45 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 19d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 46 | [ ] | Metro Last Light Redux (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 27% | 2d ago | 38% |  |
| 47 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 37d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 48 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (100%) | n/a | 6d ago | n/a |  |
| 49 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | n/a | 10d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 50 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 22d ago | n/a |  |
| 51 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 3d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 52 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | n/a | 14d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 53 | [ ] | Happy Wheels (STEAM) | 13 | 20 | 65% (last 20) | No graphics (51%) | 56% | today | 47% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 54 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 9% | 12d ago | 10% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 55 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 19d ago | n/a |  |
| 56 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 58% | 9d ago | 57% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 57 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | n/a | 11d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 58 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 59% | 5d ago | 62% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 59 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 50% | 2d ago | 41% |  |
| 60 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 49% | 1d ago | 38% |  |
| 61 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 52% | 3d ago | 83% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 62 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 42% | 22d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 63 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 58% | today | 53% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 64 | [ ] | Counter-Strike: Condition Zero (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 54% | 1d ago | 50% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 65 | [ ] | Overwatch® (STEAM) | 10 | 15 | 67% (since fix) | Does not open (67%) | 52% | today | 50% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 66 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | n/a | 58d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 67 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 14 | 20 | 70% (last 20) | Does not open (84%) | n/a | 1d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 68 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 11d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 69 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 27% | today | 10% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 70 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (36%) | n/a | today | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 71 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 13d ago | n/a |  |
| 72 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 20d ago | n/a |  |
| 73 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | n/a | 10d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 74 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 8d ago | n/a |  |
| 75 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 40% | 16d ago | n/a |  |
| 76 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 55% | 16d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 77 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 78 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 11d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 79 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | n/a | 23d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 80 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 9d ago | n/a |  |
| 81 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 12d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 82 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 83 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 44% | 3d ago | n/a |  |
| 84 | [ ] | Human Fall Flat (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 52% | 1d ago | n/a |  |
| 85 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 45% | 9d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 86 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 42% | 4d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 87 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 58% | 11d ago | n/a |  |
| 88 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 16d ago | n/a |  |
| 89 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 24d ago | n/a |  |
| 90 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 13d ago | n/a |  |
| 91 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 11d ago | n/a |  |
| 92 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 55% | 28d ago | n/a |  |
| 93 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | 55% | 6d ago | n/a |  |
| 94 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | n/a | 13d ago | n/a |  |
| 95 | [ ] | Shadow of the Tomb Raider: Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (67%) | 58% | 2d ago | 44% |  |

## Fix shipped, waiting for ratings (13)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 1d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Assassin's Creed II (STEAM) | n/a | 5 | 4 | 2d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 4 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 13d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 5 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 4d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 6 | South Park The Fractured But Whole (STEAM) | n/a | 9 | 9 | 1d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 7 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 9 | 9 | today | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 8 | Rayman Legends (STEAM) | n/a | 9 | 9 | 5d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 9 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 16d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 10 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 31d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 11 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 3 | 2 | 1d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 12 | XCOM: Enemy Unknown (STEAM) | n/a | 5 | 2 | 3d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 13 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 8d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (246)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto V Legacy (STEAM) | 169 | 228 | 74% (since fix) | Does not open (86%) | 85% | today | 85% |  |
| 2 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 47 | 72 | 65% (14d) | Does not open (59%) | 94% | today | 93% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 45 | 59 | 76% (14d) | Does not open (57%) | 85% | today | 78% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 53 | 97 | 55% (since fix) | Does not open (43%) | 80% | today | 70% |  |
| 5 | [ ] | Batman: Arkham City GOTY (STEAM) | 38 | 72 | 53% (14d) | Does not open (69%) | 73% | today | 62% |  |
| 6 | [ ] | Terraria (STEAM) | 38 | 66 | 58% (14d) | Does not open (53%) | 62% | today | 70% |  |
| 7 | [ ] | Baldur's Gate 3 (STEAM) | 38 | 61 | 62% (14d) | Does not open (71%) | 80% | today | 81% |  |
| 8 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 37 | 57 | 65% (14d) | Does not open (50%) | 74% | today | 78% |  |
| 9 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 35 | 57 | 61% (14d) | Does not open (74%) | 87% | today | 85% |  |
| 10 | [ ] | Valheim (STEAM) | 97 | 171 | 57% (since fix) | Does not open (51%) | 78% | today | 78% |  |
| 11 | [ ] | Resident Evil 2 (STEAM) | 26 | 48 | 54% (14d) | Does not open (59%) | 82% | today | 78% |  |
| 12 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 24 | 27 | 89% (14d) | Does not open (49%) | 90% | today | 93% |  |
| 13 | [ ] | Call of Duty: Black Ops III (STEAM) | 23 | 38 | 61% (14d) | Does not open (81%) | 75% | today | 69% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 21 | 100% (14d) | Does not open (89%) | 83% | today | 85% |  |
| 15 | [ ] | Devil May Cry 5 (STEAM) | 20 | 32 | 63% (14d) | Does not open (86%) | 68% | today | 66% |  |
| 16 | [ ] | Fallout: New Vegas (EPIC) | 20 | 21 | 95% (14d) | Does not open (66%) | 82% | 2d ago | 77% |  |
| 17 | [ ] | Assassin's Creed (STEAM) | 19 | 35 | 54% (14d) | Controller issues (66%) | 84% | today | 88% |  |
| 18 | [ ] | Lethal Company (STEAM) | 18 | 27 | 67% (14d) | Does not open (60%) | 82% | today | 76% |  |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 73 | 119 | 61% (since fix) | Does not open (68%) | 68% | today | 72% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | ASTRONEER (STEAM) | 17 | 33 | 52% (14d) | Does not open (63%) | 81% | today | 78% |  |
| 21 | [ ] | War Thunder (STEAM) | 17 | 22 | 77% (14d) | Does not open (93%) | 64% | today | 65% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 22 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 16 | 29 | 55% (14d) | Does not open (47%) | 80% | today | 73% |  |
| 23 | [ ] | ROB RUN (STEAM) | 16 | 31 | 52% (14d) | Does not open (78%) | 76% | today | 73% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 24 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 16 | 23 | 70% (14d) | Does not open (72%) | 70% | today | 73% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 25 | [ ] | Grand Theft Auto V (EPIC) | 16 | 21 | 76% (14d) | Does not open (88%) | 87% | 4d ago | 85% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 26 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 18 | 20 | 90% (last 20) | Does not open (75%) | 93% | 1d ago | 90% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 27 | [ ] | Dead Island Definitive Edition (STEAM) | 15 | 23 | 65% (14d) | Does not open (59%) | 89% | today | 94% |  |
| 28 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 21 | 67% (14d) | Does not open (73%) | 65% | 2d ago | 48% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 29 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 14 | 25 | 56% (14d) | Does not open (71%) | 76% | today | 89% |  |
| 30 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 14 | 23 | 61% (14d) | Does not open (86%) | 64% | today | 48% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 31 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (54%) | 94% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 32 | [ ] | Team Fortress 2 (STEAM) | 13 | 25 | 52% (14d) | Does not open (66%) | 73% | today | 68% |  |
| 33 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 73% | today | 68% |  |
| 34 | [ ] | Caves of Qud (STEAM) | 12 | 24 | 50% (14d) | Does not open (76%) | 91% | today | 95% |  |
| 35 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 84% | today | 56% (drop) |  |
| 36 | [ ] | Garry's Mod (STEAM) | 36 | 60 | 60% (since fix) | Does not open (83%) | 66% | today | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 37 | [ ] | 7 Days to Die (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 87% | 1d ago | 87% |  |
| 38 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 81% | 2d ago | 76% |  |
| 39 | [ ] | Catherine Classic (STEAM) | 17 | 20 | 85% (last 20) | No graphics (37%) | 86% | today | 89% |  |
| 40 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 11 | 20 | 55% (last 20) | Does not open (39%) | 74% | today | 77% |  |
| 41 | [ ] | Resident Evil 3 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 88% | 1d ago | 87% |  |
| 42 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 62% | 2d ago | 35% (drop) |  |
| 43 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 84% | 1d ago | 89% |  |
| 44 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 31 | 59 | 53% (since fix) | Does not open (69%) | 86% | 2d ago | 89% |  |
| 45 | [ ] | Castlevania Anniversary Collection (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 62% | today | 37% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 46 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (61%) | 61% | 1d ago | 67% |  |
| 47 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 72% | 2d ago | 67% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 48 | [ ] | Hello Kitty Island Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 69% | today | 61% |  |
| 49 | [ ] | DREDGE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (83%) | 70% | 2d ago | 48% (drop) | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 50 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 71% | 2d ago | 76% |  |
| 51 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 78% | 2d ago | 78% |  |
| 52 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 93% | today | 97% |  |
| 53 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 96% | 3d ago | 92% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 54 | [ ] | Control Ultimate Edition (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 85% | 1d ago | 79% |  |
| 55 | [ ] | Last Epoch (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 62% | 1d ago | 59% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 56 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 81% | today | 79% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 57 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 85% | 8d ago | 72% |  |
| 58 | [ ] | Quake (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 72% | today | 71% |  |
| 59 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 86% | 3d ago | 88% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 60 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 4d ago | n/a |  |
| 61 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (97%) | 77% | today | 79% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 62 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (60%) | 82% | 5d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 63 | [ ] | SurrounDead (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (72%) | 82% | 3d ago | 90% |  |
| 64 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 60% | 2d ago | 68% |  |
| 65 | [ ] | How to Fish (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 80% | 2d ago | 73% |  |
| 66 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (49%) | 67% | 3d ago | 65% |  |
| 67 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 80% | 1d ago | 84% |  |
| 68 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 82% | 2d ago | 88% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 69 | [ ] | Crypt of the NecroDancer (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 84% | today | 77% |  |
| 70 | [ ] | Alabaster Dawn (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (41%) | 69% | today | 61% |  |
| 71 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (43%) | 67% | today | 46% (drop) |  |
| 72 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (93%) | 91% | 4d ago | 79% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 73 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 91% | 1d ago | 92% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 74 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 20d ago | n/a |  |
| 75 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 60% | 2d ago | 64% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 76 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (72%) | 68% | 9d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 77 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 60% | 3d ago | 80% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 78 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 90% | today | 89% |  |
| 79 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 86% | 4d ago | 73% |  |
| 80 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 64% | 3d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 81 | [ ] | Until Then (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 77% | 1d ago | 87% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 82 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 60% | today | 32% (drop) |  |
| 83 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 74% | 1d ago | n/a |  |
| 84 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (63%) | 89% | 2d ago | 95% |  |
| 85 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 77% | 15d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 86 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 12 | 20 | 60% (last 20) | Does not open (54%) | 77% | 2d ago | 61% |  |
| 87 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (56%) | 61% | 2d ago | 51% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 88 | [ ] | Milki Delivery (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 88% | today | 91% |  |
| 89 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 29 | 52% (since fix) | Controller issues (74%) | 88% | 4d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 90 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 89% | today | n/a |  |
| 91 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 93% | 6d ago | 93% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 92 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 79% | 6d ago | 73% |  |
| 93 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (94%) | 90% | 7d ago | 92% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 94 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (87%) | 60% | 11d ago | 75% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 95 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 10 | 20 | 50% (last 20) | Does not open (85%) | 80% | 1d ago | 73% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 96 | [ ] | Disgaea 5 Complete (STEAM) | 17 | 20 | 85% (last 20) | Does not open (74%) | 82% | 1d ago | 89% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 97 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (71%) | 64% | 5d ago | 14% (drop) |  |
| 98 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 64% | 2d ago | n/a |  |
| 99 | [ ] | Delver (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 92% | 1d ago | n/a |  |
| 100 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (65%) | 93% | 1d ago | 95% |  |
| 101 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 81% | 5d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 102 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 75% | 10d ago | 75% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 103 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 82% | 7d ago | n/a |  |
| 104 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 64% | 19d ago | 45% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 105 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 77% | today | 83% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 106 | [ ] | Gambonanza (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 95% | 4d ago | 100% |  |
| 107 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 69% | 4d ago | 53% |  |
| 108 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (87%) | 83% | today | 88% |  |
| 109 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 92% | today | 94% |  |
| 110 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 60% | today | 33% (drop) |  |
| 111 | [ ] | Street Fighter™ 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 82% | today | 84% |  |
| 112 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 68% | 1d ago | 86% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 113 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (61%) | 81% | 3d ago | 63% |  |
| 114 | [ ] | Fate/stay night REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 98% | today | 90% |  |
| 115 | [ ] | MapleStory (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 75% | today | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 116 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (65%) | 83% | 9d ago | 86% |  |
| 117 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (42%) | 82% | today | 79% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 118 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (90%) | 67% | 24d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 119 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 67% | 10d ago | 70% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 120 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 68% | 11d ago | 56% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 121 | [ ] | Sable (EPIC) | 12 | 20 | 60% (last 20) | No graphics (47%) | 89% | today | 100% |  |
| 122 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 71% | 6d ago | 65% |  |
| 123 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 77% | 10d ago | 61% |  |
| 124 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 75% | 5d ago | 76% |  |
| 125 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 79% | 4d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 126 | [ ] | LET IT DIE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 75% | 2d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 127 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 69% | today | 83% |  |
| 128 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (61%) | 77% | 1d ago | 86% |  |
| 129 | [ ] | Darksiders Warmastered Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 94% | 2d ago | 95% |  |
| 130 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 65% | 2d ago | 52% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 131 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (67%) | 73% | 2d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 132 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (67%) | 86% | 1d ago | 86% |  |
| 133 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 91% | 5d ago | 91% |  |
| 134 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 89% | 1d ago | 93% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 135 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 90% | 2d ago | 88% |  |
| 136 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 67% | 16d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 137 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 95% | 9d ago | 93% |  |
| 138 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 61% | 7d ago | 52% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 139 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (88%) | 92% | 2d ago | 90% |  |
| 140 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 81% | today | 80% |  |
| 141 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 5d ago | 100% |  |
| 142 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 90% | 8d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 143 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 71% | 4d ago | 92% |  |
| 144 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 73% | 2d ago | 69% |  |
| 145 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 62% | 3d ago | 86% |  |
| 146 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 72% | 34d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 147 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (38%) | 94% | today | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 148 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 64% | 8d ago | 60% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 149 | [ ] | Gothic 1 Classic (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 76% | today | 77% |  |
| 150 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 92% | 14d ago | n/a |  |
| 151 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 82% | 1d ago | 83% |  |
| 152 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 67% | 3d ago | n/a |  |
| 153 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 68% | 5d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 154 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (52%) | 67% | 2d ago | 69% |  |
| 155 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 77% | 13d ago | 73% |  |
| 156 | [ ] | Sonic Lost World (STEAM) | 10 | 20 | 50% (last 20) | No graphics (74%) | 97% | 1d ago | 91% | [#513](https://github.com/GameNative/gamenative-compat/issues/513) |
| 157 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 86% | today | 85% |  |
| 158 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 62% | 20d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 159 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 74% | 4d ago | 73% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 160 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 90% | 1d ago | 73% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 161 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 77% | 5d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 162 | [ ] | Cat Quest II (EPIC) | 11 | 20 | 55% (last 20) | No graphics (42%) | 66% | 1d ago | 46% (drop) |  |
| 163 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 91% | 17d ago | 91% | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 164 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 81% | 5d ago | n/a |  |
| 165 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 84% | 1d ago | 88% |  |
| 166 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | 61% | 6d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 167 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 91% | 6d ago | n/a |  |
| 168 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 93% | 10d ago | 94% |  |
| 169 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 20 | 70% (last 20) | Does not open (50%) | 85% | 3d ago | 80% |  |
| 170 | [ ] | DAEMON X MACHINA (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 64% | 2d ago | 45% |  |
| 171 | [ ] | Ratatan (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 89% | 4d ago | 93% |  |
| 172 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 71% | 7d ago | n/a |  |
| 173 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 69% | 21d ago | n/a |  |
| 174 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 80% | today | 78% |  |
| 175 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 81% | 5d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 176 | [ ] | Trailmakers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (43%) | 93% | 3d ago | 93% |  |
| 177 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (63%) | 93% | 2d ago | 82% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 178 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (62%) | 100% | 12d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 179 | [ ] | Capcom Arcade Stadium (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 93% | today | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 180 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 73% | 1d ago | 78% |  |
| 181 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 24d ago | n/a |  |
| 182 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 75% | 5d ago | n/a |  |
| 183 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 76% | 4d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 184 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 60% | 16d ago | n/a |  |
| 185 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 73% | today | 66% |  |
| 186 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 61% | 11d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 187 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (40%) | 71% | 2d ago | 85% |  |
| 188 | [ ] | Metro: Last Light Complete Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (43%) | 61% | today | 73% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 189 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 87% | 4d ago | n/a |  |
| 190 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 75% | 5d ago | 69% |  |
| 191 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 62% | 6d ago | 58% |  |
| 192 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 73% | 2d ago | 76% |  |
| 193 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 92% | 9d ago | 96% |  |
| 194 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (73%) | 85% | 3d ago | 73% | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 195 | [ ] | Ultimate Custom Night (STEAM) | 11 | 20 | 55% (last 20) | No graphics (67%) | 65% | 3d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 196 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 90% | 5d ago | 93% |  |
| 197 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (57%) | 76% | today | 71% |  |
| 198 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 61% | 3d ago | 71% |  |
| 199 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 11d ago | 79% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 200 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 65% | 10d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 201 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (54%) | 88% | today | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 202 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 90% | 8d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 203 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (46%) | 96% | 6d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 204 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 60% | 9d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 205 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 87% | 9d ago | 83% |  |
| 206 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | 8d ago | n/a |  |
| 207 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 62% | 7d ago | 64% |  |
| 208 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 69% | 4d ago | n/a |  |
| 209 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 90% | 6d ago | 88% |  |
| 210 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 95% | 4d ago | 94% |  |
| 211 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (83%) | 68% | 10d ago | 76% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 212 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 13 | 20 | 65% (last 20) | No graphics (46%) | 76% | today | 75% |  |
| 213 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 100% | 22d ago | n/a |  |
| 214 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 73% | 4d ago | n/a |  |
| 215 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 69% | today | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 216 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 61% | 6d ago | 63% |  |
| 217 | [ ] | Injustice™ 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 68% | 1d ago | 58% |  |
| 218 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 77% | 2d ago | n/a |  |
| 219 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 83% | 12d ago | n/a |  |
| 220 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (59%) | 65% | today | 61% |  |
| 221 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 85% | 9d ago | n/a |  |
| 222 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 82% | 8d ago | 80% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 223 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 76% | 4d ago | 77% |  |
| 224 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 67% | 5d ago | 50% |  |
| 225 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 91% | 10d ago | 92% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 226 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (55%) | 60% | 11d ago | n/a |  |
| 227 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 81% | 3d ago | 62% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 228 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (77%) | 92% | 11d ago | n/a |  |
| 229 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (73%) | 60% | 6d ago | 67% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 230 | [ ] | Sol Cesto (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 60% | today | n/a |  |
| 231 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 90% | 6d ago | n/a |  |
| 232 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 67% | 4d ago | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 233 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (58%) | 83% | 1d ago | n/a |  |
| 234 | [ ] | Assault Android Cactus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 71% | today | n/a |  |
| 235 | [ ] | Killing Floor (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (100%) | 79% | 1d ago | 75% |  |
| 236 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 83% | 1d ago | 92% |  |
| 237 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 88% | 1d ago | 83% |  |
| 238 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | 9d ago | n/a |  |
| 239 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (64%) | 64% | 1d ago | n/a |  |
| 240 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 91% | 4d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 241 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (44%) | 76% | 3d ago | 70% | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 242 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 73% | 18d ago | n/a |  |
| 243 | [ ] | Football Manager 26 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 76% | 3d ago | 85% |  |
| 244 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 91% | 2d ago | 93% |  |
| 245 | [ ] | Beatblock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | 91% | today | 92% |  |
| 246 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 66% | 3d ago | 62% |  |

## Recently recovered (176)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 798 | 2026-12-04 | 1053 | 76% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 276 | 2026-12-17 | 479 | 62% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 257 | 68% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 169 | 2026-12-04 | 389 | 80% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Welcome to Elderfield (STEAM) | 149 | 2026-12-08 | 204 | 52% |  |
| 6 | [x] | DREDGE (EPIC) | 142 | 2026-12-06 | 182 | 70% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 7 | [x] | Metro 2033 Redux (STEAM) | 133 | 2026-12-09 | 252 | 63% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [x] | Garry's Mod (STEAM) | 130 | 2026-12-14 | 193 | 66% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Hogwarts Legacy (STEAM) | 115 | 2026-12-03 | 175 | 53% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 10 | [x] | Euro Truck Simulator 2 (STEAM) | 95 | 2026-11-23 | 180 | 64% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 11 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 89 | 2026-11-29 | 171 | 81% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 12 | [x] | Catherine Classic (STEAM) | 85 | 2026-12-04 | 148 | 86% |  |
| 13 | [x] | OMORI (STEAM) | 80 | 2026-12-07 | 115 | 41% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 14 | [x] | Sonic Adventure™ 2  (STEAM) | 74 | 2026-12-18 | 125 | 30% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 15 | [x] | Bully: Scholarship Edition (STEAM) | 72 | 2026-12-11 | 206 | 56% |  |
| 16 | [x] | Horizon Chase Turbo (EPIC) | 72 | 2026-12-03 | 199 | 64% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 17 | [x] | BioShock Remastered (EPIC) | 69 | 2026-12-14 | 110 | 68% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 18 | [x] | Cry of Fear (STEAM) | 68 | 2026-12-16 | 108 | 67% |  |
| 19 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 67 | 2026-11-23 | 89 | 80% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 20 | [x] | Pathogenic (STEAM) | 66 | 2026-12-07 | 182 | 71% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 21 | [x] | Counter-Strike (STEAM) | 64 | 2026-12-13 | 141 | 46% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 22 | [x] | Transistor (STEAM) | 59 | 2026-12-03 | 69 | 46% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 23 | [x] | Peggle Deluxe (STEAM) | 56 | 2026-12-17 | 81 | 60% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 24 | [x] | Last Epoch (STEAM) | 55 | 2026-12-18 | 81 | 62% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 25 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 122 | 86% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 26 | [x] | Bloodstained: Ritual of the Night (EPIC) | 54 | 2026-12-08 | 103 | 65% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 27 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 66 | 81% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 28 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 60 | 75% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 29 | [x] | Fallout: New Vegas PCR (STEAM) | 52 | 2026-11-20 | 84 | 74% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 30 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 51 | 2026-12-08 | 80 | 82% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 31 | [x] | GRID (STEAM) | 51 | 2026-11-21 | 77 | 50% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 32 | [x] | FINAL FANTASY XIII (STEAM) | 50 | 2026-11-22 | 311 | 70% |  |
| 33 | [x] | Castlevania Anniversary Collection (EPIC) | 50 | 2026-12-16 | 102 | 62% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 34 | [x] | POSTAL 2 (STEAM) | 49 | 2026-12-13 | 99 | 63% |  |
| 35 | [x] | Hi-Fi RUSH (STEAM) | 47 | 2026-12-12 | 82 | 61% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 36 | [x] | Until Then (STEAM) | 47 | 2026-12-10 | 76 | 77% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 37 | [x] | Sifu (EPIC) | 44 | 2026-12-11 | 96 | 70% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 38 | [x] | Absolute Drift (EPIC) | 43 | 2026-12-05 | 179 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 43 | 2026-11-25 | 57 | 81% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 40 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 79 | 62% |  |
| 41 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 41 | 2026-12-03 | 74 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 42 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 40 | 2026-11-29 | 59 | 68% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 43 | [x] | Watch_Dogs 2 (STEAM) | 39 | 2026-11-30 | 59 | 90% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 44 | [x] | Necesse (STEAM) | 39 | 2026-11-22 | 49 | 72% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 45 | [x] | Watch_Dogs (STEAM) | 37 | 2026-12-13 | 60 | 52% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 46 | [x] | DOOM 64 (EPIC) | 35 | 2026-12-18 | 99 | 60% |  |
| 47 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 70 | 78% |  |
| 48 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 55 | 70% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 49 | [x] | Saints Row: The Third (STEAM) | 35 | 2026-12-16 | 35 | 67% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 50 | [x] | A Plague Tale: Innocence (EPIC) | 33 | 2026-12-16 | 49 | 61% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 51 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 73 | 86% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 52 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 56 | 63% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 53 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 76 | 81% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 54 | [x] | Borderlands GOTY (STEAM) | 30 | 2026-12-07 | 40 | 60% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 55 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 117 | 57% |  |
| 56 | [x] | Mortal Kombat Komplete Edition (STEAM) | 29 | 2026-12-16 | 75 | 68% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 57 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 51 | 65% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 58 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 40 | 90% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 59 | [x] | Trackmania (STEAM) | 28 | 2026-12-17 | 50 | 56% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 60 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 35 | 64% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 61 | [x] | Sable (EPIC) | 27 | 2026-11-29 | 54 | 89% |  |
| 62 | [x] | HELLDIVERS™ (STEAM) | 27 | 2026-12-16 | 39 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 63 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 26 | 2026-12-18 | 40 | 60% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 64 | [x] | METAL SLUG 3 (STEAM) | 25 | 2026-11-24 | 39 | 75% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 65 | [x] | Supermarket Together (STEAM) | 25 | 2026-11-18 | 32 | 81% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 66 | [x] | Breathedge (STEAM) | 24 | 2026-11-23 | 43 | 91% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 67 | [x] | Deliver At All Costs (EPIC) | 24 | 2026-12-16 | 41 | 68% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 68 | [x] | Dead Island 2 (EPIC) | 24 | 2026-12-16 | 38 | 64% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 69 | [x] | One More Lawn (STEAM) | 24 | 2026-12-14 | 34 | 61% |  |
| 70 | [x] | A Plague Tale: Innocence (STEAM) | 24 | 2026-12-05 | 27 | 79% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 71 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 23 | 2026-12-18 | 92 | 60% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 72 | [x] | Alien: Isolation (EPIC) | 23 | 2026-12-06 | 57 | 86% |  |
| 73 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 37 | 57% |  |
| 74 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 71 | 94% |  |
| 75 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 77% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 76 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 38 | 62% |  |
| 77 | [x] | Romestead (STEAM) | 22 | 2026-12-18 | 33 | 61% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 78 | [x] | Opus Magnum (STEAM) | 22 | 2026-12-05 | 32 | 91% |  |
| 79 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 80 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 30 | 64% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 81 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 22 | 2026-12-10 | 28 | 73% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 82 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 22 | 2026-11-19 | 24 | 72% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 83 | [x] | Elite Dangerous (STEAM) | 22 | 2026-12-18 | 23 | 67% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 84 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 53 | 46% |  |
| 85 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 21 | 2026-12-16 | 52 | 64% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 86 | [x] | Flotsam (EPIC) | 21 | 2026-11-20 | 47 | 64% |  |
| 87 | [x] | Chained Echoes (GOG) | 21 | 2026-12-17 | 44 | 48% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 88 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 77% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 89 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 90% |  |
| 90 | [x] | STAR WARS™ Republic Commando (STEAM) | 20 | 2026-12-16 | 22 | 90% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 91 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 92 | [x] | Saints Row IV Re-Elected (EPIC) | 19 | 2026-12-08 | 54 | 92% |  |
| 93 | [x] | MudRunner (EPIC) | 19 | 2026-12-11 | 39 | 64% |  |
| 94 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 19 | 2026-12-11 | 31 | 56% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 95 | [x] | Metro: Last Light Complete Edition (STEAM) | 19 | 2026-12-16 | 28 | 61% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 96 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 78% |  |
| 97 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-05 | 33 | 64% |  |
| 98 | [x] | Sol Cesto (STEAM) | 18 | 2026-12-08 | 32 | 60% |  |
| 99 | [x] | CrossCode (GOG) | 18 | 2026-12-16 | 29 | 100% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 100 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 53% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 101 | [x] | Half-Life: Blue Shift (STEAM) | 18 | 2026-12-18 | 22 | 62% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 102 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 67% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 103 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 37 | 67% |  |
| 104 | [x] | Ultimate Custom Night (STEAM) | 17 | 2026-11-29 | 30 | 65% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 105 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 106 | [x] | Darksiders (STEAM) | 17 | 2026-12-16 | 27 | 67% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 107 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 24 | 84% |  |
| 108 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 23 | 75% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 109 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 49 | 72% |  |
| 110 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 34 | 58% |  |
| 111 | [x] | Faster Than Light (EPIC) | 16 | 2026-12-17 | 29 | n/a |  |
| 112 | [x] | Delver (STEAM) | 16 | 2026-12-05 | 29 | 92% |  |
| 113 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 77% |  |
| 114 | [x] | My Summer Car (STEAM) | 16 | 2026-12-16 | 28 | 62% |  |
| 115 | [x] | Look Outside (GOG) | 16 | 2026-11-29 | 24 | 73% |  |
| 116 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 117 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 118 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 93% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 119 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 35 | 25% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 120 | [x] | DEAD OR ALIVE 6 (STEAM) | 15 | 2026-12-18 | 33 | 64% |  |
| 121 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 73% |  |
| 122 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-14 | 24 | 69% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 123 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 124 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 125 | [x] | Hood Warfare 2 (STEAM) | 15 | 2026-12-17 | 22 | 69% |  |
| 126 | [x] | Maneater (STEAM) | 15 | 2026-11-29 | 21 | 65% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 127 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 74% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 128 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 129 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 45 | 72% |  |
| 130 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 35 | 40% |  |
| 131 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 14 | 2026-12-09 | 29 | 61% |  |
| 132 | [x] | Metro 2033 (STEAM) | 14 | 2026-11-29 | 29 | 69% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 133 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 134 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 2026-12-09 | 23 | 85% |  |
| 135 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 136 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 88% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 137 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 138 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 139 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 140 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 35 | 81% |  |
| 141 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 92% |  |
| 142 | [x] | Brothers - A Tale of Two Sons (EPIC) | 13 | 2026-12-16 | 23 | 60% |  |
| 143 | [x] | Katana ZERO (GOG) | 13 | 2026-12-18 | 23 | 60% |  |
| 144 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 145 | [x] | Dark Sector (STEAM) | 13 | 2026-12-04 | 20 | 90% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 146 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 147 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 148 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 90% |  |
| 149 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 22 | 77% |  |
| 150 | [x] | Gloomwood (STEAM) | 12 | 2026-12-08 | 21 | 64% |  |
| 151 | [x] | MEGA MAN X DiVE Offline (STEAM) | 12 | 2026-12-16 | 21 | 61% |  |
| 152 | [x] | Hotline Miami (GOG) | 12 | 2026-11-18 | 20 | 79% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 153 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 154 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 155 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 76% |  |
| 156 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 157 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 25 | 100% |  |
| 158 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | n/a |  |
| 159 | [x] | Football Manager 2024 (EPIC) | 11 | 2026-12-10 | 24 | 38% |  |
| 160 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 24 | 61% |  |
| 161 | [x] | Hitman: Absolution (GOG) | 11 | 2026-12-14 | 23 | 82% |  |
| 162 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 163 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 69% |  |
| 164 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 165 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 33 | 75% |  |
| 166 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 167 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | 91% |  |
| 168 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 21 | 29% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 169 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 170 | [x] | Strider (STEAM) | 9 | 2026-11-20 | 23 | 73% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 171 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 172 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 173 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 20 | n/a |  |
| 174 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 175 | [x] | Styx: Master of Shadows (EPIC) | 7 | 2026-11-23 | 20 | 50% |  |
| 176 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 20 | 82% |  |
