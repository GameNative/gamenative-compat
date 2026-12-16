# GameNative compatibility worklist

Generated: `2026-12-16T04:15:11.769Z` · Ratings since: `2026-09-17T04:15:11.769Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 89 |
| Probably does not work | 100 |
| Fix shipped, waiting for ratings | 14 |
| First launch fails | 252 |
| Mixed | 402 |
| Works | 991 |
| Total | 1848 |

## Does not work (89)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 356 | 468 | 76% (since fix) | Does not open (89%) | 58% | today | 63% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 44 | 47 | 94% (since fix) | Does not open (87%) | 55% | 1d ago | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | RimWorld (STEAM) | 41 | 41 | 100% (14d) | Does not open (67%) | 44% | today | 19% (drop) | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | Dead by Daylight (STEAM) | 32 | 40 | 80% (since fix) | Does not open (81%) | 51% | today | 52% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 5 | [x] 2026-10-18 | Project Zomboid (STEAM) | 98 | 114 | 86% (since fix) | Does not open (70%) | 31% | today | 36% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 6 | [ ] | Silver Palace (EPIC) | 22 | 23 | 96% (14d) | Does not open (100%) | 17% | today | 14% |  |
| 7 | [ ] | Path of Exile 2 (STEAM) | 21 | 29 | 72% (14d) | Does not open (68%) | 50% | today | 47% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 8 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 17 | 20 | 85% (last 20) | Does not open (84%) | 47% | 1d ago | 47% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 9 | [ ] | VRChat (STEAM) | 17 | 21 | 81% (since fix) | Does not open (84%) | 30% | 1d ago | 36% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 10 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 38% | 2d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 11 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 51% | 4d ago | 53% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 12 | [ ] | Phasmophobia (STEAM) | 18 | 20 | 90% (last 20) | Does not open (76%) | 34% | today | 37% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 13 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 43% | today | 38% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 14 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 12 | 16 | 75% (since fix) | Controller issues (52%) | 48% | 1d ago | 50% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 15 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 28% | 4d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 16 | [ ] | Bloons TD 6 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 43% | today | 30% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 17 | [ ] | Borderlands 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (75%) | 53% | 1d ago | 65% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 18 | [ ] | Hogwarts Legacy (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 45% | today | 18% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 19 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (89%) | 35% | 2d ago | 40% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 20 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 45% | 2d ago | 36% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 21 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 9% | 4d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 22 | [ ] | Mafia II (Classic) (STEAM) | 15 | 20 | 75% (last 20) | Does not open (77%) | 24% | today | 17% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 23 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 31% | 3d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 24 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 56% | today | 64% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 25 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 49% | 3d ago | 46% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 26 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 31% | 5d ago | 22% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 27 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (71%) | 52% | 7d ago | 40% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 28 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 15% | 9d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 29 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 18% | 10d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 30 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 59% | 5d ago | 60% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 31 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 6% | 1d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 32 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (90%) | 51% | 3d ago | 64% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 33 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (87%) | 59% | 9d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 34 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 55% | 2d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 35 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 23% | 3d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 36 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 10% | 6d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 37 | [ ] | Call of Duty: Black Ops II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (87%) | 47% | 2d ago | 43% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 38 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 23% | 3d ago | 26% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 39 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (69%) | 13% | 5d ago | 14% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 40 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 7% | 4d ago | 10% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 41 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (71%) | 10% | 12d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 42 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (66%) | 13% | today | 20% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 43 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 0% | 32d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 44 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 42% | 6d ago | 36% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 45 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (85%) | 0% | 2d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 46 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 54% | 5d ago | 67% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 47 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 46% | 5d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 48 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 38% | 27d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 49 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (95%) | 30% | today | 23% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 50 | [ ] | Slow Roads (STEAM) | 14 | 20 | 70% (last 20) | Does not open (40%) | 32% | today | n/a |  |
| 51 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (80%) | 7% | today | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 52 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (57%) | 0% | 49d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 53 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 10% | 16d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 54 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (92%) | 31% | 6d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 55 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 39% | today | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 56 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 8% | 7d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 57 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 13% | 28d ago | 14% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 58 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 15% | 3d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 59 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 57% | 14d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 60 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (69%) | 18% | 4d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 61 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (57%) | 8% | 14d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 62 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 7% | 5d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 63 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 41% | 4d ago | 21% (drop) | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 64 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (77%) | 21% | 8d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 65 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 23% | 6d ago | 12% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 66 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | 4% | 4d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 67 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (67%) | 12% | 5d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 68 | [ ] | Call of Duty® (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 0% | 1d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 69 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (79%) | 0% | 31d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 70 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 40% | 3d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 71 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 54% | 18d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 72 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (51%) | 51% | today | 46% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 73 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 51% | 25d ago | 47% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 74 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | 3d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 75 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 13% | today | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 76 | [ ] | DNF Duel (EPIC) | 15 | 20 | 75% (last 20) | Does not open (67%) | 41% | today | 17% (drop) | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 77 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (58%) | 46% | 1d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 78 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 11% | 10d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 79 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 33% | 8d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 80 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 19d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 81 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 35% | 2d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 82 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (58%) | 26% | 9d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 83 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 15% | 6d ago | 31% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 84 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 56% | 3d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 85 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 41% | 2d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 86 | [ ] | Arcade Paradise (EPIC) | 15 | 20 | 75% (last 20) | Does not open (83%) | 50% | today | n/a | [#577](https://github.com/GameNative/gamenative-compat/issues/577) |
| 87 | [ ] | FINAL FANTASY VIII (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 53% | 1d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 88 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 58% | 3d ago | 55% | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 89 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 0% | today | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |

## Probably does not work (100)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | BioShock (STEAM) | 53 | 77 | 69% (14d) | Does not open (51%) | 52% | today | 43% |  |
| 2 | [ ] | Terraria (STEAM) | 35 | 64 | 55% (14d) | Does not open (51%) | 59% | today | 68% |  |
| 3 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 4 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 20 | 29 | 69% (14d) | Does not open (58%) | 44% | today | 58% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 5 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 17d ago | n/a |  |
| 6 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 16 | 24 | 67% (14d) | Does not open (79%) | 50% | 1d ago | 66% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 7 | [ ] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 8 | 12 | 67% (since fix) | Does not open (71%) | 59% | today | 51% |  |
| 8 | [ ] | BeamNG.drive (STEAM) | 13 | 23 | 57% (14d) | Does not open (79%) | 59% | today | 48% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 9 | [ ] | The Sims™ 4 (STEAM) | 30 | 52 | 58% (since fix) | Does not open (83%) | 56% | 2d ago | 68% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 10 | [ ] | Saints Row 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (97%) | 39% | today | 43% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 11 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 54% | 3d ago | 56% |  |
| 12 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 29 | 53 | 55% (since fix) | Does not open (70%) | 53% | 3d ago | 67% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 58% | today | 35% (drop) | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 14 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (76%) | 42% | today | 42% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 15 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (60%) | 59% | 5d ago | 40% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 16 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (88%) | 56% | 1d ago | 80% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 17 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 9d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 18 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 24 | 37 | 65% (since fix) | Does not open (71%) | 49% | today | 73% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 19 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (74%) | 59% | 3d ago | 43% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 20 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 43d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 21 | [ ] | Far Cry® 3 (STEAM) | 8 | 15 | 53% (since fix) | Does not open (86%) | 57% | today | 59% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 22 | [ ] | Last Epoch (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 57% | today | 53% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 23 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (67%) | 59% | 1d ago | 28% (drop) |  |
| 24 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 54% | 3d ago | 60% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 25 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | today | n/a |  |
| 26 | [ ] | Max Payne 3 (STEAM) | 12 | 19 | 63% (since fix) | Does not open (88%) | 57% | today | 42% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 27 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | No graphics (45%) | n/a | 25d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 28 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 66d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 29 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | today | n/a |  |
| 30 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 30% | 4d ago | 35% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 31 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 53% | today | 44% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 32 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 32d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 33 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (64%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 34 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 59% | 4d ago | 62% |  |
| 35 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 50d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 36 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 23d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 37 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 15d ago | n/a |  |
| 38 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 19d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 39 | [ ] | DOOM (2016) (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 1d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 40 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 12d ago | n/a |  |
| 41 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 47d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 42 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (53%) | n/a | 3d ago | n/a |  |
| 43 | [ ] | Fallout (STEAM) | 12 | 20 | 60% (last 20) | Does not open (58%) | 48% | 2d ago | 44% |  |
| 44 | [ ] | Chained Echoes (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 52% | 3d ago | 33% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 45 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 17d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 46 | [ ] | Metro Last Light Redux (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 24% | today | 33% |  |
| 47 | [ ] | Super Meat Boy Forever (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 50% | today | 27% (drop) |  |
| 48 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 35d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 49 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (100%) | n/a | 4d ago | n/a |  |
| 50 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 20d ago | n/a |  |
| 51 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | n/a | 7d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 52 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 1d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 53 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | n/a | 12d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 54 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 5% | 10d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 55 | [ ] | Blood West (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 58% | 3d ago | 47% |  |
| 56 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 53% | 19d ago | n/a |  |
| 57 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 17d ago | n/a |  |
| 58 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 14d ago | n/a |  |
| 59 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 48% | today | 38% |  |
| 60 | [ ] | Poker Night 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (91%) | n/a | 4d ago | n/a |  |
| 61 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 17d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 62 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 7d ago | n/a |  |
| 63 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | n/a | 2d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 64 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (87%) | 51% | 1d ago | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 65 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 20% | 9d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 66 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 38% | 20d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 67 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 51% | today | 38% |  |
| 68 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 8d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 69 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (57%) | n/a | 21d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 70 | [ ] | Diablo® IV (STEAM) | 10 | 19 | 53% (since fix) | Does not open (65%) | 56% | 1d ago | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 71 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 56d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 72 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 18d ago | n/a |  |
| 73 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | n/a | 8d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 74 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 59% | 6d ago | 73% |  |
| 75 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 9d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 76 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 38d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 77 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 11d ago | n/a |  |
| 78 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 38% | 14d ago | n/a |  |
| 79 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 48% | 14d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 80 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 21d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 81 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 6d ago | n/a |  |
| 82 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 83 | [ ] | Overwatch® (STEAM) | 9 | 14 | 64% (since fix) | Does not open (59%) | 52% | 2d ago | 45% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 84 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 32% | 8d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 85 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 86 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 9d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 87 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 45% | 7d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 88 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 89 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (59%) | n/a | 10d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 90 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 42% | 1d ago | n/a |  |
| 91 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 41% | 2d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 92 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 14d ago | n/a |  |
| 93 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 9d ago | n/a |  |
| 94 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 22d ago | n/a |  |
| 95 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 11d ago | n/a |  |
| 96 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 12d ago | n/a |  |
| 97 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 10d ago | n/a |  |
| 98 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (40%) | 55% | 4d ago | n/a |  |
| 99 | [ ] | Shadow of the Tomb Raider: Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (67%) | 59% | today | 31% (drop) |  |
| 100 | [ ] | Sort Them Ducks (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (70%) | n/a | 2d ago | n/a |  |

## Fix shipped, waiting for ratings (14)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | today | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Trackmania (STEAM) | n/a | 9 | 1 | 3d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 5 | 4 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 11d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 6 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | 2d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 7 | South Park The Fractured But Whole (STEAM) | n/a | 8 | 8 | 2d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 8 | Rayman Legends (STEAM) | n/a | 9 | 9 | 3d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 8d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 29d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 11 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 14d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 12 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | 6d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 5 | 2 | 1d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 6d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (252)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 63 | 94 | 67% (14d) | Does not open (59%) | 95% | today | 94% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 164 | 223 | 74% (since fix) | Does not open (86%) | 85% | today | 86% |  |
| 3 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 48 | 67 | 72% (14d) | Does not open (56%) | 85% | today | 78% |  |
| 4 | [ ] | Halo: The Master Chief Collection (STEAM) | 48 | 88 | 55% (since fix) | Does not open (44%) | 81% | today | 70% |  |
| 5 | [ ] | MONSTER HUNTER RISE (STEAM) | 39 | 76 | 51% (14d) | Does not open (81%) | 69% | today | 82% |  |
| 6 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 37 | 54 | 69% (14d) | Does not open (50%) | 72% | today | 76% |  |
| 7 | [ ] | Baldur's Gate 3 (STEAM) | 35 | 59 | 59% (14d) | Does not open (71%) | 81% | today | 83% |  |
| 8 | [ ] | Valheim (STEAM) | 88 | 158 | 56% (since fix) | Does not open (50%) | 79% | today | 77% |  |
| 9 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 25 | 28 | 89% (14d) | Does not open (52%) | 89% | today | 92% |  |
| 10 | [ ] | Assassin's Creed (STEAM) | 23 | 40 | 58% (14d) | Controller issues (66%) | 82% | today | 87% |  |
| 11 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 23 | 33 | 70% (14d) | Does not open (72%) | 71% | 2d ago | 76% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 12 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 22 | 37 | 59% (14d) | Does not open (79%) | 87% | today | 85% |  |
| 13 | [ ] | Grand Theft Auto V (EPIC) | 22 | 27 | 81% (14d) | Does not open (89%) | 86% | 2d ago | 84% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 22 | 95% (14d) | Does not open (90%) | 81% | 1d ago | 87% |  |
| 15 | [ ] | Call of Duty: Black Ops III (STEAM) | 20 | 35 | 57% (14d) | Does not open (76%) | 78% | today | 72% |  |
| 16 | [ ] | Fallout: New Vegas (EPIC) | 20 | 21 | 95% (14d) | Does not open (66%) | 84% | today | 80% |  |
| 17 | [ ] | Devil May Cry 5 (STEAM) | 19 | 32 | 59% (14d) | Does not open (85%) | 66% | 1d ago | 64% |  |
| 18 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 96% | 1d ago | 94% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 72 | 116 | 62% (since fix) | Does not open (69%) | 68% | today | 73% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | Lethal Company (STEAM) | 17 | 25 | 68% (14d) | Does not open (63%) | 83% | today | 72% |  |
| 21 | [ ] | War Thunder (STEAM) | 17 | 21 | 81% (14d) | Does not open (93%) | 66% | today | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 22 | [ ] | Red Dead Redemption 2 (STEAM) | 49 | 98 | 50% (since fix) | Does not open (95%) | 83% | today | 84% |  |
| 23 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 16 | 28 | 57% (14d) | Does not open (47%) | 83% | today | 76% |  |
| 24 | [ ] | Dead Island Definitive Edition (STEAM) | 15 | 21 | 71% (14d) | Does not open (59%) | 88% | today | 92% |  |
| 25 | [ ] | ROB RUN (STEAM) | 14 | 28 | 50% (14d) | Does not open (80%) | 75% | today | 73% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 26 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 21 | 67% (14d) | Does not open (73%) | 64% | today | 48% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 27 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 14 | 20 | 70% (last 20) | Does not open (39%) | 75% | today | 80% |  |
| 28 | [ ] | 7 Days to Die (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 88% | today | 88% |  |
| 29 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (77%) | 80% | today | 70% |  |
| 30 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (58%) | 94% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 31 | [ ] | Team Fortress 2 (STEAM) | 12 | 24 | 50% (14d) | Does not open (64%) | 77% | today | 71% |  |
| 32 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 12 | 22 | 55% (14d) | Does not open (77%) | 67% | 1d ago | 53% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 33 | [ ] | Assetto Corsa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (43%) | 83% | today | 83% |  |
| 34 | [ ] | Bread and Fred (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 61% | today | 36% (drop) |  |
| 35 | [ ] | Garry's Mod (STEAM) | 35 | 58 | 60% (since fix) | Does not open (82%) | 62% | today | 67% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 36 | [ ] | Resident Evil 3 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 87% | 3d ago | 86% |  |
| 37 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (35%) | 86% | 5d ago | 91% |  |
| 38 | [ ] | Dead Space (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 71% | today | 69% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 39 | [ ] | One More Lawn (STEAM) | 18 | 20 | 90% (last 20) | Does not open (59%) | 65% | 1d ago | 80% |  |
| 40 | [ ] | DREDGE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (83%) | 69% | today | 52% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 41 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 31 | 59 | 53% (since fix) | Does not open (69%) | 88% | today | 93% |  |
| 42 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 71% | today | 79% |  |
| 43 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 85% | today | 52% (drop) |  |
| 44 | [ ] | Hello Kitty Island Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (80%) | 67% | today | 52% |  |
| 45 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 78% | today | 74% |  |
| 46 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (64%) | 69% | today | 67% |  |
| 47 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 93% | today | 100% |  |
| 48 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 96% | 1d ago | 100% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 49 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 79% | 3d ago | 80% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 50 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (71%) | 63% | today | 35% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 51 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 81% | today | 88% |  |
| 52 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 85% | 6d ago | 71% |  |
| 53 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 86% | 1d ago | 87% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 54 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 62% | today | 50% |  |
| 55 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 90% | 2d ago | n/a |  |
| 56 | [ ] | How to Fish (STEAM) | 10 | 20 | 50% (last 20) | Does not open (45%) | 83% | today | 74% |  |
| 57 | [ ] | SurrounDead (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (72%) | 79% | 1d ago | 86% |  |
| 58 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (62%) | 84% | 3d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 59 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 77% | today | 86% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 60 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (42%) | 79% | 4d ago | 67% |  |
| 61 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (49%) | 63% | 1d ago | 60% |  |
| 62 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 77% | today | 77% |  |
| 63 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 18d ago | n/a |  |
| 64 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (93%) | 89% | 2d ago | 76% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 65 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (72%) | 63% | 7d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 66 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 74% | 6d ago | 81% |  |
| 67 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (79%) | 63% | 4d ago | 62% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 68 | [ ] | Until Then (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 74% | today | 86% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 69 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 87% | 2d ago | n/a |  |
| 70 | [ ] | No, I'm not a Human (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 89% | today | 86% |  |
| 71 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (46%) | 80% | today | 61% |  |
| 72 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 12 | 20 | 60% (last 20) | Does not open (97%) | 78% | 1d ago | 76% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 73 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (95%) | 60% | 1d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 74 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 75% | today | n/a |  |
| 75 | [ ] | Tales of ARISE (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (61%) | 90% | today | 95% |  |
| 76 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (63%) | 88% | 2d ago | 90% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 77 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 98% | 1d ago | 95% |  |
| 78 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 12 | 20 | 60% (last 20) | Does not open (52%) | 77% | today | 53% (drop) |  |
| 79 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 78% | 13d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 80 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 70% | 5d ago | n/a |  |
| 81 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 81% | 1d ago | 73% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 82 | [ ] | Cyberpunk 2077 (GOG) | 11 | 20 | 55% (last 20) | Does not open (68%) | 65% | today | 50% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 83 | [ ] | FINAL FANTASY (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 83% | 2d ago | 84% |  |
| 84 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 29 | 52% (since fix) | Controller issues (74%) | 89% | 2d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 85 | [ ] | Delver (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 93% | today | n/a |  |
| 86 | [ ] | Fate/stay night REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 100% | 3d ago | 94% |  |
| 87 | [ ] | Disgaea 5 Complete (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 86% | today | 92% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 88 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 93% | 4d ago | 92% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 89 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 83% | 4d ago | n/a |  |
| 90 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 84% | 5d ago | 92% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 91 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 69% | 3d ago | 17% (drop) |  |
| 92 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | 75% | 3d ago | 80% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 93 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (65%) | 91% | 1d ago | 94% |  |
| 94 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 79% | 3d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 95 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (63%) | 68% | 8d ago | 71% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 96 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 82% | 5d ago | n/a |  |
| 97 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 62% | 17d ago | 40% (drop) | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 98 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 74% | 2d ago | 54% (drop) |  |
| 99 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 89% | 2d ago | 100% |  |
| 100 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 75% | 10d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 101 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 89% | 3d ago | n/a |  |
| 102 | [ ] | Gambonanza (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 96% | 2d ago | 100% |  |
| 103 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 84% | 5d ago | 90% |  |
| 104 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (61%) | 85% | 1d ago | 63% |  |
| 105 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 83% | 7d ago | 89% |  |
| 106 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 71% | 8d ago | 52% |  |
| 107 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (39%) | 82% | today | 75% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 108 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 76% | 3d ago | 78% |  |
| 109 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 60% | 22d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 110 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 67% | 8d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 111 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 21d ago | n/a |  |
| 112 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 10d ago | n/a |  |
| 113 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 74% | 4d ago | 64% |  |
| 114 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 62% | today | 85% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 115 | [ ] | Darksiders Warmastered Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (84%) | 94% | today | 97% |  |
| 116 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 75% | 2d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 117 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 69% | 9d ago | 69% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 118 | [ ] | LET IT DIE (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 75% | today | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 119 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (52%) | 69% | today | 58% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 120 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 85% | today | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 121 | [ ] | [REDACTED] (EPIC) | 14 | 20 | 70% (last 20) | Does not open (58%) | 62% | today | 36% (drop) |  |
| 122 | [ ] | Street Fighter™ 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | 79% | today | 87% |  |
| 123 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 91% | 3d ago | n/a |  |
| 124 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 89% | today | 85% |  |
| 125 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 67% | 1d ago | 64% |  |
| 126 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 65% | 5d ago | 45% (drop) | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 127 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (88%) | 92% | today | 90% |  |
| 128 | [ ] | Sable (EPIC) | 12 | 20 | 60% (last 20) | No graphics (45%) | 89% | today | 100% |  |
| 129 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 78% | 5d ago | 76% |  |
| 130 | [ ] | Caravan SandWitch (EPIC) | 10 | 20 | 50% (last 20) | Does not open (59%) | 77% | today | 85% |  |
| 131 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 3d ago | n/a |  |
| 132 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 73% | 12d ago | 69% |  |
| 133 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 95% | 7d ago | 92% |  |
| 134 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 13 | 20 | 65% (last 20) | Does not open (77%) | 88% | 1d ago | 89% |  |
| 135 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (53%) | 64% | 1d ago | 82% |  |
| 136 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 80% | 6d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 137 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 71% | 32d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 138 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 67% | 6d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 139 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 72% | 2d ago | 92% |  |
| 140 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 83% | 6d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 141 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 72% | 6d ago | 89% |  |
| 142 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 87% | 12d ago | n/a |  |
| 143 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 89% | 2d ago | 92% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 144 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (58%) | 67% | 3d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 145 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 71% | 10d ago | n/a |  |
| 146 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 68% | today | 67% |  |
| 147 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 80% | 11d ago | n/a |  |
| 148 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (42%) | 95% | 6d ago | 100% | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 149 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 91% | 4d ago | 91% |  |
| 150 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 74% | 1d ago | n/a |  |
| 151 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (50%) | 62% | today | 60% |  |
| 152 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 91% | 15d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 153 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 82% | 3d ago | n/a |  |
| 154 | [ ] | Capcom Arcade Stadium (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 86% | today | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 155 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 79% | 2d ago | 80% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 156 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 61% | 4d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 157 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 93% | 8d ago | 93% |  |
| 158 | [ ] | DAEMON X MACHINA (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 62% | today | n/a |  |
| 159 | [ ] | Ratatan (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 89% | 2d ago | 92% |  |
| 160 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 79% | 3d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 161 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (48%) | 76% | 3d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 162 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 84% | 6d ago | 86% |  |
| 163 | [ ] | Trailmakers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (43%) | 93% | 1d ago | 92% |  |
| 164 | [ ] | Tearscape (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (71%) | 92% | 3d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 165 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 83% | 3d ago | 85% |  |
| 166 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 92% | 4d ago | n/a |  |
| 167 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 20 | 70% (last 20) | Does not open (50%) | 81% | 1d ago | 80% |  |
| 168 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 22d ago | n/a |  |
| 169 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (73%) | 71% | 5d ago | n/a |  |
| 170 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 74% | 2d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 171 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 67% | 7d ago | 67% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 172 | [ ] | Limbus Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 78% | 1d ago | 68% |  |
| 173 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 80% | 3d ago | 76% |  |
| 174 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 93% | 1d ago | 100% |  |
| 175 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (65%) | 93% | today | 82% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 176 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (67%) | 94% | 10d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 177 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 61% | 8d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 178 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 80% | 3d ago | n/a |  |
| 179 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 65% | 3d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 180 | [ ] | Tabletop Simulator (STEAM) | 12 | 20 | 60% (last 20) | Does not open (36%) | 74% | today | 75% |  |
| 181 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (68%) | 78% | 3d ago | 75% |  |
| 182 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 75% | today | 78% |  |
| 183 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (45%) | 72% | 1d ago | 50% (drop) |  |
| 184 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 90% | 7d ago | 95% |  |
| 185 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 60% | 9d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 186 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 84% | 2d ago | n/a |  |
| 187 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 69% | 4d ago | 64% |  |
| 188 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (70%) | 92% | 3d ago | 93% |  |
| 189 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 64% | 1d ago | 71% |  |
| 190 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 80% | 1d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 191 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (54%) | 100% | 3d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 192 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 80% | 9d ago | 75% | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 193 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 74% | 1d ago | 75% |  |
| 194 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 63% | 8d ago | 62% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 195 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 69% | 7d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 196 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 62% | 1d ago | 55% |  |
| 197 | [ ] | Ultimate Custom Night (STEAM) | 11 | 20 | 55% (last 20) | No graphics (62%) | 65% | 1d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 198 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 63% | 5d ago | 67% |  |
| 199 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (80%) | 67% | 8d ago | 82% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 200 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 63% | 8d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 201 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 74% | 12d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 202 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 70% | 2d ago | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 203 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 67% | 2d ago | n/a |  |
| 204 | [ ] | Rustler - Grand Theft Horse (EPIC) | 14 | 20 | 70% (last 20) | Does not open (64%) | 69% | 2d ago | n/a |  |
| 205 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 94% | 6d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 206 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 93% | 4d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 207 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 87% | 7d ago | n/a |  |
| 208 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | 6d ago | n/a |  |
| 209 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 75% | 2d ago | n/a |  |
| 210 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (85%) | 87% | 4d ago | 86% |  |
| 211 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (67%) | 76% | 4d ago | 64% |  |
| 212 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 95% | 2d ago | 92% |  |
| 213 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 79% | today | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 214 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 100% | 20d ago | n/a |  |
| 215 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 62% | 4d ago | 53% |  |
| 216 | [ ] | State of Decay 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 69% | today | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 217 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 67% | 2d ago | n/a |  |
| 218 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 64% | 2d ago | n/a |  |
| 219 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 60% | 9d ago | n/a |  |
| 220 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 75% | today | n/a |  |
| 221 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 88% | 1d ago | 70% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 222 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 83% | 10d ago | n/a |  |
| 223 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 60% | 4d ago | 67% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 224 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 76% | 4d ago | 93% |  |
| 225 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 80% | 4d ago | n/a |  |
| 226 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 83% | 7d ago | n/a |  |
| 227 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 12 | 20 | 60% (last 20) | Does not open (54%) | 85% | 1d ago | n/a |  |
| 228 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (86%) | 80% | 6d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 229 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 81% | 6d ago | 90% | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 230 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 72% | 2d ago | 70% |  |
| 231 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 68% | 3d ago | 47% (drop) |  |
| 232 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 91% | 8d ago | 90% | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 233 | [ ] | CrossCode (GOG) | 11 | 20 | 55% (last 20) | Does not open (82%) | 83% | 1d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 234 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 60% | 9d ago | n/a |  |
| 235 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (77%) | 93% | 9d ago | n/a |  |
| 236 | [ ] | Ace Attorney Investigations Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 89% | 1d ago | 86% |  |
| 237 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | 7d ago | n/a |  |
| 238 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 62% | 2d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 239 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 90% | 2d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 240 | [ ] | Deus Ex™ GOTY Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (44%) | 71% | 1d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 241 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 9d ago | n/a |  |
| 242 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 75% | 8d ago | n/a |  |
| 243 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 79% | 16d ago | n/a |  |
| 244 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 78% | today | 90% |  |
| 245 | [ ] | Football Manager 26 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 78% | 1d ago | 90% |  |
| 246 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 71% | 1d ago | 74% |  |
| 247 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 64% | 11d ago | n/a |  |
| 248 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 89% | 6d ago | 80% |  |
| 249 | [ ] | Horny Villa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 88% | today | 92% |  |
| 250 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 60% | 26d ago | n/a |  |
| 251 | [ ] | Sons Of The Forest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 60% | 1d ago | 50% |  |
| 252 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 76% | 8d ago | 73% |  |

## Recently recovered (180)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 865 | 2026-12-04 | 1122 | 75% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | MONSTER HUNTER RISE (STEAM) | 237 | 2026-11-17 | 510 | 69% |  |
| 3 | [x] | Counter-Strike 2 (STEAM) | 181 | 2026-12-10 | 261 | 68% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 4 | [x] | Buckshot Roulette (STEAM) | 164 | 2026-12-04 | 381 | 78% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | DREDGE (EPIC) | 156 | 2026-12-06 | 197 | 69% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 6 | [x] | Welcome to Elderfield (STEAM) | 154 | 2026-12-08 | 210 | 50% |  |
| 7 | [x] | Metro 2033 Redux (STEAM) | 135 | 2026-12-09 | 259 | 60% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 8 | [x] | Garry's Mod (STEAM) | 135 | 2026-12-14 | 199 | 62% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Hogwarts Legacy (STEAM) | 115 | 2026-12-03 | 174 | 50% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 10 | [x] | Euro Truck Simulator 2 (STEAM) | 95 | 2026-11-23 | 178 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 11 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 94 | 2026-11-29 | 173 | 79% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 12 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 146 | 86% |  |
| 13 | [x] | OMORI (STEAM) | 84 | 2026-12-07 | 121 | 40% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 14 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 79 | 2026-12-09 | 113 | 63% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 15 | [x] | Pathogenic (STEAM) | 73 | 2026-12-07 | 187 | 69% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 16 | [x] | Horizon Chase Turbo (EPIC) | 72 | 2026-12-03 | 200 | 68% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 17 | [x] | BioShock Remastered (EPIC) | 71 | 2026-12-14 | 113 | 63% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 18 | [x] | ROB RUN (STEAM) | 70 | 2026-11-17 | 107 | 75% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 19 | [x] | Bully: Scholarship Edition (STEAM) | 68 | 2026-12-11 | 199 | 49% |  |
| 20 | [x] | Counter-Strike (STEAM) | 68 | 2026-12-13 | 144 | 45% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 21 | [x] | Cry of Fear (STEAM) | 68 | 2026-12-16 | 110 | 63% |  |
| 22 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 67 | 2026-11-23 | 88 | 81% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 23 | [x] | Transistor (STEAM) | 60 | 2026-12-03 | 70 | 43% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 24 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 121 | 80% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 25 | [x] | Bloodstained: Ritual of the Night (EPIC) | 54 | 2026-12-08 | 104 | 64% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 26 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 65 | 79% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 27 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 59 | 75% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 28 | [x] | POSTAL 2 (STEAM) | 52 | 2026-12-13 | 101 | 61% |  |
| 29 | [x] | Fallout: New Vegas PCR (STEAM) | 52 | 2026-11-20 | 84 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 30 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 51 | 2026-12-08 | 80 | 77% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 31 | [x] | GRID (STEAM) | 51 | 2026-11-21 | 74 | 39% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 32 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-16 | 83 | 61% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 33 | [x] | Castlevania Anniversary Collection (EPIC) | 49 | 2026-12-16 | 104 | 63% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 34 | [x] | Hi-Fi RUSH (STEAM) | 48 | 2026-12-12 | 84 | 61% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 35 | [x] | FINAL FANTASY XIII (STEAM) | 47 | 2026-11-22 | 309 | 74% |  |
| 36 | [x] | Until Then (STEAM) | 47 | 2026-12-10 | 75 | 74% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 37 | [x] | Necesse (STEAM) | 45 | 2026-11-22 | 54 | 71% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 38 | [x] | Absolute Drift (EPIC) | 44 | 2026-12-05 | 181 | 88% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 44 | 2026-11-25 | 58 | 76% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 40 | [x] | Sifu (EPIC) | 43 | 2026-12-11 | 97 | 70% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 41 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 78 | 67% |  |
| 42 | [x] | Watch_Dogs (STEAM) | 42 | 2026-12-13 | 65 | 54% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 43 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 41 | 2026-11-29 | 60 | 67% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 44 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 39 | 2026-12-03 | 71 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 45 | [x] | Watch_Dogs 2 (STEAM) | 39 | 2026-11-30 | 55 | 87% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 46 | [x] | Saints Row: The Third (STEAM) | 39 | 2026-12-16 | 39 | 60% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 47 | [x] | Hollow Knight: Silksong (GOG) | 35 | 2026-12-04 | 69 | 80% |  |
| 48 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 55 | 69% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 49 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 76 | 79% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 50 | [x] | Rivals of Aether II (STEAM) | 32 | 2026-12-16 | 47 | 65% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 51 | [x] | Sonic Generations (STEAM) | 32 | 2026-12-03 | 41 | 67% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 52 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 77% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 53 | [x] | Yume Nikki (STEAM) | 31 | 2026-11-20 | 54 | 60% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 54 | [x] | Borderlands GOTY (STEAM) | 31 | 2026-12-07 | 42 | 69% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 55 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 29 | 2026-12-12 | 120 | 55% |  |
| 56 | [x] | River City Girls (EPIC) | 29 | 2026-12-08 | 52 | 69% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 57 | [x] | HELLDIVERS™ (STEAM) | 29 | 2026-12-16 | 41 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 58 | [x] | Alex Kidd in Miracle World DX (EPIC) | 29 | 2026-12-06 | 39 | 83% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 59 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 73 | 62% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 60 | [x] | Sable (EPIC) | 28 | 2026-11-29 | 54 | 89% |  |
| 61 | [x] | Cat Quest (EPIC) | 27 | 2026-12-16 | 64 | 47% |  |
| 62 | [x] | METAL SLUG 3 (STEAM) | 27 | 2026-11-24 | 41 | 79% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 63 | [x] | War Thunder (STEAM) | 27 | 2026-12-12 | 33 | 66% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 64 | [x] | A Plague Tale: Innocence (STEAM) | 26 | 2026-12-05 | 30 | 75% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 65 | [x] | Supermarket Together (STEAM) | 25 | 2026-11-18 | 32 | 79% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 66 | [x] | Alien: Isolation (EPIC) | 24 | 2026-12-06 | 58 | 87% |  |
| 67 | [x] | Deliver At All Costs (EPIC) | 24 | 2026-12-16 | 43 | 67% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 68 | [x] | Breathedge (STEAM) | 24 | 2026-11-23 | 43 | 88% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 69 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 24 | 2026-11-17 | 43 | 72% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 70 | [x] | Dead Island 2 (EPIC) | 24 | 2026-12-16 | 39 | 60% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 71 | [x] | Darksiders (STEAM) | 24 | 2026-12-16 | 35 | 62% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 72 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 37 | 64% |  |
| 73 | [x] | One More Lawn (STEAM) | 23 | 2026-12-14 | 32 | 65% |  |
| 74 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 29 | 85% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 75 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 23 | 2026-11-19 | 25 | 71% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 76 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 72 | 94% |  |
| 77 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 79% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 78 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 67% |  |
| 79 | [x] | Romestead (STEAM) | 22 | 2026-12-08 | 33 | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 80 | [x] | Opus Magnum (STEAM) | 22 | 2026-12-05 | 32 | 92% |  |
| 81 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 69% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 82 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 31 | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 83 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 21 | 2026-12-16 | 53 | 62% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 84 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 21 | 2026-12-11 | 52 | 52% |  |
| 85 | [x] | Flotsam (EPIC) | 21 | 2026-11-20 | 47 | 54% |  |
| 86 | [x] | Plague Inc: Evolved (STEAM) | 21 | 2026-12-09 | 35 | 63% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 87 | [x] | Metro: Last Light Complete Edition (STEAM) | 21 | 2026-12-16 | 27 | 61% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 88 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 78% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 89 | [x] | MudRunner (EPIC) | 20 | 2026-12-11 | 40 | 69% |  |
| 90 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 90% |  |
| 91 | [x] | STAR WARS™ Republic Commando (STEAM) | 20 | 2026-12-16 | 22 | 80% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 92 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 93 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 94 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 19 | 2026-12-11 | 31 | 62% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 95 | [x] | CrossCode (GOG) | 19 | 2026-12-16 | 28 | 83% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 96 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 54 | 89% |  |
| 97 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 43 | 76% |  |
| 98 | [x] | DAEMON X MACHINA (EPIC) | 18 | 2026-12-05 | 34 | 62% |  |
| 99 | [x] | Sol Cesto (STEAM) | 18 | 2026-12-08 | 31 | 64% |  |
| 100 | [x] | Ultimate Custom Night (STEAM) | 18 | 2026-11-29 | 31 | 65% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 101 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 53% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 102 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 20 | 67% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 103 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 38 | 68% |  |
| 104 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 105 | [x] | Lucid Blocks (STEAM) | 17 | 2026-12-16 | 27 | 60% |  |
| 106 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 25 | 83% |  |
| 107 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-16 | 23 | 75% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 108 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-16 | 23 | 80% |  |
| 109 | [x] | GRADIUS origin collection (STEAM) | 17 | 2026-12-13 | 22 | 93% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 110 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 16 | 2026-12-05 | 52 | 77% |  |
| 111 | [x] | Goat Simulator (STEAM) | 16 | 2026-12-09 | 34 | 50% |  |
| 112 | [x] | Delver (STEAM) | 16 | 2026-12-05 | 29 | 93% |  |
| 113 | [x] | No More Heroes (STEAM) | 16 | 2026-12-07 | 29 | 77% |  |
| 114 | [x] | My Summer Car (STEAM) | 16 | 2026-12-16 | 28 | 63% |  |
| 115 | [x] | State of Decay 2 (STEAM) | 16 | 2026-12-14 | 25 | 69% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 116 | [x] | Look Outside (GOG) | 16 | 2026-11-29 | 24 | 67% |  |
| 117 | [x] | [REDACTED] (EPIC) | 16 | 2026-12-14 | 23 | 62% |  |
| 118 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 119 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 120 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 35 | 26% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 121 | [x] | Metro 2033 (STEAM) | 15 | 2026-11-29 | 32 | 72% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 122 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 68% |  |
| 123 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 124 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 125 | [x] | Maneater (STEAM) | 15 | 2026-11-29 | 21 | 63% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 126 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 74% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 127 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 128 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 47 | 70% |  |
| 129 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 34 | 29% |  |
| 130 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 131 | [x] | MEGA MAN X DiVE Offline (STEAM) | 14 | 2026-12-16 | 25 | 62% |  |
| 132 | [x] | Brothers - A Tale of Two Sons (EPIC) | 14 | 2026-12-16 | 24 | 60% |  |
| 133 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 2026-12-09 | 23 | 81% |  |
| 134 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 135 | [x] | Hotline Miami (GOG) | 14 | 2026-11-18 | 22 | 80% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 136 | [x] | Dark Sector (STEAM) | 14 | 2026-12-04 | 21 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 137 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 138 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 69% |  |
| 139 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 140 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 34 | 76% |  |
| 141 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 28 | 87% |  |
| 142 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 13 | 2026-12-09 | 26 | 55% |  |
| 143 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 144 | [x] | Knightica (EPIC) | 13 | 2026-12-16 | 20 | 70% |  |
| 145 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 146 | [x] | Super Monkey Ball Banana Mania (STEAM) | 13 | 2026-12-07 | 20 | 79% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 147 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 148 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 20 | 100% |  |
| 149 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 80% |  |
| 150 | [x] | This War of Mine (STEAM) | 12 | 2026-11-17 | 28 | 76% |  |
| 151 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 22 | 75% |  |
| 152 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 153 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 154 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 72% |  |
| 155 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 156 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 25 | 100% |  |
| 157 | [x] | Mini Metro (STEAM) | 11 | 2026-11-16 | 25 | 81% |  |
| 158 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | n/a |  |
| 159 | [x] | Strider (STEAM) | 11 | 2026-11-20 | 25 | 79% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 160 | [x] | Football Manager 2024 (EPIC) | 11 | 2026-12-10 | 24 | 35% |  |
| 161 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 24 | 64% |  |
| 162 | [x] | Hitman: Absolution (GOG) | 11 | 2026-12-14 | 23 | 82% |  |
| 163 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 22 | 75% |  |
| 164 | [x] | Drop Duchy (EPIC) | 11 | 2026-12-11 | 20 | 60% |  |
| 165 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 166 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 167 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 75% |  |
| 168 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 34 | 75% |  |
| 169 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 56% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 170 | [x] | Rollout Inline (STEAM) | 10 | 2026-12-13 | 23 | 60% |  |
| 171 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | 91% |  |
| 172 | [x] | Eastern Exorcist (EPIC) | 10 | 2026-12-16 | 21 | 64% |  |
| 173 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 21 | 27% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 174 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 175 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 176 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 177 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 178 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 9 | 2026-11-16 | 20 | 87% |  |
| 179 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 50% |  |
| 180 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
