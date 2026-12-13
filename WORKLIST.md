# GameNative compatibility worklist

Generated: `2026-12-13T04:15:12.065Z` · Ratings since: `2026-09-14T04:15:12.065Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 97 |
| Probably does not work | 112 |
| Fix shipped, waiting for ratings | 15 |
| First launch fails | 255 |
| Mixed | 410 |
| Works | 999 |
| Total | 1888 |

## Does not work (97)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 346 | 453 | 76% (since fix) | Does not open (89%) | 55% | today | 65% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 43 | 46 | 93% (since fix) | Does not open (87%) | 58% | today | 58% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | RimWorld (STEAM) | 36 | 40 | 90% (14d) | Does not open (65%) | 52% | today | 18% (drop) | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | Dead by Daylight (STEAM) | 26 | 33 | 79% (since fix) | Does not open (79%) | 56% | today | 58% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 5 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 26 | 32 | 81% (14d) | Does not open (79%) | 50% | today | 68% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 6 | [x] 2026-10-18 | Project Zomboid (STEAM) | 91 | 104 | 88% (since fix) | Does not open (68%) | 30% | today | 36% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 7 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 21 | 30 | 70% (14d) | Does not open (58%) | 44% | today | 61% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 8 | [ ] | Path of Exile 2 (STEAM) | 18 | 25 | 72% (14d) | Does not open (70%) | 54% | today | 53% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 9 | [ ] | VRChat (STEAM) | 15 | 18 | 83% (since fix) | Does not open (85%) | 30% | 1d ago | 38% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 10 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 54% | 1d ago | 55% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 11 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 44% | 6d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 12 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 50% | today | 68% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 13 | [ ] | One More Lawn (STEAM) | 19 | 20 | 95% (last 20) | Does not open (59%) | 58% | today | n/a |  |
| 14 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 26% | 1d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 15 | [ ] | Borderlands 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 47% | 1d ago | 50% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 16 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 42% | today | 28% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 17 | [ ] | Hogwarts Legacy (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 47% | today | 21% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 18 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 36% | 1d ago | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 19 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 45% | today | 53% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 20 | [ ] | Metro: Last Light Redux (STEAM) | 18 | 20 | 90% (last 20) | Does not open (94%) | 42% | today | 36% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 21 | [ ] | Phasmophobia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (73%) | 37% | today | 50% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 22 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (77%) | 23% | 6d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 23 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 10% | 1d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 24 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (71%) | 52% | 4d ago | 40% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 25 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 49% | today | n/a | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 26 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 33% | today | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 27 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (70%) | 58% | 4d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 28 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 24% | 2d ago | 14% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 29 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 53% | 2d ago | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 30 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (87%) | 20% | 6d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 31 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 19% | 7d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 32 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 53% | 13d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 33 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 51% | today | 70% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 34 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (83%) | 6% | 11d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 35 | [ ] | Stumble Guys (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 44% | 1d ago | 50% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 36 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (89%) | 53% | 6d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 37 | [ ] | Call of Duty: Black Ops II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 46% | 1d ago | 44% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 38 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 10% | 3d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 39 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 29% | today | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 40 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 22% | today | 29% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 41 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | 14d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 42 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 14% | 2d ago | 17% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 43 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (71%) | 10% | 9d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 44 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 53% | 5d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 45 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 43% | 3d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 46 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 7% | 1d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 47 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 54% | 2d ago | n/a | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 48 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 29d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 49 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 46% | 2d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 50 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 0% | 1d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 51 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 36% | 24d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 52 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (86%) | 41% | 19d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 53 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (67%) | 15% | today | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 54 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (54%) | 0% | 46d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 55 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (97%) | 10% | 13d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 56 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 0% | 9d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 57 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 18% | 3d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 58 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 35% | 11d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 59 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 0% | 4d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 60 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (97%) | 11% | 25d ago | 9% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 61 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (52%) | 15% | today | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 62 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 29% | 3d ago | 18% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 63 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 55% | 11d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 64 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (69%) | 0% | 5d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 65 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 7% | 11d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 66 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (83%) | 7% | 2d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 67 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 42% | 1d ago | 10% (drop) | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 68 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 16% | 5d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 69 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | 4% | 1d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 70 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (70%) | 17% | 2d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 71 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 0% | 28d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 72 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 40% | today | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 73 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 43% | 15d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 74 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | Does not open (54%) | 46% | 15d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 75 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (52%) | 48% | 2d ago | n/a | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 76 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 50% | 22d ago | 45% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 77 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 40% | 4d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 78 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 58% | 1d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 79 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 23% | 4d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 80 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | today | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 81 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 12% | 7d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 82 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 31% | 5d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 83 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 19% | 5d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 84 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 16d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 85 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 35% | 14d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 86 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 24% | 6d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 87 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 46% | 6d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 88 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | 17% | 8d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 89 | [ ] | Aliens vs. Predator (STEAM) | 17 | 20 | 85% (last 20) | Does not open (80%) | 35% | today | n/a | [#96](https://github.com/GameNative/gamenative-compat/issues/96) |
| 90 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 31% | 5d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 91 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 12% | 3d ago | 36% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 92 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 50% | today | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 93 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 40% | 19d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 94 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 46% | 6d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 95 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 59% | today | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 96 | [ ] | Arcade Paradise (EPIC) | 14 | 20 | 70% (last 20) | Does not open (80%) | 55% | today | n/a |  |
| 97 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 0% | 6d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |

## Probably does not work (112)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 2 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 14d ago | n/a |  |
| 3 | [ ] | Garry's Mod (STEAM) | 34 | 55 | 62% (since fix) | Does not open (83%) | 59% | today | 71% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 4 | [ ] | The Sims™ 4 (STEAM) | 28 | 49 | 57% (since fix) | Does not open (83%) | 56% | today | 71% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 5 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 53% | today | 50% |  |
| 6 | [ ] | Saints Row 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (97%) | 39% | 1d ago | 50% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 7 | [ ] | Castlevania Anniversary Collection (EPIC) | 11 | 20 | 55% (last 20) | Does not open (71%) | 55% | today | 25% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 8 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 29 | 53 | 55% (since fix) | Does not open (73%) | 49% | today | 82% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 9 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 58% | 3d ago | 91% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 10 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 6d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 11 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 34 | 68% (since fix) | Does not open (72%) | 48% | 1d ago | n/a | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 12 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 40d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 13 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 50% | 2d ago | n/a |  |
| 14 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 55% | today | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 15 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 53% | 14d ago | n/a |  |
| 16 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (48%) | 50% | today | 23% (drop) |  |
| 17 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 63d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 18 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 49% | 3d ago | 29% (drop) | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 19 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | No graphics (45%) | n/a | 22d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 20 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 31% | 1d ago | 39% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 21 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (93%) | 59% | 1d ago | 60% |  |
| 22 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 29d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 23 | [ ] | Max Payne 3 (STEAM) | 11 | 18 | 61% (since fix) | Does not open (87%) | 51% | 3d ago | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 24 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (63%) | n/a | 1d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 25 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 20d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 26 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 12d ago | n/a |  |
| 27 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 50% | today | n/a |  |
| 28 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 59% | 2d ago | 80% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 29 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 47d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 30 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 16d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 31 | [ ] | Slow Roads (STEAM) | 13 | 20 | 65% (last 20) | Does not open (38%) | 29% | today | n/a |  |
| 32 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | n/a | 1d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 33 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 36d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 34 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 9d ago | n/a |  |
| 35 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 7d ago | n/a |  |
| 36 | [ ] | Chained Echoes (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 56% | today | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 37 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 44d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 38 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | n/a | 3d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 39 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 57% | today | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 40 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 32d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 41 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 1d ago | n/a |  |
| 42 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 30d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 43 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 14d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 44 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 17d ago | n/a |  |
| 45 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | n/a | 9d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 46 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 6% | 7d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 47 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 26d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 48 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | n/a | 3d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 49 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | n/a | 17d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 50 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | n/a | 8d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 51 | [ ] | Blood West (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 54% | today | n/a |  |
| 52 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 14d ago | n/a |  |
| 53 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 11d ago | n/a |  |
| 54 | [ ] | Poker Night 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | n/a | 1d ago | n/a |  |
| 55 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 14d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 56 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 4d ago | n/a |  |
| 57 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 11d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 58 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 45% | 8d ago | n/a | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 59 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 18% | 6d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 60 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 33% | 17d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 61 | [ ] | Metro Last Light Redux (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 21% | 1d ago | n/a |  |
| 62 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 54% | 10d ago | n/a |  |
| 63 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | n/a | 8d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 64 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 5d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 65 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | n/a | 6d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 66 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 59% | 1d ago | n/a |  |
| 67 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 18d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 68 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 10d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 69 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 53d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 70 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 56% | 3d ago | 69% |  |
| 71 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 6d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 72 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 8d ago | n/a |  |
| 73 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 56% | 2d ago | 60% |  |
| 74 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 53% | 6d ago | n/a |  |
| 75 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 31% | 11d ago | n/a |  |
| 76 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 15d ago | n/a |  |
| 77 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | n/a | 5d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 78 | [ ] | CrossCode (GOG) | 13 | 20 | 65% (last 20) | Does not open (84%) | n/a | 2d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 79 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 35d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 80 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 3d ago | n/a |  |
| 81 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 82 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 59% | today | n/a |  |
| 83 | [ ] | Diablo® IV (STEAM) | 9 | 18 | 50% (since fix) | Does not open (59%) | 56% | 1d ago | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 84 | [ ] | Overwatch® (STEAM) | 9 | 13 | 69% (since fix) | Does not open (63%) | 58% | today | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 85 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 50% | 11d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 86 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 18d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 87 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | today | n/a |  |
| 88 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 6d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 89 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 4d ago | n/a |  |
| 90 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 30% | 5d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 91 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (40%) | 58% | today | n/a |  |
| 92 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 42% | 14d ago | n/a |  |
| 93 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 54% | 1d ago | n/a |  |
| 94 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 38d ago | n/a |  |
| 95 | [ ] | SimCity 4 Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | 2d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 96 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 46% | 4d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 97 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | 6d ago | n/a |  |
| 98 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 59% | 6d ago | n/a |  |
| 99 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 11d ago | n/a |  |
| 100 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 32% | 5d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 101 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 6d ago | n/a |  |
| 102 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 56% | 20d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 103 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 57% | 13d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 104 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 19d ago | n/a |  |
| 105 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 9d ago | n/a |  |
| 106 | [ ] | Asphalt Legends  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 47% | 4d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 107 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (22%) | 50% | 3d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 108 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 7d ago | n/a |  |
| 109 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 8d ago | n/a |  |
| 110 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 46% | 8d ago | n/a |  |
| 111 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (36%) | 55% | 1d ago | n/a |  |
| 112 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | 25d ago | n/a |  |

## Fix shipped, waiting for ratings (15)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 7 | 4 | today |  |
| 3 | Trackmania (STEAM) | n/a | 9 | 1 | today | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 11d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 5 | Assassin's Creed II (STEAM) | n/a | 4 | 4 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 6 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 8d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 7 | Red Dead Redemption (STEAM) | 2026-11-04 | 5 | 4 | today | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 8 | South Park The Fractured But Whole (STEAM) | n/a | 7 | 7 | 2d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 5d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | Rayman Legends (STEAM) | n/a | 9 | 9 | today | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 11 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 11d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 12 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 26d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 4 | 2 | 4d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | 3d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 15 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 3d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (255)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 65 | 90 | 72% (14d) | Does not open (58%) | 95% | today | 95% |  |
| 2 | [ ] | Borderlands 2 (STEAM) | 62 | 109 | 57% (14d) | Does not open (77%) | 74% | today | 66% |  |
| 3 | [ ] | Grand Theft Auto V Legacy (STEAM) | 160 | 217 | 74% (since fix) | Does not open (87%) | 85% | today | 88% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 48 | 65 | 74% (14d) | Does not open (55%) | 84% | today | 78% |  |
| 5 | [ ] | MONSTER HUNTER RISE (STEAM) | 48 | 86 | 56% (14d) | Does not open (81%) | 66% | today | 78% |  |
| 6 | [ ] | Absolum (STEAM) | 40 | 75 | 53% (14d) | Does not open (81%) | 83% | today | 87% |  |
| 7 | [ ] | Halo: The Master Chief Collection (STEAM) | 30 | 60 | 50% (since fix) | Does not open (44%) | 85% | today | 71% |  |
| 8 | [ ] | BioShock (STEAM) | 35 | 55 | 64% (14d) | Does not open (46%) | 60% | today | 50% |  |
| 9 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 35 | 51 | 69% (14d) | Does not open (48%) | 72% | today | 79% |  |
| 10 | [ ] | Baldur's Gate 3 (STEAM) | 33 | 58 | 57% (14d) | Does not open (72%) | 82% | today | 86% |  |
| 11 | [ ] | Valheim (STEAM) | 82 | 148 | 55% (since fix) | Does not open (49%) | 78% | today | 68% |  |
| 12 | [ ] | Grand Theft Auto V (EPIC) | 25 | 31 | 81% (14d) | Does not open (89%) | 83% | today | 80% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 13 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 22 | 23 | 96% (14d) | Does not open (73%) | 96% | today | n/a | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 22 | 95% (14d) | Does not open (90%) | 79% | 1d ago | 90% |  |
| 15 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 21 | 30 | 70% (14d) | Does not open (72%) | 75% | today | 82% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 16 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 20 | 21 | 95% (14d) | Does not open (52%) | 87% | today | 90% |  |
| 17 | [ ] | Bread and Fred (EPIC) | 20 | 35 | 57% (14d) | Does not open (58%) | 62% | today | 28% (drop) |  |
| 18 | [ ] | ROB RUN (STEAM) | 19 | 34 | 56% (14d) | Does not open (80%) | 76% | today | 78% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 19 | [ ] | Counter-Strike 2 (STEAM) | 67 | 109 | 61% (since fix) | Does not open (68%) | 63% | today | 68% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 20 | [ ] | Assassin's Creed (STEAM) | 17 | 30 | 57% (14d) | Controller issues (70%) | 81% | today | 85% |  |
| 21 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 23 | 74% (14d) | Does not open (59%) | 87% | today | 87% |  |
| 22 | [ ] | Lethal Company (STEAM) | 17 | 24 | 71% (14d) | Does not open (63%) | 83% | today | 70% |  |
| 23 | [ ] | Terraria (STEAM) | 16 | 30 | 53% (14d) | Does not open (50%) | 60% | 1d ago | 72% |  |
| 24 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 16 | 27 | 59% (14d) | Does not open (81%) | 89% | today | 88% |  |
| 25 | [ ] | BeamNG.drive (STEAM) | 15 | 27 | 56% (14d) | Does not open (79%) | 60% | today | 49% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 26 | [ ] | Devil May Cry 5 (STEAM) | 15 | 28 | 54% (14d) | Does not open (84%) | 66% | today | 61% |  |
| 27 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 15 | 28 | 54% (14d) | Does not open (43%) | 83% | today | 75% |  |
| 28 | [ ] | Rocket League (STEAM) | 17 | 20 | 85% (last 20) | Does not open (79%) | 81% | today | 65% |  |
| 29 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (35%) | 78% | 2d ago | 94% |  |
| 30 | [ ] | Assetto Corsa (STEAM) | 13 | 24 | 54% (14d) | Controller issues (45%) | 82% | today | 83% |  |
| 31 | [ ] | Fallout: New Vegas (EPIC) | 20 | 20 | 100% (last 20) | Does not open (60%) | 84% | today | 76% |  |
| 32 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 62% | 3d ago | 56% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 33 | [ ] | Fallout: New Vegas Ultimate Edition (GOG) | 12 | 23 | 52% (14d) | Does not open (58%) | 80% | today | 83% |  |
| 34 | [ ] | Resident Evil 3 (STEAM) | 12 | 23 | 52% (14d) | Does not open (78%) | 85% | today | 87% |  |
| 35 | [ ] | ASTRONEER (STEAM) | 12 | 21 | 57% (14d) | Does not open (61%) | 81% | today | 69% |  |
| 36 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 85% | today | 100% |  |
| 37 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 94% | 1d ago | 100% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 38 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (38%) | 75% | 1d ago | 82% |  |
| 39 | [ ] | 7 Days to Die (STEAM) | 14 | 20 | 70% (last 20) | Does not open (71%) | 84% | today | 84% |  |
| 40 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 84% | today | 38% (drop) |  |
| 41 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 11 | 21 | 52% (14d) | Does not open (76%) | 69% | today | 53% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 42 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 75% | today | 86% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 43 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 29 | 52 | 56% (since fix) | Does not open (72%) | 87% | today | 91% |  |
| 44 | [ ] | DREDGE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (84%) | 66% | 2d ago | 42% (drop) | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 45 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 16 | 20 | 80% (last 20) | No graphics (63%) | 89% | today | 96% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 46 | [ ] | American Truck Simulator (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 69% | today | 65% |  |
| 47 | [ ] | Euro Truck Simulator 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 66% | 2d ago | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 48 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 67% | today | 59% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 49 | [ ] | Dead Space (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 70% | 1d ago | 61% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 50 | [ ] | Overcooked! 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (93%) | 81% | 5d ago | n/a |  |
| 51 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 86% | today | 80% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 52 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 88% | 3d ago | 71% |  |
| 53 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 73% | 1d ago | 67% |  |
| 54 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 80% | today | 86% |  |
| 55 | [ ] | Hello Kitty Island Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 70% | today | 44% (drop) |  |
| 56 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 69% | 2d ago | n/a |  |
| 57 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (97%) | 65% | 5d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 58 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 72% | 2d ago | 93% |  |
| 59 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (61%) | 86% | today | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 60 | [ ] | Until Then (STEAM) | 12 | 20 | 60% (last 20) | Does not open (87%) | 67% | 1d ago | 88% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 61 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 79% | today | 87% |  |
| 62 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (43%) | 79% | 1d ago | n/a |  |
| 63 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (51%) | 65% | today | 60% |  |
| 64 | [ ] | FINAL FANTASY (STEAM) | 13 | 20 | 65% (last 20) | Does not open (95%) | 83% | 1d ago | 88% |  |
| 65 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (90%) | 92% | today | 75% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 66 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 73% | 3d ago | 60% |  |
| 67 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 15d ago | n/a |  |
| 68 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (60%) | 69% | 2d ago | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 69 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 89% | today | 80% |  |
| 70 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (76%) | 65% | today | 45% (drop) | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 71 | [ ] | Mark of the Deep (EPIC) | 10 | 20 | 50% (last 20) | Does not open (87%) | 61% | today | n/a | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 72 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 62% | 1d ago | 70% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 73 | [ ] | Tales of ARISE (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (62%) | 90% | today | 91% |  |
| 74 | [ ] | SurrounDead (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (76%) | 80% | 2d ago | n/a |  |
| 75 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 12 | 20 | 60% (last 20) | Does not open (82%) | 79% | 1d ago | 73% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 76 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 63% | today | 32% (drop) | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 77 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (71%) | 76% | 1d ago | n/a |  |
| 78 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 79% | 2d ago | n/a |  |
| 79 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 71% | 10d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 80 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (48%) | 83% | 1d ago | 60% |  |
| 81 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 28 | 54% (since fix) | Controller issues (75%) | 90% | 1d ago | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 82 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (63%) | 89% | 2d ago | n/a |  |
| 83 | [ ] | Fate/stay night REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 100% | today | 100% |  |
| 84 | [ ] | Far Cry® 3 (STEAM) | 7 | 12 | 58% (since fix) | Does not open (85%) | 60% | today | 59% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 85 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 90% | 1d ago | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 86 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 90% | 1d ago | n/a |  |
| 87 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 84% | 2d ago | n/a | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 88 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (48%) | 88% | today | n/a |  |
| 89 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 63% | today | n/a |  |
| 90 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 94% | 5d ago | n/a |  |
| 91 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 84% | 1d ago | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 92 | [ ] | Last Epoch (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 61% | today | 55% |  |
| 93 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 88% | today | 87% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 94 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 16 | 20 | 80% (last 20) | Does not open (75%) | 70% | today | n/a |  |
| 95 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (52%) | 75% | today | 76% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 96 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 84% | 6d ago | 100% |  |
| 97 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (77%) | 84% | 1d ago | 88% |  |
| 98 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (38%) | 79% | 2d ago | 50% (drop) | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 99 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 83% | 2d ago | 94% |  |
| 100 | [ ] | Loftia (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 65% | 1d ago | n/a |  |
| 101 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 78% | today | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 102 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 66% | 5d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 103 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 78% | 2d ago | n/a |  |
| 104 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 68% | 7d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 105 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 93% | today | n/a |  |
| 106 | [ ] | DOOM 64 (EPIC) | 11 | 20 | 55% (last 20) | Does not open (63%) | 63% | today | 31% (drop) |  |
| 107 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 85% | 4d ago | 92% |  |
| 108 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 78% | 6d ago | n/a |  |
| 109 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 69% | today | 67% |  |
| 110 | [ ] | Sable (EPIC) | 14 | 20 | 70% (last 20) | No graphics (41%) | 87% | 1d ago | 100% |  |
| 111 | [ ] | Mini Motorways (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 76% | today | 70% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 112 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 74% | 5d ago | 42% (drop) |  |
| 113 | [ ] | Cassette Beasts (EPIC) | 10 | 20 | 50% (last 20) | Does not open (68%) | 81% | today | n/a |  |
| 114 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 62% | 4d ago | n/a |  |
| 115 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 7d ago | n/a |  |
| 116 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 77% | 1d ago | 64% |  |
| 117 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 66% | 5d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 118 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 74% | 6d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 119 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 18d ago | n/a |  |
| 120 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 75% | 1d ago | 81% |  |
| 121 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 69% | today | 50% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 122 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (74%) | 93% | 1d ago | 88% |  |
| 123 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 60% | 7d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 124 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 64% | 17d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 125 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 69% | 2d ago | 54% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 126 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 91% | today | n/a |  |
| 127 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 93% | 1d ago | 93% |  |
| 128 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 63% | 1d ago | 50% |  |
| 129 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | today | n/a |  |
| 130 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (44%) | 82% | 2d ago | 61% |  |
| 131 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 73% | 9d ago | 73% |  |
| 132 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 98% | 4d ago | 100% |  |
| 133 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 79% | 2d ago | 78% |  |
| 134 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 75% | 12d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 135 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (83%) | 82% | 3d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 136 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 83% | 9d ago | n/a |  |
| 137 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 61% | 1d ago | n/a |  |
| 138 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 82% | 8d ago | n/a |  |
| 139 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (50%) | 80% | today | n/a |  |
| 140 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 71% | 29d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 141 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 71% | 3d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 142 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 86% | 10d ago | n/a |  |
| 143 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 74% | 1d ago | n/a |  |
| 144 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 64% | 3d ago | 85% |  |
| 145 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 88% | today | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 146 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 80% | 7d ago | n/a |  |
| 147 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (47%) | 93% | today | n/a |  |
| 148 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 84% | 8d ago | 91% |  |
| 149 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | today | 91% |  |
| 150 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 100% | 3d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 151 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 83% | 6d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 152 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 91% | 1d ago | n/a |  |
| 153 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 96% | 6d ago | n/a |  |
| 154 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 84% | 2d ago | 83% |  |
| 155 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 62% | today | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 156 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 61% | 7d ago | n/a |  |
| 157 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 81% | today | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 158 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 69% | today | n/a |  |
| 159 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 90% | today | n/a |  |
| 160 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (36%) | 75% | 10d ago | n/a |  |
| 161 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 89% | 5d ago | n/a |  |
| 162 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 78% | 4d ago | n/a |  |
| 163 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 83% | today | 85% |  |
| 164 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 84% | today | 91% |  |
| 165 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 81% | 3d ago | n/a |  |
| 166 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (42%) | 85% | 1d ago | 80% |  |
| 167 | [ ] | Tearscape (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (71%) | 100% | today | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 168 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 89% | 12d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 169 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (67%) | 80% | today | n/a |  |
| 170 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 93% | 1d ago | n/a |  |
| 171 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (57%) | 62% | 13d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 172 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 19d ago | n/a |  |
| 173 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (71%) | 70% | 2d ago | n/a |  |
| 174 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 60% | 16d ago | n/a |  |
| 175 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 66% | 4d ago | n/a | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 176 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 89% | 7d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 177 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 64% | 5d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 178 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 82% | 4d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 179 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 71% | today | n/a |  |
| 180 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | 78% | 1d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 181 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (59%) | 62% | today | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 182 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 75% | today | 69% |  |
| 183 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 91% | 4d ago | 100% |  |
| 184 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 86% | today | n/a |  |
| 185 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (69%) | 92% | today | n/a | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 186 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 62% | 6d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 187 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 75% | 1d ago | n/a |  |
| 188 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 70% | 4d ago | 72% |  |
| 189 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (68%) | 90% | today | 91% |  |
| 190 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 71% | 13d ago | 46% (drop) |  |
| 191 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 84% | 4d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 192 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 85% | today | 89% |  |
| 193 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (79%) | 63% | 5d ago | 71% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 194 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 80% | 1d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 195 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (55%) | 100% | today | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 196 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 81% | 1d ago | 90% |  |
| 197 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 61% | 5d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 198 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 69% | 4d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 199 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 81% | today | 65% |  |
| 200 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 72% | 6d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 201 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 67% | 5d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 202 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 70% | 8d ago | 80% |  |
| 203 | [ ] | Metro Exodus (STEAM) | 13 | 20 | 65% (last 20) | Does not open (89%) | 83% | today | n/a |  |
| 204 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 94% | 3d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 205 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 89% | 1d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 206 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 73% | 1d ago | 67% |  |
| 207 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 92% | 4d ago | n/a |  |
| 208 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 68% | 3d ago | n/a |  |
| 209 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 86% | 1d ago | 86% |  |
| 210 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (67%) | 79% | 1d ago | n/a |  |
| 211 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 64% | 1d ago | n/a |  |
| 212 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 75% | 9d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 213 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 60% | 1d ago | 50% |  |
| 214 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 64% | today | n/a |  |
| 215 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (56%) | 80% | 7d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 216 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 62% | 6d ago | n/a |  |
| 217 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 92% | 7d ago | n/a |  |
| 218 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 60% | 1d ago | n/a | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 219 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 73% | 1d ago | n/a |  |
| 220 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | 95% | today | n/a |  |
| 221 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | 1d ago | n/a |  |
| 222 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 85% | 4d ago | n/a |  |
| 223 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (54%) | 93% | 9d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 224 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 100% | 17d ago | n/a |  |
| 225 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 60% | 6d ago | n/a |  |
| 226 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 64% | today | n/a |  |
| 227 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 87% | 5d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 228 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 92% | 6d ago | n/a |  |
| 229 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 71% | 1d ago | n/a |  |
| 230 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (88%) | 71% | 3d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 231 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 82% | 3d ago | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 232 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 93% | 17d ago | n/a |  |
| 233 | [ ] | Devil Daggers (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 69% | 2d ago | n/a |  |
| 234 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 72% | 3d ago | n/a |  |
| 235 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 83% | 4d ago | n/a |  |
| 236 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 80% | 4d ago | n/a |  |
| 237 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (54%) | 91% | 12d ago | n/a |  |
| 238 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 92% | 12d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 239 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 88% | 6d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 240 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 6d ago | n/a |  |
| 241 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 89% | 3d ago | n/a |  |
| 242 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 73% | 5d ago | n/a |  |
| 243 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 77% | 13d ago | n/a |  |
| 244 | [ ] | Magicraft (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 87% | 3d ago | n/a |  |
| 245 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 83% | 7d ago | 100% |  |
| 246 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 70% | 4d ago | 80% |  |
| 247 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 84% | 3d ago | 79% |  |
| 248 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 80% | today | n/a |  |
| 249 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 70% | 8d ago | n/a |  |
| 250 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 70% | 23d ago | n/a |  |
| 251 | [ ] | Crystar (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (44%) | 70% | 1d ago | n/a |  |
| 252 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (73%) | 70% | 4d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 253 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 74% | 5d ago | n/a |  |
| 254 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (33%) | 76% | 10d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 255 | [ ] | Azure Striker Gunvolt Trilogy Enhanced (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 100% | 1d ago | n/a |  |

## Recently recovered (175)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 921 | 2026-12-04 | 1189 | 71% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 286 | 2026-11-14 | 475 | 83% |  |
| 3 | [x] | MONSTER HUNTER RISE (STEAM) | 240 | 2026-11-17 | 515 | 66% |  |
| 4 | [x] | Welcome to Elderfield (STEAM) | 192 | 2026-12-08 | 252 | 50% |  |
| 5 | [x] | Counter-Strike 2 (STEAM) | 180 | 2026-12-10 | 260 | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 6 | [x] | Buckshot Roulette (STEAM) | 166 | 2026-12-04 | 380 | 76% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 7 | [x] | DREDGE (EPIC) | 161 | 2026-12-06 | 202 | 66% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Alan Wake (STEAM) | 155 | 2026-11-14 | 201 | 94% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | Metro 2033 Redux (STEAM) | 135 | 2026-12-09 | 266 | 57% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 10 | [x] | Hogwarts Legacy (STEAM) | 116 | 2026-12-03 | 172 | 45% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 11 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 103 | 2026-11-29 | 179 | 75% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 12 | [x] | Euro Truck Simulator 2 (STEAM) | 99 | 2026-11-23 | 181 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 13 | [x] | OMORI (STEAM) | 91 | 2026-12-07 | 128 | 48% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 14 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 146 | 78% |  |
| 15 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 84 | 2026-12-09 | 118 | 62% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 16 | [x] | Far Cry® 3 (STEAM) | 82 | 2026-12-04 | 95 | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 17 | [x] | Pathogenic (STEAM) | 78 | 2026-12-07 | 194 | 69% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 18 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 73 | 2026-11-23 | 93 | 79% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 19 | [x] | Counter-Strike (STEAM) | 72 | 2026-12-13 | 149 | 39% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 20 | [x] | Horizon Chase Turbo (EPIC) | 71 | 2026-12-03 | 208 | 66% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 21 | [x] | ROB RUN (STEAM) | 69 | 2026-11-17 | 103 | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 22 | [x] | Bully: Scholarship Edition (STEAM) | 68 | 2026-12-11 | 197 | 41% |  |
| 23 | [x] | Call of Duty: Black Ops (STEAM) | 67 | 2026-11-13 | 90 | 32% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 24 | [x] | Transistor (STEAM) | 62 | 2026-12-03 | 72 | 47% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 25 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 58 | 2026-11-15 | 101 | 76% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 26 | [x] | MapleStory (STEAM) | 56 | 2026-12-08 | 61 | 68% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 27 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 55 | 2026-12-06 | 126 | 75% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 28 | [x] | POSTAL 2 (STEAM) | 55 | 2026-12-13 | 105 | 56% |  |
| 29 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 65 | 75% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 30 | [x] | Last Epoch (STEAM) | 53 | 2026-12-11 | 80 | 61% |  |
| 31 | [x] | GRID (STEAM) | 53 | 2026-11-21 | 74 | 38% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 32 | [x] | Hi-Fi RUSH (STEAM) | 52 | 2026-12-12 | 91 | 58% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 33 | [x] | Fallout: New Vegas PCR (STEAM) | 52 | 2026-11-20 | 83 | 74% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 34 | [x] | Until Then (STEAM) | 52 | 2026-12-10 | 81 | 67% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 35 | [x] | Bloodstained: Ritual of the Night (EPIC) | 50 | 2026-12-08 | 98 | 67% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 36 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 48 | 2026-12-08 | 78 | 71% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 37 | [x] | Necesse (STEAM) | 48 | 2026-11-22 | 57 | 72% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 38 | [x] | FINAL FANTASY XIII (STEAM) | 47 | 2026-11-22 | 385 | 75% |  |
| 39 | [x] | Absolute Drift (EPIC) | 47 | 2026-12-05 | 192 | 76% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 40 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 84% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 41 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 46 | 2026-11-25 | 60 | 81% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 42 | [x] | Sifu (EPIC) | 45 | 2026-12-11 | 98 | 65% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 43 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 44 | 2026-11-29 | 65 | 63% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 44 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 80 | 63% |  |
| 45 | [x] | Watch_Dogs (STEAM) | 42 | 2026-12-13 | 65 | 51% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 46 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 41 | 2026-12-06 | 57 | 65% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 47 | [x] | Watch_Dogs 2 (STEAM) | 41 | 2026-11-30 | 52 | 79% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 48 | [x] | Hollow Knight: Silksong (GOG) | 37 | 2026-12-04 | 68 | 80% |  |
| 49 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 35 | 2026-12-03 | 71 | 89% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 50 | [x] | Mark of the Deep (EPIC) | 34 | 2026-12-13 | 52 | 61% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 51 | [x] | Alex Kidd in Miracle World DX (EPIC) | 34 | 2026-12-06 | 44 | 82% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 52 | [x] | Rivals of Aether II (STEAM) | 33 | 2026-12-13 | 48 | 62% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 53 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 44 | 69% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 54 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 75 | 73% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 55 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 55 | 62% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 56 | [x] | HELLDIVERS™ (STEAM) | 32 | 2026-11-30 | 44 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 57 | [x] | Sonic Generations (STEAM) | 32 | 2026-12-03 | 41 | 66% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 58 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 31 | 2026-12-12 | 124 | 58% |  |
| 59 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 94 | 63% |  |
| 60 | [x] | METAL SLUG 3 (STEAM) | 31 | 2026-11-24 | 44 | 84% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 61 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 74 | 76% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 62 | [x] | Sable (EPIC) | 30 | 2026-11-29 | 55 | 87% |  |
| 63 | [x] | Counter-Strike:Global Offensive (STEAM) | 29 | 2026-12-13 | 46 | 51% |  |
| 64 | [x] | River City Girls (EPIC) | 28 | 2026-12-08 | 54 | 69% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 65 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 28 | 2026-11-17 | 45 | 69% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 66 | [x] | Supermarket Together (STEAM) | 27 | 2026-11-18 | 34 | 78% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 67 | [x] | War Thunder (STEAM) | 27 | 2026-12-12 | 33 | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 68 | [x] | Alien: Isolation (EPIC) | 26 | 2026-12-06 | 61 | 76% |  |
| 69 | [x] | A Plague Tale: Innocence (STEAM) | 26 | 2026-12-05 | 30 | 75% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 70 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 25 | 2026-12-11 | 56 | 49% |  |
| 71 | [x] | Breathedge (STEAM) | 25 | 2026-11-23 | 44 | 88% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 72 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 24 | 2026-11-15 | 34 | 70% |  |
| 73 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 35 | 65% |  |
| 74 | [x] | Romestead (STEAM) | 23 | 2026-12-08 | 34 | 62% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 75 | [x] | Opus Magnum (STEAM) | 23 | 2026-12-05 | 33 | 93% |  |
| 76 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 28 | 64% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 77 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 23 | 2026-11-19 | 25 | 71% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 78 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 72 | 84% |  |
| 79 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 40 | 62% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 80 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 75% |  |
| 81 | [x] | Plague Inc: Evolved (STEAM) | 22 | 2026-12-09 | 36 | 61% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 82 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 74% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 83 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 31 | 71% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 84 | [x] | MudRunner (EPIC) | 21 | 2026-12-11 | 41 | 63% |  |
| 85 | [x] | Metro 2033 (STEAM) | 21 | 2026-11-29 | 38 | 75% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 86 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 71% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 87 | [x] | Flotsam (EPIC) | 20 | 2026-11-20 | 45 | 54% |  |
| 88 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 38 | 81% |  |
| 89 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 90 | [x] | Grim Dawn (GOG) | 19 | 2026-12-11 | 40 | 80% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 91 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 92 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 19 | 2026-12-11 | 31 | 57% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 93 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 29 | 62% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 94 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 18 | 2026-12-05 | 51 | 73% |  |
| 95 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 74% |  |
| 96 | [x] | Big Walk (STEAM) | 18 | 2026-11-29 | 31 | 80% |  |
| 97 | [x] | No More Heroes (STEAM) | 18 | 2026-12-07 | 31 | 68% |  |
| 98 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 56% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 99 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 21 | 66% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 100 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 101 | [x] | Saints Row IV Re-Elected (EPIC) | 17 | 2026-12-08 | 51 | 78% |  |
| 102 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 38 | 64% |  |
| 103 | [x] | Goat Simulator (STEAM) | 17 | 2026-12-09 | 35 | 53% |  |
| 104 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 29 | 62% |  |
| 105 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 106 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-12 | 23 | 80% |  |
| 107 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 16 | 2026-11-15 | 32 | 72% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 108 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 16 | 2026-12-09 | 26 | 70% |  |
| 109 | [x] | Hotline Miami (GOG) | 16 | 2026-11-18 | 25 | 71% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 110 | [x] | Maneater (STEAM) | 16 | 2026-11-29 | 22 | 67% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 111 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 112 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 113 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 92% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 114 | [x] | Assassin's Creed Odyssey (STEAM) | 15 | 2026-12-13 | 33 | 26% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 115 | [x] | Subnautica 2 (STEAM) | 15 | 2026-11-15 | 24 | 89% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 116 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 117 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 118 | [x] | Hood Warfare 2 (STEAM) | 15 | 2026-12-12 | 22 | 60% |  |
| 119 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 75% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 120 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 121 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 46 | 62% |  |
| 122 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 34 | 31% |  |
| 123 | [x] | DAEMON X MACHINA (EPIC) | 14 | 2026-12-05 | 31 | 59% |  |
| 124 | [x] | Football Manager 2024 (EPIC) | 14 | 2026-12-10 | 27 | 36% |  |
| 125 | [x] | MEGA MAN X DiVE Offline (STEAM) | 14 | 2026-12-12 | 27 | 60% |  |
| 126 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 127 | [x] | Mortal Shell (EPIC) | 14 | 2026-12-12 | 24 | 61% |  |
| 128 | [x] | Drop Duchy (EPIC) | 14 | 2026-12-11 | 23 | 60% |  |
| 129 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 23 | 64% |  |
| 130 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 131 | [x] | Dark Sector (STEAM) | 14 | 2026-12-04 | 21 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 132 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 133 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 20 | 68% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 134 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 135 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 35 | 73% |  |
| 136 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 29 | 83% |  |
| 137 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 13 | 2026-12-09 | 27 | 56% |  |
| 138 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 139 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 22 | 100% |  |
| 140 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 141 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 142 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 143 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 144 | [x] | Mirror's Edge™ (GOG) | 12 | 2026-11-13 | 33 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 145 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 71% |  |
| 146 | [x] | Mini Metro (STEAM) | 12 | 2026-11-16 | 27 | 71% |  |
| 147 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 26 | n/a |  |
| 148 | [x] | Delver (STEAM) | 12 | 2026-12-05 | 24 | 85% |  |
| 149 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 150 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 20 | 60% |  |
| 151 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 152 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 153 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 72% |  |
| 154 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 155 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 69% |  |
| 156 | [x] | Strider (STEAM) | 11 | 2026-11-20 | 24 | 77% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 157 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 11 | 2026-12-04 | 23 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 158 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 159 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 160 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 73% |  |
| 161 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 162 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 35 | 77% |  |
| 163 | [x] | Rollout Inline (STEAM) | 10 | 2026-12-13 | 27 | 70% |  |
| 164 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 62% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 165 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | n/a |  |
| 166 | [x] | Crystar (STEAM) | 10 | 2026-12-12 | 22 | 70% |  |
| 167 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 21 | 29% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 168 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 169 | [x] | This War of Mine (STEAM) | 9 | 2026-11-17 | 25 | 79% |  |
| 170 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 171 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 172 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 173 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 9 | 2026-11-16 | 20 | 87% |  |
| 174 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 53% |  |
| 175 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 7 | 2026-11-13 | 32 | 83% |  |
