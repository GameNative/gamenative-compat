# GameNative compatibility worklist

Generated: `2027-01-02T04:15:11.802Z` · Ratings since: `2026-10-04T04:15:11.802Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 82 |
| Probably does not work | 100 |
| Fix shipped, waiting for ratings | 4 |
| First launch fails | 209 |
| Mixed | 399 |
| Works | 1039 |
| Total | 1833 |

## Does not work (82)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 538 | 676 | 80% (since fix) | Does not open (90%) | 52% | today | 48% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 78 | 85 | 92% (14d) | Does not open (80%) | 29% | today | 20% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Another Crab's Treasure (EPIC) | 56 | 72 | 78% (14d) | Does not open (80%) | 36% | today | 30% | [#616](https://github.com/GameNative/gamenative-compat/issues/616) |
| 4 | [ ] | Path of Exile 2 (STEAM) | 52 | 66 | 79% (14d) | Does not open (79%) | 57% | today | 57% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 5 | [ ] | ELDEN RING (STEAM) | 111 | 122 | 91% (since fix) | Does not open (90%) | 56% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | Silver Palace (EPIC) | 43 | 45 | 96% (14d) | Does not open (88%) | 25% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 7 | [ ] | Bloons TD 6 (EPIC) | 25 | 31 | 81% (14d) | Does not open (89%) | 37% | today | 32% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 128 | 155 | 83% (since fix) | Does not open (76%) | 30% | today | 30% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Phasmophobia (STEAM) | 22 | 28 | 79% (14d) | Does not open (79%) | 34% | today | 29% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 10 | [ ] | Hogwarts Legacy (EPIC) | 21 | 23 | 91% (14d) | Does not open (85%) | 16% | today | 16% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 11 | [ ] | Dead by Daylight (STEAM) | 43 | 61 | 70% (since fix) | Does not open (85%) | 56% | today | 46% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 12 | [ ] | Sifu (EPIC) | 19 | 23 | 83% (14d) | Does not open (83%) | 51% | 3d ago | 49% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 13 | [ ] | The Witcher: Enhanced Edition (GOG) | 20 | 20 | 100% (last 20) | Does not open (78%) | 14% | today | 14% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 14 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 47% | 2d ago | 45% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 15 | [ ] | Cat Quest (EPIC) | 15 | 20 | 75% (last 20) | Does not open (63%) | 31% | today | 27% | [#618](https://github.com/GameNative/gamenative-compat/issues/618) |
| 16 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 33 | 47 | 70% (since fix) | Controller issues (51%) | 58% | today | 58% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 17 | [ ] | BioShock (STEAM) | 17 | 20 | 85% (last 20) | Does not open (58%) | 39% | 14d ago | 37% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 18 | [ ] | [REDACTED] (EPIC) | 20 | 20 | 100% (last 20) | Does not open (67%) | 30% | 2d ago | 30% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 19 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 39% | 2d ago | 32% | [#606](https://github.com/GameNative/gamenative-compat/issues/606) |
| 20 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 14 | 20 | 70% (last 20) | Does not open (84%) | 38% | 1d ago | 36% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 21 | [ ] | eFootball™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (71%) | 53% | today | 54% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 22 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (82%) | 24% | 2d ago | 19% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 23 | [ ] | Cassette Beasts (EPIC) | 14 | 20 | 70% (last 20) | Does not open (79%) | 44% | 1d ago | 42% | [#619](https://github.com/GameNative/gamenative-compat/issues/619) |
| 24 | [ ] | Super Animal Royale (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 27% | 1d ago | 25% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 25 | [ ] | Order of the Sinking Star (STEAM) | 15 | 20 | 75% (last 20) | Does not open (74%) | 55% | 1d ago | 51% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 26 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (78%) | 35% | 7d ago | 32% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 27 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 20% | 3d ago | 23% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 28 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 49% | 1d ago | 47% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 29 | [ ] | Backpack Hero (EPIC) | 16 | 20 | 80% (last 20) | Does not open (89%) | 26% | today | 27% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 30 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (80%) | 42% | 1d ago | 42% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 31 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 29% | today | 32% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 32 | [ ] | Dirt Town (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 13% | 1d ago | 14% | [#613](https://github.com/GameNative/gamenative-compat/issues/613) |
| 33 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (92%) | 4% | 2d ago | 5% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 34 | [ ] | DNF Duel (EPIC) | 17 | 20 | 85% (last 20) | Does not open (75%) | 37% | today | 33% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 35 | [ ] | ScourgeBringer (STEAM) | 17 | 20 | 85% (last 20) | Does not open (91%) | 33% | today | 27% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 36 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 47% | 1d ago | 50% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 37 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 20% | 4d ago | 20% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 38 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 24% | today | 18% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 39 | [ ] | Counter-Strike:Global Offensive (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 38% | today | 40% | [#610](https://github.com/GameNative/gamenative-compat/issues/610) |
| 40 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 42% | 4d ago | 41% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 41 | [ ] | Dust: An Elysian Tail (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 18% | 1d ago | 20% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 42 | [ ] | Lossless Scaling (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 3d ago | 0% | [#614](https://github.com/GameNative/gamenative-compat/issues/614) |
| 43 | [ ] | Scott Pilgrim vs The World (STEAM) | 14 | 18 | 78% (since fix) | Does not open (71%) | 35% | 3d ago | 26% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 44 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (84%) | 0% | 1d ago | 0% | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 45 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 55% | 1d ago | 55% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 46 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 13% | 26d ago | 10% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 47 | [ ] | Blood West (EPIC) | 18 | 20 | 90% (last 20) | Does not open (73%) | 33% | today | 34% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 48 | [ ] | Driver: Parallel Lines (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 50% | 1d ago | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 49 | [ ] | Rayman Legends (STEAM) | 10 | 12 | 83% (since fix) | Does not open (93%) | 16% | 3d ago | 14% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 50 | [ ] | Bad Cheese (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 45% | 3d ago | 56% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 51 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 14% | 7d ago | 15% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 52 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 35% | 7d ago | 29% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 53 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (71%) | 13% | 1d ago | 14% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 54 | [ ] | CPM 2 (STEAM) | 16 | 20 | 80% (last 20) | Does not open (86%) | 12% | today | 15% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 55 | [ ] | Astral Ascent (EPIC) | 15 | 20 | 75% (last 20) | Does not open (87%) | 27% | today | 21% | [#607](https://github.com/GameNative/gamenative-compat/issues/607) |
| 56 | [ ] | Need for Speed™ Heat  (STEAM) | 11 | 12 | 92% (since fix) | Does not open (76%) | 15% | today | 16% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 57 | [ ] | Call of Duty® (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 0% | today | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 58 | [ ] | Dead Island 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (95%) | 43% | 1d ago | 38% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 59 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 29% | 9d ago | 31% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 60 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 0% | 10d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 61 | [ ] | Wizard101 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 47% | 3d ago | 48% | [#612](https://github.com/GameNative/gamenative-compat/issues/612) |
| 62 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 20% | 3d ago | 20% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 63 | [ ] | AK-xolotl: Together (EPIC) | 19 | 20 | 95% (last 20) | Does not open (74%) | 17% | 1d ago | 18% | [#611](https://github.com/GameNative/gamenative-compat/issues/611) |
| 64 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 18% | 49d ago | 18% | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 65 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (68%) | 11% | today | 7% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 66 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 12 | 12 | 100% (since fix) | Does not open (100%) | 22% | 1d ago | 24% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 67 | [ ] | Saints Row: The Third (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 40% | 1d ago | 46% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 68 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (74%) | 28% | 8d ago | 25% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 69 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 31% | 6d ago | 29% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 70 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (94%) | 46% | 12d ago | 42% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 71 | [ ] | Dying Light (EPIC) | 15 | 20 | 75% (last 20) | Does not open (90%) | 56% | today | 56% | [#620](https://github.com/GameNative/gamenative-compat/issues/620) |
| 72 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (81%) | 25% | 5d ago | 30% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 73 | [ ] | Burnout™ Paradise Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 25% | 1d ago | 19% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 74 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 50% | 11d ago | 44% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 75 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 14% | 7d ago | 16% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 76 | [ ] | Prince of Persia The Lost Crown (STEAM) | 12 | 13 | 92% (since fix) | Does not open (94%) | 8% | 2d ago | 5% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 77 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 14% | 3d ago | 8% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 78 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (94%) | 33% | 17d ago | 36% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 79 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (77%) | 8% | 8d ago | 8% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 80 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 38% | 18d ago | 33% | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 81 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 45% | 1d ago | 47% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 82 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 24% | 3d ago | 24% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |

## Probably does not work (100)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 37 | 66 | 56% (14d) | Does not open (89%) | 58% | today | 55% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | Rocket League® (EPIC) | 10 | 20 | 50% (since fix) | Does not open (79%) | 51% | today | 44% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 3 | [ ] | Car Park Capital (STEAM) | 19 | 20 | 95% (14d) | No graphics (64%) | n/a | today | n/a |  |
| 4 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 17 | 31 | 55% (14d) | Does not open (78%) | 54% | today | 51% |  |
| 5 | [ ] | Monument Valley 3 (EPIC) | 17 | 25 | 68% (14d) | Does not open (92%) | 29% | today | 25% |  |
| 6 | [ ] | Horizon Chase Turbo (EPIC) | 15 | 25 | 60% (14d) | Does not open (85%) | 40% | today | 37% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 7 | [ ] | VRChat (STEAM) | 32 | 47 | 68% (since fix) | Does not open (84%) | 29% | today | 26% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 8 | [ ] | The Sims™ 4 (STEAM) | 53 | 87 | 61% (since fix) | Does not open (86%) | 57% | today | 55% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 9 | [ ] | Injustice™ 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (91%) | 51% | today | 51% | [#617](https://github.com/GameNative/gamenative-compat/issues/617) |
| 10 | [ ] | DREDGE (EPIC) | 12 | 20 | 60% (14d) | Does not open (80%) | 53% | today | 56% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 11 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 9d ago | n/a |  |
| 12 | [ ] | Saints Row 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (98%) | 34% | 1d ago | 31% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 13 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 44% | today | 43% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 14 | [ ] | Cyberpunk 2077 (GOG) | 13 | 20 | 65% (last 20) | Does not open (63%) | 49% | 1d ago | 49% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 15 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 34d ago | n/a |  |
| 16 | [ ] | BeamNG.drive (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 51% | today | 50% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 17 | [ ] | Control (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 55% | 1d ago | 53% |  |
| 18 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 24% | 3d ago | 24% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 19 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 27 | 46 | 59% (since fix) | Does not open (71%) | 44% | today | 44% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 20 | [ ] | Bread and Fred (EPIC) | 10 | 20 | 50% (last 20) | Does not open (63%) | 43% | 1d ago | 42% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 21 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (72%) | 28% | 1d ago | 24% |  |
| 22 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (73%) | n/a | 3d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 23 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 57% | 6d ago | 59% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 24 | [ ] | Fallout 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 56% | 1d ago | 56% |  |
| 25 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 10d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 26 | [ ] | Dungeon Rampage Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (47%) | n/a | today | n/a |  |
| 27 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 58% | 4d ago | 53% |  |
| 28 | [ ] | Vampire Survivors (EPIC) | 12 | 20 | 60% (last 20) | Does not open (89%) | 56% | today | 56% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 29 | [ ] | Max Payne 3 (STEAM) | 18 | 27 | 67% (since fix) | Does not open (82%) | 50% | today | 44% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 30 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 50% | 18d ago | 53% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 31 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 24d ago | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 32 | [ ] | DAEMON X MACHINA (EPIC) | 12 | 20 | 60% (last 20) | Does not open (94%) | 53% | 3d ago | 57% |  |
| 33 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 60d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 34 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 53% | 2d ago | 53% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 35 | [ ] | Super Meat Boy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (86%) | 40% | 2d ago | 38% |  |
| 36 | [ ] | Diablo® IV (STEAM) | 20 | 29 | 69% (since fix) | Does not open (94%) | 52% | today | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 37 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Does not open (40%) | 58% | today | 55% |  |
| 38 | [ ] | Call of Duty: Black Ops II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 58% | 2d ago | 56% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 39 | [ ] | Overcooked! 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (94%) | 59% | 1d ago | 60% |  |
| 40 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 12d ago | n/a |  |
| 41 | [ ] | River City Girls (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 59% | 1d ago | 54% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 42 | [ ] | The Witcher 3: Wild Hunt — Remastered (GOG) | 11 | 20 | 55% (last 20) | Does not open (55%) | 56% | today | 56% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 43 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 57% | 3d ago | 56% |  |
| 44 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 14d ago | n/a |  |
| 45 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (79%) | n/a | 1d ago | n/a |  |
| 46 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (63%) | 35% | 1d ago | 37% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 47 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (52%) | n/a | 42d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 48 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | n/a | 19d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 49 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 16 | 69% (since fix) | Does not open (83%) | 52% | 2d ago | 52% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 50 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 53% | 8d ago | 53% |  |
| 51 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | n/a | 49d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 52 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 15d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 53 | [ ] | MudRunner (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 30% | 3d ago | 27% | [#608](https://github.com/GameNative/gamenative-compat/issues/608) |
| 54 | [ ] | Dishonored 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (95%) | 58% | today | 57% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 55 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 53% | 3d ago | 57% |  |
| 56 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 14d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 57 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 6d ago | n/a |  |
| 58 | [ ] | Sorry We're Closed (EPIC) | 13 | 20 | 65% (last 20) | Does not open (83%) | 28% | 3d ago | 20% |  |
| 59 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | 6d ago | n/a |  |
| 60 | [ ] | Mafia II (Classic) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 40% | 1d ago | 41% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 61 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 36d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 62 | [ ] | Rune Factory 5 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | n/a | 3d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 63 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 50% | today | 50% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 64 | [ ] | Salt and Sanctuary (EPIC) | 11 | 20 | 55% (last 20) | Does not open (90%) | 37% | 2d ago | 28% |  |
| 65 | [ ] | The Isle (STEAM) | 6 | 11 | 55% (since fix) | Does not open (70%) | 45% | 5d ago | n/a |  |
| 66 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (91%) | n/a | 2d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 67 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 16d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 68 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (81%) | n/a | 7d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 69 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | n/a | 14d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 70 | [ ] | PAYDAY: The Heist (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | n/a | 5d ago | n/a |  |
| 71 | [ ] | Eastern Exorcist (EPIC) | 13 | 20 | 65% (last 20) | Does not open (55%) | 55% | today | 50% | [#615](https://github.com/GameNative/gamenative-compat/issues/615) |
| 72 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 13d ago | n/a |  |
| 73 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (64%) | n/a | today | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 74 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 28% | 4d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 75 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 32% | 12d ago | 32% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 76 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | n/a | 7d ago | n/a |  |
| 77 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | n/a | 19d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 78 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (60%) | n/a | 3d ago | n/a |  |
| 79 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 33% | 8d ago | 27% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 80 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | 1d ago | n/a |  |
| 81 | [ ] | MEGA MAN X DiVE Offline (STEAM) | 11 | 20 | 55% (last 20) | Does not open (63%) | 54% | today | 55% |  |
| 82 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 52d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 83 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | n/a | 26d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 84 | [ ] | XCOM: Enemy Unknown (STEAM) | 13 | 20 | 65% (last 20) | Does not open (82%) | 43% | today | 39% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |
| 85 | [ ] | Maneater (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 35% | 5d ago | 33% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 86 | [ ] | Overwatch® (STEAM) | 11 | 19 | 58% (since fix) | Does not open (64%) | 50% | 3d ago | 47% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 87 | [ ] | Game Dev Tycoon (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | n/a | 2d ago | n/a |  |
| 88 | [ ] | LONESTAR (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | n/a | 3d ago | n/a |  |
| 89 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 40% | 16d ago | 40% |  |
| 90 | [ ] | Alba - A Wildlife Adventure (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 30% | 2d ago | 29% |  |
| 91 | [ ] | Katana ZERO (GOG) | 11 | 20 | 55% (last 20) | Does not open (83%) | n/a | 1d ago | n/a |  |
| 92 | [ ] | The Lord of The Rings: Return to Moria™ (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | 20% | 1d ago | n/a |  |
| 93 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 46% | 6d ago | 45% |  |
| 94 | [ ] | Heroes of Might and Magic III: Horn of the Abyss (GOG) | 11 | 20 | 55% (last 20) | Does not open (38%) | 41% | today | 40% |  |
| 95 | [ ] | Tower and Sword of Succubus (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 3d ago | n/a |  |
| 96 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | 1d ago | n/a |  |
| 97 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 7d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 98 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | n/a | 1d ago | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 99 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (57%) | n/a | 9d ago | n/a | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 100 | [ ] | Songs of Conquest (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | n/a | 2d ago | n/a |  |

## Fix shipped, waiting for ratings (4)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 2d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 2 | Assassin's Creed II (STEAM) | n/a | 9 | 8 | 4d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 3 | Watch Dogs 2 (EPIC) | 2026-12-10 | 0 | 0 | 28d ago | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 4 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 4 | 4 | 2d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |

## Works, but the first launch usually fails (209)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 81 | 113 | 72% (14d) | Does not open (60%) | 94% | today | 95% |  |
| 2 | [ ] | Terraria (STEAM) | 64 | 96 | 67% (14d) | Does not open (53%) | 65% | today | 66% |  |
| 3 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 61 | 95 | 64% (14d) | Does not open (71%) | 90% | today | 90% |  |
| 4 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 58 | 87 | 67% (14d) | Does not open (59%) | 86% | today | 86% |  |
| 5 | [ ] | Halo: The Master Chief Collection (STEAM) | 130 | 221 | 59% (since fix) | Does not open (53%) | 71% | today | 69% |  |
| 6 | [ ] | Grand Theft Auto V Legacy (STEAM) | 216 | 325 | 66% (since fix) | Does not open (86%) | 82% | today | 82% |  |
| 7 | [ ] | Catherine Classic (STEAM) | 38 | 50 | 76% (14d) | No graphics (54%) | 91% | today | 91% |  |
| 8 | [ ] | Call of Duty: Black Ops III (STEAM) | 36 | 49 | 73% (14d) | Does not open (86%) | 60% | today | 61% |  |
| 9 | [ ] | Half-Life (STEAM) | 35 | 68 | 51% (14d) | Does not open (60%) | 82% | today | 81% |  |
| 10 | [ ] | Valheim (STEAM) | 142 | 237 | 60% (since fix) | Does not open (48%) | 86% | today | 86% |  |
| 11 | [ ] | The Forest (STEAM) | 32 | 38 | 84% (14d) | Does not open (67%) | 85% | today | 87% |  |
| 12 | [ ] | The Witcher 3: Wild Hunt — Remastered (STEAM) | 30 | 60 | 50% (14d) | Does not open (68%) | 81% | 1d ago | 82% |  |
| 13 | [ ] | Red Dead Redemption 2 (STEAM) | 102 | 165 | 62% (since fix) | Does not open (88%) | 79% | today | 82% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 24 | 26 | 92% (14d) | Does not open (87%) | 79% | today | 78% |  |
| 15 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 23 | 27 | 85% (14d) | Does not open (56%) | 95% | today | 95% |  |
| 16 | [ ] | Hatsune Miku: Project DIVA Mega Mix+ (STEAM) | 22 | 34 | 65% (14d) | Does not open (88%) | 81% | today | 84% |  |
| 17 | [ ] | Assetto Corsa (STEAM) | 19 | 22 | 86% (14d) | Does not open (51%) | 67% | 2d ago | 69% |  |
| 18 | [ ] | Teardown (STEAM) | 19 | 32 | 59% (14d) | Does not open (48%) | 76% | today | 78% |  |
| 19 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 18 | 21 | 86% (14d) | Does not open (54%) | 77% | today | 76% |  |
| 20 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 18 | 27 | 67% (14d) | Does not open (35%) | 67% | today | 65% |  |
| 21 | [ ] | Being a DIK (STEAM) | 18 | 27 | 67% (14d) | Does not open (76%) | 74% | 2d ago | 79% |  |
| 22 | [ ] | Graveyard Keeper (EPIC) | 18 | 29 | 62% (14d) | Does not open (75%) | 62% | 1d ago | 58% |  |
| 23 | [ ] | Counter-Strike 2 (STEAM) | 89 | 144 | 62% (since fix) | Does not open (69%) | 64% | today | 67% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 24 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (52%) | 94% | 1d ago | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 25 | [ ] | Hogwarts Legacy (STEAM) | 43 | 80 | 54% (since fix) | Does not open (77%) | 60% | today | 60% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 26 | [ ] | ROB RUN (STEAM) | 16 | 26 | 62% (14d) | Does not open (75%) | 73% | today | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 27 | [ ] | Dead as Disco (STEAM) | 16 | 20 | 80% (14d) | Does not open (84%) | 81% | today | 80% |  |
| 28 | [ ] | Team Fortress 2 (STEAM) | 15 | 29 | 52% (14d) | Does not open (65%) | 70% | today | 70% |  |
| 29 | [ ] | Dub Night Live (STEAM) | 18 | 20 | 90% (last 20) | Does not open (68%) | 69% | today | 69% |  |
| 30 | [ ] | Deadlock (STEAM) | 15 | 20 | 75% (last 20) | Does not open (47%) | 77% | today | 78% |  |
| 31 | [ ] | A Plague Tale: Innocence (STEAM) | 20 | 20 | 100% (last 20) | Does not open (88%) | 71% | today | 74% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 32 | [ ] | Alabaster Dawn (STEAM) | 13 | 21 | 62% (14d) | No graphics (39%) | 71% | today | 71% |  |
| 33 | [ ] | TBH: Task Bar Hero (STEAM) | 13 | 21 | 62% (14d) | Does not open (57%) | 76% | today | 71% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 34 | [ ] | Garry's Mod (STEAM) | 52 | 103 | 50% (since fix) | Does not open (76%) | 68% | today | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 35 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 17 | 20 | 85% (last 20) | Does not open (75%) | 96% | today | 95% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 36 | [ ] | Fallout: New Vegas (EPIC) | 13 | 20 | 65% (last 20) | Does not open (73%) | 80% | today | 80% |  |
| 37 | [ ] | Grand Theft Auto: Vice City (STEAM) | 17 | 20 | 85% (last 20) | Does not open (40%) | 63% | 2d ago | 63% |  |
| 38 | [ ] | Divinity: Original Sin 2 (STEAM) | 10 | 20 | 50% (14d) | Does not open (76%) | 82% | 1d ago | 81% |  |
| 39 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 12 | 20 | 60% (last 20) | Does not open (41%) | 71% | today | 71% |  |
| 40 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | 65% | 3d ago | 64% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 41 | [ ] | Door Kickers: Action Squad (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 94% | today | 97% |  |
| 42 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 67% | 2d ago | 65% |  |
| 43 | [ ] | Dead Space (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 69% | 3d ago | 70% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 44 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 60% | 8d ago | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 45 | [ ] | Pillars of Eternity (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 97% | today | 96% |  |
| 46 | [ ] | Rocket League (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 69% | today | 73% |  |
| 47 | [ ] | BlazBlue Centralfiction (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 93% | 1d ago | 93% |  |
| 48 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 12 | 20 | 60% (last 20) | Does not open (60%) | 80% | today | 84% |  |
| 49 | [ ] | Last Epoch (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 78% | 1d ago | 79% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 50 | [ ] | One More Lawn (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 60% | 3d ago | 57% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 51 | [ ] | Milki Delivery (STEAM) | 12 | 20 | 60% (last 20) | Does not open (56%) | 94% | 1d ago | 94% |  |
| 52 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 67% | 2d ago | 64% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 53 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (63%) | 100% | 9d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 54 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (90%) | 66% | 3d ago | 57% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 55 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 13 | 20 | 65% (last 20) | Does not open (68%) | 66% | today | 65% |  |
| 56 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 12 | 20 | 60% (last 20) | Does not open (91%) | 69% | today | 64% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 57 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (46%) | 83% | today | 81% |  |
| 58 | [ ] | Fable - The Lost Chapters (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 88% | 1d ago | 87% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 59 | [ ] | Stumble Guys (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 62% | today | 60% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 60 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (58%) | 66% | 2d ago | 66% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 61 | [ ] | SurrounDead (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (71%) | 95% | 1d ago | 96% |  |
| 62 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (44%) | 66% | today | 67% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 63 | [ ] | Castlevania Advance Collection (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (96%) | 90% | today | 96% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 64 | [ ] | Borderlands 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (74%) | 78% | today | 75% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 65 | [ ] | just volleyball (STEAM) | 10 | 20 | 50% (last 20) | Does not open (79%) | 90% | today | 90% |  |
| 66 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (66%) | 82% | 2d ago | 87% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 67 | [ ] | Grand Theft Auto V (EPIC) | 11 | 20 | 55% (last 20) | Does not open (86%) | 90% | today | 90% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 68 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 90% | 3d ago | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 69 | [ ] | Mortal Kombat 11 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 71% | today | 68% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 70 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 78% | today | 78% |  |
| 71 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 11 | 20 | 55% (last 20) | Does not open (78%) | 86% | today | 89% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 72 | [ ] | Cry of Fear (STEAM) | 14 | 20 | 70% (last 20) | Does not open (48%) | 73% | 1d ago | 73% |  |
| 73 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 94% | 8d ago | 94% |  |
| 74 | [ ] | DiRT Rally 2.0 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 89% | 3d ago | 85% |  |
| 75 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 68% | 6d ago | 60% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 76 | [ ] | Slow Roads (STEAM) | 16 | 20 | 80% (last 20) | Does not open (45%) | 73% | 2d ago | 73% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 77 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 16 | 20 | 80% (last 20) | No graphics (48%) | 93% | 3d ago | 92% |  |
| 78 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 64% | 1d ago | 63% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 79 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | 1d ago | 100% |  |
| 80 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 23 | 45 | 51% (since fix) | Does not open (79%) | 73% | 1d ago | 76% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 81 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (66%) | 86% | 8d ago | 94% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 82 | [ ] | Yakuza: Like a Dragon (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 66% | 2d ago | 66% |  |
| 83 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (77%) | 97% | 3d ago | 97% |  |
| 84 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 75% | 2d ago | 77% |  |
| 85 | [ ] | Mafia: Definitive Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 67% | 1d ago | 72% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 86 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 90% | 7d ago | n/a |  |
| 87 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 64% | 3d ago | 68% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 88 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 82% | 4d ago | 77% |  |
| 89 | [ ] | Deponia (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 89% | 3d ago | 89% |  |
| 90 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (71%) | 92% | today | 91% |  |
| 91 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 77% | 1d ago | 76% |  |
| 92 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (75%) | 63% | 12d ago | 60% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 93 | [ ] | Rez Infinite (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 82% | 4d ago | 79% |  |
| 94 | [ ] | Peggle Deluxe (STEAM) | 14 | 27 | 52% (since fix) | Does not open (84%) | 78% | 5d ago | 79% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 95 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 9d ago | 81% |  |
| 96 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (56%) | 71% | 13d ago | 67% |  |
| 97 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 85% | 6d ago | 84% |  |
| 98 | [ ] | Stardew Valley (GOG) | 10 | 20 | 50% (last 20) | Controller issues (58%) | 62% | today | 70% |  |
| 99 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 65% | 3d ago | 58% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 100 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (50%) | 71% | 2d ago | 82% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 101 | [ ] | Heartopia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (87%) | 90% | today | 94% |  |
| 102 | [ ] | Aniimo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 70% | 1d ago | 72% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 103 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 100% | 7d ago | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 104 | [ ] | Astral Party  (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 94% | today | 93% |  |
| 105 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (81%) | 88% | 10d ago | 91% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 106 | [ ] | LEGO® City Undercover (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 86% | today | 85% |  |
| 107 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 79% | 3d ago | 79% |  |
| 108 | [ ] | Cyberpunk 2077 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 82% | 2d ago | 78% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 109 | [ ] | Palia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 90% | 2d ago | 90% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 110 | [ ] | Street Fighter™ 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 82% | 1d ago | 83% |  |
| 111 | [ ] | Caravan SandWitch (EPIC) | 12 | 20 | 60% (last 20) | Does not open (64%) | 71% | today | 71% |  |
| 112 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 87% | 1d ago | 91% |  |
| 113 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 11 | 20 | 55% (last 20) | Does not open (50%) | 80% | today | 82% |  |
| 114 | [ ] | Minecraft Dungeons II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 83% | 3d ago | 82% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 115 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 73% | 5d ago | 72% |  |
| 116 | [ ] | Rune Factory 3 Special (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 87% | 5d ago | 88% |  |
| 117 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 67% | 14d ago | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 118 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 84% | 5d ago | 88% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 119 | [ ] | Disgaea 5 Complete (STEAM) | 14 | 20 | 70% (last 20) | Does not open (70%) | 91% | 5d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 120 | [ ] | Black Mesa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (74%) | 90% | 3d ago | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 121 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 71% | today | 69% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 122 | [ ] | A Plague Tale: Innocence (EPIC) | 16 | 20 | 80% (last 20) | Does not open (68%) | 65% | 1d ago | 57% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 123 | [ ] | Digimon Survive (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (84%) | 97% | today | 97% |  |
| 124 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 66% | 3d ago | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 125 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 64% | 6d ago | n/a |  |
| 126 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 86% | 6d ago | 83% |  |
| 127 | [ ] | KINGDOM HEARTS HD 2.8 Final Chapter Prologue (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 91% | 3d ago | 90% |  |
| 128 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 85% | today | 85% |  |
| 129 | [ ] | Sol Cesto (EPIC) | 15 | 20 | 75% (last 20) | Does not open (52%) | 91% | today | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 130 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (72%) | 61% | 2d ago | 59% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 131 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (67%) | 79% | 4d ago | 77% |  |
| 132 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 93% | 9d ago | 92% |  |
| 133 | [ ] | River City Girls 2 (EPIC) | 12 | 20 | 60% (last 20) | No graphics (64%) | 61% | 2d ago | 57% |  |
| 134 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 92% | today | 90% |  |
| 135 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (60%) | 90% | 4d ago | 93% |  |
| 136 | [ ] | V Rising (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 71% | 3d ago | 73% |  |
| 137 | [ ] | Torchlight II (EPIC) | 16 | 20 | 80% (last 20) | Does not open (75%) | 73% | 1d ago | 71% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 138 | [ ] | Changed (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 61% | today | 67% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 139 | [ ] | Forgive Me Father (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 78% | today | 80% |  |
| 140 | [ ] | Legend of Mana (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 100% | today | 100% |  |
| 141 | [ ] | ONE PIECE: Grand Gourmet (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (69%) | 96% | today | 95% |  |
| 142 | [ ] | Isekai: Waifu Overlord (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 78% | today | 82% |  |
| 143 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 91% | 4d ago | 89% |  |
| 144 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 76% | 4d ago | 81% |  |
| 145 | [ ] | Plague Inc: Evolved (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 67% | today | 69% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 146 | [ ] | Battle Brothers (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 71% | today | 69% |  |
| 147 | [ ] | Aliens versus Predator Classic 2000 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (80%) | 75% | 2d ago | 79% |  |
| 148 | [ ] | Darksiders (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 69% | today | 70% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 149 | [ ] | Assault Android Cactus (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 76% | today | 71% |  |
| 150 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 84% | 3d ago | 84% |  |
| 151 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | 1d ago | 100% |  |
| 152 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 87% | 3d ago | 87% |  |
| 153 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 88% | 2d ago | 88% |  |
| 154 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 83% | today | 86% |  |
| 155 | [ ] | Disney Dreamlight Valley (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 70% | 5d ago | 68% |  |
| 156 | [ ] | Sheepy: A Short Adventure (STEAM) | 14 | 20 | 70% (last 20) | Does not open (63%) | 62% | 6d ago | 64% | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 157 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 79% | 4d ago | 83% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 158 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 70% | 2d ago | 71% |  |
| 159 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 68% | 2d ago | 70% |  |
| 160 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 68% | 5d ago | 69% |  |
| 161 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (67%) | 86% | today | 85% |  |
| 162 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 79% | 20d ago | 83% |  |
| 163 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 72% | 10d ago | 73% |  |
| 164 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (50%) | 75% | 7d ago | 81% |  |
| 165 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 98% | 5d ago | 98% |  |
| 166 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 81% | 13d ago | 80% |  |
| 167 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 64% | 9d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 168 | [ ] | Opus Magnum (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 85% | 2d ago | 83% |  |
| 169 | [ ] | Sonic Superstars (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 92% | today | 91% |  |
| 170 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (79%) | 96% | today | 96% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 171 | [ ] | Far Far West (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 65% | 3d ago | 67% |  |
| 172 | [ ] | Human Fall Flat (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 73% | 1d ago | 74% |  |
| 173 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 88% | 1d ago | 90% |  |
| 174 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 84% | 9d ago | 83% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 175 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 86% | 2d ago | 87% |  |
| 176 | [ ] | Okami HD (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (83%) | 97% | 3d ago | 97% |  |
| 177 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 92% | 4d ago | 91% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 178 | [ ] | Super Monkey Ball Banana Mania (STEAM) | 13 | 20 | 65% (last 20) | Does not open (50%) | 74% | today | 75% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 179 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 63% | 4d ago | 73% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 180 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | 90% | 3d ago | n/a |  |
| 181 | [ ] | Akane (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 92% | today | 92% |  |
| 182 | [ ] | Gothic 1 Classic (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 63% | today | 71% |  |
| 183 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 68% | 2d ago | 68% |  |
| 184 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 67% | 14d ago | 73% |  |
| 185 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 85% | 5d ago | 87% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 186 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 75% | 4d ago | 71% |  |
| 187 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (81%) | 87% | 1d ago | 86% |  |
| 188 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 91% | today | 89% |  |
| 189 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 73% | 9d ago | 71% |  |
| 190 | [ ] | Metro: Last Light Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (45%) | 71% | 3d ago | 73% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 191 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 61% | 2d ago | 63% |  |
| 192 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 68% | 1d ago | 68% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 193 | [ ] | Metro Exodus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 89% | 2d ago | 88% |  |
| 194 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 6d ago | 96% |  |
| 195 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 63% | 4d ago | 62% |  |
| 196 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 90% | 5d ago | 90% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 197 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 62% | 11d ago | 62% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 198 | [ ] | Capcom Arcade Stadium (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 94% | 1d ago | 93% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 199 | [ ] | Marvel's Spider-Man: Miles Morales (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 73% | today | 76% |  |
| 200 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 92% | 1d ago | 92% |  |
| 201 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (64%) | 94% | 8d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 202 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (40%) | 67% | 1d ago | 77% |  |
| 203 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 76% | 1d ago | 73% |  |
| 204 | [ ] | Crystar (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (50%) | 91% | today | n/a |  |
| 205 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 74% | today | 87% |  |
| 206 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 69% | 6d ago | 69% |  |
| 207 | [ ] | Jurassic World Evolution 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 79% | today | 83% | [#448](https://github.com/GameNative/gamenative-compat/issues/448) |
| 208 | [ ] | SWORN (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 90% | 4d ago | 90% |  |
| 209 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 74% | 2d ago | 76% |  |

## Recently recovered (164)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 648 | 2026-12-04 | 920 | 81% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 279 | 2026-12-17 | 479 | 65% |  |
| 3 | [x] | Buckshot Roulette (STEAM) | 174 | 2026-12-04 | 424 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 4 | [x] | Counter-Strike 2 (STEAM) | 173 | 2026-12-10 | 247 | 64% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 5 | [x] | Hogwarts Legacy (STEAM) | 130 | 2027-01-02 | 200 | 60% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 123 | 2026-12-09 | 233 | 77% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | Borderlands 2 (EPIC) | 117 | 2026-12-29 | 147 | 78% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 8 | [x] | Catherine Classic (STEAM) | 101 | 2026-12-04 | 163 | 91% |  |
| 9 | [x] | Garry's Mod (STEAM) | 99 | 2026-12-14 | 175 | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 10 | [x] | Bully: Scholarship Edition (STEAM) | 80 | 2026-12-11 | 218 | 81% |  |
| 11 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 74 | 2026-12-23 | 123 | 75% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 12 | [x] | Pathogenic (STEAM) | 73 | 2026-12-07 | 211 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 13 | [x] | Just Cause 2 (STEAM) | 72 | 2026-12-24 | 108 | 53% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 14 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 68 | 2026-12-23 | 86 | 65% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 15 | [x] | Grand Theft Auto V Enhanced (EPIC) | 64 | 2027-01-01 | 68 | 66% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 16 | [x] | Counter-Strike (STEAM) | 62 | 2026-12-31 | 138 | 66% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 17 | [x] | OMORI (STEAM) | 61 | 2026-12-07 | 104 | 37% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 18 | [x] | Cry of Fear (STEAM) | 61 | 2026-12-16 | 93 | 73% |  |
| 19 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 61 | 2026-12-09 | 89 | 85% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 20 | [x] | DOOM 3: BFG Edition (STEAM) | 59 | 2026-12-28 | 101 | 67% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 21 | [x] | Sonic Adventure™ 2  (STEAM) | 56 | 2026-12-18 | 109 | 39% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 22 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 56 | 2026-12-03 | 82 | 94% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 23 | [x] | Minecraft Dungeons II (STEAM) | 55 | 2026-12-20 | 75 | 83% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 24 | [x] | Welcome to Elderfield (STEAM) | 54 | 2026-12-08 | 100 | 65% |  |
| 25 | [x] | MapleStory (STEAM) | 54 | 2026-12-08 | 62 | 84% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 26 | [x] | Last Epoch (STEAM) | 53 | 2026-12-18 | 79 | 78% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 27 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 45 | 2026-12-06 | 114 | 81% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 28 | [x] | Hello Kitty Island Adventure (STEAM) | 42 | 2026-12-25 | 126 | 68% |  |
| 29 | [x] | Poppy Playtime (STEAM) | 41 | 2026-12-08 | 85 | 67% |  |
| 30 | [x] | Mark of the Deep (EPIC) | 41 | 2026-12-13 | 70 | 62% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 31 | [x] | POSTAL 2 (STEAM) | 40 | 2026-12-13 | 91 | 72% |  |
| 32 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 40 | 2026-12-08 | 65 | 86% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 33 | [x] | Happy Wheels (STEAM) | 40 | 2026-12-26 | 57 | 64% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 34 | [x] | Absolute Drift (EPIC) | 39 | 2026-12-05 | 166 | 90% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 35 | [x] | Until Then (STEAM) | 39 | 2026-12-10 | 69 | 86% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 36 | [x] | Prototype (STEAM) | 38 | 2026-12-27 | 69 | 64% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 37 | [x] | A Plague Tale: Innocence (STEAM) | 38 | 2026-12-05 | 39 | 71% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 38 | [x] | Moonstone Island (STEAM) | 36 | 2026-12-21 | 67 | 65% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 39 | [x] | Peggle Deluxe (STEAM) | 36 | 2026-12-21 | 63 | 78% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 40 | [x] | Transistor (STEAM) | 36 | 2026-12-03 | 50 | 57% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 41 | [x] | Far Cry® 3 (STEAM) | 34 | 2026-12-19 | 53 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 42 | [x] | One More Lawn (STEAM) | 33 | 2026-12-30 | 49 | 60% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 43 | [x] | Detroit: Become Human (STEAM) | 33 | 2026-12-24 | 35 | 63% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 44 | [x] | Owlboy (STEAM) | 32 | 2026-12-03 | 79 | 80% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 45 | [x] | BioShock (2007) (STEAM) | 31 | 2026-12-25 | 78 | 64% |  |
| 46 | [x] | Art of Rally (EPIC) | 31 | 2026-12-10 | 70 | 82% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 47 | [x] | Call of Duty: World at War (STEAM) | 31 | 2026-12-22 | 54 | 82% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 48 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 30 | 2026-12-12 | 113 | 77% |  |
| 49 | [x] | Stumble Guys (STEAM) | 30 | 2026-12-30 | 52 | 62% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 50 | [x] | Hi-Fi RUSH (STEAM) | 29 | 2026-12-12 | 72 | 78% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 51 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 29 | 2026-12-27 | 39 | 66% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 52 | [x] | Mortal Kombat 11 (STEAM) | 29 | 2026-12-23 | 39 | 71% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 53 | [x] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 28 | 2026-12-28 | 69 | 68% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 54 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 67 | 94% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 55 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 49 | 68% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 56 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 27 | 2026-12-21 | 45 | 64% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 57 | [x] | Alex Kidd in Miracle World DX (EPIC) | 27 | 2026-12-06 | 38 | 96% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 58 | [x] | Sol Cesto (EPIC) | 27 | 2027-01-02 | 32 | 91% | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 59 | [x] | Alien: Isolation (EPIC) | 26 | 2026-12-06 | 86 | 66% |  |
| 60 | [x] | Hollow Knight: Silksong (GOG) | 26 | 2026-12-04 | 76 | 79% |  |
| 61 | [x] | War Thunder (STEAM) | 26 | 2026-12-30 | 33 | 60% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 62 | [x] | Doki Doki Literature Club Plus! (EPIC) | 25 | 2026-12-30 | 50 | 66% |  |
| 63 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 42 | 89% |  |
| 64 | [x] | Plague Inc: Evolved (STEAM) | 25 | 2026-12-21 | 40 | 67% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 65 | [x] | My Singing Monsters (STEAM) | 24 | 2026-12-31 | 26 | 71% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 66 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 51 | 78% |  |
| 67 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 23 | 2027-01-01 | 46 | 68% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 68 | [x] | Black Mesa (STEAM) | 23 | 2026-12-20 | 34 | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 69 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 22 | 2026-12-18 | 78 | 53% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 70 | [x] | Watch_Dogs (STEAM) | 22 | 2026-12-13 | 47 | 77% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 71 | [x] | Slow Roads (STEAM) | 22 | 2026-12-24 | 44 | 73% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 72 | [x] | Sonic Generations (STEAM) | 22 | 2027-01-01 | 37 | 57% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 73 | [x] | HELLDIVERS™ (STEAM) | 22 | 2026-12-16 | 36 | 88% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 74 | [x] | A Plague Tale: Innocence (EPIC) | 22 | 2027-01-01 | 30 | 65% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 75 | [x] | Deliver At All Costs (EPIC) | 21 | 2026-12-16 | 35 | 84% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 76 | [x] | South Park The Fractured But Whole (STEAM) | 21 | 2026-12-30 | 35 | 57% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 77 | [x] | MECCHA CHAMELEON (STEAM) | 21 | 2027-01-01 | 30 | 61% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 78 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 21 | 2026-12-10 | 27 | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 79 | [x] | Supermarket Together (STEAM) | 21 | 2026-12-30 | 27 | 65% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 80 | [x] | GRADIUS origin collection (STEAM) | 21 | 2026-12-13 | 26 | 71% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 81 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 56% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 82 | [x] | One-armed robber (STEAM) | 20 | 2026-12-27 | 30 | 70% |  |
| 83 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 84 | [x] | Darksiders Warmastered Edition (STEAM) | 19 | 2026-12-07 | 70 | 91% |  |
| 85 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 19 | 2026-12-11 | 55 | 47% |  |
| 86 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 37 | 43% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 87 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 33 | 90% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 88 | [x] | Borderlands GOTY (STEAM) | 19 | 2026-12-23 | 33 | 75% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 89 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 19 | 2026-12-24 | 30 | 63% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 90 | [x] | Mafia: Definitive Edition (STEAM) | 19 | 2026-12-21 | 26 | 67% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 91 | [x] | Sheepy: A Short Adventure (STEAM) | 19 | 2027-01-02 | 26 | 62% | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |
| 92 | [x] | Darksiders (STEAM) | 19 | 2026-12-16 | 25 | 69% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 93 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 47 | 77% |  |
| 94 | [x] | Changed (STEAM) | 18 | 2027-01-02 | 25 | 61% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 95 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 39 | 85% |  |
| 96 | [x] | Rivals of Aether II (STEAM) | 17 | 2026-12-19 | 32 | 74% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 97 | [x] | Grim Dawn (GOG) | 17 | 2026-12-31 | 30 | 62% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 98 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 81% |  |
| 99 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 100 | [x] | Half-Life: Blue Shift (STEAM) | 17 | 2026-12-21 | 20 | 72% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 101 | [x] | STAR WARS™ Republic Commando (STEAM) | 17 | 2026-12-16 | 20 | 74% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 102 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 16 | 2026-12-09 | 32 | 50% |  |
| 103 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 74% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 104 | [x] | Mass Effect (2007) (STEAM) | 16 | 2027-01-02 | 23 | 64% | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 105 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 67% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 106 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 15 | 2026-12-05 | 46 | 72% |  |
| 107 | [x] | PAYDAY 2 (STEAM) | 15 | 2026-12-19 | 31 | 84% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 108 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 28 | 80% |  |
| 109 | [x] | No More Heroes (STEAM) | 15 | 2026-12-07 | 26 | 91% |  |
| 110 | [x] | Metro: Last Light Complete Edition (STEAM) | 15 | 2026-12-16 | 25 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 111 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 68% |  |
| 112 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 23 | 85% |  |
| 113 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 114 | [x] | Saints Row IV Re-Elected (EPIC) | 14 | 2026-12-08 | 46 | 84% |  |
| 115 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 44 | 83% |  |
| 116 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 35 | 50% |  |
| 117 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-30 | 33 | 64% |  |
| 118 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 25 | 73% |  |
| 119 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 120 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 121 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 122 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 42 | 87% |  |
| 123 | [x] | River City Girls 2 (EPIC) | 13 | 2027-01-02 | 28 | 61% |  |
| 124 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 28 | 26% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 125 | [x] | No Socks RPG (STEAM) | 13 | 2026-12-22 | 28 | 81% |  |
| 126 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 13 | 2026-12-11 | 27 | 62% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 127 | [x] | STAR WARS™ Episode I: Racer (GOG) | 13 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 128 | [x] | My Summer Car (STEAM) | 13 | 2026-12-30 | 25 | 61% |  |
| 129 | [x] | The Outer Worlds (EPIC) | 13 | 2027-01-01 | 24 | 92% |  |
| 130 | [x] | Human Fall Flat (STEAM) | 13 | 2026-12-25 | 24 | 73% |  |
| 131 | [x] | tModLoader (STEAM) | 13 | 2027-01-02 | 24 | 21% | [#73](https://github.com/GameNative/gamenative-compat/issues/73) |
| 132 | [x] | STEINS;GATE RE:BOOT (STEAM) | 13 | 2026-12-20 | 21 | 79% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 133 | [x] | Hitman 2: Silent Assassin (STEAM) | 13 | 2026-12-28 | 20 | 72% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 134 | [x] | Super Monkey Ball Banana Mania (STEAM) | 13 | 2026-12-07 | 20 | 74% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 135 | [x] | Sol Cesto (STEAM) | 12 | 2026-12-08 | 27 | 58% |  |
| 136 | [x] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 2027-01-02 | 21 | 90% |  |
| 137 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 138 | [x] | Dark Sector (STEAM) | 12 | 2026-12-04 | 20 | 90% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 139 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-29 | 20 | 62% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 140 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 141 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 20 | 75% |  |
| 142 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 143 | [x] | Goat Simulator (STEAM) | 11 | 2026-12-09 | 30 | 61% |  |
| 144 | [x] | Asphalt Legends  (STEAM) | 11 | 2026-12-22 | 27 | 54% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 145 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 24 | 82% |  |
| 146 | [x] | Antichamber (STEAM) | 11 | 2026-12-26 | 24 | 67% |  |
| 147 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 21 | 91% |  |
| 148 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 149 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 150 | [x] | LEGO® MARVEL's Avengers (STEAM) | 10 | 2026-12-14 | 30 | 77% |  |
| 151 | [x] | Jurassic World Evolution 2 (STEAM) | 10 | 2027-01-02 | 20 | 79% | [#448](https://github.com/GameNative/gamenative-compat/issues/448) |
| 152 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 153 | [x] | Barotrauma (STEAM) | 9 | 2026-12-29 | 25 | 54% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 154 | [x] | Brothers - A Tale of Two Sons (EPIC) | 9 | 2026-12-16 | 22 | 94% |  |
| 155 | [x] | CrossCode (GOG) | 9 | 2026-12-16 | 21 | 82% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 156 | [x] | Faster Than Light (EPIC) | 9 | 2026-12-17 | 20 | 91% |  |
| 157 | [x] | Outbound (STEAM) | 9 | 2026-12-21 | 20 | n/a |  |
| 158 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 27 | 95% |  |
| 159 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 160 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 24 | 100% |  |
| 161 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 162 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 5 | 2026-12-04 | 23 | 73% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 163 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 46 | 80% | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
| 164 | [x] | Yakuza 3 Remastered (STEAM) | 1 | 2026-12-29 | 21 | 93% |  |
