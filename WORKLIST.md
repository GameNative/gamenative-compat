# GameNative compatibility worklist

Generated: `2026-12-12T04:15:11.818Z` · Ratings since: `2026-09-13T04:15:11.818Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Probably does not work | 118 |
| Fix shipped, waiting for ratings | 16 |
| First launch fails | 260 |
| Mixed | 406 |
| Works | 1001 |
| Total | 1889 |

## Does not work (88)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 340 | 445 | 76% (since fix) | Does not open (89%) | 53% | today | 62% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | ELDEN RING (STEAM) | 43 | 46 | 93% (since fix) | Does not open (87%) | 59% | today | 59% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 3 | [ ] | RimWorld (STEAM) | 37 | 43 | 86% (14d) | Does not open (64%) | 54% | today | 18% (drop) | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 4 | [x] 2026-10-18 | Project Zomboid (STEAM) | 90 | 103 | 87% (since fix) | Does not open (68%) | 32% | today | 38% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 5 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 22 | 28 | 79% (14d) | Does not open (78%) | 48% | today | 60% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 6 | [ ] | VRChat (STEAM) | 15 | 18 | 83% (since fix) | Does not open (84%) | 30% | today | 38% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 7 | [ ] | Super Animal Royale (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 46% | 5d ago | n/a | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 8 | [ ] | Order of the Sinking Star (STEAM) | 18 | 21 | 86% (14d) | Does not open (71%) | 55% | today | n/a | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 9 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 16 | 20 | 80% (last 20) | Does not open (100%) | 23% | today | n/a | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 10 | [ ] | Borderlands 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (76%) | 44% | today | 45% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 11 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 18 | 20 | 90% (last 20) | Does not open (86%) | 47% | today | 63% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 12 | [ ] | Hogwarts Legacy (EPIC) | 14 | 20 | 70% (last 20) | Does not open (83%) | 48% | 1d ago | 19% (drop) | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 13 | [ ] | Metro: Last Light Redux (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 39% | 4d ago | 20% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 14 | [ ] | Bloons TD 6 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (80%) | 43% | today | 30% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 15 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (90%) | 35% | today | n/a | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 16 | [ ] | Phasmophobia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (70%) | 38% | 1d ago | 58% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 17 | [ ] | Mafia II (Classic) (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 22% | 5d ago | n/a | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 18 | [ ] | Forza Horizon 4 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (69%) | 46% | 4d ago | 62% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 19 | [ ] | ScourgeBringer (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 10% | today | n/a | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 20 | [ ] | Scott Pilgrim vs The World (STEAM) | 10 | 13 | 77% (since fix) | Does not open (71%) | 52% | 3d ago | n/a | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 21 | [ ] | Vampire Survivors (EPIC) | 14 | 20 | 70% (last 20) | Does not open (66%) | 47% | 2d ago | n/a | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 22 | [ ] | Driver: Parallel Lines (STEAM) | 19 | 20 | 95% (last 20) | Does not open (67%) | 31% | 1d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 23 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (70%) | 59% | 3d ago | 27% (drop) | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 24 | [ ] | Path of Exile (STEAM) | 15 | 20 | 75% (last 20) | Does not open (84%) | 24% | 1d ago | 17% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 25 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 10% | 5d ago | n/a | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 26 | [ ] | Dust: An Elysian Tail (STEAM) | 19 | 20 | 95% (last 20) | Does not open (84%) | 20% | 6d ago | n/a | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 27 | [ ] | Mortal Kombat 11 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 56% | 1d ago | n/a | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 28 | [ ] | Dead Island 2 (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 49% | 12d ago | n/a | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 29 | [ ] | Path of Exile 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (78%) | 56% | today | 55% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 30 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | 48% | 1d ago | 71% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 31 | [ ] | Stumble Guys (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 42% | today | 50% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 32 | [ ] | skate. (STEAM) | 19 | 20 | 95% (last 20) | Does not open (82%) | 7% | 10d ago | 0% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 33 | [ ] | Peggle Deluxe (STEAM) | 12 | 17 | 71% (since fix) | Does not open (90%) | 53% | 5d ago | n/a | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 34 | [ ] | Call of Duty: Black Ops II (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 48% | today | 47% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 35 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 6% | 2d ago | n/a | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 36 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (89%) | 30% | 5d ago | n/a | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 37 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 50% | 13d ago | n/a | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 38 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (69%) | 15% | 1d ago | n/a | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 39 | [ ] | Metro 2033 Redux (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 44% | 2d ago | n/a | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 40 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | 7% | today | n/a | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 41 | [ ] | CARRION (GOG) | 19 | 20 | 95% (last 20) | Does not open (71%) | 10% | 8d ago | n/a | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 42 | [ ] | Detroit: Become Human (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 51% | 4d ago | n/a | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 43 | [ ] | Minecraft Dungeons II (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 51% | 1d ago | n/a | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 44 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (88%) | 0% | 28d ago | n/a | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 45 | [ ] | VALORANT (EPIC) | 16 | 20 | 80% (last 20) | Does not open (91%) | 44% | 1d ago | n/a | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 46 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (81%) | 0% | today | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 47 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (71%) | 36% | 23d ago | n/a | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 48 | [ ] | Dead Space 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (66%) | 24% | 1d ago | 30% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 49 | [ ] | Saints Row: The Third (STEAM) | 20 | 20 | 100% (last 20) | Does not open (82%) | 39% | 18d ago | n/a | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 50 | [ ] | Ghost Trick: Phantom Detective (STEAM) | 20 | 20 | 100% (last 20) | Does not open (54%) | 0% | 45d ago | n/a | [#72](https://github.com/GameNative/gamenative-compat/issues/72) |
| 51 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 17% | 2d ago | n/a | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 52 | [ ] | The Witcher: Enhanced Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (66%) | 11% | 2d ago | n/a | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 53 | [ ] | Burnout™ Paradise Remastered (STEAM) | 19 | 20 | 95% (last 20) | Does not open (97%) | 10% | 12d ago | n/a | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 54 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (79%) | 9% | 8d ago | n/a | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 55 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (89%) | 32% | 10d ago | n/a | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 56 | [ ] | Prince of Persia The Lost Crown (STEAM) | 10 | 11 | 91% (since fix) | Does not open (94%) | 28% | 2d ago | 20% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 57 | [ ] | GRID 2 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 0% | 3d ago | n/a | [#25](https://github.com/GameNative/gamenative-compat/issues/25) |
| 58 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (97%) | 10% | 24d ago | 9% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 59 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (54%) | 17% | 11d ago | n/a | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 60 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (69%) | 0% | 4d ago | n/a | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 61 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (69%) | 47% | today | n/a | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 62 | [ ] | Elite Dangerous (STEAM) | 19 | 20 | 95% (last 20) | Does not open (89%) | 55% | 10d ago | n/a | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 63 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 6% | 10d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 64 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (84%) | 7% | 1d ago | n/a | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 65 | [ ] | Fallout (GOG) | 14 | 20 | 70% (last 20) | Does not open (78%) | 12% | 4d ago | n/a | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 66 | [ ] | GrandChase (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | 4% | today | n/a | [#84](https://github.com/GameNative/gamenative-compat/issues/84) |
| 67 | [ ] | The Evil Within (EPIC) | 19 | 20 | 95% (last 20) | Does not open (70%) | 18% | 1d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 68 | [ ] | Blood Omen: Legacy of Kain (GOG) | 16 | 20 | 80% (last 20) | Does not open (54%) | 46% | 14d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 69 | [ ] | Marvel Rivals (STEAM) | 18 | 20 | 90% (last 20) | Does not open (82%) | 0% | 27d ago | n/a | [#47](https://github.com/GameNative/gamenative-compat/issues/47) |
| 70 | [ ] | Half-Life: Blue Shift (STEAM) | 17 | 20 | 85% (last 20) | Does not open (94%) | 43% | 14d ago | n/a | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 71 | [ ] | Happy Wheels (STEAM) | 14 | 20 | 70% (last 20) | No graphics (52%) | 46% | 1d ago | n/a | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 72 | [ ] | Beat Saber (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 48% | 21d ago | n/a | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 73 | [ ] | Sheepy: A Short Adventure (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 19% | 4d ago | n/a | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 74 | [ ] | Halo: Spartan Assault (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 45% | 3d ago | n/a | [#284](https://github.com/GameNative/gamenative-compat/issues/284) |
| 75 | [ ] | Fahrenheit: Indigo Prophecy Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 23% | 3d ago | n/a | [#190](https://github.com/GameNative/gamenative-compat/issues/190) |
| 76 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 12% | 6d ago | n/a | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 77 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (64%) | 31% | 4d ago | n/a | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 78 | [ ] | SteamVR (STEAM) | 16 | 20 | 80% (last 20) | Does not open (80%) | 8% | 15d ago | n/a | [#528](https://github.com/GameNative/gamenative-compat/issues/528) |
| 79 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 38% | 13d ago | n/a | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 80 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | Does not open (62%) | 22% | 5d ago | n/a | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 81 | [ ] | DNF Duel (EPIC) | 14 | 20 | 70% (last 20) | Does not open (71%) | 48% | 5d ago | n/a | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 82 | [ ] | Split/Second (STEAM) | 17 | 20 | 85% (last 20) | No graphics (63%) | 18% | 7d ago | n/a | [#89](https://github.com/GameNative/gamenative-compat/issues/89) |
| 83 | [ ] | Mafia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 31% | 4d ago | n/a | [#120](https://github.com/GameNative/gamenative-compat/issues/120) |
| 84 | [ ] | tModLoader (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 12% | 2d ago | n/a | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 85 | [ ] | FINAL FANTASY VIII (STEAM) | 16 | 20 | 80% (last 20) | Does not open (63%) | 40% | 18d ago | n/a | [#150](https://github.com/GameNative/gamenative-compat/issues/150) |
| 86 | [ ] | Diablo + Hellfire (GOG) | 15 | 20 | 75% (last 20) | Does not open (67%) | 50% | 5d ago | n/a | [#111](https://github.com/GameNative/gamenative-compat/issues/111) |
| 87 | [ ] | OneShot (STEAM) | 14 | 20 | 70% (last 20) | Does not open (92%) | 0% | 5d ago | n/a | [#174](https://github.com/GameNative/gamenative-compat/issues/174) |
| 88 | [ ] | Overwatch® (STEAM) | 8 | 11 | 73% (since fix) | Does not open (63%) | 53% | 19d ago | n/a | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |

## Probably does not work (118)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Terra Memoria (STEAM) | 23 | 24 | 96% (14d) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 2 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 20 | 29 | 69% (14d) | Does not open (61%) | 44% | today | 61% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 3 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (14d) | Graphics glitches (90%) | n/a | 13d ago | n/a |  |
| 4 | [ ] | Dead by Daylight (STEAM) | 10 | 16 | 63% (since fix) | Does not open (71%) | 57% | today | 60% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 5 | [ ] | Garry's Mod (STEAM) | 33 | 52 | 63% (since fix) | Does not open (83%) | 58% | today | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 6 | [ ] | Saints Row 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (98%) | 37% | today | 52% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 7 | [ ] | eFootball™ (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 54% | today | 50% |  |
| 8 | [ ] | The Sims™ 4 (STEAM) | 26 | 46 | 57% (since fix) | Does not open (82%) | 57% | today | 83% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 9 | [ ] | Castlevania Anniversary Collection (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 59% | 1d ago | 31% (drop) | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 10 | [ ] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 28 | 51 | 55% (since fix) | Does not open (75%) | 46% | 1d ago | 78% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 11 | [ ] | POSTAL 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (59%) | 55% | 2d ago | 44% |  |
| 12 | [ ] | Mark of the Deep (EPIC) | 11 | 20 | 55% (last 20) | Does not open (87%) | 54% | 3d ago | n/a | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 13 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (88%) | n/a | 5d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 14 | [x] 2026-10-18 | Just Cause 2 (STEAM) | 23 | 34 | 68% (since fix) | Does not open (74%) | 52% | today | n/a | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 15 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | 50% | 1d ago | n/a |  |
| 16 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 39d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 17 | [ ] | Watch_Dogs (STEAM) | 8 | 16 | 50% (since fix) | Does not open (83%) | 48% | 2d ago | 73% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 18 | [ ] | L.A. Noire (STEAM) | 12 | 20 | 60% (since fix) | Does not open (96%) | 57% | today | n/a | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 19 | [ ] | Counter-Strike (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 36% | 1d ago | 30% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 20 | [ ] | DEAD OR ALIVE 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 50% | 13d ago | n/a |  |
| 21 | [ ] | Cat Quest (EPIC) | 10 | 20 | 50% (last 20) | Does not open (45%) | 51% | 2d ago | 27% (drop) |  |
| 22 | [ ] | Prototype (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 46% | 2d ago | 20% (drop) | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 23 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | No graphics (45%) | n/a | 21d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 24 | [ ] | Marie's Adventure (STEAM) | 20 | 20 | 100% (last 20) | Does not open (100%) | n/a | 62d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 25 | [ ] | Sonic Adventure™ 2  (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 33% | today | 47% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 26 | [ ] | Max Payne 3 (STEAM) | 11 | 18 | 61% (since fix) | Does not open (87%) | 45% | 2d ago | n/a | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 27 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (67%) | n/a | 28d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 28 | [ ] | Sol Cesto (EPIC) | 19 | 20 | 95% (last 20) | Does not open (63%) | n/a | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 29 | [ ] | Mortal Kombat Komplete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 59% | 1d ago | n/a | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 30 | [ ] | Door Kickers 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (86%) | n/a | 19d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 31 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 11d ago | n/a |  |
| 32 | [ ] | Three Kingdoms : Alias (STEAM) | 20 | 20 | 100% (last 20) | No graphics (97%) | n/a | 46d ago | n/a | [#81](https://github.com/GameNative/gamenative-compat/issues/81) |
| 33 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 15d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 34 | [ ] | System Shock 2: 25th Anniversary Remaster (EPIC) | 11 | 20 | 55% (last 20) | Does not open (85%) | 50% | 1d ago | n/a |  |
| 35 | [ ] | Sniper Elite 4 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (97%) | n/a | 43d ago | n/a | [#44](https://github.com/GameNative/gamenative-compat/issues/44) |
| 36 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | n/a | today | n/a | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 37 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (86%) | n/a | 35d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 38 | [ ] | Owlboy (GOG) | 14 | 20 | 70% (last 20) | Does not open (67%) | n/a | 8d ago | n/a |  |
| 39 | [ ] | The Outer Worlds (EPIC) | 13 | 20 | 65% (last 20) | Does not open (90%) | n/a | 6d ago | n/a |  |
| 40 | [ ] | Slow Roads (STEAM) | 12 | 20 | 60% (last 20) | Does not open (36%) | 30% | 1d ago | n/a |  |
| 41 | [ ] | STAR WARS™ Republic Commando (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | n/a | 2d ago | n/a | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 42 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 31d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 43 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (91%) | n/a | today | n/a |  |
| 44 | [ ] | WRC 7 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (74%) | n/a | 29d ago | n/a | [#202](https://github.com/GameNative/gamenative-compat/issues/202) |
| 45 | [ ] | Sleeping Dogs™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (89%) | n/a | 13d ago | n/a | [#94](https://github.com/GameNative/gamenative-compat/issues/94) |
| 46 | [ ] | Blossom Tales 2: The Minotaur Prince (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | n/a | 25d ago | n/a | [#231](https://github.com/GameNative/gamenative-compat/issues/231) |
| 47 | [ ] | DJMAX RESPECT V (STEAM) | 19 | 20 | 95% (last 20) | Does not open (68%) | n/a | 16d ago | n/a | [#137](https://github.com/GameNative/gamenative-compat/issues/137) |
| 48 | [ ] | Forza Horizon 5 (STEAM) | 19 | 20 | 95% (last 20) | Does not open (70%) | n/a | 2d ago | n/a | [#187](https://github.com/GameNative/gamenative-compat/issues/187) |
| 49 | [ ] | Brutal Legend (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | n/a | 16d ago | n/a |  |
| 50 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (67%) | 6% | 6d ago | n/a | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 51 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (60%) | n/a | 13d ago | n/a |  |
| 52 | [ ] | Deliver At All Costs (EPIC) | 12 | 20 | 60% (last 20) | Does not open (63%) | 57% | today | n/a | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 53 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 16 | 20 | 80% (last 20) | Does not open (78%) | n/a | 7d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 54 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (83%) | n/a | 10d ago | n/a | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 55 | [ ] | Katana ZERO (GOG) | 12 | 20 | 60% (last 20) | Does not open (83%) | n/a | 10d ago | n/a |  |
| 56 | [ ] | Poker Night 2 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (92%) | n/a | today | n/a |  |
| 57 | [ ] | PRAGMATA (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | n/a | 7d ago | n/a | [#176](https://github.com/GameNative/gamenative-compat/issues/176) |
| 58 | [ ] | F.E.A.R. 2: Project Origin + Reborn (GOG) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 13d ago | n/a | [#478](https://github.com/GameNative/gamenative-compat/issues/478) |
| 59 | [ ] | Kernel Hearts (EPIC) | 17 | 20 | 85% (last 20) | Does not open (94%) | n/a | 3d ago | n/a |  |
| 60 | [ ] | Black Mesa (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 44% | 7d ago | n/a | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 61 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (56%) | 17% | 5d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 62 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 35% | 16d ago | n/a | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 63 | [ ] | Metro Last Light Redux (EPIC) | 11 | 20 | 55% (last 20) | Does not open (75%) | 23% | today | n/a |  |
| 64 | [ ] | Fallout (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 56% | 9d ago | n/a |  |
| 65 | [ ] | Counter-Strike:Global Offensive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 58% | today | n/a |  |
| 66 | [ ] | Wonder Boy The Dragons Trap (EPIC) | 17 | 20 | 85% (last 20) | Does not open (80%) | n/a | 16d ago | n/a | [#142](https://github.com/GameNative/gamenative-compat/issues/142) |
| 67 | [ ] | Tom Clancy's Rainbow Six Siege (STEAM) | 17 | 20 | 85% (last 20) | Does not open (85%) | n/a | 4d ago | n/a | [#366](https://github.com/GameNative/gamenative-compat/issues/366) |
| 68 | [ ] | Northgard: Definitive Edition (STEAM) | 16 | 20 | 80% (last 20) | Does not open (95%) | n/a | 4d ago | n/a | [#232](https://github.com/GameNative/gamenative-compat/issues/232) |
| 69 | [ ] | Alpha Protocol (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 17d ago | n/a | [#135](https://github.com/GameNative/gamenative-compat/issues/135) |
| 70 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (91%) | n/a | 5d ago | n/a | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 71 | [ ] | Rivals of Aether II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 57% | 4d ago | n/a | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 72 | [ ] | Blood West (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 56% | 9d ago | n/a |  |
| 73 | [ ] | The Swapper (STEAM) | 16 | 20 | 80% (last 20) | No graphics (53%) | n/a | 9d ago | n/a | [#283](https://github.com/GameNative/gamenative-compat/issues/283) |
| 74 | [ ] | DOOM Eternal (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | n/a | 11d ago | n/a | [#115](https://github.com/GameNative/gamenative-compat/issues/115) |
| 75 | [ ] | 창세기전 외전: 서풍의 광시곡 리마스터 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (87%) | n/a | 52d ago | n/a | [#257](https://github.com/GameNative/gamenative-compat/issues/257) |
| 76 | [ ] | POSTAL: Brain Damaged (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | n/a | 14d ago | n/a |  |
| 77 | [ ] | Mafia: Definitive Edition (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 51% | 2d ago | 67% |  |
| 78 | [ ] | BAJA: Edge of Control HD (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 5d ago | n/a | [#333](https://github.com/GameNative/gamenative-compat/issues/333) |
| 79 | [ ] | Tyr (STEAM) | 13 | 20 | 65% (last 20) | Directx error (40%) | n/a | 34d ago | n/a | [#396](https://github.com/GameNative/gamenative-compat/issues/396) |
| 80 | [ ] | DRAPLINE (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 81 | [ ] | Tower and Sword of Succubus (STEAM) | 12 | 20 | 60% (last 20) | No graphics (75%) | n/a | 7d ago | n/a |  |
| 82 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 57% | 1d ago | n/a |  |
| 83 | [ ] | Super Meat Boy Forever (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 50% | 5d ago | n/a |  |
| 84 | [ ] | LEGO® Worlds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 31% | 10d ago | n/a |  |
| 85 | [ ] | Diablo® IV (STEAM) | 9 | 18 | 50% (since fix) | Does not open (60%) | 56% | today | n/a | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 86 | [ ] | Graveyard Keeper 2 (GOG) | 14 | 20 | 70% (last 20) | Does not open (100%) | n/a | 5d ago | n/a |  |
| 87 | [ ] | DOOM 3 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (74%) | n/a | 4d ago | n/a | [#78](https://github.com/GameNative/gamenative-compat/issues/78) |
| 88 | [ ] | CrossCode (GOG) | 13 | 20 | 65% (last 20) | Does not open (84%) | n/a | 1d ago | n/a | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 89 | [ ] | Songs of Conquest (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | n/a | 2d ago | n/a |  |
| 90 | [ ] | LEGO® MARVEL's Avengers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 56% | 2d ago | n/a |  |
| 91 | [ ] | Fishing Planet (STEAM) | 13 | 20 | 65% (last 20) | Does not open (93%) | 48% | 10d ago | n/a | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 92 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 13 | 20 | 65% (last 20) | Does not open (79%) | n/a | 17d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 93 | [ ] | Smushi Come Home (GOG) | 13 | 20 | 65% (last 20) | Does not open (54%) | n/a | 5d ago | n/a | [#465](https://github.com/GameNative/gamenative-compat/issues/465) |
| 94 | [ ] | FINAL FANTASY VII REMAKE INTERGRADE (EPIC) | 12 | 20 | 60% (last 20) | Does not open (100%) | n/a | 3d ago | n/a |  |
| 95 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 30% | 4d ago | n/a | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 96 | [ ] | [REDACTED] (EPIC) | 13 | 20 | 65% (last 20) | No graphics (44%) | 52% | 3d ago | n/a |  |
| 97 | [ ] | Alabaster Dawn Demo (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (67%) | 42% | 13d ago | n/a |  |
| 98 | [ ] | Sid Meier's Civilization VI (EPIC) | 13 | 20 | 65% (last 20) | Does not open (62%) | 54% | today | n/a |  |
| 99 | [ ] | Evenicle (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (69%) | n/a | 37d ago | n/a |  |
| 100 | [ ] | SimCity 4 Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (85%) | n/a | 1d ago | n/a | [#186](https://github.com/GameNative/gamenative-compat/issues/186) |
| 101 | [ ] | Lost Planet: Extreme Condition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (75%) | 50% | 3d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 102 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 12 | 20 | 60% (last 20) | Does not open (89%) | 56% | 5d ago | n/a |  |
| 103 | [ ] | Hitman 2: Silent Assassin (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 29% | 4d ago | n/a | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 104 | [ ] | Lucid Blocks (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 58% | 5d ago | n/a |  |
| 105 | [ ] | Brothers - A Tale of Two Sons (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 56% | 5d ago | n/a |  |
| 106 | [ ] | HIROTONFA’s American Revolution Smuggler (STEAM) | 11 | 20 | 55% (last 20) | No graphics (90%) | n/a | 10d ago | n/a |  |
| 107 | [ ] | Asphalt Legends  (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 44% | 3d ago | n/a | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 108 | [ ] | Borderlands: The Pre-Sequel (EPIC) | 12 | 20 | 60% (last 20) | Does not open (22%) | 50% | 2d ago | n/a | [#221](https://github.com/GameNative/gamenative-compat/issues/221) |
| 109 | [ ] | Romancing SaGa -Minstrel Song- Remastered (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (100%) | n/a | 5d ago | n/a |  |
| 110 | [ ] | Darksiders (STEAM) | 11 | 20 | 55% (last 20) | Does not open (77%) | 59% | 19d ago | n/a | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 111 | [ ] | Absolum Demo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | n/a | 18d ago | n/a |  |
| 112 | [ ] | Trials Survivors (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | n/a | 7d ago | n/a |  |
| 113 | [ ] | Faster Than Light (EPIC) | 10 | 20 | 50% (last 20) | Controller issues (40%) | n/a | 8d ago | n/a |  |
| 114 | [ ] | A Plague Tale: Innocence (GOG) | 11 | 20 | 55% (last 20) | Does not open (100%) | n/a | 6d ago | n/a |  |
| 115 | [ ] | Eastern Exorcist (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | 46% | 7d ago | n/a |  |
| 116 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | No graphics (36%) | n/a | today | n/a |  |
| 117 | [ ] | Rollout Inline (STEAM) | 10 | 20 | 50% (last 20) | Does not open (90%) | n/a | 22d ago | n/a |  |
| 118 | [ ] | Hitman: Absolution (GOG) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | 24d ago | n/a |  |

## Fix shipped, waiting for ratings (16)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Rocket League® (EPIC) | 2026-12-10 | 0 | 0 | today | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 2 | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 2026-12-01 | 6 | 4 | today |  |
| 3 | Trackmania (STEAM) | n/a | 7 | 1 | 8d ago | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 4 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 10d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 5 | Assassin's Creed II (STEAM) | n/a | 2 | 2 | today | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 6 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 7d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 7 | Red Dead Redemption (STEAM) | 2026-11-04 | 4 | 3 | today | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 8 | South Park The Fractured But Whole (STEAM) | n/a | 7 | 7 | 1d ago | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 9 | Dragon Age™ Inquisition (STEAM) | 2026-11-04 | 8 | 8 | 4d ago | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 10 | Rayman Legends (STEAM) | n/a | 8 | 8 | today | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 11 | ARC Raiders (STEAM) | 2026-12-01 | 0 | 0 | 25d ago | [#104](https://github.com/GameNative/gamenative-compat/issues/104) |
| 12 | EA SPORTS FC™ 26 (STEAM) | 2026-11-04 | 5 | 5 | 10d ago | [#172](https://github.com/GameNative/gamenative-compat/issues/172) |
| 13 | XCOM: Enemy Unknown (STEAM) | n/a | 4 | 2 | 3d ago | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 14 | ELDEN RING NIGHTREIGN (STEAM) | 2026-12-01 | 2 | 1 | 2d ago | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 15 | Need for Speed™ Heat  (STEAM) | 2026-11-04 | 9 | 8 | 2d ago | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 16 | Assassin's Creed Odyssey (STEAM) | n/a | 8 | 4 | 8d ago | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |

## Works, but the first launch usually fails (260)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 67 | 90 | 74% (14d) | Does not open (58%) | 95% | today | 95% |  |
| 2 | [ ] | Borderlands 2 (STEAM) | 65 | 114 | 57% (14d) | Does not open (77%) | 74% | today | 66% |  |
| 3 | [ ] | Grand Theft Auto V Legacy (STEAM) | 156 | 211 | 74% (since fix) | Does not open (87%) | 85% | today | 87% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 52 | 69 | 75% (14d) | Does not open (55%) | 84% | today | 77% |  |
| 5 | [ ] | MONSTER HUNTER RISE (STEAM) | 50 | 88 | 57% (14d) | Does not open (81%) | 65% | today | 78% |  |
| 6 | [ ] | Absolum (STEAM) | 41 | 75 | 55% (14d) | Does not open (81%) | 82% | today | 86% |  |
| 7 | [ ] | Halo: The Master Chief Collection (STEAM) | 30 | 58 | 52% (since fix) | Does not open (44%) | 86% | today | 70% |  |
| 8 | [ ] | Slay the Spire (STEAM) | 37 | 74 | 50% (14d) | Does not open (83%) | 70% | today | 78% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 9 | [ ] | Valheim (STEAM) | 78 | 142 | 55% (since fix) | Does not open (48%) | 77% | today | 67% |  |
| 10 | [ ] | Grand Theft Auto V (EPIC) | 26 | 30 | 87% (14d) | Does not open (88%) | 82% | 2d ago | 80% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 11 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 25 | 27 | 93% (14d) | Does not open (90%) | 78% | today | 86% |  |
| 12 | [ ] | Bread and Fred (EPIC) | 25 | 49 | 51% (14d) | Does not open (54%) | 64% | 1d ago | 28% (drop) |  |
| 13 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 24 | 35 | 69% (14d) | Does not open (47%) | 73% | today | 75% |  |
| 14 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 20 | 21 | 95% (14d) | Does not open (71%) | 94% | 1d ago | n/a | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 15 | [ ] | Assassin's Creed (STEAM) | 18 | 31 | 58% (14d) | Controller issues (70%) | 82% | 1d ago | 87% |  |
| 16 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 18 | 29 | 62% (14d) | Does not open (73%) | 75% | today | 82% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 17 | [ ] | Counter-Strike 2 (STEAM) | 66 | 108 | 61% (since fix) | Does not open (68%) | 61% | today | 63% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 18 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 19 | 20 | 95% (last 20) | Does not open (52%) | 87% | today | 88% |  |
| 19 | [ ] | Dead Island Definitive Edition (STEAM) | 17 | 24 | 71% (14d) | Does not open (59%) | 88% | today | 85% |  |
| 20 | [ ] | ROB RUN (STEAM) | 17 | 33 | 52% (14d) | Does not open (79%) | 76% | today | 81% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 21 | [ ] | Red Dead Redemption 2 (STEAM) | 45 | 90 | 50% (since fix) | Does not open (95%) | 86% | today | 87% |  |
| 22 | [ ] | Terraria (STEAM) | 16 | 31 | 52% (14d) | Does not open (50%) | 61% | today | 81% |  |
| 23 | [ ] | Devil May Cry 5 (STEAM) | 16 | 27 | 59% (14d) | Does not open (85%) | 66% | today | 52% |  |
| 24 | [ ] | Lethal Company (STEAM) | 16 | 22 | 73% (14d) | Does not open (61%) | 83% | today | 72% |  |
| 25 | [ ] | Rocket League (STEAM) | 16 | 20 | 80% (last 20) | Does not open (79%) | 81% | today | 64% |  |
| 26 | [ ] | Catherine Classic (STEAM) | 18 | 20 | 90% (last 20) | No graphics (35%) | 75% | 1d ago | 93% |  |
| 27 | [ ] | BeamNG.drive (STEAM) | 13 | 24 | 54% (14d) | Does not open (79%) | 62% | today | 51% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 28 | [ ] | War Thunder (STEAM) | 17 | 20 | 85% (last 20) | Does not open (100%) | 62% | 2d ago | 57% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 29 | [ ] | Castlevania Advance Collection (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (97%) | 94% | today | 100% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 30 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (37%) | 75% | today | 83% |  |
| 31 | [ ] | DREDGE (EPIC) | 13 | 20 | 65% (last 20) | Does not open (84%) | 65% | 1d ago | 44% (drop) | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 32 | [ ] | Bloodstained: Ritual of the Night (STEAM) | 11 | 22 | 50% (14d) | Does not open (78%) | 88% | today | 93% |  |
| 33 | [ ] | Resident Evil 3 (STEAM) | 11 | 22 | 50% (14d) | Does not open (76%) | 85% | today | 90% |  |
| 34 | [ ] | just volleyball (STEAM) | 11 | 20 | 55% (14d) | Does not open (69%) | 81% | 1d ago | 100% |  |
| 35 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 29 | 51 | 57% (since fix) | Does not open (73%) | 86% | today | 93% |  |
| 36 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 88% | today | 88% |  |
| 37 | [ ] | One More Lawn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 61% | 9d ago | n/a |  |
| 38 | [ ] | Euro Truck Simulator 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 66% | 1d ago | 63% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 39 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (91%) | 86% | today | 38% (drop) |  |
| 40 | [ ] | Dead Space (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 71% | today | 62% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 41 | [ ] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 75% | today | 92% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 42 | [ ] | American Truck Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 67% | today | 59% |  |
| 43 | [ ] | Overcooked! 2 (EPIC) | 15 | 20 | 75% (last 20) | Does not open (93%) | 81% | 4d ago | n/a |  |
| 44 | [ ] | 7 Days to Die (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 84% | today | 82% |  |
| 45 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (50%) | 89% | 2d ago | 75% |  |
| 46 | [ ] | Resident Evil 7 Biohazard (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 72% | today | 74% |  |
| 47 | [ ] | WendyQuest (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 73% | 1d ago | n/a |  |
| 48 | [ ] | The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 79% | today | 83% |  |
| 49 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (97%) | 73% | 4d ago | n/a | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 50 | [ ] | FINAL FANTASY VIII - REMASTERED (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 73% | 1d ago | 92% |  |
| 51 | [ ] | Moonlighter (EPIC) | 20 | 20 | 100% (last 20) | No graphics (61%) | 87% | 1d ago | n/a | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 52 | [ ] | Tales of ARISE (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (62%) | 90% | 6d ago | n/a |  |
| 53 | [ ] | Fallout: New Vegas (EPIC) | 20 | 20 | 100% (last 20) | Does not open (59%) | 85% | 1d ago | 71% |  |
| 54 | [ ] | Until Then (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 64% | today | 89% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 55 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 15 | 20 | 75% (last 20) | No graphics (61%) | 88% | 3d ago | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 56 | [ ] | Alabaster Dawn (STEAM) | 17 | 20 | 85% (last 20) | Controller issues (40%) | 79% | today | n/a |  |
| 57 | [ ] | FINAL FANTASY (STEAM) | 13 | 20 | 65% (last 20) | Does not open (95%) | 82% | today | 86% |  |
| 58 | [ ] | Quake (STEAM) | 10 | 20 | 50% (last 20) | Does not open (61%) | 73% | 2d ago | n/a |  |
| 59 | [ ] | Moonstone Island (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (59%) | 65% | 1d ago | n/a | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 60 | [ ] | Rune Factory 3 Special (STEAM) | 15 | 20 | 75% (last 20) | Does not open (89%) | 100% | 14d ago | n/a |  |
| 61 | [ ] | Cry of Fear (STEAM) | 15 | 20 | 75% (last 20) | Does not open (51%) | 67% | 3d ago | n/a |  |
| 62 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 20 | 35 | 57% (since fix) | Does not open (80%) | 64% | today | n/a | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 63 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 27 | 67% (since fix) | Does not open (89%) | 60% | 2d ago | 91% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 64 | [ ] | METAL GEAR SOLID - Master Collection Version (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (90%) | 94% | 3d ago | n/a | [#33](https://github.com/GameNative/gamenative-compat/issues/33) |
| 65 | [ ] | Hello Kitty Island Adventure (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 74% | today | 43% (drop) |  |
| 66 | [ ] | SurrounDead (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (73%) | 81% | 1d ago | n/a |  |
| 67 | [ ] | No, I'm not a Human (STEAM) | 12 | 20 | 60% (last 20) | Does not open (61%) | 88% | today | 73% |  |
| 68 | [ ] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 12 | 20 | 60% (last 20) | Does not open (82%) | 78% | today | 67% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 69 | [ ] | Sifu (EPIC) | 10 | 20 | 50% (last 20) | Does not open (76%) | 61% | today | 38% (drop) | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 70 | [ ] | Art of Rally (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 68% | today | 100% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 71 | [ ] | Borderlands 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 86% | 1d ago | 81% | [#88](https://github.com/GameNative/gamenative-compat/issues/88) |
| 72 | [ ] | Resident Evil 4 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 78% | today | 84% |  |
| 73 | [ ] | Selaco (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 81% | 6d ago | n/a |  |
| 74 | [ ] | Stardew Valley (GOG) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 79% | 1d ago | n/a |  |
| 75 | [ ] | Fate/stay night REMASTERED (STEAM) | 13 | 20 | 65% (last 20) | No graphics (54%) | 100% | 3d ago | 100% |  |
| 76 | [ ] | Alien: Isolation (EPIC) | 12 | 20 | 60% (last 20) | Does not open (75%) | 74% | today | n/a |  |
| 77 | [ ] | Bad Cheese (EPIC) | 14 | 20 | 70% (last 20) | Does not open (94%) | 67% | 9d ago | n/a | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 78 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 67% | 3d ago | 38% (drop) | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 79 | [ ] | Far Cry® 3 (STEAM) | 7 | 10 | 70% (since fix) | Does not open (83%) | 60% | 1d ago | 61% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 80 | [ ] | Ni no Kuni Wrath of the White Witch™ Remastered (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (63%) | 90% | 1d ago | n/a |  |
| 81 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (48%) | 83% | today | n/a |  |
| 82 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 15 | 28 | 54% (since fix) | Controller issues (75%) | 86% | today | n/a | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 83 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 14 | 20 | 70% (last 20) | Does not open (69%) | 63% | today | 43% (drop) | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 84 | [ ] | Aniimo (STEAM) | 15 | 20 | 75% (last 20) | Does not open (75%) | 90% | today | n/a | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 85 | [ ] | BATTLETECH (STEAM) | 15 | 20 | 75% (last 20) | Does not open (45%) | 90% | today | n/a |  |
| 86 | [ ] | Dishonored 2 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (90%) | 84% | 1d ago | n/a | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 87 | [ ] | MudRunner (EPIC) | 13 | 20 | 65% (last 20) | Does not open (67%) | 63% | 12d ago | n/a |  |
| 88 | [ ] | Gambonanza (STEAM) | 13 | 20 | 65% (last 20) | Does not open (71%) | 93% | 4d ago | n/a |  |
| 89 | [ ] | Disgaea 5 Complete (STEAM) | 18 | 20 | 90% (last 20) | Does not open (70%) | 84% | today | n/a | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 90 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 17 | 20 | 85% (last 20) | Does not open (75%) | 67% | today | n/a |  |
| 91 | [ ] | Last Epoch (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 60% | today | n/a |  |
| 92 | [ ] | Darksiders Warmastered Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (84%) | 80% | 5d ago | 100% |  |
| 93 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 63% | today | 25% (drop) |  |
| 94 | [ ] | Disco Elysium - The Final Cut (EPIC) | 11 | 20 | 55% (last 20) | Does not open (77%) | 82% | today | 83% |  |
| 95 | [ ] | Fable - The Lost Chapters (STEAM) | 11 | 20 | 55% (last 20) | Does not open (38%) | 80% | 1d ago | 55% (drop) | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 96 | [ ] | SONIC X SHADOW GENERATIONS (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 82% | 1d ago | 93% |  |
| 97 | [ ] | Loftia (STEAM) | 10 | 20 | 50% (last 20) | Does not open (95%) | 62% | today | n/a |  |
| 98 | [ ] | Palia (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 65% | 4d ago | n/a | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 99 | [ ] | Astral Party  (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 83% | 1d ago | n/a |  |
| 100 | [ ] | MapleStory (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | 66% | 6d ago | n/a | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 101 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 89% | 3d ago | 91% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 102 | [ ] | Supermarket Together (STEAM) | 18 | 20 | 90% (last 20) | Does not open (57%) | 78% | 4d ago | n/a | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 103 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 12 | 20 | 60% (last 20) | Does not open (42%) | 91% | today | n/a |  |
| 104 | [ ] | TBH: Task Bar Hero (STEAM) | 12 | 20 | 60% (last 20) | Does not open (48%) | 77% | 5d ago | 79% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 105 | [ ] | Mini Motorways (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 74% | 3d ago | n/a | [#99](https://github.com/GameNative/gamenative-compat/issues/99) |
| 106 | [ ] | Guild Wars 2® (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 85% | 3d ago | 92% |  |
| 107 | [ ] | River City Girls (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 66% | 1d ago | n/a | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 108 | [ ] | Saints Row IV Re-Elected (EPIC) | 11 | 20 | 55% (last 20) | Does not open (46%) | 73% | 5d ago | n/a |  |
| 109 | [ ] | Deadlock (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 77% | 4d ago | n/a |  |
| 110 | [ ] | Devil May Cry 4 Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 72% | today | 77% |  |
| 111 | [ ] | Dishonored - Definitive Edition (EPIC) | 10 | 20 | 50% (last 20) | Does not open (93%) | 60% | today | n/a |  |
| 112 | [ ] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 62% | 3d ago | n/a |  |
| 113 | [ ] | Sable (EPIC) | 14 | 20 | 70% (last 20) | No graphics (39%) | 87% | today | n/a |  |
| 114 | [ ] | Asterigos: Curse of the Stars (STEAM) | 13 | 20 | 65% (last 20) | Graphics glitches (73%) | 100% | 6d ago | n/a |  |
| 115 | [ ] | No Rest for the Wicked (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 79% | today | n/a |  |
| 116 | [ ] | PAYDAY: The Heist (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 80% | 17d ago | n/a |  |
| 117 | [ ] | Street Fighter™ 6 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 73% | today | 79% |  |
| 118 | [ ] | Age of Empires II (2013) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 84% | 1d ago | n/a |  |
| 119 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 95% | today | 93% |  |
| 120 | [ ] | Cyberpunk 2077 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (69%) | 63% | 4d ago | n/a | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 121 | [ ] | MY HERO ULTRA RUMBLE (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 67% | 6d ago | n/a | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 122 | [ ] | Beyond: Two Souls (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 76% | 5d ago | n/a | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 123 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 15 | 20 | 75% (last 20) | Does not open (48%) | 93% | 4d ago | n/a |  |
| 124 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 64% | 16d ago | n/a | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 125 | [ ] | Call of Duty: World at War (STEAM) | 13 | 20 | 65% (last 20) | Does not open (42%) | 71% | 1d ago | n/a | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 126 | [ ] | Football Manager 27 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 93% | today | 92% |  |
| 127 | [ ] | Chained Echoes (GOG) | 11 | 20 | 55% (last 20) | Does not open (58%) | 63% | today | n/a | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 128 | [ ] | Poppy Playtime (STEAM) | 10 | 20 | 50% (last 20) | Does not open (59%) | 65% | today | 57% |  |
| 129 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 10 | 20 | 50% (last 20) | Does not open (44%) | 82% | 1d ago | 61% |  |
| 130 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 78% | 1d ago | 62% |  |
| 131 | [ ] | A Plague Tale: Innocence (STEAM) | 18 | 20 | 90% (last 20) | Does not open (77%) | 76% | 11d ago | n/a | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 132 | [ ] | Gothic 1 Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 74% | 8d ago | 73% |  |
| 133 | [ ] | Super Battle Golf (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 98% | 3d ago | 100% |  |
| 134 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 13 | 20 | 65% (last 20) | Does not open (84%) | 76% | 2d ago | n/a | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 135 | [ ] | Dead Rising 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 73% | today | n/a |  |
| 136 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 13 | 20 | 65% (last 20) | Does not open (76%) | 60% | 4d ago | n/a | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 137 | [ ] | Yakuza: Like a Dragon (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 67% | 2d ago | 85% |  |
| 138 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 83% | 8d ago | n/a |  |
| 139 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 81% | 6d ago | n/a |  |
| 140 | [ ] | Mortal Shell (EPIC) | 12 | 20 | 60% (last 20) | Does not open (60%) | 60% | today | n/a |  |
| 141 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (70%) | 79% | 7d ago | n/a |  |
| 142 | [ ] | Monster Hunter Wilds (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 100% | 2d ago | n/a | [#161](https://github.com/GameNative/gamenative-compat/issues/161) |
| 143 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 72% | 28d ago | n/a | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 144 | [ ] | Changed (STEAM) | 16 | 20 | 80% (last 20) | Does not open (59%) | 72% | 2d ago | n/a | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 145 | [ ] | Ratatan (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 91% | 9d ago | n/a |  |
| 146 | [ ] | Trailmakers (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (47%) | 96% | 2d ago | n/a |  |
| 147 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 82% | 7d ago | n/a |  |
| 148 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 96% | 6d ago | n/a |  |
| 149 | [ ] | Capcom Arcade Stadium (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 83% | 5d ago | n/a | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 150 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 91% | today | n/a |  |
| 151 | [ ] | Digimon Survive (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (81%) | 96% | 5d ago | n/a |  |
| 152 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 84% | 1d ago | n/a |  |
| 153 | [ ] | Max Payne 2: The Fall of Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (44%) | 78% | 3d ago | n/a |  |
| 154 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (48%) | 65% | 6d ago | n/a |  |
| 155 | [ ] | Horizon Zero Dawn™ Complete Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (52%) | 81% | 2d ago | n/a | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 156 | [ ] | HuniePop (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 81% | 2d ago | n/a |  |
| 157 | [ ] | Worms Armageddon (STEAM) | 10 | 20 | 50% (last 20) | Does not open (42%) | 88% | today | n/a |  |
| 158 | [ ] | Gunfire Reborn (STEAM) | 17 | 20 | 85% (last 20) | Does not open (95%) | 90% | 11d ago | n/a | [#46](https://github.com/GameNative/gamenative-compat/issues/46) |
| 159 | [ ] | Stick It to the Stickman (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 90% | 9d ago | n/a |  |
| 160 | [ ] | A Plague Tale: Innocence (EPIC) | 14 | 20 | 70% (last 20) | Does not open (81%) | 64% | today | n/a | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 161 | [ ] | Control Ultimate Edition (GOG) | 14 | 20 | 70% (last 20) | Does not open (82%) | 70% | 7d ago | n/a |  |
| 162 | [ ] | Tabletop Simulator (STEAM) | 14 | 20 | 70% (last 20) | Does not open (36%) | 74% | 9d ago | n/a |  |
| 163 | [ ] | Ultimate Custom Night (STEAM) | 14 | 20 | 70% (last 20) | No graphics (57%) | 76% | 12d ago | n/a | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 164 | [ ] | Hylics (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (75%) | 89% | 4d ago | n/a |  |
| 165 | [ ] | Mass Effect (2007) (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 64% | 8d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 166 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (71%) | 75% | 1d ago | n/a |  |
| 167 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (62%) | 60% | 15d ago | n/a |  |
| 168 | [ ] | Sonic Origins (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 79% | 1d ago | n/a |  |
| 169 | [ ] | Sonic Generations (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 67% | 3d ago | n/a | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 170 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 79% | 1d ago | 77% |  |
| 171 | [ ] | Space Engineers (STEAM) | 18 | 20 | 90% (last 20) | No graphics (53%) | 80% | 6d ago | n/a |  |
| 172 | [ ] | Opus Magnum (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 100% | today | n/a |  |
| 173 | [ ] | Metro: Last Light Complete Edition (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 62% | 4d ago | n/a | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 174 | [ ] | Torchlight II (EPIC) | 14 | 20 | 70% (last 20) | Does not open (89%) | 88% | 3d ago | n/a | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 175 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 18d ago | n/a |  |
| 176 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (63%) | 78% | today | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 177 | [ ] | Heavy Rain (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (68%) | 88% | 11d ago | n/a |  |
| 178 | [ ] | Abiotic Factor (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 84% | 13d ago | n/a |  |
| 179 | [ ] | Aggelos (STEAM) | 15 | 20 | 75% (last 20) | No graphics (68%) | 89% | 6d ago | n/a | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 180 | [ ] | Limbus Company (STEAM) | 11 | 20 | 55% (last 20) | Does not open (82%) | 88% | 1d ago | 83% |  |
| 181 | [ ] | One-armed robber (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (74%) | 71% | today | n/a |  |
| 182 | [ ] | Yu-Gi-Oh!  Master Duel (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 69% | 3d ago | 58% |  |
| 183 | [ ] | Cat Quest II (EPIC) | 10 | 20 | 50% (last 20) | Does not open (40%) | 70% | 12d ago | 45% (drop) |  |
| 184 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 91% | 3d ago | 100% |  |
| 185 | [ ] | Big Walk (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 79% | 3d ago | n/a |  |
| 186 | [ ] | Romestead (STEAM) | 12 | 20 | 60% (last 20) | Does not open (67%) | 60% | 5d ago | n/a | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 187 | [ ] | Isekai: Waifu Overlord (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 90% | 2d ago | 100% |  |
| 188 | [ ] | METAL SLUG 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (77%) | 76% | 3d ago | n/a | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 189 | [ ] | LEGO® Harry Potter: Years 1-4 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (69%) | 84% | 3d ago | n/a |  |
| 190 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 61% | today | n/a |  |
| 191 | [ ] | Call of Duty: Black Ops II - Zombies (STEAM) | 6 | 12 | 50% (since fix) | Does not open (79%) | 60% | 4d ago | 64% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 192 | [ ] | METAL GEAR SOLID 3: Snake Eater - Master Collection Version (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (55%) | 92% | 9d ago | n/a | [#220](https://github.com/GameNative/gamenative-compat/issues/220) |
| 193 | [ ] | FINAL FANTASY XIII-2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 82% | today | n/a | [#41](https://github.com/GameNative/gamenative-compat/issues/41) |
| 194 | [ ] | Party Animals (STEAM) | 14 | 20 | 70% (last 20) | Does not open (55%) | 67% | 5d ago | n/a | [#268](https://github.com/GameNative/gamenative-compat/issues/268) |
| 195 | [ ] | Gothic II: Gold Classic (STEAM) | 14 | 20 | 70% (last 20) | Does not open (44%) | 62% | 15d ago | n/a | [#518](https://github.com/GameNative/gamenative-compat/issues/518) |
| 196 | [ ] | SnowRunner (STEAM) | 13 | 20 | 65% (last 20) | Does not open (94%) | 84% | 1d ago | n/a | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 197 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 13 | 20 | 65% (last 20) | Does not open (44%) | 73% | 7d ago | n/a |  |
| 198 | [ ] | Look Outside (GOG) | 13 | 20 | 65% (last 20) | Does not open (100%) | 64% | today | n/a |  |
| 199 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 81% | today | n/a |  |
| 200 | [ ] | Plague Inc: Evolved (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 62% | 4d ago | n/a | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 201 | [ ] | Borderlands GOTY (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 75% | 3d ago | n/a | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 202 | [ ] | Your Only Move Is HUSTLE (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 83% | today | 95% |  |
| 203 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 10 | 20 | 50% (last 20) | No graphics (67%) | 78% | today | n/a |  |
| 204 | [ ] | Metro Exodus (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 83% | 3d ago | n/a |  |
| 205 | [ ] | Maneater (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 66% | 4d ago | n/a | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 206 | [ ] | Dark Sector (STEAM) | 13 | 20 | 65% (last 20) | Does not open (54%) | 94% | 2d ago | n/a | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 207 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 92% | today | n/a | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 208 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (63%) | 75% | today | 64% |  |
| 209 | [ ] | Serious Sam 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 92% | 3d ago | n/a |  |
| 210 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 67% | 2d ago | n/a |  |
| 211 | [ ] | Heroes of Might and Magic: Olden Era (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | 5d ago | n/a |  |
| 212 | [ ] | Warframe (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 85% | today | 86% |  |
| 213 | [ ] | Russian Fishing 4 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (100%) | 70% | 8d ago | n/a | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 214 | [ ] | Jazz Jackrabbit 2: The Secret Files (GOG) | 14 | 20 | 70% (last 20) | No graphics (43%) | 67% | today | n/a |  |
| 215 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 14 | 20 | 70% (last 20) | Does not open (46%) | 68% | 7d ago | n/a | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 216 | [ ] | Ys VI: The Ark of Napishtim (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 100% | 16d ago | n/a |  |
| 217 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 62% | today | n/a |  |
| 218 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (56%) | 80% | 6d ago | n/a | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 219 | [ ] | Sol Cesto (STEAM) | 11 | 20 | 55% (last 20) | Does not open (69%) | 62% | 5d ago | n/a |  |
| 220 | [ ] | Turbo Overkill (STEAM) | 11 | 20 | 55% (last 20) | No graphics (91%) | 92% | 6d ago | n/a |  |
| 221 | [ ] | HELLDIVERS™ (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 60% | today | n/a | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 222 | [ ] | GUILTY GEAR Xrd REV 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (92%) | 73% | today | n/a |  |
| 223 | [ ] | LEGO® Builder's Journey (EPIC) | 10 | 20 | 50% (last 20) | No graphics (63%) | 71% | today | n/a |  |
| 224 | [ ] | Delver (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | today | n/a |  |
| 225 | [ ] | Lost and Found Co. (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 82% | 3d ago | n/a |  |
| 226 | [ ] | DOOM 3: BFG Edition (GOG) | 13 | 20 | 65% (last 20) | No graphics (50%) | 93% | 8d ago | n/a | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 227 | [ ] | Moonlight Peaks (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 82% | 2d ago | n/a | [#426](https://github.com/GameNative/gamenative-compat/issues/426) |
| 228 | [ ] | Secrets of Grindea (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 87% | 4d ago | n/a | [#169](https://github.com/GameNative/gamenative-compat/issues/169) |
| 229 | [ ] | ASTLIBRA ～生きた証～ Revision (STEAM) | 10 | 20 | 50% (last 20) | No graphics (78%) | 93% | 5d ago | n/a |  |
| 230 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | 92% | 5d ago | n/a |  |
| 231 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 82% | 3d ago | n/a |  |
| 232 | [ ] | Sonic Frontiers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (44%) | 86% | 1d ago | n/a |  |
| 233 | [ ] | Hotline Miami (GOG) | 12 | 20 | 60% (last 20) | Does not open (88%) | 73% | 2d ago | n/a | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 234 | [ ] | Donut Dodo (STEAM) | 12 | 20 | 60% (last 20) | Does not open (83%) | 94% | 16d ago | n/a |  |
| 235 | [ ] | Devil Daggers (STEAM) | 12 | 20 | 60% (last 20) | Does not open (70%) | 75% | 1d ago | n/a |  |
| 236 | [ ] | Sonic Superstars (STEAM) | 12 | 20 | 60% (last 20) | Does not open (71%) | 72% | 2d ago | n/a |  |
| 237 | [ ] | State of Decay 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 12d ago | n/a | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 238 | [ ] | CLANNAD (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 83% | 3d ago | n/a |  |
| 239 | [ ] | Binary Domain (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 60% | 42d ago | n/a |  |
| 240 | [ ] | DRAGON QUEST MONSTERS: The Withered World DEMO (STEAM) | 12 | 20 | 60% (last 20) | Does not open (64%) | 68% | 6d ago | n/a |  |
| 241 | [ ] | [WoG] War of Genesis: Idle Loot (STEAM) | 12 | 20 | 60% (last 20) | Does not open (88%) | 93% | 34d ago | n/a |  |
| 242 | [ ] | The Witcher 3: Wild Hunt - Complete Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (57%) | 85% | 11d ago | n/a |  |
| 243 | [ ] | CRUEL (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 92% | 11d ago | n/a | [#242](https://github.com/GameNative/gamenative-compat/issues/242) |
| 244 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 91% | 5d ago | n/a | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 245 | [ ] | Drop Duchy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (100%) | 60% | 5d ago | n/a |  |
| 246 | [ ] | Horny Villa (STEAM) | 11 | 20 | 55% (last 20) | Does not open (78%) | 88% | 2d ago | n/a |  |
| 247 | [ ] | Gloomwood (STEAM) | 11 | 20 | 55% (last 20) | No graphics (60%) | 73% | 4d ago | n/a |  |
| 248 | [ ] | Timberborn (STEAM) | 11 | 20 | 55% (last 20) | No graphics (78%) | 75% | 12d ago | n/a |  |
| 249 | [ ] | Magicraft (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 91% | 2d ago | n/a |  |
| 250 | [ ] | Zero Escape: The Nonary Games (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 83% | 6d ago | n/a |  |
| 251 | [ ] | Injustice™ 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | 71% | 3d ago | n/a |  |
| 252 | [ ] | HITMAN World of Assassination (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 81% | 2d ago | 77% |  |
| 253 | [ ] | Human Resource Machine (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 70% | 7d ago | n/a |  |
| 254 | [ ] | Sons Of The Forest (STEAM) | 11 | 20 | 55% (last 20) | Does not open (71%) | 66% | 4d ago | n/a |  |
| 255 | [ ] | Crystar (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (44%) | 70% | today | n/a |  |
| 256 | [ ] | S.T.A.L.K.E.R.: Shadow of Chernobyl (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (73%) | 70% | 3d ago | n/a | [#371](https://github.com/GameNative/gamenative-compat/issues/371) |
| 257 | [ ] | Killing Floor (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (100%) | 75% | 4d ago | n/a |  |
| 258 | [ ] | Deus Ex™ GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (33%) | 77% | 9d ago | n/a | [#170](https://github.com/GameNative/gamenative-compat/issues/170) |
| 259 | [ ] | Azure Striker Gunvolt Trilogy Enhanced (STEAM) | 10 | 20 | 50% (last 20) | Does not open (86%) | 95% | today | n/a |  |
| 260 | [ ] | BioShock 2 Remastered (EPIC) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | 14d ago | n/a |  |

## Recently recovered (170)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 947 | 2026-12-04 | 1225 | 70% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 285 | 2026-11-14 | 474 | 82% |  |
| 3 | [x] | MONSTER HUNTER RISE (STEAM) | 241 | 2026-11-17 | 518 | 65% |  |
| 4 | [x] | Welcome to Elderfield (STEAM) | 204 | 2026-12-08 | 264 | 52% |  |
| 5 | [x] | Counter-Strike 2 (STEAM) | 181 | 2026-12-10 | 261 | 61% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 6 | [x] | Buckshot Roulette (STEAM) | 164 | 2026-12-04 | 377 | 75% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 7 | [x] | DREDGE (EPIC) | 161 | 2026-12-06 | 202 | 65% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 8 | [x] | Alan Wake (STEAM) | 160 | 2026-11-14 | 203 | 96% | [#5](https://github.com/GameNative/gamenative-compat/issues/5) |
| 9 | [x] | Metro 2033 Redux (STEAM) | 136 | 2026-12-09 | 266 | 56% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 10 | [x] | Hogwarts Legacy (STEAM) | 117 | 2026-12-03 | 173 | 43% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 11 | [x] | Diablo II: Resurrected – Infernal Edition (STEAM) | 108 | 2026-11-29 | 184 | 76% | [#456](https://github.com/GameNative/gamenative-compat/issues/456) |
| 12 | [x] | Euro Truck Simulator 2 (STEAM) | 100 | 2026-11-23 | 184 | 66% | [#445](https://github.com/GameNative/gamenative-compat/issues/445) |
| 13 | [x] | OMORI (STEAM) | 92 | 2026-12-07 | 130 | 49% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 14 | [x] | Far Cry® 3 (STEAM) | 87 | 2026-12-04 | 99 | 60% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 15 | [x] | Plants vs. Zombies: Game of the Year (STEAM) | 85 | 2026-12-09 | 119 | 64% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 16 | [x] | Catherine Classic (STEAM) | 84 | 2026-12-04 | 148 | 75% |  |
| 17 | [x] | Pathogenic (STEAM) | 79 | 2026-12-07 | 197 | 68% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 18 | [x] | LEGO® Star Wars™: The Skywalker Saga (EPIC) | 73 | 2026-11-23 | 93 | 78% | [#507](https://github.com/GameNative/gamenative-compat/issues/507) |
| 19 | [x] | Call of Duty: Black Ops (STEAM) | 72 | 2026-11-13 | 96 | 28% | [#6](https://github.com/GameNative/gamenative-compat/issues/6) |
| 20 | [x] | Horizon Chase Turbo (EPIC) | 71 | 2026-12-03 | 207 | 66% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 21 | [x] | Bully: Scholarship Edition (STEAM) | 68 | 2026-12-11 | 197 | 37% |  |
| 22 | [x] | ROB RUN (STEAM) | 67 | 2026-11-17 | 100 | 76% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 23 | [x] | Transistor (STEAM) | 65 | 2026-12-03 | 75 | 50% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 24 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (EPIC) | 58 | 2026-11-15 | 101 | 78% | [#22](https://github.com/GameNative/gamenative-compat/issues/22) |
| 25 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 57 | 2026-12-06 | 128 | 72% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 26 | [x] | MapleStory (STEAM) | 56 | 2026-12-08 | 61 | 66% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 27 | [x] | Until Then (STEAM) | 54 | 2026-12-10 | 84 | 64% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 28 | [x] | Fallout: New Vegas PCR (STEAM) | 53 | 2026-11-20 | 85 | 75% | [#501](https://github.com/GameNative/gamenative-compat/issues/501) |
| 29 | [x] | GRID (STEAM) | 53 | 2026-11-21 | 73 | 43% | [#67](https://github.com/GameNative/gamenative-compat/issues/67) |
| 30 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 53 | 2026-12-09 | 64 | 75% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 31 | [x] | Hi-Fi RUSH (STEAM) | 52 | 2026-12-12 | 91 | 58% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 32 | [x] | Last Epoch (STEAM) | 52 | 2026-12-11 | 79 | 60% |  |
| 33 | [x] | A Plague Tale: Innocence (EPIC) | 50 | 2026-12-05 | 85 | 64% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 34 | [x] | Necesse (STEAM) | 49 | 2026-11-22 | 58 | 73% | [#12](https://github.com/GameNative/gamenative-compat/issues/12) |
| 35 | [x] | FINAL FANTASY XIII (STEAM) | 48 | 2026-11-22 | 388 | 76% |  |
| 36 | [x] | Absolute Drift (EPIC) | 47 | 2026-12-05 | 193 | 73% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 37 | [x] | Bloodstained: Ritual of the Night (EPIC) | 47 | 2026-12-08 | 95 | 63% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 38 | [x] | Sifu (EPIC) | 46 | 2026-12-11 | 98 | 61% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 39 | [x] | Road Rash™: 30th Anniversary Edition (STEAM) | 46 | 2026-11-13 | 77 | 85% | [#517](https://github.com/GameNative/gamenative-compat/issues/517) |
| 40 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 46 | 2026-12-08 | 76 | 73% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 41 | [x] | Call of Duty: Black Ops II - Zombies (STEAM) | 44 | 2026-11-29 | 65 | 60% | [#36](https://github.com/GameNative/gamenative-compat/issues/36) |
| 42 | [x] | Horizon Zero Dawn™ Complete Edition (STEAM) | 44 | 2026-11-25 | 58 | 81% | [#90](https://github.com/GameNative/gamenative-compat/issues/90) |
| 43 | [x] | Poppy Playtime (STEAM) | 43 | 2026-12-08 | 81 | 65% |  |
| 44 | [x] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 42 | 2026-12-06 | 58 | 73% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 45 | [x] | Watch_Dogs 2 (STEAM) | 41 | 2026-11-30 | 53 | 79% | [#103](https://github.com/GameNative/gamenative-compat/issues/103) |
| 46 | [x] | Hollow Knight: Silksong (GOG) | 38 | 2026-12-04 | 67 | 69% |  |
| 47 | [x] | HELLDIVERS™ (STEAM) | 35 | 2026-11-30 | 47 | 60% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 48 | [x] | Alex Kidd in Miracle World DX (EPIC) | 35 | 2026-12-06 | 45 | 76% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 49 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 34 | 2026-12-03 | 70 | 88% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 50 | [x] | Borderlands GOTY (STEAM) | 33 | 2026-12-07 | 44 | 75% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 51 | [x] | DOOM 64 (EPIC) | 32 | 2026-12-06 | 94 | 63% |  |
| 52 | [x] | Yume Nikki (STEAM) | 32 | 2026-11-20 | 55 | 62% | [#468](https://github.com/GameNative/gamenative-compat/issues/468) |
| 53 | [x] | Sonic Generations (STEAM) | 32 | 2026-12-03 | 41 | 67% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 54 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 31 | 2026-12-12 | 123 | 57% |  |
| 55 | [x] | Art of Rally (EPIC) | 31 | 2026-12-10 | 74 | 68% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 56 | [x] | Sable (EPIC) | 31 | 2026-11-29 | 58 | 87% |  |
| 57 | [x] | METAL SLUG 3 (STEAM) | 31 | 2026-11-24 | 44 | 76% | [#95](https://github.com/GameNative/gamenative-compat/issues/95) |
| 58 | [x] | A Plague Tale: Innocence (STEAM) | 31 | 2026-12-05 | 35 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 59 | [x] | Owlboy (STEAM) | 30 | 2026-12-03 | 73 | 75% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 60 | [x] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 30 | 2026-12-12 | 43 | 60% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 61 | [x] | Alien: Isolation (EPIC) | 29 | 2026-12-06 | 65 | 74% |  |
| 62 | [x] | Call of Duty: Modern Warfare 2 (2009) (STEAM) | 29 | 2026-11-17 | 46 | 73% | [#45](https://github.com/GameNative/gamenative-compat/issues/45) |
| 63 | [x] | River City Girls (EPIC) | 28 | 2026-12-08 | 53 | 66% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 64 | [x] | War Thunder (STEAM) | 27 | 2026-12-12 | 33 | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 65 | [x] | Metro 2033 (STEAM) | 26 | 2026-11-29 | 43 | 69% | [#63](https://github.com/GameNative/gamenative-compat/issues/63) |
| 66 | [x] | Supermarket Together (STEAM) | 26 | 2026-11-18 | 33 | 78% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 67 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 25 | 2026-12-11 | 56 | 53% |  |
| 68 | [x] | Breathedge (STEAM) | 25 | 2026-11-23 | 44 | 85% | [#112](https://github.com/GameNative/gamenative-compat/issues/112) |
| 69 | [x] | Loftia (STEAM) | 23 | 2026-12-12 | 35 | 62% |  |
| 70 | [x] | Opus Magnum (STEAM) | 23 | 2026-12-05 | 34 | 100% |  |
| 71 | [x] | Romestead (STEAM) | 23 | 2026-12-08 | 34 | 60% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 72 | [x] | Ratchet & Clank: Rift Apart (STEAM) | 23 | 2026-11-15 | 33 | 67% |  |
| 73 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 23 | 2026-12-10 | 29 | 64% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 74 | [x] | FINAL FANTASY VII REBIRTH (STEAM) | 23 | 2026-11-19 | 25 | 72% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 75 | [x] | Darksiders Warmastered Edition (STEAM) | 22 | 2026-12-07 | 75 | 80% |  |
| 76 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 22 | 2026-12-08 | 39 | 60% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 77 | [x] | Sorry We're Closed (EPIC) | 22 | 2026-11-29 | 39 | 80% |  |
| 78 | [x] | Plague Inc: Evolved (STEAM) | 22 | 2026-12-09 | 36 | 62% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 79 | [x] | Beyond: Two Souls (STEAM) | 22 | 2026-11-30 | 31 | 76% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 80 | [x] | Changed (STEAM) | 22 | 2026-11-23 | 31 | 72% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 81 | [x] | Chained Echoes (GOG) | 21 | 2026-11-19 | 42 | 63% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 82 | [x] | Bad Cheese (EPIC) | 20 | 2026-12-07 | 50 | 67% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 83 | [x] | Flotsam (EPIC) | 20 | 2026-11-20 | 45 | 50% |  |
| 84 | [x] | MudRunner (EPIC) | 20 | 2026-12-11 | 40 | 63% |  |
| 85 | [x] | Overcooked! 2 (EPIC) | 20 | 2026-12-04 | 38 | 81% |  |
| 86 | [x] | Mass Effect (2007) (STEAM) | 20 | 2026-12-05 | 27 | 64% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 87 | [x] | Resident Evil Village Gold Edition Gameplay Demo (STEAM) | 20 | 2026-11-22 | 21 | 73% | [#331](https://github.com/GameNative/gamenative-compat/issues/331) |
| 88 | [x] | Grim Dawn (GOG) | 19 | 2026-12-11 | 40 | 80% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 89 | [x] | Asterigos: Curse of the Stars (STEAM) | 19 | 2026-11-30 | 33 | 100% |  |
| 90 | [x] | Ultimate Custom Night (STEAM) | 19 | 2026-11-29 | 29 | 76% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 91 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 18 | 2026-12-05 | 51 | 69% |  |
| 92 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 45 | 73% |  |
| 93 | [x] | Dying Light (EPIC) | 18 | 2026-12-06 | 40 | 64% |  |
| 94 | [x] | No More Heroes (STEAM) | 18 | 2026-12-07 | 31 | 67% |  |
| 95 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 18 | 2026-12-11 | 30 | 53% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 96 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 18 | 2026-12-03 | 24 | 58% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 97 | [x] | Maneater (STEAM) | 18 | 2026-11-29 | 24 | 66% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 98 | [x] | Cyberpunk 2077 (EPIC) | 18 | 2026-11-29 | 21 | 63% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 99 | [x] | Mafia II: Definitive Edition (GOG) | 18 | 2026-11-15 | 20 | 60% | [#455](https://github.com/GameNative/gamenative-compat/issues/455) |
| 100 | [x] | Saints Row IV Re-Elected (EPIC) | 17 | 2026-12-08 | 52 | 73% |  |
| 101 | [x] | Goat Simulator (STEAM) | 17 | 2026-12-09 | 35 | 50% |  |
| 102 | [x] | Sol Cesto (STEAM) | 17 | 2026-12-08 | 33 | 62% |  |
| 103 | [x] | Big Walk (STEAM) | 17 | 2026-11-29 | 30 | 79% |  |
| 104 | [x] | Nioh: Complete Edition (STEAM) | 17 | 2026-11-23 | 28 | 100% | [#204](https://github.com/GameNative/gamenative-compat/issues/204) |
| 105 | [x] | Hotline Miami (GOG) | 17 | 2026-11-18 | 26 | 73% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 106 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-12 | 23 | 80% |  |
| 107 | [x] | Russian Fishing 4 (STEAM) | 17 | 2026-12-01 | 23 | 70% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 108 | [x] | Ghost of Tsushima DIRECTOR'S CUT (STEAM) | 16 | 2026-11-15 | 32 | 73% | [#530](https://github.com/GameNative/gamenative-compat/issues/530) |
| 109 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 16 | 2026-12-09 | 27 | 73% |  |
| 110 | [x] | Subnautica 2 (STEAM) | 16 | 2026-11-15 | 25 | 92% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 111 | [x] | DOOM 3: BFG Edition (GOG) | 16 | 2026-12-01 | 23 | 93% | [#269](https://github.com/GameNative/gamenative-compat/issues/269) |
| 112 | [x] | Crusader Kings III (STEAM) | 16 | 2026-11-18 | 21 | 86% | [#397](https://github.com/GameNative/gamenative-compat/issues/397) |
| 113 | [x] | Assassin's Creed IV Black Flag (STEAM) | 16 | 2026-11-29 | 20 | 87% | [#244](https://github.com/GameNative/gamenative-compat/issues/244) |
| 114 | [x] | Football Manager 2024 (EPIC) | 15 | 2026-12-10 | 28 | 36% |  |
| 115 | [x] | State of Decay 2 (STEAM) | 15 | 2026-12-11 | 25 | 60% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 116 | [x] | Yakuza 0 (GOG) | 15 | 2026-11-25 | 22 | 64% | [#378](https://github.com/GameNative/gamenative-compat/issues/378) |
| 117 | [x] | Hood Warfare 2 (STEAM) | 15 | 2026-12-12 | 22 | 60% |  |
| 118 | [x] | Life is Strange: Before the Storm Remastered (STEAM) | 15 | 2026-11-29 | 20 | 100% | [#402](https://github.com/GameNative/gamenative-compat/issues/402) |
| 119 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 46 | 62% |  |
| 120 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 33 | 27% |  |
| 121 | [x] | DAEMON X MACHINA (EPIC) | 14 | 2026-12-05 | 32 | 58% |  |
| 122 | [x] | MEGA MAN X DiVE Offline (STEAM) | 14 | 2026-12-12 | 29 | 62% |  |
| 123 | [x] | Look Outside (GOG) | 14 | 2026-11-29 | 26 | 64% |  |
| 124 | [x] | STAR WARS™ Episode I: Racer (GOG) | 14 | 2026-12-08 | 25 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 125 | [x] | Mortal Shell (EPIC) | 14 | 2026-12-12 | 24 | 60% |  |
| 126 | [x] | Ys VI: The Ark of Napishtim (STEAM) | 14 | 2026-11-26 | 24 | 100% |  |
| 127 | [x] | Drop Duchy (EPIC) | 14 | 2026-12-11 | 23 | 60% |  |
| 128 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 129 | [x] | Dark Sector (STEAM) | 14 | 2026-12-04 | 21 | 94% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 130 | [x] | Spark the Electric Jester (STEAM) | 14 | 2026-11-13 | 20 | 77% | [#377](https://github.com/GameNative/gamenative-compat/issues/377) |
| 131 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 20 | 68% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 132 | [x] | Ys: Memories of Celceta (STEAM) | 14 | 2026-11-27 | 20 | 67% |  |
| 133 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 13 | 2026-12-03 | 35 | 73% |  |
| 134 | [x] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 2026-11-24 | 30 | 83% |  |
| 135 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 13 | 2026-12-09 | 27 | 54% |  |
| 136 | [x] | Mini Metro (STEAM) | 13 | 2026-11-16 | 27 | 71% |  |
| 137 | [x] | Mafia II (Classic) (GOG) | 13 | 2026-11-24 | 23 | 73% | [#435](https://github.com/GameNative/gamenative-compat/issues/435) |
| 138 | [x] | Rustler - Grand Theft Horse (EPIC) | 13 | 2026-12-04 | 21 | 67% |  |
| 139 | [x] | Warhammer 40,000: Boltgun (GOG) | 13 | 2026-11-13 | 21 | 100% |  |
| 140 | [x] | Decktamer (STEAM) | 13 | 2026-11-26 | 20 | 64% |  |
| 141 | [x] | The Legend of Heroes: Trails of Cold Steel II (STEAM) | 13 | 2026-11-16 | 20 | 81% |  |
| 142 | [x] | Mirror's Edge™ (GOG) | 12 | 2026-11-13 | 33 | 92% | [#235](https://github.com/GameNative/gamenative-compat/issues/235) |
| 143 | [x] | LEGO® Builder's Journey (EPIC) | 12 | 2026-12-07 | 29 | 71% |  |
| 144 | [x] | Akane (STEAM) | 12 | 2026-11-29 | 27 | n/a |  |
| 145 | [x] | Delver (STEAM) | 12 | 2026-12-05 | 24 | 85% |  |
| 146 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 12 | 2026-12-04 | 24 | 100% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 147 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 148 | [x] | Forgive Me Father (STEAM) | 12 | 2026-11-15 | 20 | 85% |  |
| 149 | [x] | Hitman: Contracts (STEAM) | 12 | 2026-11-23 | 20 | 64% |  |
| 150 | [x] | Sonic Superstars (STEAM) | 12 | 2026-11-21 | 20 | 72% |  |
| 151 | [x] | War of Dots (STEAM) | 12 | 2026-11-30 | 20 | 82% | [#274](https://github.com/GameNative/gamenative-compat/issues/274) |
| 152 | [x] | CS2D (STEAM) | 11 | 2026-11-29 | 35 | 77% |  |
| 153 | [x] | Spooky's Jump Scare Mansion (STEAM) | 11 | 2026-11-25 | 25 | 67% |  |
| 154 | [x] | Strider (STEAM) | 11 | 2026-11-20 | 24 | 77% | [#126](https://github.com/GameNative/gamenative-compat/issues/126) |
| 155 | [x] | Gloomwood (STEAM) | 11 | 2026-12-08 | 21 | 73% |  |
| 156 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 157 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 158 | [x] | The Stanley Parable (STEAM) | 11 | 2026-11-13 | 20 | 75% |  |
| 159 | [x] | Baldur's Gate: Enhanced Edition (GOG) | 10 | 2026-11-26 | 24 | 69% | [#183](https://github.com/GameNative/gamenative-compat/issues/183) |
| 160 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 10 | 2026-12-10 | 22 | n/a |  |
| 161 | [x] | Crystar (STEAM) | 10 | 2026-12-12 | 22 | 70% |  |
| 162 | [x] | Goose Goose Duck (STEAM) | 10 | 2026-11-18 | 20 | 42% | [#236](https://github.com/GameNative/gamenative-compat/issues/236) |
| 163 | [x] | Secret of Mana (STEAM) | 10 | 2026-11-18 | 20 | 70% |  |
| 164 | [x] | This War of Mine (STEAM) | 9 | 2026-11-17 | 24 | 81% |  |
| 165 | [x] | Pillars of Eternity (STEAM) | 9 | 2026-11-21 | 21 | 100% |  |
| 166 | [x] | Grim Fandango Remastered (GOG) | 9 | 2026-12-01 | 20 | n/a | [#375](https://github.com/GameNative/gamenative-compat/issues/375) |
| 167 | [x] | Call of Duty: Black Ops II - Multiplayer (STEAM) | 9 | 2026-11-17 | 20 | 33% |  |
| 168 | [x] | Shadow Tactics: Blades of the Shogun (STEAM) | 9 | 2026-11-16 | 20 | 87% |  |
| 169 | [x] | Styx: Master of Shadows (EPIC) | 8 | 2026-11-23 | 21 | 53% |  |
| 170 | [x] | Shiren the Wanderer: The Tower of Fortune and the Dice of Fate (STEAM) | 7 | 2026-11-13 | 32 | 83% |  |
