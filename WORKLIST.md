# GameNative compatibility worklist

Generated: `2026-12-14T04:15:11.790Z` · Ratings since: `2026-09-15T04:15:11.790Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 93 |
| Probably does not work | 110 |
| Fix shipped, waiting for ratings | 15 |
| First launch fails | 255 |
| Mixed | 412 |
| Works | 993 |
| Total | 1878 |

## Does not work (93)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 353 | 461 | 77% (since fix) | Does not open (90%) | 56% | today | 63% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 43 | 46 | 93% (since fix) | Does not open (87%) | 57% | 1d ago | 55% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | RimWorld (STEAM) | 37 | 40 | 93% (14d) | Does not open (65%) | 49% | today | 20% (drop) | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [ ] | Dead by Daylight (STEAM) | 28 | 35 | 80% (since fix) | Does not open (80%) | 56% | today | 57% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 5 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 25 | 32 | 78% (14d) | Does not open (79%) | 49% | today | 67% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 6 | [x] 2026-10-18 | Project Zomboid (STEAM) | 91 | 105 | 87% (since fix) | Does not open (71%) | 30% | today | 35% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 7 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 21 | 30 | 70% (14d) | Does not open (58%) | 43% | 1d ago | 60% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 8 | [ ] | Path of Exile 2 (STEAM) | 20 | 28 | 71% (14d) | Does not open (70%) | 49% | today | 48% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 9 | [ ] | VRChat (STEAM) | 15 | 18 | 83% (since fix) | Does not open (85%) | 29% | 2d ago | 35% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 10 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (80%) | 42% | today | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 11 | [ ] | Order of the Sinking Star (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 53% | 2d ago | 46% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 12 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 17 | 20 | 85% (last 20) | Does not open (84%) | 47% | today | 57% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 13 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 26% | 2d ago | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 14 | [ ] | Phasmophobia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (74%) | 34% | today | 39% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 15 | [ ] | Borderlands 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (75%) | 48% | 2d ago | 57% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 16 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 41% | 1d ago | 27% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 17 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 10 | 14 | 71% (since fix) | Controller issues (53%) | 48% | today | 50% |  |
| 18 | [ ] | Hogwarts Legacy (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 47% | 1d ago | 21% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 19 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 36% | today | 55% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 20 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (72%) | 44% | 1d ago | 50% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 21 | [ ] | Metro: Last Light Redux (STEAM) | 16 | 20 | 80% (last 20) | Does not open (94%) | 44% | today | 38% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 22 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (77%) | 23% | 7d ago | 20% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 23 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 9% | 2d ago | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 24 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 33% | 1d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 25 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (67%) | 49% | 1d ago | 40% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 26 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (71%) | 54% | 5d ago | 40% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 27 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | 24% | 3d ago | 12% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 28 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | 52% | 3d ago | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 29 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (87%) | 20% | 7d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 30 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 19% | 8d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 31 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (84%) | 6% | today | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 32 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 52% | 14d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 33 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 52% | 1d ago | 71% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 34 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (88%) | 52% | 7d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 35 | [ ] | Last Epoch (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 58% | today | 50% |  |
| 36 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 56% | today | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 37 | [ ] | Call of Duty: Black Ops II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (86%) | 46% | today | 42% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 38 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 24% | 1d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 39 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 10% | 4d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 40 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 21% | 1d ago | 25% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 41 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 53% | 15d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 42 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 14% | 3d ago | 21% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 43 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 39% | 4d ago | 36% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 44 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 7% | 2d ago | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 45 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (71%) | 9% | 10d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 46 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 52% | 3d ago | 73% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 47 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 30d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 48 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (82%) | 0% | today | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 49 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 44% | 3d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 50 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 36% | 25d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 51 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 47% | 20d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 52 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (67%) | 17% | 1d ago | 25% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 53 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | No graphics (57%) | 0% | 47d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 54 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 25% | 4d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 55 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | 10% | 14d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 56 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 0% | 10d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 57 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 33% | 12d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 58 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 25% | 4d ago | 17% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 59 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 0% | 5d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 60 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (96%) | 10% | 26d ago | 7% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 61 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 15% | 1d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 62 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (69%) | 0% | 6d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 63 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 7% | 12d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 64 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (68%) | 42% | 2d ago | 17% (drop) | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 65 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (77%) | 16% | 6d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 66 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | 4% | 2d ago | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 67 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (81%) | 8% | 3d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 68 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (68%) | 17% | 3d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 69 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 57% | 16d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 70 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (52%) | 49% | 3d ago | 50% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 71 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 0% | 29d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 72 | [ ] | TEKKEN 8 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (73%) | 37% | 1d ago | n/a | [#306](https://github.com/GameNative/gamenative-compat/issues/306) |
| 73 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | Does not open (54%) | 46% | today | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 74 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 51% | 23d ago | 50% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 75 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (86%) | 0% | 1d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 76 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 31% | 6d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 77 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 15% | 6d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 78 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 40% | 5d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 79 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 31% | today | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 80 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 56% | 2d ago | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 81 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 23% | 5d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 82 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (85%) | 12% | 8d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 83 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 7% | 17d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 84 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (59%) | 24% | 7d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 85 | [ ] | Resident Evil (GOG) | 17 | 20 | 85% (last 20) | Does not open (88%) | 41% | today | n/a | [#265](https://github.com/GameNative/gamenative-compat/issues/265) |
| 86 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 12% | 4d ago | 29% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 87 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 44% | 7d ago | 18% (drop) | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 88 | [ ] | STEINS;GATE RE:BOOT (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 47% | 1d ago | n/a | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 89 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 44% | 20d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 90 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 43% | today | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 91 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 57% | 1d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 92 | [ ] | Arcade Paradise (EPIC) | 14 | 20 | 70% (last 20) | Does not open (82%) | 50% | today | n/a | [#577](https://github.com/GameNative/gamenative-compat/issues/577) |
| 93 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (91%) | 0% | 7d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |

## Probably does not work (110)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | BioShock (STEAM) | 40 | 61 | 66% (14d) | Does not open (48%) | 57% | today | 47% |  |
| 2 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 3 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 15d ago | n/a |  |
| 4 | [ ] | BeamNG.drive (STEAM) | 15 | 27 | 56% (14d) | Does not open (80%) | 59% | today | 48% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 5 | [ ] | The Sims™ 4 (STEAM) | 30 | 52 | 58% (since fix) | Does not open (83%) | 57% | today | 70% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 6 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 52% | 1d ago | 48% |  |
| 7 | [ ] | Saints Row 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (97%) | 40% | 2d ago | 50% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 8 | [ ] | Castlevania Anniversary Collection (EPIC) | 11 | 20 | 55% (last 20) | Does not open (71%) | 57% | 1d ago | 28% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 9 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 29 | 53 | 55% (since fix) | Does not open (73%) | 50% | 1d ago | 73% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 10 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (97%) | 59% | today | 33% (drop) | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 11 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 7d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 12 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 57% | 4d ago | 83% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 13 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 36 | 64% (since fix) | Does not open (71%) | 48% | today | 70% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 14 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 41d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 15 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 50% | 3d ago | n/a |  |
| 16 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 38% | today | 40% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 17 | [ ] | L.A. Noire (STEAM) | 12 | 21 | 57% (since fix) | Does not open (96%) | 52% | 1d ago | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 18 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 54% | 15d ago | n/a |  |
| 19 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 13 | 20 | 65% (last 20) | Does not open (87%) | 52% | today | n/a |  |
| 20 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (46%) | 42% | today | 19% (drop) |  |
| 21 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | No graphics (45%) | n/a | 23d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 22 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 64d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 23 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 30% | 2d ago | 38% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 24 | [ ] | Max Payne 3 (STEAM) | 11 | 18 | 61% (since fix) | Does not open (87%) | 51% | 4d ago | 40% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 25 | [ ] | Prototype (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 49% | today | 33% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 26 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 30d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 27 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (63%) | n/a | 2d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 28 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 19d ago | n/a |  |
| 29 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 58% | 3d ago | 82% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 30 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 48d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 31 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 21d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 32 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 13d ago | n/a |  |
| 33 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 17d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 34 | [ ] | Slow Roads (STEAM) | 13 | 20 | 65% (last 20) | Does not open (38%) | 29% | 1d ago | n/a |  |
| 35 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 10d ago | n/a |  |
| 36 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 45d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 37 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | n/a | 4d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 38 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | n/a | 2d ago | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 39 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 37d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 40 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 8d ago | n/a |  |
| 41 | [ ] | Fallout (STEAM) | 12 | 20 | 60% (last 20) | Does not open (52%) | 48% | today | 40% |  |
| 42 | [ ] | Chained Echoes (GOG) | 10 | 20 | 50% (last 20) | Does not open (58%) | 55% | 1d ago | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 43 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 56% | 1d ago | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 44 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 33d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 45 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | 2d ago | n/a |  |
| 46 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 15d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 47 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | n/a | 10d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 48 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (65%) | n/a | 18d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 49 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 18d ago | n/a |  |
| 50 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 6% | 8d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 51 | [ ] | Blood West (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | 55% | 1d ago | 42% |  |
| 52 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 54% | 17d ago | n/a |  |
| 53 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (50%) | n/a | 15d ago | n/a |  |
| 54 | [ ] | Poker Night 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | n/a | 2d ago | n/a |  |
| 55 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 15d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 56 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 5d ago | n/a |  |
| 57 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | n/a | 12d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 58 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 47% | 9d ago | n/a | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 59 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 18% | 7d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 60 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (59%) | 57% | 1d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 61 | [ ] | Metro Last Light Redux (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 15% | 2d ago | n/a |  |
| 62 | [ ] | Super Meat Boy Forever (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 50% | today | n/a |  |
| 63 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 48% | today | 35% |  |
| 64 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | n/a | 9d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 65 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 15 | 20 | 75% (last 20) | Does not open (77%) | n/a | today | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 66 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | n/a | 7d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 67 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 33% | 18d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 68 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 53% | today | 40% |  |
| 69 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 6d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 70 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 19d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 71 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 54d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 72 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 58% | 4d ago | 79% |  |
| 73 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 7d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 74 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 9d ago | n/a |  |
| 75 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 16d ago | n/a |  |
| 76 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (72%) | n/a | 6d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 77 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 36d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 78 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 4d ago | n/a |  |
| 79 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 57% | 3d ago | 64% |  |
| 80 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 36% | 12d ago | n/a |  |
| 81 | [ ] | Diablo® IV (STEAM) | 9 | 18 | 50% (since fix) | Does not open (59%) | 56% | 2d ago | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 82 | [ ] | Overwatch® (STEAM) | 9 | 14 | 64% (since fix) | Does not open (63%) | 58% | today | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 83 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 46% | 12d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 84 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 19d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 85 | [ ] | Graveyard Keeper 2 (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 86 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 7d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 87 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 57% | 2d ago | 50% |  |
| 88 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (56%) | n/a | 8d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 89 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 1d ago | n/a |  |
| 90 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 31% | 6d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 91 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 54% | 2d ago | n/a |  |
| 92 | [ ] | SimCity 4 Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | 3d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 93 | [ ] | CrossCode (GOG) | 12 | 20 | 60% (last 20) | Does not open (84%) | n/a | today | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 94 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 45% | 5d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 95 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 96 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 53% | 7d ago | n/a |  |
| 97 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 45% | 15d ago | n/a |  |
| 98 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 39d ago | n/a |  |
| 99 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 37% | today | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 100 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 7d ago | n/a |  |
| 101 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 59% | today | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 102 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 54% | 7d ago | n/a |  |
| 103 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 20d ago | n/a |  |
| 104 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 12d ago | n/a |  |
| 105 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 8d ago | n/a |  |
| 106 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 9d ago | n/a |  |
| 107 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 10d ago | n/a |  |
| 108 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 50% | 9d ago | n/a |  |
| 109 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (36%) | 55% | 2d ago | n/a |  |
| 110 | [ ] | Sort Them Ducks (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (70%) | n/a | today | n/a |  |

## Fix shipped, waiting for ratings (15)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | today | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 3 | Trackmania (STEAM) | n/a | 9 | 1 | 1d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Assassin's Creed II (STEAM) | n/a | 4 | 4 | 1d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 5 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 9d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 6 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 2 | 2 | today | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 7 | Red Dead Redemption (STEAM) | 2026-11-04 | 5 | 4 | 1d ago | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 8 | South Park The Fractured But Whole (STEAM) | n/a | 8 | 8 | today | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 9 | Rayman Legends (STEAM) | n/a | 9 | 9 | 1d ago | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 10 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 6d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 11 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 12d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 12 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 27d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 4 | 2 | 5d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | 4d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 15 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 4d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |

## Works, but the first launch usually fails (255)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 64 | 87 | 74% (14d) | Does not open (58%) | 95% | today | 94% |  |
| 2 | [ ] | Grand Theft Auto V Legacy (STEAM) | 160 | 217 | 74% (since fix) | Does not open (86%) | 86% | 1d ago | 87% |  |
| 3 | [ ] | Borderlands 2 (STEAM) | 54 | 103 | 52% (14d) | Does not open (77%) | 74% | today | 70% |  |
| 4 | [ ] | MONSTER HUNTER RISE (STEAM) | 46 | 84 | 55% (14d) | Does not open (80%) | 67% | today | 80% |  |
| 5 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 43 | 63 | 68% (14d) | Does not open (55%) | 83% | today | 77% |  |
| 6 | [ ] | Halo: The Master Chief Collection (STEAM) | 36 | 69 | 52% (since fix) | Does not open (44%) | 83% | today | 69% |  |
| 7 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 35 | 52 | 67% (14d) | Does not open (48%) | 73% | today | 80% |  |
| 8 | [ ] | Baldur's Gate 3 (STEAM) | 31 | 57 | 54% (14d) | Does not open (73%) | 83% | today | 88% |  |
| 9 | [ ] | Valheim (STEAM) | 85 | 152 | 56% (since fix) | Does not open (49%) | 78% | today | 72% |  |
| 10 | [ ] | Grand Theft Auto V (EPIC) | 26 | 32 | 81% (14d) | Does not open (89%) | 82% | today | 78% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 11 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 24 | 35 | 69% (14d) | Does not open (72%) | 73% | today | 78% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 12 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 23 | 24 | 96% (14d) | Does not open (75%) | 95% | today | 90% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 13 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 23 | 24 | 96% (14d) | Does not open (50%) | 87% | today | 91% |  |
| 14 | [ ] | Resident Evil 2 (STEAM) | 22 | 44 | 50% (14d) | Does not open (62%) | 82% | today | 76% |  |
| 15 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 22 | 95% (14d) | Does not open (90%) | 83% | today | 89% |  |
| 16 | [ ] | Terraria (STEAM) | 20 | 36 | 56% (14d) | Does not open (49%) | 60% | today | 70% |  |
| 17 | [ ] | ROB RUN (STEAM) | 20 | 34 | 59% (14d) | Does not open (80%) | 76% | today | 77% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 18 | [ ] | Counter-Strike 2 (STEAM) | 70 | 113 | 62% (since fix) | Does not open (69%) | 66% | today | 73% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 19 | [ ] | Devil May Cry 5 (STEAM) | 18 | 30 | 60% (14d) | Does not open (84%) | 65% | today | 59% |  |
| 20 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 18 | 29 | 62% (14d) | Does not open (82%) | 86% | today | 83% |  |
| 21 | [ ] | Bread and Fred (EPIC) | 18 | 30 | 60% (14d) | Does not open (58%) | 61% | 1d ago | 28% (drop) |  |
| 22 | [ ] | Assassin's Creed (STEAM) | 17 | 30 | 57% (14d) | Controller issues (71%) | 83% | today | 91% |  |
| 23 | [ ] | Call of Duty: Black Ops III (STEAM) | 17 | 33 | 52% (14d) | Does not open (78%) | 81% | today | 77% |  |
| 24 | [ ] | Lethal Company (STEAM) | 17 | 24 | 71% (14d) | Does not open (63%) | 83% | 1d ago | 72% |  |
| 25 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (14d) | Does not open (94%) | 60% | today | 56% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 26 | [ ] | Fallout: New Vegas (EPIC) | 19 | 20 | 95% (last 20) | Does not open (62%) | 85% | today | 81% |  |
| 27 | [ ] | Fallout 3: Game of the Year Edition (GOG) | 15 | 30 | 50% (14d) | Does not open (44%) | 82% | today | 70% |  |
| 28 | [ ] | ASTRONEER (STEAM) | 15 | 26 | 58% (14d) | Does not open (59%) | 82% | today | 75% |  |
| 29 | [ ] | Dead Island Definitive Edition (STEAM) | 15 | 21 | 71% (14d) | Does not open (59%) | 87% | 1d ago | 89% |  |
| 30 | [ ] | Rocket League (STEAM) | 17 | 20 | 85% (last 20) | Does not open (78%) | 81% | 1d ago | 71% |  |
| 31 | [ ] | Probably Stolen (STEAM) | 14 | 27 | 52% (14d) | Does not open (60%) | 83% | today | 78% |  |
| 32 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 14 | 20 | 70% (14d) | Does not open (41%) | 75% | today | 85% |  |
| 33 | [ ] | Fallout: New Vegas Ultimate Edition (GOG) | 13 | 25 | 52% (14d) | Does not open (58%) | 80% | today | 80% |  |
| 34 | [ ] | Assetto Corsa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (44%) | 82% | 1d ago | 82% |  |
| 35 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 13 | 23 | 57% (14d) | Does not open (76%) | 73% | today | 59% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 36 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (35%) | 82% | 3d ago | 95% |  |
| 37 | [ ] | One More Lawn (STEAM) | 19 | 20 | 95% (last 20) | Does not open (59%) | 61% | 1d ago | n/a |  |
| 38 | [ ] | Resident Evil 3 (STEAM) | 12 | 22 | 55% (14d) | Does not open (77%) | 86% | 1d ago | 84% |  |
| 39 | [ ] | Sid Meier's Civilization VI (STEAM) | 12 | 24 | 50% (14d) | Does not open (55%) | 86% | 1d ago | 82% |  |
| 40 | [ ] | Garry's Mod (STEAM) | 34 | 56 | 61% (since fix) | Does not open (83%) | 61% | today | 71% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 41 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (61%) | 92% | today | 97% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 42 | [ ] | 7 Days to Die (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 86% | today | 85% |  |
| 43 | [ ] | just volleyball (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 88% | 1d ago | 100% |  |
| 44 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (88%) | 84% | today | 42% (drop) |  |
| 45 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 95% | 2d ago | 100% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 46 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 29 | 52 | 56% (since fix) | Does not open (71%) | 89% | 1d ago | 92% |  |
| 47 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | 74% | 1d ago | 81% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 48 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (72%) | 63% | today | 48% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 49 | [ ] | DREDGE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (84%) | 65% | 3d ago | 43% (drop) | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 50 | [ ] | Dead Space (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 69% | today | 66% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 51 | [ ] | American Truck Simulator (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 69% | 1d ago | 69% |  |
| 52 | [ ] | Borderlands 3 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (54%) | 86% | 1d ago | 85% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 53 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 87% | 4d ago | 70% |  |
| 54 | [ ] | Euro Truck Simulator 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (68%) | 65% | today | 68% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 55 | [ ] | Overcooked! 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (93%) | 91% | today | n/a |  |
| 56 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 76% | 2d ago | 72% |  |
| 57 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 79% | today | 83% |  |
| 58 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 69% | today | 60% |  |
| 59 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (61%) | 86% | 1d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 60 | [ ] | Hello Kitty Island Adventure (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 68% | 1d ago | 43% (drop) |  |
| 61 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (43%) | 78% | 2d ago | 70% |  |
| 62 | [ ] | Until Then (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 71% | 2d ago | 88% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 63 | [ ] | Cry of Fear (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | 60% | 1d ago | 57% |  |
| 64 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 78% | 1d ago | 83% |  |
| 65 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (91%) | 92% | today | 80% | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 66 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 16d ago | n/a |  |
| 67 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (60%) | 61% | 3d ago | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 68 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 73% | 4d ago | 69% |  |
| 69 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (70%) | 60% | 5d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 70 | [ ] | Alien: Isolation (EPIC) | 11 | 20 | 55% (last 20) | Does not open (79%) | 81% | today | n/a |  |
| 71 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 63% | 2d ago | 64% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 72 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (46%) | 80% | today | 54% (drop) |  |
| 73 | [ ] | No, I'm not a Human (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 90% | 1d ago | 83% |  |
| 74 | [ ] | Tales of ARISE (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (62%) | 90% | 1d ago | 92% |  |
| 75 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (78%) | 64% | 1d ago | 44% (drop) | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 76 | [ ] | SurrounDead (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (79%) | 78% | 3d ago | 80% |  |
| 77 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 81% | 2d ago | 75% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 78 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 77% | today | 76% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 79 | [ ] | Far Cry® 3 (STEAM) | 8 | 14 | 57% (since fix) | Does not open (86%) | 60% | today | 59% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 80 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 61% | 1d ago | 36% (drop) | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 81 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 78% | 3d ago | n/a |  |
| 82 | [ ] | Cave Story+ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (64%) | 88% | today | 88% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 83 | [ ] | FINAL FANTASY (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 82% | today | 87% |  |
| 84 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 71% | 11d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 85 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 29 | 52% (since fix) | Controller issues (74%) | 90% | today | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 86 | [ ] | Fate/stay night REMASTERED (STEAM) | 12 | 20 | 60% (last 20) | No graphics (56%) | 100% | 1d ago | 93% |  |
| 87 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (76%) | 93% | 2d ago | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 88 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 86% | 2d ago | n/a |  |
| 89 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (95%) | 84% | 3d ago | 90% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 90 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (48%) | 81% | 1d ago | 60% |  |
| 91 | [ ] | Disgaea 5 Complete (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 82% | today | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 92 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (62%) | 91% | today | 100% |  |
| 93 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 62% | 1d ago | 17% (drop) |  |
| 94 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 71% | today | 73% |  |
| 95 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 20 | 65% (last 20) | Does not open (52%) | 75% | 1d ago | 79% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 96 | [ ] | Saints Row IV Re-Elected (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | today | n/a |  |
| 97 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 90% | 7d ago | 100% |  |
| 98 | [ ] | Cassette Beasts (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 72% | today | n/a |  |
| 99 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 81% | 3d ago | 91% |  |
| 100 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (55%) | 80% | 1d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 101 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 66% | 6d ago | 60% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 102 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 72% | 8d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 103 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 76% | 3d ago | n/a |  |
| 104 | [ ] | Gambonanza (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 94% | today | n/a |  |
| 105 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Does not open (48%) | 96% | 1d ago | n/a |  |
| 106 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 85% | 5d ago | 88% |  |
| 107 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 69% | 1d ago | 70% |  |
| 108 | [ ] | Disco Elysium - The Final Cut (EPIC) | 10 | 20 | 50% (last 20) | Does not open (76%) | 82% | today | 86% |  |
| 109 | [ ] | Fable - The Lost Chapters (STEAM) | 10 | 20 | 50% (last 20) | Does not open (38%) | 82% | today | 69% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 110 | [ ] | Sable (EPIC) | 14 | 20 | 70% (last 20) | No graphics (43%) | 87% | 2d ago | 100% |  |
| 111 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (64%) | 75% | 2d ago | 64% |  |
| 112 | [ ] | Mini Motorways (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 76% | 1d ago | 75% | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 113 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 73% | 6d ago | 46% (drop) |  |
| 114 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 10 | 20 | 50% (last 20) | Does not open (62%) | 71% | today | 83% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 115 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (92%) | 60% | 2d ago | 62% |  |
| 116 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 76% | 2d ago | 85% |  |
| 117 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 8d ago | n/a |  |
| 118 | [ ] | DOOM 64 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (63%) | 60% | today | 25% (drop) |  |
| 119 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 68% | 6d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 120 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 67% | 7d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 121 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 62% | today | 58% |  |
| 122 | [ ] | River City Girls (EPIC) | 10 | 20 | 50% (last 20) | Does not open (50%) | 69% | 1d ago | 50% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 123 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (74%) | 92% | 2d ago | 83% |  |
| 124 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (73%) | 74% | today | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 125 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 69% | 18d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 126 | [ ] | Age of Empires II (2013) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 91% | 1d ago | n/a |  |
| 127 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 91% | 2d ago | 88% |  |
| 128 | [ ] | Fallout 4: Game of the Year Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (65%) | 86% | today | 57% (drop) |  |
| 129 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 67% | 3d ago | 44% (drop) | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 130 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 77% | 3d ago | 79% |  |
| 131 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 1d ago | n/a |  |
| 132 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (44%) | 81% | 3d ago | 62% |  |
| 133 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 62% | 12d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 134 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 75% | 10d ago | 75% |  |
| 135 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | 5d ago | 100% |  |
| 136 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 73% | 4d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 137 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (86%) | 82% | 4d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 138 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 75% | today | 92% |  |
| 139 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 68% | 4d ago | 86% |  |
| 140 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 88% | today | 91% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 141 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 88% | 10d ago | n/a |  |
| 142 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 79% | 8d ago | n/a |  |
| 143 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 63% | 2d ago | n/a |  |
| 144 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 81% | 9d ago | n/a |  |
| 145 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Does not open (43%) | 93% | 1d ago | n/a |  |
| 146 | [ ] | Space Engineers (STEAM) | 19 | 20 | 95% (last 20) | No graphics (50%) | 80% | 1d ago | n/a |  |
| 147 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 100% | 4d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 148 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 68% | 30d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 149 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (86%) | 96% | 7d ago | n/a |  |
| 150 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 78% | today | n/a |  |
| 151 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 86% | 9d ago | 92% |  |
| 152 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 65% | 1d ago | 80% |  |
| 153 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 82% | 7d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 154 | [ ] | Torchlight II (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 78% | today | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 155 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 91% | 2d ago | n/a |  |
| 156 | [ ] | Ratatan (STEAM) | 13 | 20 | 65% (last 20) | Does not open (47%) | 87% | today | 82% |  |
| 157 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 86% | 3d ago | 86% |  |
| 158 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 12 | 20 | 60% (last 20) | Does not open (76%) | 71% | 1d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 159 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 61% | 8d ago | n/a |  |
| 160 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | 1d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 161 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 82% | 4d ago | 90% |  |
| 162 | [ ] | Tearscape (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (71%) | 91% | 1d ago | n/a | [#248](https://github.com/GameNative/gamenative-compat/issues/248) |
| 163 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 88% | 13d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 164 | [ ] | Big Walk (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 79% | 1d ago | n/a |  |
| 165 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 90% | 1d ago | n/a |  |
| 166 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 93% | 2d ago | n/a |  |
| 167 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (36%) | 74% | 11d ago | n/a |  |
| 168 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 90% | 6d ago | 92% |  |
| 169 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (71%) | 74% | 3d ago | n/a |  |
| 170 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (53%) | 68% | today | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 171 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 69% | 5d ago | 73% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 172 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | 60% | 12d ago | n/a |  |
| 173 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 82% | 1d ago | 80% |  |
| 174 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 85% | 1d ago | 93% |  |
| 175 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 89% | 8d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 176 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (53%) | 62% | 6d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 177 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 20d ago | n/a |  |
| 178 | [ ] | Control Ultimate Edition (GOG) | 13 | 20 | 65% (last 20) | Does not open (82%) | 73% | 1d ago | n/a |  |
| 179 | [ ] | Ultimate Custom Night (STEAM) | 13 | 20 | 65% (last 20) | No graphics (57%) | 65% | today | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 180 | [ ] | Sonic Origins (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 80% | 1d ago | 73% |  |
| 181 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 91% | 1d ago | n/a |  |
| 182 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 91% | 5d ago | 94% |  |
| 183 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (65%) | 62% | 7d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 184 | [ ] | Metro Exodus (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 81% | today | n/a |  |
| 185 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 75% | 2d ago | n/a |  |
| 186 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 72% | 5d ago | 75% |  |
| 187 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (69%) | 92% | 1d ago | n/a | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 188 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 79% | 2d ago | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 189 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 64% | 6d ago | 60% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 190 | [ ] | Heavy Rain (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (71%) | 92% | 1d ago | 92% |  |
| 191 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 83% | 5d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 192 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 80% | 1d ago | 68% |  |
| 193 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 84% | 1d ago | 89% |  |
| 194 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (81%) | 64% | 6d ago | 71% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 195 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (47%) | 100% | 1d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 196 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 73% | 7d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 197 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 68% | 6d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 198 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 79% | 2d ago | 77% |  |
| 199 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (50%) | 80% | 9d ago | 83% |  |
| 200 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 94% | 4d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 201 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (47%) | 90% | 2d ago | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 202 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 69% | 5d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 203 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 70% | 2d ago | 64% |  |
| 204 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 91% | 5d ago | n/a |  |
| 205 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 73% | 4d ago | n/a |  |
| 206 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 75% | today | n/a |  |
| 207 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 84% | 2d ago | 79% |  |
| 208 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (67%) | 75% | 2d ago | 70% |  |
| 209 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (80%) | 95% | today | n/a |  |
| 210 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 61% | 1d ago | n/a |  |
| 211 | [ ] | Rustler - Grand Theft Horse (EPIC) | 14 | 20 | 70% (last 20) | Does not open (58%) | 68% | today | n/a |  |
| 212 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 78% | 10d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 213 | [ ] | Ghostwire Tokyo (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 67% | today | n/a | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 214 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 64% | today | n/a |  |
| 215 | [ ] | Look Outside (GOG) | 12 | 20 | 60% (last 20) | Does not open (100%) | 67% | today | n/a |  |
| 216 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 67% | today | n/a |  |
| 217 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 74% | 2d ago | 91% |  |
| 218 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | 2d ago | n/a |  |
| 219 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (40%) | 67% | 1d ago | n/a |  |
| 220 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (54%) | 93% | 10d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 221 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (54%) | 100% | 18d ago | n/a |  |
| 222 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 73% | today | n/a |  |
| 223 | [ ] | Dying Light (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 63% | 1d ago | 42% (drop) |  |
| 224 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 90% | 6d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 225 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 92% | 8d ago | n/a |  |
| 226 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 61% | 2d ago | 55% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 227 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (77%) | 93% | 7d ago | n/a |  |
| 228 | [ ] | Ace Attorney Investigations Collection (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 94% | today | 95% |  |
| 229 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 71% | 2d ago | n/a |  |
| 230 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 85% | 5d ago | n/a |  |
| 231 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (88%) | 75% | 4d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 232 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 93% | 18d ago | n/a |  |
| 233 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (82%) | 82% | 4d ago | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 234 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 62% | 7d ago | n/a |  |
| 235 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 14d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 236 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (54%) | 79% | 5d ago | n/a |  |
| 237 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 86% | 5d ago | n/a |  |
| 238 | [ ] | Devil Daggers (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 69% | 3d ago | n/a |  |
| 239 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (54%) | 83% | 13d ago | n/a |  |
| 240 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (92%) | 92% | today | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 241 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 91% | 7d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 242 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 7d ago | n/a |  |
| 243 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 89% | 4d ago | n/a |  |
| 244 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 75% | 6d ago | n/a |  |
| 245 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (75%) | 79% | 14d ago | n/a |  |
| 246 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 68% | 5d ago | 73% |  |
| 247 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 88% | 4d ago | 81% |  |
| 248 | [ ] | Divinum (STEAM) | 11 | 20 | 55% (last 20) | Does not open (89%) | 80% | 1d ago | n/a |  |
| 249 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 65% | today | 50% |  |
| 250 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | 60% | 24d ago | n/a |  |
| 251 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (73%) | 70% | 5d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 252 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 71% | 6d ago | n/a |  |
| 253 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (78%) | 82% | today | n/a |  |
| 254 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (33%) | 71% | 11d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 255 | [ ] | Azure Striker Gunvolt Trilogy Enhanced (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | today | n/a |  |

## Recently recovered (171)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 908 | 2026-12-04 | 1171 | 72% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 287 | 2026-11-14 | 477 | 83% |  |
| 3 | [x] | MONSTER HUNTER RISE (STEAM) | 238 | 2026-11-17 | 512 | 67% |  |
| 4 | [x] | Counter-Strike 2 (STEAM) | 181 | 2026-12-10 | 262 | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [x] | Welcome to Elderfield (STEAM) | 165 | 2026-12-08 | 224 | 48% |  |
| 6 | [x] | Buckshot Roulette (STEAM) | 162 | 2026-12-04 | 378 | 77% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 7 | [x] | DREDGE (EPIC) | 161 | 2026-12-06 | 202 | 65% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Alan Wake (STEAM) | 152 | 2026-11-14 | 199 | 93% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | Metro 2033 Redux (STEAM) | 135 | 2026-12-09 | 261 | 59% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 10 | [x] | Garry's Mod (STEAM) | 135 | 2026-12-14 | 201 | 61% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 11 | [x] | Hogwarts Legacy (STEAM) | 117 | 2026-12-03 | 174 | 48% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 12 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 102 | 2026-11-29 | 179 | 74% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 13 | [x] | Euro Truck Simulator 2 (STEAM) | 94 | 2026-11-23 | 175 | 65% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 14 | [x] | OMORI (STEAM) | 90 | 2026-12-07 | 128 | 44% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 15 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 146 | 82% |  |
| 16 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 83 | 2026-12-09 | 117 | 63% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 17 | [x] | Far Cry® 3 (STEAM) | 80 | 2026-12-04 | 94 | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 18 | [x] | Pathogenic (STEAM) | 78 | 2026-12-07 | 194 | 69% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 19 | [x] | BioShock Remastered (EPIC) | 74 | 2026-12-14 | 119 | 60% | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 20 | [x] | Counter-Strike (STEAM) | 70 | 2026-12-13 | 145 | 42% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 21 | [x] | ROB RUN (STEAM) | 70 | 2026-11-17 | 104 | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 22 | [x] | Horizon Chase Turbo (EPIC) | 69 | 2026-12-03 | 203 | 65% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 23 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 69 | 2026-11-23 | 89 | 81% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 24 | [x] | Bully: Scholarship Edition (STEAM) | 67 | 2026-12-11 | 194 | 43% |  |
| 25 | [x] | Transistor (STEAM) | 62 | 2026-12-03 | 72 | 45% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 26 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 58 | 2026-11-15 | 101 | 72% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 27 | [x] | POSTAL 2 (STEAM) | 55 | 2026-12-13 | 106 | 56% |  |
| 28 | [x] | MapleStory (STEAM) | 55 | 2026-12-08 | 60 | 72% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 29 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 54 | 2026-12-06 | 124 | 78% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 30 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 54 | 2026-12-09 | 65 | 74% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 31 | [x] | Bloodstained: Ritual of the Night (EPIC) | 53 | 2026-12-08 | 101 | 63% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 32 | [x] | Fallout: New Vegas PCR (STEAM) | 52 | 2026-11-20 | 84 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 33 | [x] | GRID (STEAM) | 52 | 2026-11-21 | 73 | 35% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 34 | [x] | Hi-Fi RUSH (STEAM) | 51 | 2026-12-12 | 90 | 63% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 35 | [x] | Until Then (STEAM) | 50 | 2026-12-10 | 78 | 71% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 36 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 49 | 2026-12-08 | 79 | 71% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 37 | [x] | FINAL FANTASY XIII (STEAM) | 47 | 2026-11-22 | 384 | 76% |  |
| 38 | [x] | Absolute Drift (EPIC) | 47 | 2026-12-05 | 188 | 82% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 39 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 46 | 2026-11-25 | 60 | 79% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 40 | [x] | Sifu (EPIC) | 44 | 2026-12-11 | 97 | 64% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 41 | [x] | Necesse (STEAM) | 44 | 2026-11-22 | 53 | 71% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 42 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 43 | 2026-11-29 | 63 | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 43 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 79 | 62% |  |
| 44 | [x] | Watch_Dogs (STEAM) | 42 | 2026-12-13 | 65 | 51% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 45 | [x] | Watch_Dogs 2 (STEAM) | 41 | 2026-11-30 | 53 | 81% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 46 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 37 | 2026-12-03 | 73 | 92% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 47 | [x] | Hollow Knight: Silksong (GOG) | 37 | 2026-12-04 | 70 | 79% |  |
| 48 | [x] | Mark of the Deep (EPIC) | 35 | 2026-12-13 | 54 | 65% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 49 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 44 | 69% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 50 | [x] | Art of Rally (EPIC) | 32 | 2026-12-10 | 76 | 73% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 51 | [x] | HELLDIVERS™ (STEAM) | 32 | 2026-11-30 | 44 | 61% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 52 | [x] | Alex Kidd in Miracle World DX (EPIC) | 32 | 2026-12-06 | 42 | 82% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 53 | [x] | Sonic Generations (STEAM) | 32 | 2026-12-03 | 41 | 69% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 54 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 31 | 2026-12-12 | 123 | 55% |  |
| 55 | [x] | DOOM 64 (EPIC) | 31 | 2026-12-06 | 95 | 60% |  |
| 56 | [x] | Owlboy (STEAM) | 31 | 2026-12-03 | 75 | 76% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 57 | [x] | Yume Nikki (STEAM) | 31 | 2026-11-20 | 54 | 59% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 58 | [x] | Sable (EPIC) | 29 | 2026-11-29 | 54 | 87% |  |
| 59 | [x] | METAL SLUG 3 (STEAM) | 29 | 2026-11-24 | 42 | 83% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 60 | [x] | River City Girls (EPIC) | 28 | 2026-12-08 | 52 | 69% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 61 | [x] | War Thunder (STEAM) | 28 | 2026-12-12 | 33 | 60% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 62 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 27 | 2026-11-17 | 46 | 72% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 63 | [x] | A Plague Tale: Innocence (STEAM) | 27 | 2026-12-05 | 31 | 74% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 64 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 25 | 2026-12-11 | 56 | 51% |  |
| 65 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 25 | 2026-11-15 | 35 | 71% |  |
| 66 | [x] | Supermarket Together (STEAM) | 25 | 2026-11-18 | 32 | 80% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 67 | [x] | Alien: Isolation (EPIC) | 24 | 2026-12-06 | 58 | 81% |  |
| 68 | [x] | Breathedge (STEAM) | 24 | 2026-11-23 | 43 | 88% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 69 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-14 | 60 | 60% |  |
| 70 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 36 | 65% |  |
| 71 | [x] | One More Lawn (STEAM) | 23 | 2026-12-14 | 31 | 61% |  |
| 72 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 28 | 69% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 73 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 23 | 2026-11-19 | 25 | 68% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 74 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 72 | 90% |  |
| 75 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 40 | 71% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 76 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 69% |  |
| 77 | [x] | Plague Inc: Evolved (STEAM) | 22 | 2026-12-09 | 36 | 64% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 78 | [x] | Romestead (STEAM) | 22 | 2026-12-08 | 33 | 62% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 79 | [x] | Opus Magnum (STEAM) | 22 | 2026-12-05 | 32 | 93% |  |
| 80 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 67% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 81 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 31 | 73% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 82 | [x] | Elite Dangerous (STEAM) | 22 | 2026-12-14 | 23 | 62% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 83 | [x] | Metro 2033 (STEAM) | 21 | 2026-11-29 | 38 | 71% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 84 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 71% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 85 | [x] | Flotsam (EPIC) | 20 | 2026-11-20 | 45 | 54% |  |
| 86 | [x] | MudRunner (EPIC) | 20 | 2026-12-11 | 40 | 62% |  |
| 87 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 39 | 91% |  |
| 88 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 89 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 90 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 19 | 2026-12-11 | 31 | 59% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 91 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 30 | 65% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 92 | [x] | Saints Row IV Re-Elected (EPIC) | 18 | 2026-12-08 | 54 | 79% |  |
| 93 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 44 | 70% |  |
| 94 | [x] | Sol Cesto (STEAM) | 18 | 2026-12-08 | 31 | 67% |  |
| 95 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 53% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 96 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 21 | 68% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 97 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 98 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 17 | 2026-12-05 | 51 | 76% |  |
| 99 | [x] | Dying Light (EPIC) | 17 | 2026-12-06 | 38 | 63% |  |
| 100 | [x] | Goat Simulator (STEAM) | 17 | 2026-12-09 | 35 | 59% |  |
| 101 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 30 | 79% |  |
| 102 | [x] | No More Heroes (STEAM) | 17 | 2026-12-07 | 30 | 73% |  |
| 103 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 104 | [x] | Look Outside (GOG) | 16 | 2026-11-29 | 25 | 67% |  |
| 105 | [x] | Hotline Miami (GOG) | 16 | 2026-11-18 | 24 | 75% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 106 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 107 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 108 | [x] | GRADIUS origin collection (STEAM) | 16 | 2026-12-13 | 20 | 92% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 109 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 15 | 2026-11-15 | 31 | 72% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 110 | [x] | [REDACTED] (EPIC) | 15 | 2026-12-14 | 23 | 67% |  |
| 111 | [x] | Subnautica 2 (STEAM) | 15 | 2026-11-15 | 23 | 90% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 112 | [x] | Rustler - Grand Theft Horse (EPIC) | 15 | 2026-12-04 | 22 | 68% |  |
| 113 | [x] | DOOM 3: BFG Edition (GOG) | 15 | 2026-12-01 | 22 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 114 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 115 | [x] | Maneater (STEAM) | 15 | 2026-11-29 | 21 | 68% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 116 | [x] | Russian Fishing 4 (STEAM) | 15 | 2026-12-01 | 21 | 78% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 117 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 118 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 47 | 64% |  |
| 119 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 34 | 31% |  |
| 120 | [x] | Assassin's Creed Odyssey (STEAM) | 14 | 2026-12-13 | 32 | 23% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 121 | [x] | DAEMON X MACHINA (EPIC) | 14 | 2026-12-05 | 31 | 62% |  |
| 122 | [x] | Football Manager 2024 (EPIC) | 14 | 2026-12-10 | 27 | 37% |  |
| 123 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 124 | [x] | Mortal Shell (EPIC) | 14 | 2026-12-12 | 24 | 63% |  |
| 125 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 14 | 2026-12-09 | 23 | 80% |  |
| 126 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 127 | [x] | State of Decay 2 (STEAM) | 14 | 2026-12-14 | 23 | 60% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 128 | [x] | Dark Sector (STEAM) | 14 | 2026-12-04 | 21 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 129 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 67% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 130 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 20 | 68% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 131 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 132 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 34 | 74% |  |
| 133 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 29 | 88% |  |
| 134 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 13 | 2026-12-09 | 26 | 56% |  |
| 135 | [x] | Katana ZERO (GOG) | 13 | 2026-12-14 | 23 | 60% |  |
| 136 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 137 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 2026-11-26 | 22 | 100% |  |
| 138 | [x] | Sonic Superstars (STEAM) | 13 | 2026-11-21 | 21 | 73% |  |
| 139 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 140 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 141 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 71% |  |
| 142 | [x] | This War of Mine (STEAM) | 12 | 2026-11-17 | 28 | 70% |  |
| 143 | [x] | Mini Metro (STEAM) | 12 | 2026-11-16 | 27 | 73% |  |
| 144 | [x] | Delver (STEAM) | 12 | 2026-12-05 | 24 | 85% |  |
| 145 | [x] | Drop Duchy (EPIC) | 12 | 2026-12-11 | 21 | 60% |  |
| 146 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 147 | [x] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 2026-12-13 | 20 | 62% |  |
| 148 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 149 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 150 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 151 | [x] | Akane (STEAM) | 11 | 2026-11-29 | 25 | n/a |  |
| 152 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 67% |  |
| 153 | [x] | Strider (STEAM) | 11 | 2026-11-20 | 25 | 77% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 154 | [x] | Hitman: Absolution (GOG) | 11 | 2026-12-14 | 23 | 82% |  |
| 155 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 23 | 61% |  |
| 156 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 22 | 75% |  |
| 157 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 158 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 159 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 20 | 75% |  |
| 160 | [x] | CS2D (STEAM) | 10 | 2026-11-29 | 35 | 83% |  |
| 161 | [x] | Rollout Inline (STEAM) | 10 | 2026-12-13 | 27 | 60% |  |
| 162 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 59% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 163 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | n/a |  |
| 164 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 21 | 27% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 165 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 166 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 167 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 168 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 169 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 9 | 2026-11-16 | 20 | 87% |  |
| 170 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 56% |  |
| 171 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 8 | 2026-12-04 | 20 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
