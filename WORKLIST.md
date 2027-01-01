# GameNative compatibility worklist

Generated: `2027-01-01T04:15:11.827Z` · Ratings since: `2026-10-03T04:15:11.827Z` · Telemetry window: `21` days on `Adreno + Turnip`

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
| Does not work | 92 |
| Probably does not work | 93 |
| Fix shipped, waiting for ratings | 4 |
| First launch fails | 214 |
| Mixed | 382 |
| Works | 1049 |
| Total | 1834 |

## Does not work (92)

Open issues track these. Pick one and fix it. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/430).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Grand Theft Auto IV: The Complete Edition (STEAM) | 530 | 662 | 80% (since fix) | Does not open (90%) | 51% | today | 49% | [#524](https://github.com/GameNative/gamenative-compat/issues/524) |
| 2 | [ ] | RimWorld (STEAM) | 83 | 89 | 93% (14d) | Does not open (81%) | 26% | today | 21% | [#576](https://github.com/GameNative/gamenative-compat/issues/576) |
| 3 | [ ] | Silver Palace (EPIC) | 54 | 56 | 96% (14d) | Does not open (89%) | 24% | today | 21% | [#581](https://github.com/GameNative/gamenative-compat/issues/581) |
| 4 | [ ] | Path of Exile 2 (STEAM) | 52 | 66 | 79% (14d) | Does not open (79%) | 57% | today | 57% | [#199](https://github.com/GameNative/gamenative-compat/issues/199) |
| 5 | [ ] | ELDEN RING (STEAM) | 105 | 114 | 92% (since fix) | Does not open (90%) | 54% | today | 54% | [#575](https://github.com/GameNative/gamenative-compat/issues/575) |
| 6 | [ ] | Another Crab's Treasure (EPIC) | 45 | 55 | 82% (14d) | Does not open (79%) | 34% | today | 29% | [#616](https://github.com/GameNative/gamenative-compat/issues/616) |
| 7 | [ ] | Bloons TD 6 (EPIC) | 25 | 30 | 83% (14d) | Does not open (90%) | 34% | today | 31% | [#525](https://github.com/GameNative/gamenative-compat/issues/525) |
| 8 | [x] 2026-10-18 | Project Zomboid (STEAM) | 125 | 150 | 83% (since fix) | Does not open (74%) | 30% | today | 30% | [#1](https://github.com/GameNative/gamenative-compat/issues/1) |
| 9 | [ ] | Phasmophobia (STEAM) | 22 | 27 | 81% (14d) | Does not open (79%) | 30% | 1d ago | 28% | [#573](https://github.com/GameNative/gamenative-compat/issues/573) |
| 10 | [ ] | Dead by Daylight (STEAM) | 43 | 60 | 72% (since fix) | Does not open (85%) | 50% | today | 44% | [#92](https://github.com/GameNative/gamenative-compat/issues/92) |
| 11 | [ ] | The Witcher: Enhanced Edition (GOG) | 20 | 20 | 100% (last 20) | Does not open (76%) | 16% | 8d ago | 16% | [#23](https://github.com/GameNative/gamenative-compat/issues/23) |
| 12 | [ ] | Sifu (EPIC) | 19 | 23 | 83% (14d) | Does not open (83%) | 48% | 2d ago | 49% | [#535](https://github.com/GameNative/gamenative-compat/issues/535) |
| 13 | [ ] | Hogwarts Legacy (EPIC) | 18 | 20 | 90% (14d) | Does not open (85%) | 18% | today | 17% | [#537](https://github.com/GameNative/gamenative-compat/issues/537) |
| 14 | [ ] | Apollo Justice: Ace Attorney Trilogy (STEAM) | 16 | 20 | 80% (14d) | Does not open (86%) | 46% | 1d ago | 46% | [#457](https://github.com/GameNative/gamenative-compat/issues/457) |
| 15 | [ ] | Monument Valley 3 (EPIC) | 16 | 23 | 70% (14d) | Does not open (92%) | 28% | today | 26% |  |
| 16 | [ ] | The Elder Scrolls IV: Oblivion - Game of the Year Edition Deluxe (GOG) | 15 | 21 | 71% (14d) | Does not open (84%) | 38% | today | 38% | [#493](https://github.com/GameNative/gamenative-compat/issues/493) |
| 17 | [ ] | ARMORED CORE™ VI FIRES OF RUBICON™ (STEAM) | 33 | 45 | 73% (since fix) | Controller issues (51%) | 58% | today | 58% | [#578](https://github.com/GameNative/gamenative-compat/issues/578) |
| 18 | [ ] | BioShock (STEAM) | 17 | 20 | 85% (last 20) | Does not open (57%) | 40% | 13d ago | 39% | [#583](https://github.com/GameNative/gamenative-compat/issues/583) |
| 19 | [ ] | [REDACTED] (EPIC) | 20 | 20 | 100% (last 20) | Does not open (67%) | 29% | 1d ago | 29% | [#584](https://github.com/GameNative/gamenative-compat/issues/584) |
| 20 | [ ] | Red Dead Redemption 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (95%) | 37% | 1d ago | 31% | [#606](https://github.com/GameNative/gamenative-compat/issues/606) |
| 21 | [ ] | Injustice™ 2 (STEAM) | 14 | 20 | 70% (14d) | Does not open (91%) | 51% | today | 51% | [#617](https://github.com/GameNative/gamenative-compat/issues/617) |
| 22 | [ ] | VRChat (STEAM) | 30 | 37 | 81% (since fix) | Does not open (84%) | 28% | today | 26% | [#562](https://github.com/GameNative/gamenative-compat/issues/562) |
| 23 | [ ] | eFootball™ (STEAM) | 16 | 20 | 80% (last 20) | Does not open (69%) | 52% | today | 54% | [#603](https://github.com/GameNative/gamenative-compat/issues/603) |
| 24 | [ ] | Cat Quest (EPIC) | 14 | 20 | 70% (last 20) | Does not open (61%) | 29% | 1d ago | 27% | [#618](https://github.com/GameNative/gamenative-compat/issues/618) |
| 25 | [ ] | Cassette Beasts (EPIC) | 14 | 20 | 70% (last 20) | Does not open (79%) | 43% | today | 41% |  |
| 26 | [ ] | Path of Exile (STEAM) | 16 | 20 | 80% (last 20) | Does not open (83%) | 21% | 1d ago | 19% | [#59](https://github.com/GameNative/gamenative-compat/issues/59) |
| 27 | [ ] | Super Animal Royale (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 31% | today | 32% | [#237](https://github.com/GameNative/gamenative-compat/issues/237) |
| 28 | [ ] | Order of the Sinking Star (STEAM) | 15 | 20 | 75% (last 20) | Does not open (74%) | 54% | today | 52% | [#508](https://github.com/GameNative/gamenative-compat/issues/508) |
| 29 | [ ] | Castlevania Anniversary Collection (EPIC) | 17 | 20 | 85% (last 20) | Does not open (78%) | 31% | 6d ago | 30% | [#556](https://github.com/GameNative/gamenative-compat/issues/556) |
| 30 | [ ] | Poker Night 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 21% | 2d ago | 23% | [#604](https://github.com/GameNative/gamenative-compat/issues/604) |
| 31 | [ ] | Mega Man Battle Network Legacy Collection Vol. 1 (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 50% | today | 47% | [#496](https://github.com/GameNative/gamenative-compat/issues/496) |
| 32 | [ ] | Forza Horizon 4 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (81%) | 45% | today | 45% | [#514](https://github.com/GameNative/gamenative-compat/issues/514) |
| 33 | [ ] | Dirt Town (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 13% | today | 13% | [#613](https://github.com/GameNative/gamenative-compat/issues/613) |
| 34 | [ ] | Dead Space 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (63%) | 32% | 7d ago | 33% | [#34](https://github.com/GameNative/gamenative-compat/issues/34) |
| 35 | [ ] | Backpack Hero (EPIC) | 15 | 20 | 75% (last 20) | Does not open (89%) | 25% | 3d ago | 26% | [#601](https://github.com/GameNative/gamenative-compat/issues/601) |
| 36 | [ ] | skate. (STEAM) | 20 | 20 | 100% (last 20) | Does not open (93%) | 5% | 1d ago | 5% | [#7](https://github.com/GameNative/gamenative-compat/issues/7) |
| 37 | [ ] | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version (STEAM) | 14 | 20 | 70% (last 20) | Does not open (75%) | 50% | today | 52% | [#602](https://github.com/GameNative/gamenative-compat/issues/602) |
| 38 | [ ] | Breath of Fire IV (STEAM) | 19 | 20 | 95% (last 20) | Does not open (79%) | 17% | 3d ago | 17% | [#203](https://github.com/GameNative/gamenative-compat/issues/203) |
| 39 | [ ] | Kenshi (STEAM) | 20 | 20 | 100% (last 20) | Does not open (91%) | 22% | 3d ago | 18% | [#452](https://github.com/GameNative/gamenative-compat/issues/452) |
| 40 | [ ] | Saints Row 2 (GOG) | 16 | 20 | 80% (last 20) | Does not open (88%) | 42% | 3d ago | 45% | [#58](https://github.com/GameNative/gamenative-compat/issues/58) |
| 41 | [ ] | Dust: An Elysian Tail (STEAM) | 15 | 20 | 75% (last 20) | Does not open (85%) | 19% | today | 20% | [#28](https://github.com/GameNative/gamenative-compat/issues/28) |
| 42 | [ ] | Lossless Scaling (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 0% | 2d ago | 0% | [#614](https://github.com/GameNative/gamenative-compat/issues/614) |
| 43 | [ ] | Scott Pilgrim vs The World (STEAM) | 14 | 18 | 78% (since fix) | Does not open (71%) | 38% | 2d ago | 30% | [#109](https://github.com/GameNative/gamenative-compat/issues/109) |
| 44 | [ ] | CARRION (GOG) | 20 | 20 | 100% (last 20) | Does not open (84%) | 0% | today | 0% | [#213](https://github.com/GameNative/gamenative-compat/issues/213) |
| 45 | [ ] | ScourgeBringer (STEAM) | 19 | 20 | 95% (last 20) | Does not open (91%) | 12% | today | 13% | [#141](https://github.com/GameNative/gamenative-compat/issues/141) |
| 46 | [ ] | DNF Duel (EPIC) | 18 | 20 | 90% (last 20) | Does not open (74%) | 33% | today | 32% | [#540](https://github.com/GameNative/gamenative-compat/issues/540) |
| 47 | [ ] | Metro: Last Light Redux (STEAM) | 15 | 20 | 75% (last 20) | Does not open (94%) | 52% | today | 54% | [#473](https://github.com/GameNative/gamenative-compat/issues/473) |
| 48 | [ ] | Rayman Legends (STEAM) | 10 | 12 | 83% (since fix) | Does not open (93%) | 18% | 2d ago | 16% | [#201](https://github.com/GameNative/gamenative-compat/issues/201) |
| 49 | [ ] | Warhammer 40,000: Space Marine - Anniversary Edition (STEAM) | 19 | 20 | 95% (last 20) | Does not open (85%) | 14% | 25d ago | 10% | [#37](https://github.com/GameNative/gamenative-compat/issues/37) |
| 50 | [ ] | Driver: Parallel Lines (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | 40% | today | n/a | [#522](https://github.com/GameNative/gamenative-compat/issues/522) |
| 51 | [ ] | Bad Cheese (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 50% | 2d ago | 56% | [#560](https://github.com/GameNative/gamenative-compat/issues/560) |
| 52 | [ ] | Metro 2033 Redux (EPIC) | 17 | 20 | 85% (last 20) | Does not open (70%) | 15% | 6d ago | 15% | [#561](https://github.com/GameNative/gamenative-compat/issues/561) |
| 53 | [ ] | Counter-Strike:Global Offensive (STEAM) | 15 | 20 | 75% (last 20) | Does not open (79%) | 42% | 2d ago | 44% | [#610](https://github.com/GameNative/gamenative-compat/issues/610) |
| 54 | [ ] | Blood West (EPIC) | 18 | 20 | 90% (last 20) | Does not open (73%) | 32% | today | 32% | [#590](https://github.com/GameNative/gamenative-compat/issues/590) |
| 55 | [ ] | Super Meat Boy Forever (EPIC) | 16 | 20 | 80% (last 20) | Does not open (94%) | 34% | 6d ago | 28% | [#589](https://github.com/GameNative/gamenative-compat/issues/589) |
| 56 | [ ] | Astral Ascent (EPIC) | 16 | 20 | 80% (last 20) | Does not open (87%) | 21% | 4d ago | 17% | [#607](https://github.com/GameNative/gamenative-compat/issues/607) |
| 57 | [ ] | Tony Hawk's™ Pro Skater™ 1 + 2 (EPIC) | 20 | 20 | 100% (last 20) | Does not open (75%) | 12% | today | 12% | [#319](https://github.com/GameNative/gamenative-compat/issues/319) |
| 58 | [ ] | Dead Island 2 (EPIC) | 14 | 20 | 70% (last 20) | Does not open (95%) | 42% | today | 36% | [#552](https://github.com/GameNative/gamenative-compat/issues/552) |
| 59 | [ ] | CPM 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 14% | 22d ago | 15% | [#243](https://github.com/GameNative/gamenative-compat/issues/243) |
| 60 | [ ] | Need for Speed™ Heat  (STEAM) | 10 | 11 | 91% (since fix) | Does not open (75%) | 16% | 1d ago | 16% | [#49](https://github.com/GameNative/gamenative-compat/issues/49) |
| 61 | [ ] | STAR WARS: Galactic Racer™ (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | 31% | 8d ago | 31% | [#288](https://github.com/GameNative/gamenative-compat/issues/288) |
| 62 | [ ] | AK-xolotl: Together (EPIC) | 19 | 20 | 95% (last 20) | Does not open (74%) | 17% | today | 18% | [#611](https://github.com/GameNative/gamenative-compat/issues/611) |
| 63 | [ ] | Deadly Premonition: The Director's Cut (STEAM) | 19 | 20 | 95% (last 20) | Does not open (71%) | 0% | 9d ago | 0% | [#520](https://github.com/GameNative/gamenative-compat/issues/520) |
| 64 | [ ] | Wizard101 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (64%) | 50% | 2d ago | 50% | [#612](https://github.com/GameNative/gamenative-compat/issues/612) |
| 65 | [ ] | Red Dead Redemption (STEAM) | 19 | 20 | 95% (last 20) | Does not open (94%) | 22% | 2d ago | 22% | [#516](https://github.com/GameNative/gamenative-compat/issues/516) |
| 66 | [ ] | Call of Duty® (STEAM) | 17 | 20 | 85% (last 20) | Does not open (67%) | 0% | 5d ago | 0% | [#124](https://github.com/GameNative/gamenative-compat/issues/124) |
| 67 | [ ] | Enshrouded (STEAM) | 16 | 20 | 80% (last 20) | Does not open (81%) | 13% | 48d ago | 14% | [#129](https://github.com/GameNative/gamenative-compat/issues/129) |
| 68 | [ ] | Gorilla Tag (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 11% | 11d ago | 8% | [#442](https://github.com/GameNative/gamenative-compat/issues/442) |
| 69 | [ ] | Grand Theft Auto III - The Definitive Edition (STEAM) | 12 | 12 | 100% (since fix) | Does not open (100%) | 22% | today | 24% | [#219](https://github.com/GameNative/gamenative-compat/issues/219) |
| 70 | [ ] | Saints Row: The Third (STEAM) | 19 | 20 | 95% (last 20) | Does not open (86%) | 43% | today | 46% | [#27](https://github.com/GameNative/gamenative-compat/issues/27) |
| 71 | [ ] | Jurassic World Evolution 2 (EPIC) | 18 | 20 | 90% (last 20) | Does not open (75%) | 18% | 7d ago | 18% | [#598](https://github.com/GameNative/gamenative-compat/issues/598) |
| 72 | [ ] | Metro Last Light Redux (EPIC) | 15 | 20 | 75% (last 20) | Does not open (82%) | 29% | 5d ago | 29% | [#595](https://github.com/GameNative/gamenative-compat/issues/595) |
| 73 | [ ] | VALORANT (EPIC) | 15 | 20 | 75% (last 20) | Does not open (95%) | 48% | 11d ago | 45% | [#527](https://github.com/GameNative/gamenative-compat/issues/527) |
| 74 | [ ] | Sid Meier's Civilization VI (EPIC) | 15 | 20 | 75% (last 20) | Does not open (81%) | 17% | 6d ago | 17% | [#599](https://github.com/GameNative/gamenative-compat/issues/599) |
| 75 | [ ] | Mirror's Edge™ Catalyst (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 27% | 4d ago | 30% | [#454](https://github.com/GameNative/gamenative-compat/issues/454) |
| 76 | [ ] | HELLDIVERS™ 2 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (100%) | 15% | 2d ago | 8% | [#17](https://github.com/GameNative/gamenative-compat/issues/17) |
| 77 | [ ] | Burnout™ Paradise Remastered (STEAM) | 18 | 20 | 90% (last 20) | Does not open (94%) | 28% | today | 19% | [#35](https://github.com/GameNative/gamenative-compat/issues/35) |
| 78 | [ ] | Beat Saber (STEAM) | 18 | 20 | 90% (last 20) | Does not open (56%) | 50% | 10d ago | 43% | [#136](https://github.com/GameNative/gamenative-compat/issues/136) |
| 79 | [ ] | Mafia: Definitive Edition (GOG) | 17 | 20 | 85% (last 20) | Does not open (94%) | 33% | 16d ago | 36% | [#125](https://github.com/GameNative/gamenative-compat/issues/125) |
| 80 | [ ] | Prince of Persia The Lost Crown (STEAM) | 12 | 13 | 92% (since fix) | Does not open (95%) | 12% | 1d ago | 8% | [#114](https://github.com/GameNative/gamenative-compat/issues/114) |
| 81 | [ ] | Axiom Verge 2 (STEAM) | 18 | 20 | 90% (last 20) | No graphics (58%) | 8% | 19d ago | 9% | [#134](https://github.com/GameNative/gamenative-compat/issues/134) |
| 82 | [ ] | Eastern Exorcist (EPIC) | 14 | 20 | 70% (last 20) | Does not open (55%) | 50% | 2d ago | 50% | [#615](https://github.com/GameNative/gamenative-compat/issues/615) |
| 83 | [ ] | Deus Ex: Game of the Year Edition (STEAM) | 17 | 20 | 85% (last 20) | Does not open (87%) | 16% | 2d ago | 10% | [#76](https://github.com/GameNative/gamenative-compat/issues/76) |
| 84 | [ ] | Heroes of Might and Magic® 3: Complete (GOG) | 16 | 20 | 80% (last 20) | Does not open (77%) | 8% | 7d ago | 8% | [#51](https://github.com/GameNative/gamenative-compat/issues/51) |
| 85 | [ ] | Changed (STEAM) | 15 | 20 | 75% (last 20) | Does not open (71%) | 59% | 3d ago | 65% | [#529](https://github.com/GameNative/gamenative-compat/issues/529) |
| 86 | [ ] | Dying Light (EPIC) | 14 | 20 | 70% (last 20) | Does not open (100%) | 51% | today | 53% |  |
| 87 | [ ] | Blood Omen: Legacy of Kain (GOG) | 15 | 20 | 75% (last 20) | No graphics (70%) | 50% | 17d ago | n/a | [#539](https://github.com/GameNative/gamenative-compat/issues/539) |
| 88 | [ ] | Hitman: Absolution (STEAM) | 15 | 20 | 75% (last 20) | Does not open (93%) | 52% | today | 50% | [#105](https://github.com/GameNative/gamenative-compat/issues/105) |
| 89 | [ ] | GOALS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (86%) | 38% | 17d ago | 33% | [#118](https://github.com/GameNative/gamenative-compat/issues/118) |
| 90 | [ ] | Spore (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 41% | today | 45% | [#75](https://github.com/GameNative/gamenative-compat/issues/75) |
| 91 | [ ] | Command & Conquer: Red Alert™ 2 and Yuri’s Revenge™ (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 19% | 2d ago | 19% | [#93](https://github.com/GameNative/gamenative-compat/issues/93) |
| 92 | [ ] | XCOM: Enemy Unknown (STEAM) | 14 | 20 | 70% (last 20) | Does not open (82%) | 38% | today | 36% | [#62](https://github.com/GameNative/gamenative-compat/issues/62) |

## Probably does not work (93)

Fewer one-star ratings than the list above, or a thin sample. Needs confirmation on a device before it gets an issue. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/431).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Dungeon Clawler (EPIC) | 36 | 64 | 56% (14d) | Does not open (89%) | 57% | today | 54% | [#596](https://github.com/GameNative/gamenative-compat/issues/596) |
| 2 | [ ] | Car Park Capital (STEAM) | 19 | 20 | 95% (last 20) | No graphics (64%) | n/a | 4d ago | n/a |  |
| 3 | [ ] | Hogwarts Legacy (STEAM) | 39 | 74 | 53% (since fix) | Does not open (78%) | 58% | today | 60% | [#500](https://github.com/GameNative/gamenative-compat/issues/500) |
| 4 | [ ] | Horizon Chase Turbo (EPIC) | 15 | 24 | 63% (14d) | Does not open (85%) | 41% | today | 37% | [#546](https://github.com/GameNative/gamenative-compat/issues/546) |
| 5 | [ ] | Crash Bandicoot™ N. Sane Trilogy (STEAM) | 15 | 26 | 58% (14d) | Does not open (80%) | 53% | today | 52% |  |
| 6 | [ ] | The Sims™ 4 (STEAM) | 53 | 86 | 62% (since fix) | Does not open (88%) | 57% | today | 58% | [#503](https://github.com/GameNative/gamenative-compat/issues/503) |
| 7 | [ ] | Terra Memoria (STEAM) | 19 | 20 | 95% (last 20) | Does not open (100%) | n/a | 8d ago | n/a |  |
| 8 | [ ] | Saints Row 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (98%) | 33% | today | 32% | [#419](https://github.com/GameNative/gamenative-compat/issues/419) |
| 9 | [ ] | Bloodstained: Ritual of the Night (EPIC) | 13 | 20 | 65% (last 20) | Does not open (74%) | 42% | today | 42% | [#564](https://github.com/GameNative/gamenative-compat/issues/564) |
| 10 | [ ] | Cyberpunk 2077 (GOG) | 13 | 20 | 65% (last 20) | Does not open (64%) | 49% | today | 49% | [#505](https://github.com/GameNative/gamenative-compat/issues/505) |
| 11 | [ ] | DREDGE (EPIC) | 11 | 20 | 55% (last 20) | Does not open (80%) | 53% | today | 55% | [#489](https://github.com/GameNative/gamenative-compat/issues/489) |
| 12 | [ ] | BeamNG.drive (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 50% | today | 49% | [#486](https://github.com/GameNative/gamenative-compat/issues/486) |
| 13 | [ ] | Terraforming Titans (STEAM) | 20 | 20 | 100% (last 20) | Graphics glitches (90%) | n/a | 33d ago | n/a |  |
| 14 | [ ] | Control (EPIC) | 10 | 20 | 50% (last 20) | Does not open (55%) | 53% | today | 52% |  |
| 15 | [ ] | DEATH STRANDING DIRECTOR'S CUT (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 28% | 2d ago | 28% | [#139](https://github.com/GameNative/gamenative-compat/issues/139) |
| 16 | [ ] | Plants vs. Zombies: Game of the Year (STEAM) | 27 | 45 | 60% (since fix) | Does not open (72%) | 46% | today | 48% | [#15](https://github.com/GameNative/gamenative-compat/issues/15) |
| 17 | [ ] | Bread and Fred (EPIC) | 10 | 20 | 50% (last 20) | Does not open (63%) | 41% | today | 39% | [#597](https://github.com/GameNative/gamenative-compat/issues/597) |
| 18 | [ ] | DOOM 64 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (72%) | 29% | today | 25% |  |
| 19 | [ ] | The Evil Within (EPIC) | 20 | 20 | 100% (last 20) | Does not open (73%) | n/a | 2d ago | n/a | [#568](https://github.com/GameNative/gamenative-compat/issues/568) |
| 20 | [ ] | L.A. Noire (STEAM) | 18 | 27 | 67% (since fix) | Does not open (88%) | 56% | 5d ago | 59% | [#446](https://github.com/GameNative/gamenative-compat/issues/446) |
| 21 | [ ] | Fallout 3 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (55%) | 59% | today | 58% |  |
| 22 | [ ] | theHunter Classic (STEAM) | 20 | 20 | 100% (last 20) | No graphics (85%) | n/a | 9d ago | n/a | [#480](https://github.com/GameNative/gamenative-compat/issues/480) |
| 23 | [ ] | LEGO® Worlds (STEAM) | 13 | 20 | 65% (last 20) | Does not open (86%) | 58% | 3d ago | 53% |  |
| 24 | [ ] | Need for Speed™ Hot Pursuit Remastered (STEAM) | 18 | 28 | 64% (since fix) | Does not open (100%) | 52% | 17d ago | 53% | [#193](https://github.com/GameNative/gamenative-compat/issues/193) |
| 25 | [ ] | Vampire Survivors (EPIC) | 13 | 20 | 65% (last 20) | Does not open (88%) | 56% | 1d ago | 56% | [#434](https://github.com/GameNative/gamenative-compat/issues/434) |
| 26 | [ ] | Max Payne 3 (STEAM) | 17 | 26 | 65% (since fix) | Does not open (81%) | 48% | today | 44% | [#98](https://github.com/GameNative/gamenative-compat/issues/98) |
| 27 | [ ] | BioShock Remastered (EPIC) | 14 | 20 | 70% (last 20) | Does not open (77%) | n/a | 23d ago | n/a | [#547](https://github.com/GameNative/gamenative-compat/issues/547) |
| 28 | [ ] | DAEMON X MACHINA (EPIC) | 12 | 20 | 60% (last 20) | Does not open (94%) | 55% | 2d ago | 58% |  |
| 29 | [ ] | KINGDOM HEARTS HD 1.5+2.5 ReMIX (EPIC) | 11 | 20 | 55% (last 20) | Does not open (98%) | 53% | 1d ago | 53% | [#531](https://github.com/GameNative/gamenative-compat/issues/531) |
| 30 | [ ] | To The Moon (GOG) | 18 | 20 | 90% (last 20) | Does not open (86%) | n/a | 59d ago | n/a | [#474](https://github.com/GameNative/gamenative-compat/issues/474) |
| 31 | [ ] | Call of Duty: Black Ops II (STEAM) | 12 | 20 | 60% (last 20) | Does not open (90%) | 54% | 1d ago | 53% | [#24](https://github.com/GameNative/gamenative-compat/issues/24) |
| 32 | [ ] | Super Meat Boy (EPIC) | 11 | 20 | 55% (last 20) | Does not open (86%) | 39% | 1d ago | 37% |  |
| 33 | [ ] | Diablo® IV (STEAM) | 19 | 28 | 68% (since fix) | Does not open (94%) | 52% | 1d ago | 50% | [#65](https://github.com/GameNative/gamenative-compat/issues/65) |
| 34 | [ ] | Owlboy (GOG) | 15 | 20 | 75% (last 20) | Does not open (60%) | n/a | 11d ago | n/a |  |
| 35 | [ ] | Cat Quest II (EPIC) | 13 | 20 | 65% (last 20) | Does not open (40%) | 56% | 2d ago | 55% |  |
| 36 | [ ] | Knightica (EPIC) | 13 | 20 | 65% (last 20) | Does not open (100%) | n/a | 13d ago | n/a |  |
| 37 | [ ] | River City Girls (EPIC) | 12 | 20 | 60% (last 20) | Does not open (59%) | 54% | today | 51% | [#550](https://github.com/GameNative/gamenative-compat/issues/550) |
| 38 | [ ] | Mega Man Star Force Legacy Collection (STEAM) | 11 | 20 | 55% (last 20) | Does not open (56%) | 54% | 2d ago | 54% |  |
| 39 | [ ] | Asterigos: Curse of the Stars (STEAM) | 12 | 20 | 60% (last 20) | Graphics glitches (73%) | n/a | today | n/a |  |
| 40 | [ ] | Fallout (STEAM) | 13 | 20 | 65% (last 20) | Does not open (60%) | 36% | today | 38% | [#585](https://github.com/GameNative/gamenative-compat/issues/585) |
| 41 | [ ] | RoboCop: Rogue City (STEAM) | 20 | 20 | 100% (last 20) | Directx error (52%) | n/a | 41d ago | n/a | [#100](https://github.com/GameNative/gamenative-compat/issues/100) |
| 42 | [ ] | Tales of Berseria (STEAM) | 20 | 20 | 100% (last 20) | Does not open (78%) | n/a | 18d ago | n/a | [#123](https://github.com/GameNative/gamenative-compat/issues/123) |
| 43 | [ ] | MudRunner (EPIC) | 12 | 20 | 60% (last 20) | Does not open (81%) | 26% | 2d ago | 21% | [#608](https://github.com/GameNative/gamenative-compat/issues/608) |
| 44 | [ ] | STAR WARS™ Battlefront™ II (STEAM) | 11 | 16 | 69% (since fix) | Does not open (83%) | 56% | 1d ago | 55% | [#605](https://github.com/GameNative/gamenative-compat/issues/605) |
| 45 | [ ] | The Witcher 3: Wild Hunt — Remastered (GOG) | 10 | 20 | 50% (last 20) | Does not open (54%) | 54% | 4d ago | 56% | [#412](https://github.com/GameNative/gamenative-compat/issues/412) |
| 46 | [ ] | Flotsam (EPIC) | 10 | 20 | 50% (last 20) | Does not open (83%) | 53% | 7d ago | 53% |  |
| 47 | [ ] | Dragon Age™ Inquisition (STEAM) | 10 | 10 | 100% (since fix) | Does not open (94%) | n/a | 13d ago | n/a | [#296](https://github.com/GameNative/gamenative-compat/issues/296) |
| 48 | [ ] | AION 2 (STEAM) | 20 | 20 | 100% (last 20) | Does not open (68%) | n/a | 48d ago | n/a | [#282](https://github.com/GameNative/gamenative-compat/issues/282) |
| 49 | [ ] | Marie's Adventure (STEAM) | 19 | 20 | 95% (last 20) | Does not open (96%) | n/a | 14d ago | n/a | [#287](https://github.com/GameNative/gamenative-compat/issues/287) |
| 50 | [ ] | Delver (STEAM) | 11 | 20 | 55% (last 20) | Does not open (86%) | n/a | 5d ago | n/a |  |
| 51 | [ ] | Sid Meier's Civilization III: Complete (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 56% | 2d ago | 57% |  |
| 52 | [ ] | MOUSE: P.I. For Hire (GOG) | 17 | 20 | 85% (last 20) | Does not open (75%) | n/a | 5d ago | n/a |  |
| 53 | [ ] | Sorry We're Closed (EPIC) | 13 | 20 | 65% (last 20) | Does not open (83%) | 28% | 2d ago | 20% |  |
| 54 | [ ] | Salt and Sanctuary (EPIC) | 11 | 20 | 55% (last 20) | Does not open (90%) | 32% | 1d ago | 22% |  |
| 55 | [ ] | Mafia II (Classic) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 41% | today | 43% | [#29](https://github.com/GameNative/gamenative-compat/issues/29) |
| 56 | [ ] | SaGa Frontier 2 Remastered (STEAM) | 18 | 20 | 90% (last 20) | Controller issues (100%) | n/a | 35d ago | n/a | [#482](https://github.com/GameNative/gamenative-compat/issues/482) |
| 57 | [ ] | Rune Factory 5 (STEAM) | 18 | 20 | 90% (last 20) | Does not open (71%) | n/a | 2d ago | n/a | [#358](https://github.com/GameNative/gamenative-compat/issues/358) |
| 58 | [ ] | The Isle (STEAM) | 6 | 11 | 55% (since fix) | Does not open (70%) | 46% | 4d ago | 36% |  |
| 59 | [ ] | Singularity™ (GOG) | 17 | 20 | 85% (last 20) | Does not open (93%) | n/a | 15d ago | n/a | [#247](https://github.com/GameNative/gamenative-compat/issues/247) |
| 60 | [ ] | Door Kickers 2 (STEAM) | 16 | 20 | 80% (last 20) | No graphics (84%) | n/a | 6d ago | n/a | [#57](https://github.com/GameNative/gamenative-compat/issues/57) |
| 61 | [ ] | Sol Cesto (EPIC) | 15 | 20 | 75% (last 20) | Does not open (55%) | n/a | 2d ago | n/a | [#18](https://github.com/GameNative/gamenative-compat/issues/18) |
| 62 | [ ] | River City Girls 2 (EPIC) | 12 | 20 | 60% (last 20) | No graphics (64%) | 58% | 1d ago | 59% |  |
| 63 | [ ] | Dishonored 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (94%) | 59% | 4d ago | 57% | [#353](https://github.com/GameNative/gamenative-compat/issues/353) |
| 64 | [ ] | DOOM (2016) (GOG) | 17 | 20 | 85% (last 20) | Does not open (91%) | n/a | 1d ago | n/a | [#80](https://github.com/GameNative/gamenative-compat/issues/80) |
| 65 | [ ] | The Wolf Among Us (STEAM) | 16 | 20 | 80% (last 20) | Does not open (76%) | n/a | 13d ago | n/a | [#60](https://github.com/GameNative/gamenative-compat/issues/60) |
| 66 | [ ] | Kathy Rain: Director’s Cut (GOG) | 13 | 20 | 65% (last 20) | No graphics (100%) | n/a | 12d ago | n/a |  |
| 67 | [ ] | Counter-Strike: Condition Zero (STEAM) | 11 | 20 | 55% (last 20) | Does not open (58%) | 47% | 4d ago | 50% | [#223](https://github.com/GameNative/gamenative-compat/issues/223) |
| 68 | [ ] | CODE VEIN (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | 29% | 3d ago | 32% | [#181](https://github.com/GameNative/gamenative-compat/issues/181) |
| 69 | [ ] | Fallout (GOG) | 13 | 20 | 65% (last 20) | Does not open (86%) | 30% | 11d ago | 30% | [#133](https://github.com/GameNative/gamenative-compat/issues/133) |
| 70 | [ ] | Jade Empire: Special Edition (GOG) | 13 | 20 | 65% (last 20) | Graphics glitches (50%) | 45% | 18d ago | n/a | [#276](https://github.com/GameNative/gamenative-compat/issues/276) |
| 71 | [ ] | Mass Effect (2007) (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | n/a | 8d ago | n/a | [#165](https://github.com/GameNative/gamenative-compat/issues/165) |
| 72 | [ ] | Five Nights at Freddy's 3 (STEAM) | 13 | 20 | 65% (last 20) | No graphics (60%) | n/a | 2d ago | n/a |  |
| 73 | [ ] | Insaniquarium! Deluxe (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 22% | 7d ago | 24% | [#189](https://github.com/GameNative/gamenative-compat/issues/189) |
| 74 | [ ] | Overwatch® (STEAM) | 11 | 19 | 58% (since fix) | Does not open (64%) | 49% | 2d ago | 46% | [#74](https://github.com/GameNative/gamenative-compat/issues/74) |
| 75 | [ ] | Donut Dodo (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | n/a | today | n/a |  |
| 76 | [ ] | Deskrawl: Idle ARPG (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | n/a | 51d ago | n/a | [#506](https://github.com/GameNative/gamenative-compat/issues/506) |
| 77 | [ ] | Transformers: Fall of Cybertron (STEAM) | 13 | 20 | 65% (last 20) | Does not open (57%) | n/a | 25d ago | n/a | [#304](https://github.com/GameNative/gamenative-compat/issues/304) |
| 78 | [ ] | Maneater (STEAM) | 13 | 20 | 65% (last 20) | Does not open (78%) | 33% | 4d ago | 32% | [#534](https://github.com/GameNative/gamenative-compat/issues/534) |
| 79 | [ ] | Summer Pockets REFLECTION BLUE (STEAM) | 12 | 20 | 60% (last 20) | No graphics (60%) | n/a | 2d ago | n/a |  |
| 80 | [ ] | Game Dev Tycoon (STEAM) | 11 | 20 | 55% (last 20) | Does not open (45%) | n/a | 1d ago | n/a |  |
| 81 | [ ] | LONESTAR (EPIC) | 11 | 20 | 55% (last 20) | Does not open (83%) | n/a | 2d ago | n/a |  |
| 82 | [ ] | The Elder Scrolls III: Morrowind GOTY Edition (GOG) | 10 | 20 | 50% (last 20) | Does not open (55%) | 39% | 15d ago | 39% |  |
| 83 | [ ] | Alba - A Wildlife Adventure (EPIC) | 12 | 20 | 60% (last 20) | Does not open (70%) | 29% | 1d ago | 27% |  |
| 84 | [ ] | Katana ZERO (GOG) | 11 | 20 | 55% (last 20) | Does not open (83%) | n/a | today | n/a |  |
| 85 | [ ] | The Lord of The Rings: Return to Moria™ (EPIC) | 11 | 20 | 55% (last 20) | Does not open (60%) | n/a | today | n/a |  |
| 86 | [ ] | Clustertruck (STEAM) | 10 | 20 | 50% (last 20) | Does not open (89%) | 43% | 5d ago | 43% |  |
| 87 | [ ] | Capcom Arcade 2nd Stadium (STEAM) | 11 | 20 | 55% (last 20) | Does not open (88%) | 39% | 16d ago | 42% |  |
| 88 | [ ] | Tower and Sword of Succubus (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 2d ago | n/a |  |
| 89 | [ ] | AKIBA'S TRIP: Undead & Undressed (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | n/a | today | n/a |  |
| 90 | [ ] | Lost Planet: Extreme Condition (STEAM) | 10 | 20 | 50% (last 20) | No graphics (75%) | n/a | 6d ago | n/a | [#173](https://github.com/GameNative/gamenative-compat/issues/173) |
| 91 | [ ] | Blossom Tales: The Sleeping King (STEAM) | 10 | 20 | 50% (last 20) | Does not open (88%) | n/a | today | n/a | [#119](https://github.com/GameNative/gamenative-compat/issues/119) |
| 92 | [ ] | Turbo Overkill (STEAM) | 10 | 20 | 50% (last 20) | No graphics (89%) | n/a | 9d ago | n/a |  |
| 93 | [ ] | Songs of Conquest (EPIC) | 10 | 20 | 50% (last 20) | No graphics (50%) | n/a | 1d ago | n/a |  |

## Fix shipped, waiting for ratings (4)

A fix reached these games. They stay off the broken lists while ratings from players who have the fix come in, then the data decides again.

| # | Game | Fix shipped | Ratings since the fix | One-star since the fix | Newest rating | Issue |
|---:|---|---|---:|---:|---|---|
| 1 | Fall Guys (EPIC) | 2026-12-10 | 0 | 0 | 1d ago | [#32](https://github.com/GameNative/gamenative-compat/issues/32) |
| 2 | Assassin's Creed II (STEAM) | n/a | 9 | 8 | 3d ago | [#20](https://github.com/GameNative/gamenative-compat/issues/20) |
| 3 | MY HERO ULTRA RUMBLE (STEAM) | 2026-12-01 | 4 | 4 | 1d ago | [#91](https://github.com/GameNative/gamenative-compat/issues/91) |
| 4 | Sheepy: A Short Adventure (STEAM) | 2026-12-22 | 8 | 5 | 5d ago | [#87](https://github.com/GameNative/gamenative-compat/issues/87) |

## Works, but the first launch usually fails (214)

Most users get a frame on screen eventually. The first run is the problem: a redistributable, a launcher, a login or a config change. Tick games off in the [checklist](https://github.com/GameNative/gamenative-compat/issues/432).

| # | | Game | One-star ratings | Ratings | One-star | Top reason | Users rendered | Newest rating | Newest release rendered | Issue |
|---:|---|---|---:|---:|---:|---|---:|---|---:|---|
| 1 | [ ] | Sleeping Dogs: Definitive Edition (STEAM) | 81 | 113 | 72% (14d) | Does not open (59%) | 93% | today | 94% |  |
| 2 | [ ] | Spyro™ Reignited Trilogy (STEAM) | 68 | 104 | 65% (14d) | Does not open (70%) | 90% | today | 90% |  |
| 3 | [ ] | Halo: The Master Chief Collection (STEAM) | 128 | 218 | 59% (since fix) | Does not open (53%) | 72% | today | 70% |  |
| 4 | [ ] | Terraria (STEAM) | 57 | 86 | 66% (14d) | Does not open (54%) | 66% | today | 67% |  |
| 5 | [ ] | Grand Theft Auto V Legacy (STEAM) | 216 | 313 | 69% (since fix) | Does not open (86%) | 82% | today | 82% |  |
| 6 | [ ] | The Elder Scrolls V: Skyrim (STEAM) | 52 | 83 | 63% (14d) | Does not open (58%) | 86% | 1d ago | 85% |  |
| 7 | [ ] | Call of Duty: Black Ops III (STEAM) | 40 | 51 | 78% (14d) | Does not open (85%) | 62% | today | 62% |  |
| 8 | [ ] | Catherine Classic (STEAM) | 37 | 49 | 76% (14d) | No graphics (53%) | 91% | 1d ago | 91% |  |
| 9 | [ ] | Valheim (STEAM) | 139 | 232 | 60% (since fix) | Does not open (49%) | 85% | today | 85% |  |
| 10 | [ ] | The Forest (STEAM) | 28 | 34 | 82% (14d) | Does not open (65%) | 85% | today | 87% |  |
| 11 | [ ] | STAR WARS™ Knights of the Old Republic™ (STEAM) | 23 | 27 | 85% (14d) | Does not open (56%) | 94% | today | 94% |  |
| 12 | [ ] | Red Dead Redemption 2 (STEAM) | 91 | 152 | 60% (since fix) | Does not open (91%) | 79% | today | 80% |  |
| 13 | [ ] | Hatsune Miku: Project DIVA Mega Mix+ (STEAM) | 22 | 36 | 61% (14d) | Does not open (88%) | 84% | 1d ago | 85% |  |
| 14 | [ ] | Grand Theft Auto V Enhanced (STEAM) | 21 | 23 | 91% (14d) | Does not open (86%) | 79% | today | 79% |  |
| 15 | [ ] | Assetto Corsa (STEAM) | 21 | 25 | 84% (14d) | Does not open (51%) | 67% | 1d ago | 69% |  |
| 16 | [ ] | Baldur's Gate 3 (STEAM) | 20 | 39 | 51% (14d) | Does not open (74%) | 76% | today | 76% |  |
| 17 | [ ] | Sekiro™: Shadows Die Twice (STEAM) | 19 | 38 | 50% (14d) | Does not open (54%) | 93% | today | 94% |  |
| 18 | [ ] | Clair Obscur: Expedition 33 (STEAM) | 19 | 21 | 90% (14d) | Does not open (54%) | 76% | today | 76% |  |
| 19 | [ ] | ROB RUN (STEAM) | 19 | 29 | 66% (14d) | Does not open (75%) | 74% | today | 74% | [#533](https://github.com/GameNative/gamenative-compat/issues/533) |
| 20 | [ ] | Teardown (STEAM) | 19 | 31 | 61% (14d) | Does not open (48%) | 79% | today | 80% |  |
| 21 | [ ] | Deadlock (STEAM) | 18 | 22 | 82% (14d) | Does not open (47%) | 79% | today | 78% |  |
| 22 | [ ] | Fate/stay night REMASTERED (STEAM) | 18 | 36 | 50% (14d) | No graphics (59%) | 93% | today | 94% |  |
| 23 | [ ] | Being a DIK (STEAM) | 18 | 27 | 67% (14d) | Does not open (76%) | 77% | 1d ago | 79% |  |
| 24 | [ ] | Graveyard Keeper (EPIC) | 18 | 29 | 62% (14d) | Does not open (75%) | 61% | today | 58% |  |
| 25 | [ ] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (52%) | 93% | today | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 26 | [ ] | Counter-Strike 2 (STEAM) | 88 | 143 | 62% (since fix) | Does not open (68%) | 65% | 2d ago | 66% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 27 | [ ] | Factorio (STEAM) | 16 | 27 | 59% (14d) | Does not open (42%) | 87% | 3d ago | 87% |  |
| 28 | [ ] | Dub Night Live (STEAM) | 18 | 20 | 90% (last 20) | Does not open (67%) | 69% | today | 68% |  |
| 29 | [ ] | STAR WARS™: The Force Unleashed™ Ultimate Sith Edition (STEAM) | 15 | 22 | 68% (14d) | Does not open (34%) | 67% | 1d ago | 66% |  |
| 30 | [ ] | Dead as Disco (STEAM) | 14 | 20 | 70% (14d) | Does not open (81%) | 81% | today | 80% |  |
| 31 | [ ] | TBH: Task Bar Hero (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 78% | today | 76% | [#40](https://github.com/GameNative/gamenative-compat/issues/40) |
| 32 | [ ] | Fallout: New Vegas (EPIC) | 15 | 20 | 75% (last 20) | Does not open (72%) | 79% | today | 78% |  |
| 33 | [ ] | Alabaster Dawn (STEAM) | 13 | 20 | 65% (last 20) | No graphics (39%) | 70% | today | 71% |  |
| 34 | [ ] | Garry's Mod (STEAM) | 51 | 102 | 50% (since fix) | Does not open (76%) | 68% | today | 69% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 35 | [ ] | METAL GEAR SOLID: Peace Walker - Master Collection Version (STEAM) | 17 | 20 | 85% (last 20) | Does not open (76%) | 96% | 1d ago | 96% | [#485](https://github.com/GameNative/gamenative-compat/issues/485) |
| 36 | [ ] | Grand Theft Auto: Vice City (STEAM) | 17 | 20 | 85% (last 20) | Does not open (40%) | 62% | 1d ago | 61% |  |
| 37 | [ ] | Marvel’s Spider-Man Remastered (STEAM) | 13 | 20 | 65% (last 20) | Does not open (41%) | 71% | 2d ago | 72% |  |
| 38 | [ ] | The Elder Scrolls III: Morrowind (STEAM) | 11 | 20 | 55% (last 20) | Does not open (87%) | 67% | 2d ago | 66% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 39 | [ ] | DiRT Rally (STEAM) | 12 | 20 | 60% (last 20) | Does not open (86%) | 97% | today | 97% |  |
| 40 | [ ] | Mass Effect™ Legendary Edition (STEAM) | 41 | 81 | 51% (since fix) | Does not open (57%) | 81% | today | 82% |  |
| 41 | [ ] | Ratchet & Clank: Rift Apart (STEAM) | 19 | 20 | 95% (last 20) | Does not open (76%) | 65% | 1d ago | 66% |  |
| 42 | [ ] | Dead Space (STEAM) | 17 | 20 | 85% (last 20) | Does not open (65%) | 70% | 2d ago | 70% | [#131](https://github.com/GameNative/gamenative-compat/issues/131) |
| 43 | [ ] | War Thunder (STEAM) | 16 | 20 | 80% (last 20) | Does not open (92%) | 63% | 7d ago | 62% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 44 | [ ] | Divinity: Original Sin 2 (STEAM) | 10 | 20 | 50% (14d) | Does not open (76%) | 83% | today | 83% |  |
| 45 | [ ] | Door Kickers: Action Squad (STEAM) | 10 | 20 | 50% (14d) | No graphics (53%) | 94% | today | 97% |  |
| 46 | [ ] | Rocket League (STEAM) | 14 | 20 | 70% (last 20) | Does not open (80%) | 73% | 1d ago | 74% |  |
| 47 | [ ] | Noita (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 91% | today | 91% |  |
| 48 | [ ] | BlazBlue Centralfiction (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 94% | today | 94% |  |
| 49 | [ ] | Last Epoch (STEAM) | 14 | 20 | 70% (last 20) | Does not open (89%) | 76% | today | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 50 | [ ] | Pillars of Eternity (STEAM) | 14 | 20 | 70% (last 20) | Does not open (83%) | 97% | 3d ago | 97% |  |
| 51 | [ ] | One More Lawn (STEAM) | 12 | 20 | 60% (last 20) | Does not open (66%) | 63% | 2d ago | 60% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 52 | [ ] | Milki Delivery (STEAM) | 12 | 20 | 60% (last 20) | Does not open (56%) | 94% | today | 94% |  |
| 53 | [ ] | Doki Doki Literature Club Plus! (EPIC) | 14 | 20 | 70% (last 20) | Does not open (72%) | 65% | 1d ago | 64% |  |
| 54 | [ ] | DOOM 3: BFG Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (73%) | 67% | 1d ago | 64% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 55 | [ ] | Moonlighter (EPIC) | 19 | 20 | 95% (last 20) | No graphics (63%) | 100% | 8d ago | 100% | [#152](https://github.com/GameNative/gamenative-compat/issues/152) |
| 56 | [ ] | Grand Theft Auto V Enhanced (EPIC) | 18 | 20 | 90% (last 20) | Does not open (90%) | 60% | 2d ago | 54% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 57 | [ ] | FINAL FANTASY XV WINDOWS EDITION (STEAM) | 13 | 20 | 65% (last 20) | Does not open (88%) | 68% | today | 65% | [#240](https://github.com/GameNative/gamenative-compat/issues/240) |
| 58 | [ ] | Pigeon Agents (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 71% | today | 74% |  |
| 59 | [ ] | Fable - The Lost Chapters (STEAM) | 15 | 20 | 75% (last 20) | Does not open (44%) | 88% | today | 87% | [#79](https://github.com/GameNative/gamenative-compat/issues/79) |
| 60 | [ ] | Star Wars: Battlefront 2 (Classic, 2005) (STEAM) | 10 | 20 | 50% (last 20) | Does not open (71%) | 75% | 3d ago | 78% | [#443](https://github.com/GameNative/gamenative-compat/issues/443) |
| 61 | [ ] | Stellar Blade™ (STEAM) | 17 | 20 | 85% (last 20) | Does not open (44%) | 83% | today | 81% |  |
| 62 | [ ] | Castlevania Advance Collection (STEAM) | 15 | 20 | 75% (last 20) | Controller issues (96%) | 92% | today | 98% | [#492](https://github.com/GameNative/gamenative-compat/issues/492) |
| 63 | [ ] | just volleyball (STEAM) | 11 | 20 | 55% (last 20) | Does not open (79%) | 91% | today | 90% |  |
| 64 | [ ] | Counter-Strike (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 67% | 1d ago | 67% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 65 | [ ] | SurrounDead (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (72%) | 96% | today | 96% |  |
| 66 | [ ] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 13 | 20 | 65% (last 20) | Does not open (46%) | 67% | today | 67% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 67 | [ ] | Grand Theft Auto V (EPIC) | 12 | 20 | 60% (last 20) | Does not open (86%) | 91% | today | 90% | [#509](https://github.com/GameNative/gamenative-compat/issues/509) |
| 68 | [ ] | Stumble Guys (STEAM) | 12 | 20 | 60% (last 20) | Does not open (69%) | 61% | today | 59% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 69 | [ ] | Cave Story+ (STEAM) | 18 | 20 | 90% (last 20) | Does not open (65%) | 83% | 1d ago | 86% | [#494](https://github.com/GameNative/gamenative-compat/issues/494) |
| 70 | [ ] | Slay the Princess — The Pristine Cut (STEAM) | 10 | 20 | 50% (last 20) | Does not open (58%) | 82% | today | 84% |  |
| 71 | [ ] | SnowRunner (STEAM) | 17 | 20 | 85% (last 20) | Does not open (88%) | 91% | 2d ago | 90% | [#130](https://github.com/GameNative/gamenative-compat/issues/130) |
| 72 | [ ] | Five Nights at Freddy's: Into the Pit (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 88% | 2d ago | 89% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 73 | [ ] | Dumpster Gang (STEAM) | 10 | 20 | 50% (last 20) | Does not open (62%) | 85% | 1d ago | 88% |  |
| 74 | [ ] | Resident Evil 7 Biohazard (STEAM) | 11 | 20 | 55% (last 20) | Does not open (70%) | 76% | today | 77% |  |
| 75 | [ ] | Cry of Fear (STEAM) | 14 | 20 | 70% (last 20) | Does not open (47%) | 73% | today | 72% |  |
| 76 | [ ] | Guild Wars 2® (STEAM) | 13 | 20 | 65% (last 20) | Does not open (65%) | 95% | 7d ago | 95% |  |
| 77 | [ ] | DiRT Rally 2.0 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (92%) | 86% | 2d ago | 85% |  |
| 78 | [ ] | Dungeon Rampage Remastered (STEAM) | 19 | 20 | 95% (last 20) | Controller issues (47%) | 80% | 1d ago | n/a |  |
| 79 | [ ] | Slow Roads (STEAM) | 16 | 20 | 80% (last 20) | Does not open (50%) | 73% | 1d ago | 73% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 80 | [ ] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 16 | 20 | 80% (last 20) | Does not open (100%) | 64% | 5d ago | 60% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 81 | [ ] | PAC-MAN WORLD Re-PAC (STEAM) | 16 | 20 | 80% (last 20) | No graphics (48%) | 92% | 2d ago | 92% |  |
| 82 | [ ] | Suikoden I&II HD Remaster Gate Rune and Dunan Unification Wars (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 100% | today | 100% |  |
| 83 | [ ] | Battlefield: Bad Company™ 2 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (60%) | 66% | today | 63% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 84 | [x] 2026-10-18 | Age of Empires II: Definitive Edition (STEAM) | 23 | 45 | 51% (since fix) | Does not open (79%) | 74% | today | 73% | [#26](https://github.com/GameNative/gamenative-compat/issues/26) |
| 85 | [ ] | STORY OF SEASONS: Grand Bazaar (STEAM) | 18 | 33 | 55% (since fix) | Controller issues (68%) | 86% | 7d ago | 94% | [#427](https://github.com/GameNative/gamenative-compat/issues/427) |
| 86 | [ ] | Yakuza: Like a Dragon (STEAM) | 14 | 20 | 70% (last 20) | Does not open (65%) | 66% | 1d ago | 67% |  |
| 87 | [ ] | Digimon World: Next Order (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (77%) | 97% | 2d ago | 97% |  |
| 88 | [ ] | Little Witch in the Woods (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 83% | today | 83% |  |
| 89 | [ ] | LEGO® Batman™: Legacy of the Dark Knight (STEAM) | 10 | 20 | 50% (last 20) | Does not open (78%) | 75% | 1d ago | 76% |  |
| 90 | [ ] | Mortal Kombat 11 (STEAM) | 17 | 20 | 85% (last 20) | Does not open (74%) | 70% | 1d ago | 68% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 91 | [ ] | Mafia: Definitive Edition (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 72% | today | 73% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 92 | [ ] | Legacy of Kain: Defiance Remastered (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 91% | 6d ago | n/a |  |
| 93 | [ ] | Ultimate Custom Night (STEAM) | 12 | 20 | 60% (last 20) | No graphics (50%) | 70% | 2d ago | 71% | [#182](https://github.com/GameNative/gamenative-compat/issues/182) |
| 94 | [ ] | Prey (STEAM) | 10 | 20 | 50% (last 20) | Does not open (47%) | 78% | 3d ago | 77% |  |
| 95 | [ ] | Deponia (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 89% | 2d ago | 89% |  |
| 96 | [ ] | A Plague Tale: Innocence (STEAM) | 19 | 20 | 95% (last 20) | Does not open (88%) | 76% | today | 80% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 97 | [ ] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (55%) | 78% | today | 77% |  |
| 98 | [ ] | Peggle Deluxe (STEAM) | 14 | 27 | 52% (since fix) | Does not open (84%) | 78% | 4d ago | 79% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 99 | [ ] | Prince of Persia®: The Sands of Time (GOG) | 13 | 20 | 65% (last 20) | Does not open (56%) | 71% | 12d ago | 69% |  |
| 100 | [ ] | Overcooked! 2 (EPIC) | 12 | 20 | 60% (last 20) | Does not open (94%) | 65% | today | 65% |  |
| 101 | [ ] | Higurashi When They Cry Hou - Ch.1 Onikakushi (STEAM) | 12 | 20 | 60% (last 20) | No graphics (57%) | 81% | 5d ago | 81% |  |
| 102 | [ ] | Borderlands 2 (EPIC) | 10 | 20 | 50% (last 20) | Does not open (74%) | 76% | today | 74% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 103 | [ ] | Escape from Duckov (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (76%) | 92% | 3d ago | 91% |  |
| 104 | [ ] | Detroit: Become Human (STEAM) | 19 | 20 | 95% (last 20) | Does not open (77%) | 62% | 11d ago | 59% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 105 | [ ] | Rez Infinite (STEAM) | 18 | 20 | 90% (last 20) | Does not open (88%) | 81% | 3d ago | 78% |  |
| 106 | [ ] | Astral Party  (STEAM) | 14 | 20 | 70% (last 20) | Does not open (88%) | 94% | 3d ago | 93% |  |
| 107 | [ ] | BATTLETECH (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 83% | 8d ago | 82% |  |
| 108 | [ ] | Supermarket Together (STEAM) | 17 | 20 | 85% (last 20) | Does not open (53%) | 62% | 2d ago | 58% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 109 | [ ] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 16 | 20 | 80% (last 20) | Does not open (65%) | 100% | 6d ago | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 110 | [ ] | GRADIUS origin collection (STEAM) | 16 | 20 | 80% (last 20) | Controller issues (50%) | 77% | 1d ago | 83% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 111 | [ ] | Heartopia (STEAM) | 16 | 20 | 80% (last 20) | Does not open (93%) | 95% | today | 95% |  |
| 112 | [ ] | Aniimo (STEAM) | 14 | 20 | 70% (last 20) | Does not open (77%) | 72% | today | 74% | [#495](https://github.com/GameNative/gamenative-compat/issues/495) |
| 113 | [ ] | HELLDIVERS™ (STEAM) | 12 | 20 | 60% (last 20) | Does not open (72%) | 83% | 9d ago | 86% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 114 | [ ] | HOT WHEELS UNLEASHED™ (EPIC) | 12 | 20 | 60% (last 20) | Does not open (50%) | 79% | 2d ago | 82% |  |
| 115 | [ ] | Stardew Valley (GOG) | 10 | 20 | 50% (last 20) | Controller issues (59%) | 65% | today | 70% |  |
| 116 | [ ] | Street Fighter™ 6 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (70%) | 82% | today | 84% |  |
| 117 | [ ] | No Rest for the Wicked (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 79% | 2d ago | 79% |  |
| 118 | [ ] | Cyberpunk 2077 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (75%) | 79% | 1d ago | 78% | [#422](https://github.com/GameNative/gamenative-compat/issues/422) |
| 119 | [ ] | Watch Dogs 2 (EPIC) | 19 | 20 | 95% (last 20) | Does not open (76%) | 62% | 27d ago | 62% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 120 | [ ] | Palia (STEAM) | 15 | 20 | 75% (last 20) | Does not open (63%) | 88% | 1d ago | 84% | [#267](https://github.com/GameNative/gamenative-compat/issues/267) |
| 121 | [ ] | Prince of Persia: The Sands of Time (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (50%) | 70% | 4d ago | 68% |  |
| 122 | [ ] | HuniePop (STEAM) | 12 | 20 | 60% (last 20) | Does not open (78%) | 88% | today | 92% |  |
| 123 | [ ] | Rune Factory 3 Special (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 93% | 4d ago | 96% |  |
| 124 | [ ] | Minecraft Dungeons II (STEAM) | 14 | 20 | 70% (last 20) | Does not open (79%) | 83% | 2d ago | 82% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 125 | [ ] | Black Mesa (STEAM) | 10 | 20 | 50% (last 20) | Does not open (75%) | 90% | 2d ago | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 126 | [ ] | LET IT DIE (STEAM) | 15 | 20 | 75% (last 20) | Does not open (92%) | 67% | 13d ago | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 127 | [ ] | MapleStory (STEAM) | 14 | 20 | 70% (last 20) | Does not open (73%) | 84% | 4d ago | 89% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 128 | [ ] | Disgaea 5 Complete (STEAM) | 14 | 20 | 70% (last 20) | Does not open (69%) | 90% | 4d ago | 90% | [#77](https://github.com/GameNative/gamenative-compat/issues/77) |
| 129 | [ ] | Beyond: Two Souls (STEAM) | 14 | 20 | 70% (last 20) | Does not open (67%) | 68% | 2d ago | 68% | [#438](https://github.com/GameNative/gamenative-compat/issues/438) |
| 130 | [ ] | DEAD OR ALIVE 6 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 70% | 5d ago | n/a |  |
| 131 | [ ] | Caravan SandWitch (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 67% | today | 69% |  |
| 132 | [ ] | KINGDOM HEARTS HD 2.8 Final Chapter Prologue (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 91% | 2d ago | 90% |  |
| 133 | [ ] | My Singing Monsters (STEAM) | 18 | 20 | 90% (last 20) | Does not open (93%) | 69% | 4d ago | 69% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 134 | [ ] | A Plague Tale: Innocence (EPIC) | 16 | 20 | 80% (last 20) | Does not open (68%) | 61% | today | 56% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 135 | [ ] | Digimon Survive (STEAM) | 14 | 20 | 70% (last 20) | Controller issues (84%) | 96% | 1d ago | 96% |  |
| 136 | [ ] | Super Battle Golf (STEAM) | 13 | 20 | 65% (last 20) | Does not open (83%) | 93% | 8d ago | 93% |  |
| 137 | [ ] | ONE PIECE: Grand Gourmet (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (69%) | 92% | 2d ago | 91% |  |
| 138 | [ ] | Unturned (STEAM) | 11 | 20 | 55% (last 20) | Does not open (62%) | 86% | 5d ago | 85% |  |
| 139 | [ ] | Torchlight II (EPIC) | 16 | 20 | 80% (last 20) | Does not open (75%) | 73% | today | 73% | [#444](https://github.com/GameNative/gamenative-compat/issues/444) |
| 140 | [ ] | MECCHA CHAMELEON (STEAM) | 15 | 20 | 75% (last 20) | Does not open (72%) | 60% | 1d ago | 58% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 141 | [ ] | Return to Monkey Island (STEAM) | 13 | 20 | 65% (last 20) | No graphics (67%) | 80% | 3d ago | 77% |  |
| 142 | [ ] | The Outer Worlds (EPIC) | 12 | 20 | 60% (last 20) | Does not open (90%) | 90% | 12d ago | n/a |  |
| 143 | [ ] | Sable (EPIC) | 11 | 20 | 55% (last 20) | No graphics (47%) | 91% | 3d ago | 94% |  |
| 144 | [ ] | V Rising (STEAM) | 11 | 20 | 55% (last 20) | Does not open (80%) | 70% | 2d ago | 72% |  |
| 145 | [ ] | Dota 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (81%) | 78% | 3d ago | 79% |  |
| 146 | [ ] | STAR WARS™ Republic Commando (STEAM) | 17 | 20 | 85% (last 20) | Does not open (93%) | 74% | 6d ago | 78% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 147 | [ ] | PAYDAY: The Heist (STEAM) | 14 | 20 | 70% (last 20) | Does not open (81%) | 80% | 4d ago | 80% |  |
| 148 | [ ] | Max Payne (STEAM) | 12 | 20 | 60% (last 20) | Controller issues (57%) | 81% | 2d ago | 84% |  |
| 149 | [ ] | RuneScape: Dragonwilds (STEAM) | 10 | 20 | 50% (last 20) | Does not open (65%) | 90% | 3d ago | 89% |  |
| 150 | [ ] | No Socks RPG (STEAM) | 10 | 20 | 50% (last 20) | Graphics glitches (92%) | 80% | 3d ago | 77% |  |
| 151 | [ ] | FINAL FANTASY VII REBIRTH (STEAM) | 16 | 20 | 80% (last 20) | Does not open (73%) | 88% | 1d ago | 88% | [#158](https://github.com/GameNative/gamenative-compat/issues/158) |
| 152 | [ ] | Aliens versus Predator Classic 2000 (STEAM) | 15 | 20 | 75% (last 20) | Does not open (80%) | 75% | 1d ago | 79% |  |
| 153 | [ ] | Darksiders (STEAM) | 14 | 20 | 70% (last 20) | Does not open (57%) | 71% | today | 74% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 154 | [ ] | Assault Android Cactus (STEAM) | 13 | 20 | 65% (last 20) | Does not open (73%) | 79% | 2d ago | 75% |  |
| 155 | [ ] | GRID Autosport (STEAM) | 12 | 20 | 60% (last 20) | Does not open (100%) | 100% | today | 100% |  |
| 156 | [ ] | Car Mechanic Simulator 2018 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (77%) | 88% | 2d ago | 88% |  |
| 157 | [ ] | Age of Empires II (2013) (STEAM) | 11 | 20 | 55% (last 20) | Does not open (61%) | 88% | 1d ago | 88% |  |
| 158 | [ ] | Mortal Shell (EPIC) | 11 | 20 | 55% (last 20) | Does not open (64%) | 66% | 4d ago | 69% |  |
| 159 | [ ] | ABZU (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 80% | 19d ago | 84% |  |
| 160 | [ ] | Disney Dreamlight Valley (STEAM) | 10 | 20 | 50% (last 20) | Does not open (60%) | 70% | 4d ago | 69% |  |
| 161 | [ ] | MELTY BLOOD Actress Again Current Code (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 86% | today | 85% |  |
| 162 | [ ] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 15 | 20 | 75% (last 20) | Does not open (88%) | 67% | today | n/a | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 163 | [ ] | Aggelos (STEAM) | 14 | 20 | 70% (last 20) | No graphics (53%) | 79% | 3d ago | 83% | [#148](https://github.com/GameNative/gamenative-compat/issues/148) |
| 164 | [ ] | One-armed robber (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (69%) | 71% | 1d ago | 70% |  |
| 165 | [ ] | Big Walk (STEAM) | 13 | 20 | 65% (last 20) | Does not open (69%) | 71% | 1d ago | 72% |  |
| 166 | [ ] | Alex Kidd in Miracle World DX (EPIC) | 12 | 20 | 60% (last 20) | Does not open (78%) | 96% | 10d ago | 96% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 167 | [ ] | Gothic 1 Classic (STEAM) | 11 | 20 | 55% (last 20) | Does not open (67%) | 69% | today | 71% |  |
| 168 | [ ] | Lost and Found Co. (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 86% | 4d ago | 86% |  |
| 169 | [ ] | Resident Evil Village (STEAM) | 10 | 20 | 50% (last 20) | Does not open (64%) | 84% | 2d ago | 84% |  |
| 170 | [ ] | Limbus Company (STEAM) | 10 | 20 | 50% (last 20) | Does not open (76%) | 73% | 9d ago | 75% |  |
| 171 | [ ] | MX Bikes (STEAM) | 10 | 20 | 50% (last 20) | No graphics (47%) | 78% | 6d ago | 80% |  |
| 172 | [ ] | Sonic Superstars (STEAM) | 14 | 20 | 70% (last 20) | Does not open (50%) | 92% | 1d ago | 91% |  |
| 173 | [ ] | Roguecraft DX (STEAM) | 13 | 20 | 65% (last 20) | Does not open (80%) | 100% | 6d ago | n/a |  |
| 174 | [ ] | Hylics (STEAM) | 13 | 20 | 65% (last 20) | Controller issues (75%) | 98% | 4d ago | 98% |  |
| 175 | [ ] | Hood Warfare 2 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 80% | 12d ago | 79% |  |
| 176 | [ ] | Opus Magnum (STEAM) | 13 | 20 | 65% (last 20) | Does not open (64%) | 85% | 1d ago | 85% |  |
| 177 | [ ] | Far Far West (STEAM) | 12 | 20 | 60% (last 20) | Does not open (85%) | 60% | 2d ago | 61% |  |
| 178 | [ ] | Human Fall Flat (STEAM) | 12 | 20 | 60% (last 20) | Does not open (55%) | 74% | today | 74% |  |
| 179 | [ ] | Dead Rising 2 (STEAM) | 11 | 20 | 55% (last 20) | Does not open (93%) | 91% | today | 93% |  |
| 180 | [ ] | Deliver At All Costs (EPIC) | 11 | 20 | 55% (last 20) | Does not open (53%) | 86% | 8d ago | 85% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 181 | [ ] | STAR WARS™ Jedi Knight: Jedi Academy™ (STEAM) | 11 | 20 | 55% (last 20) | No graphics (70%) | 83% | 1d ago | 85% |  |
| 182 | [ ] | Okami HD (STEAM) | 10 | 20 | 50% (last 20) | Controller issues (83%) | 95% | 2d ago | 95% |  |
| 183 | [ ] | Isekai: Waifu Overlord (STEAM) | 10 | 20 | 50% (last 20) | Does not open (70%) | 80% | 4d ago | 84% |  |
| 184 | [ ] | Russian Fishing 4 (STEAM) | 13 | 20 | 65% (last 20) | Does not open (100%) | 92% | 3d ago | 91% | [#214](https://github.com/GameNative/gamenative-compat/issues/214) |
| 185 | [ ] | Heroes of Might & Magic III - HD Edition (STEAM) | 12 | 20 | 60% (last 20) | Does not open (92%) | 65% | 3d ago | 73% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 186 | [ ] | Moonlighter (GOG) | 12 | 20 | 60% (last 20) | No graphics (64%) | 73% | 13d ago | 79% |  |
| 187 | [ ] | Subnautica 2 (STEAM) | 12 | 20 | 60% (last 20) | Does not open (50%) | 82% | 4d ago | 88% | [#205](https://github.com/GameNative/gamenative-compat/issues/205) |
| 188 | [ ] | My Summer Car (STEAM) | 11 | 20 | 55% (last 20) | Does not open (60%) | 61% | 1d ago | 63% |  |
| 189 | [ ] | DRAPLINE (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 71% | 8d ago | 71% |  |
| 190 | [ ] | Dead Island (STEAM) | 11 | 20 | 55% (last 20) | Does not open (90%) | 65% | today | 65% | [#437](https://github.com/GameNative/gamenative-compat/issues/437) |
| 191 | [ ] | Sonic Origins (STEAM) | 10 | 20 | 50% (last 20) | Does not open (72%) | 69% | 1d ago | 68% |  |
| 192 | [ ] | Gloomwood (STEAM) | 12 | 20 | 60% (last 20) | No graphics (64%) | 76% | 3d ago | 73% |  |
| 193 | [ ] | Control Ultimate Edition (GOG) | 11 | 20 | 55% (last 20) | Does not open (81%) | 87% | today | 86% |  |
| 194 | [ ] | Akane (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 89% | 1d ago | 89% |  |
| 195 | [ ] | Metro: Last Light Complete Edition (STEAM) | 11 | 20 | 55% (last 20) | Graphics glitches (45%) | 71% | 2d ago | 73% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 196 | [ ] | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS (STEAM) | 11 | 20 | 55% (last 20) | Does not open (50%) | 97% | 5d ago | 96% |  |
| 197 | [ ] | Metro Exodus (STEAM) | 11 | 20 | 55% (last 20) | Does not open (100%) | 88% | 1d ago | 88% |  |
| 198 | [ ] | The Secret of Monkey Island: Special Edition (STEAM) | 10 | 20 | 50% (last 20) | Does not open (83%) | 63% | 3d ago | 61% |  |
| 199 | [ ] | G.I. Joe Wrath of Cobra (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 77% | 4d ago | 83% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 200 | [ ] | Dark Sector (STEAM) | 12 | 20 | 60% (last 20) | No graphics (55%) | 90% | 1d ago | 89% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 201 | [ ] | Grim Dawn (GOG) | 11 | 20 | 55% (last 20) | No graphics (63%) | 62% | 10d ago | 62% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 202 | [ ] | No More Heroes (STEAM) | 11 | 20 | 55% (last 20) | Does not open (73%) | 85% | 22d ago | 82% |  |
| 203 | [ ] | Crystar (STEAM) | 11 | 20 | 55% (last 20) | Controller issues (50%) | 92% | 18d ago | 90% |  |
| 204 | [ ] | Hotline Miami (GOG) | 11 | 20 | 55% (last 20) | Does not open (64%) | 94% | 7d ago | 93% | [#166](https://github.com/GameNative/gamenative-compat/issues/166) |
| 205 | [ ] | Capcom Arcade Stadium (STEAM) | 10 | 20 | 50% (last 20) | Does not open (82%) | 94% | today | 93% | [#140](https://github.com/GameNative/gamenative-compat/issues/140) |
| 206 | [ ] | Serious Sam 2 (STEAM) | 10 | 20 | 50% (last 20) | Does not open (56%) | 92% | today | 92% |  |
| 207 | [ ] | CICADAMATA" (STEAM) | 11 | 20 | 55% (last 20) | Does not open (75%) | 77% | 1d ago | 75% |  |
| 208 | [ ] | Antichamber (STEAM) | 10 | 20 | 50% (last 20) | Does not open (40%) | 60% | today | 64% |  |
| 209 | [ ] | DDNet (STEAM) | 10 | 20 | 50% (last 20) | Does not open (100%) | 76% | today | 75% |  |
| 210 | [ ] | Viewfinder (EPIC) | 10 | 20 | 50% (last 20) | Does not open (71%) | 69% | 5d ago | 69% |  |
| 211 | [ ] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 10 | 20 | 50% (last 20) | Does not open (63%) | 90% | 8d ago | 90% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 212 | [ ] | SWORN (STEAM) | 10 | 20 | 50% (last 20) | Does not open (50%) | 90% | 3d ago | 90% |  |
| 213 | [ ] | Sven Co-op (STEAM) | 10 | 20 | 50% (last 20) | Does not open (80%) | 75% | 9d ago | 86% |  |
| 214 | [ ] | Scrap Mechanic (STEAM) | 10 | 20 | 50% (last 20) | No graphics (56%) | 74% | 1d ago | 76% |  |

## Recently recovered (161)

Games that left the two broken lists in the last 30 days. Their issues close after 3 nights in a row of staying out.

| # | | Game | One-star ratings | Recovered since | Ratings | Users rendered | Issue |
|---:|---|---|---:|---|---:|---:|---|
| 1 | [x] | Slay the Spire (STEAM) | 656 | 2026-12-04 | 921 | 82% | [#484](https://github.com/GameNative/gamenative-compat/issues/484) |
| 2 | [x] | Terraria (STEAM) | 272 | 2026-12-17 | 471 | 66% |  |
| 3 | [x] | Rocket League® (EPIC) | 270 | 2026-12-31 | 365 | 47% | [#488](https://github.com/GameNative/gamenative-compat/issues/488) |
| 4 | [x] | Buckshot Roulette (STEAM) | 173 | 2026-12-04 | 421 | 81% | [#558](https://github.com/GameNative/gamenative-compat/issues/558) |
| 5 | [x] | Counter-Strike 2 (STEAM) | 173 | 2026-12-10 | 251 | 65% | [#10](https://github.com/GameNative/gamenative-compat/issues/10) |
| 6 | [x] | Metro 2033 Redux (STEAM) | 124 | 2026-12-09 | 232 | 76% | [#490](https://github.com/GameNative/gamenative-compat/issues/490) |
| 7 | [x] | Borderlands 2 (EPIC) | 112 | 2026-12-29 | 142 | 76% | [#460](https://github.com/GameNative/gamenative-compat/issues/460) |
| 8 | [x] | Garry's Mod (STEAM) | 101 | 2026-12-14 | 182 | 68% | [#450](https://github.com/GameNative/gamenative-compat/issues/450) |
| 9 | [x] | Catherine Classic (STEAM) | 101 | 2026-12-04 | 163 | 91% |  |
| 10 | [x] | Bully: Scholarship Edition (STEAM) | 78 | 2026-12-11 | 219 | 82% |  |
| 11 | [x] | Just Cause 2 (STEAM) | 77 | 2026-12-24 | 117 | 57% | [#3](https://github.com/GameNative/gamenative-compat/issues/3) |
| 12 | [x] | The Elder Scrolls IV: Oblivion Game of the Year Edition (2009) (STEAM) | 75 | 2026-12-23 | 122 | 75% | [#2](https://github.com/GameNative/gamenative-compat/issues/2) |
| 13 | [x] | Pathogenic (STEAM) | 73 | 2026-12-07 | 206 | 80% | [#572](https://github.com/GameNative/gamenative-compat/issues/572) |
| 14 | [x] | The Elder Scrolls III: Morrowind (STEAM) | 71 | 2026-12-23 | 89 | 67% | [#19](https://github.com/GameNative/gamenative-compat/issues/19) |
| 15 | [x] | Grand Theft Auto V Enhanced (EPIC) | 66 | 2027-01-01 | 70 | 60% | [#609](https://github.com/GameNative/gamenative-compat/issues/609) |
| 16 | [x] | Counter-Strike (STEAM) | 64 | 2026-12-31 | 140 | 67% | [#14](https://github.com/GameNative/gamenative-compat/issues/14) |
| 17 | [x] | OMORI (STEAM) | 63 | 2026-12-07 | 106 | 37% | [#487](https://github.com/GameNative/gamenative-compat/issues/487) |
| 18 | [x] | Cry of Fear (STEAM) | 62 | 2026-12-16 | 94 | 73% |  |
| 19 | [x] | Melvor Idle 2: A RuneScape Adventure (STEAM) | 61 | 2026-12-09 | 88 | 87% | [#543](https://github.com/GameNative/gamenative-compat/issues/543) |
| 20 | [x] | Minecraft Dungeons II (STEAM) | 61 | 2026-12-20 | 81 | 83% | [#418](https://github.com/GameNative/gamenative-compat/issues/418) |
| 21 | [x] | DOOM 3: BFG Edition (STEAM) | 59 | 2026-12-28 | 101 | 67% | [#55](https://github.com/GameNative/gamenative-compat/issues/55) |
| 22 | [x] | Sonic Adventure™ 2  (STEAM) | 57 | 2026-12-18 | 110 | 39% | [#467](https://github.com/GameNative/gamenative-compat/issues/467) |
| 23 | [x] | Welcome to Elderfield (STEAM) | 56 | 2026-12-08 | 101 | 69% |  |
| 24 | [x] | STAR WARS™ Knights of the Old Republic™ II: The Sith Lords™ (STEAM) | 56 | 2026-12-03 | 82 | 93% | [#565](https://github.com/GameNative/gamenative-compat/issues/565) |
| 25 | [x] | MapleStory (STEAM) | 55 | 2026-12-08 | 63 | 84% | [#553](https://github.com/GameNative/gamenative-compat/issues/553) |
| 26 | [x] | Last Epoch (STEAM) | 53 | 2026-12-18 | 80 | 76% | [#579](https://github.com/GameNative/gamenative-compat/issues/579) |
| 27 | [x] | Batman™ Arkham Asylum Game of the Year Edition (EPIC) | 44 | 2026-12-06 | 112 | 82% | [#563](https://github.com/GameNative/gamenative-compat/issues/563) |
| 28 | [x] | Happy Wheels (STEAM) | 43 | 2026-12-26 | 60 | 62% | [#498](https://github.com/GameNative/gamenative-compat/issues/498) |
| 29 | [x] | Poppy Playtime (STEAM) | 42 | 2026-12-08 | 86 | 66% |  |
| 30 | [x] | Hello Kitty Island Adventure (STEAM) | 41 | 2026-12-25 | 124 | 69% |  |
| 31 | [x] | POSTAL 2 (STEAM) | 41 | 2026-12-13 | 93 | 71% |  |
| 32 | [x] | Prototype (STEAM) | 40 | 2026-12-27 | 73 | 66% | [#13](https://github.com/GameNative/gamenative-compat/issues/13) |
| 33 | [x] | Five Nights at Freddy's: Into the Pit (EPIC) | 40 | 2026-12-08 | 64 | 88% | [#53](https://github.com/GameNative/gamenative-compat/issues/53) |
| 34 | [x] | Until Then (STEAM) | 39 | 2026-12-10 | 70 | 85% | [#559](https://github.com/GameNative/gamenative-compat/issues/559) |
| 35 | [x] | Mark of the Deep (EPIC) | 39 | 2026-12-13 | 67 | 62% | [#549](https://github.com/GameNative/gamenative-compat/issues/549) |
| 36 | [x] | Absolute Drift (EPIC) | 38 | 2026-12-05 | 164 | 92% | [#555](https://github.com/GameNative/gamenative-compat/issues/555) |
| 37 | [x] | Moonstone Island (STEAM) | 37 | 2026-12-21 | 67 | 64% | [#497](https://github.com/GameNative/gamenative-compat/issues/497) |
| 38 | [x] | Peggle Deluxe (STEAM) | 37 | 2026-12-21 | 64 | 78% | [#433](https://github.com/GameNative/gamenative-compat/issues/433) |
| 39 | [x] | Transistor (STEAM) | 36 | 2026-12-03 | 50 | 60% | [#30](https://github.com/GameNative/gamenative-compat/issues/30) |
| 40 | [x] | Detroit: Become Human (STEAM) | 36 | 2026-12-24 | 38 | 62% | [#50](https://github.com/GameNative/gamenative-compat/issues/50) |
| 41 | [x] | Far Cry® 3 (STEAM) | 35 | 2026-12-19 | 54 | 62% | [#16](https://github.com/GameNative/gamenative-compat/issues/16) |
| 42 | [x] | One More Lawn (STEAM) | 33 | 2026-12-30 | 49 | 63% | [#592](https://github.com/GameNative/gamenative-compat/issues/592) |
| 43 | [x] | Owlboy (STEAM) | 32 | 2026-12-03 | 79 | 80% | [#545](https://github.com/GameNative/gamenative-compat/issues/545) |
| 44 | [x] | Art of Rally (EPIC) | 31 | 2026-12-10 | 70 | 83% | [#567](https://github.com/GameNative/gamenative-compat/issues/567) |
| 45 | [x] | Call of Duty: World at War (STEAM) | 31 | 2026-12-22 | 54 | 81% | [#66](https://github.com/GameNative/gamenative-compat/issues/66) |
| 46 | [x] | Call of Duty 4: Modern Warfare (2007) (STEAM) | 30 | 2026-12-12 | 114 | 78% |  |
| 47 | [x] | A Plague Tale: Innocence (STEAM) | 30 | 2026-12-05 | 32 | 76% | [#64](https://github.com/GameNative/gamenative-compat/issues/64) |
| 48 | [x] | BioShock (2007) (STEAM) | 29 | 2026-12-25 | 75 | 64% |  |
| 49 | [x] | Hi-Fi RUSH (STEAM) | 29 | 2026-12-12 | 72 | 77% | [#499](https://github.com/GameNative/gamenative-compat/issues/499) |
| 50 | [x] | Stumble Guys (STEAM) | 29 | 2026-12-30 | 51 | 61% | [#570](https://github.com/GameNative/gamenative-compat/issues/570) |
| 51 | [x] | Mortal Kombat Komplete Edition (STEAM) | 28 | 2026-12-16 | 69 | 94% | [#548](https://github.com/GameNative/gamenative-compat/issues/548) |
| 52 | [x] | DRAGON QUEST MONSTERS: The Withered World (STEAM) | 28 | 2026-12-27 | 38 | 67% | [#574](https://github.com/GameNative/gamenative-compat/issues/574) |
| 53 | [x] | Hollow Knight: Silksong (GOG) | 27 | 2026-12-04 | 77 | 78% |  |
| 54 | [x] | JoJo's Bizarre Adventure: All-Star Battle R (STEAM) | 27 | 2026-12-28 | 68 | 64% | [#588](https://github.com/GameNative/gamenative-compat/issues/588) |
| 55 | [x] | Trackmania (STEAM) | 27 | 2026-12-17 | 49 | 66% | [#117](https://github.com/GameNative/gamenative-compat/issues/117) |
| 56 | [x] | Battlefield: Bad Company™ 2 (STEAM) | 27 | 2026-12-21 | 45 | 66% | [#593](https://github.com/GameNative/gamenative-compat/issues/593) |
| 57 | [x] | Mortal Kombat 11 (STEAM) | 27 | 2026-12-23 | 37 | 70% | [#569](https://github.com/GameNative/gamenative-compat/issues/569) |
| 58 | [x] | Alien: Isolation (EPIC) | 26 | 2026-12-06 | 84 | 65% |  |
| 59 | [x] | Slow Roads (STEAM) | 26 | 2026-12-24 | 48 | 73% | [#582](https://github.com/GameNative/gamenative-compat/issues/582) |
| 60 | [x] | Alex Kidd in Miracle World DX (EPIC) | 26 | 2026-12-06 | 37 | 96% | [#127](https://github.com/GameNative/gamenative-compat/issues/127) |
| 61 | [x] | War Thunder (STEAM) | 26 | 2026-12-30 | 33 | 63% | [#198](https://github.com/GameNative/gamenative-compat/issues/198) |
| 62 | [x] | Loftia (STEAM) | 25 | 2026-12-12 | 42 | 89% |  |
| 63 | [x] | System Shock 2: 25th Anniversary Remaster (EPIC) | 24 | 2026-12-18 | 89 | 51% | [#580](https://github.com/GameNative/gamenative-compat/issues/580) |
| 64 | [x] | Doki Doki Literature Club Plus! (EPIC) | 24 | 2026-12-30 | 48 | 65% |  |
| 65 | [x] | Black Mesa (STEAM) | 24 | 2026-12-20 | 39 | 90% | [#38](https://github.com/GameNative/gamenative-compat/issues/38) |
| 66 | [x] | HELLDIVERS™ (STEAM) | 24 | 2026-12-16 | 38 | 83% | [#39](https://github.com/GameNative/gamenative-compat/issues/39) |
| 67 | [x] | Dishonored - Definitive Edition (EPIC) | 23 | 2026-12-20 | 51 | 77% |  |
| 68 | [x] | Teenage Mutant Ninja Turtles: Shredder's Revenge (EPIC) | 23 | 2027-01-01 | 46 | 64% | [#551](https://github.com/GameNative/gamenative-compat/issues/551) |
| 69 | [x] | Overcooked! 2 (EPIC) | 23 | 2026-12-04 | 42 | 65% |  |
| 70 | [x] | Plague Inc: Evolved (STEAM) | 23 | 2026-12-21 | 38 | 68% | [#526](https://github.com/GameNative/gamenative-compat/issues/526) |
| 71 | [x] | My Singing Monsters (STEAM) | 23 | 2026-12-31 | 25 | 69% | [#278](https://github.com/GameNative/gamenative-compat/issues/278) |
| 72 | [x] | Watch_Dogs (STEAM) | 22 | 2026-12-13 | 47 | 78% | [#82](https://github.com/GameNative/gamenative-compat/issues/82) |
| 73 | [x] | Sonic Generations (STEAM) | 22 | 2027-01-01 | 36 | 55% | [#70](https://github.com/GameNative/gamenative-compat/issues/70) |
| 74 | [x] | A Plague Tale: Innocence (EPIC) | 22 | 2027-01-01 | 30 | 61% | [#557](https://github.com/GameNative/gamenative-compat/issues/557) |
| 75 | [x] | Dungeon Rampage Remastered (STEAM) | 22 | 2026-12-23 | 23 | 80% |  |
| 76 | [x] | Deliver At All Costs (EPIC) | 21 | 2026-12-16 | 35 | 86% | [#538](https://github.com/GameNative/gamenative-compat/issues/538) |
| 77 | [x] | South Park The Fractured But Whole (STEAM) | 21 | 2026-12-30 | 33 | 51% | [#101](https://github.com/GameNative/gamenative-compat/issues/101) |
| 78 | [x] | MECCHA CHAMELEON (STEAM) | 21 | 2027-01-01 | 30 | 60% | [#31](https://github.com/GameNative/gamenative-compat/issues/31) |
| 79 | [x] | Freddy Fazbear's Pizzeria Simulator (STEAM) | 21 | 2026-12-10 | 27 | 100% | [#411](https://github.com/GameNative/gamenative-compat/issues/411) |
| 80 | [x] | Supermarket Together (STEAM) | 21 | 2026-12-30 | 27 | 62% | [#515](https://github.com/GameNative/gamenative-compat/issues/515) |
| 81 | [x] | GRADIUS origin collection (STEAM) | 21 | 2026-12-13 | 26 | 77% | [#479](https://github.com/GameNative/gamenative-compat/issues/479) |
| 82 | [x] | Watch Dogs 2 (EPIC) | 21 | 2026-12-26 | 22 | 62% | [#399](https://github.com/GameNative/gamenative-compat/issues/399) |
| 83 | [x] | Darksiders Warmastered Edition (STEAM) | 20 | 2026-12-07 | 72 | 93% |  |
| 84 | [x] | One-armed robber (STEAM) | 20 | 2026-12-27 | 31 | 71% |  |
| 85 | [x] | Elite Dangerous (STEAM) | 20 | 2026-12-18 | 22 | 90% | [#132](https://github.com/GameNative/gamenative-compat/issues/132) |
| 86 | [x] | Tomb Raider I-III Remastered Starring Lara Croft (GOG) | 19 | 2026-12-11 | 55 | 44% |  |
| 87 | [x] | Chained Echoes (GOG) | 19 | 2026-12-17 | 37 | 38% | [#542](https://github.com/GameNative/gamenative-compat/issues/542) |
| 88 | [x] | G.I. Joe Wrath of Cobra (EPIC) | 19 | 2026-12-08 | 33 | 77% | [#536](https://github.com/GameNative/gamenative-compat/issues/536) |
| 89 | [x] | Borderlands GOTY (STEAM) | 19 | 2026-12-23 | 32 | 75% | [#48](https://github.com/GameNative/gamenative-compat/issues/48) |
| 90 | [x] | Heroes of Might & Magic III - HD Edition (STEAM) | 19 | 2026-12-24 | 30 | 65% | [#86](https://github.com/GameNative/gamenative-compat/issues/86) |
| 91 | [x] | Mafia: Definitive Edition (STEAM) | 19 | 2026-12-21 | 26 | 72% | [#586](https://github.com/GameNative/gamenative-compat/issues/586) |
| 92 | [x] | ENDER LILIES: Quietus of the Knights (EPIC) | 18 | 2026-12-03 | 47 | 77% |  |
| 93 | [x] | Darksiders (STEAM) | 18 | 2026-12-16 | 24 | 71% | [#56](https://github.com/GameNative/gamenative-compat/issues/56) |
| 94 | [x] | GUILTY GEAR Xrd REV 2 (STEAM) | 17 | 2026-12-03 | 39 | 87% |  |
| 95 | [x] | Roguecraft DX (STEAM) | 17 | 2027-01-01 | 38 | 100% |  |
| 96 | [x] | Rivals of Aether II (STEAM) | 17 | 2026-12-19 | 32 | 70% | [#512](https://github.com/GameNative/gamenative-compat/issues/512) |
| 97 | [x] | Grim Dawn (GOG) | 17 | 2026-12-31 | 30 | 62% | [#147](https://github.com/GameNative/gamenative-compat/issues/147) |
| 98 | [x] | Hood Warfare 2 (STEAM) | 17 | 2026-12-17 | 24 | 80% |  |
| 99 | [x] | PAYDAY: The Heist (STEAM) | 17 | 2026-12-30 | 24 | 80% |  |
| 100 | [x] | LET IT DIE (STEAM) | 17 | 2026-12-24 | 22 | 67% | [#566](https://github.com/GameNative/gamenative-compat/issues/566) |
| 101 | [x] | Half-Life: Blue Shift (STEAM) | 17 | 2026-12-21 | 20 | 72% | [#305](https://github.com/GameNative/gamenative-compat/issues/305) |
| 102 | [x] | STAR WARS™ Republic Commando (STEAM) | 17 | 2026-12-16 | 20 | 74% | [#106](https://github.com/GameNative/gamenative-compat/issues/106) |
| 103 | [x] | Command & Conquer™ Generals Zero Hour (STEAM) | 16 | 2026-12-09 | 32 | 52% |  |
| 104 | [x] | Romestead (STEAM) | 16 | 2026-12-20 | 27 | 76% | [#164](https://github.com/GameNative/gamenative-compat/issues/164) |
| 105 | [x] | ZONE OF THE ENDERS THE 2nd RUNNER : MARS / ANUBIS ZONE OF THE ENDERS : MARS (STEAM) | 16 | 2026-12-20 | 21 | 67% | [#386](https://github.com/GameNative/gamenative-compat/issues/386) |
| 106 | [x] | Saints Row IV Re-Elected (EPIC) | 15 | 2026-12-08 | 48 | 84% |  |
| 107 | [x] | Rise of the Tomb Raider: 20 Year Celebration (EPIC) | 15 | 2026-12-05 | 46 | 68% |  |
| 108 | [x] | HOT WHEELS UNLEASHED™ (EPIC) | 15 | 2026-12-09 | 27 | 79% |  |
| 109 | [x] | Metro: Last Light Complete Edition (STEAM) | 15 | 2026-12-16 | 25 | 71% | [#188](https://github.com/GameNative/gamenative-compat/issues/188) |
| 110 | [x] | No More Heroes (STEAM) | 15 | 2026-12-07 | 25 | 85% |  |
| 111 | [x] | Mortal Shell (EPIC) | 15 | 2026-12-12 | 24 | 66% |  |
| 112 | [x] | Opus Magnum (STEAM) | 15 | 2026-12-05 | 23 | 85% |  |
| 113 | [x] | ELDEN RING NIGHTREIGN (STEAM) | 15 | 2026-12-03 | 21 | 42% | [#180](https://github.com/GameNative/gamenative-compat/issues/180) |
| 114 | [x] | LEGO® Batman™ 3: Beyond Gotham (STEAM) | 14 | 2026-12-12 | 44 | 85% |  |
| 115 | [x] | Resident Evil 3: Raccoon City Demo  (STEAM) | 14 | 2026-12-04 | 35 | 53% |  |
| 116 | [x] | DEAD OR ALIVE 6 (STEAM) | 14 | 2026-12-30 | 33 | 70% |  |
| 117 | [x] | Goat Simulator (STEAM) | 14 | 2026-12-09 | 32 | 62% |  |
| 118 | [x] | DRAPLINE (STEAM) | 14 | 2026-12-21 | 25 | 71% |  |
| 119 | [x] | Shank 2 (STEAM) | 14 | 2026-12-08 | 23 | 90% |  |
| 120 | [x] | Super Monkey Ball Banana Mania (STEAM) | 14 | 2026-12-07 | 21 | 83% | [#541](https://github.com/GameNative/gamenative-compat/issues/541) |
| 121 | [x] | Ghostwire Tokyo (EPIC) | 14 | 2026-12-14 | 20 | 70% | [#544](https://github.com/GameNative/gamenative-compat/issues/544) |
| 122 | [x] | Rustler - Grand Theft Horse (EPIC) | 14 | 2026-12-04 | 20 | 67% |  |
| 123 | [x] | Terror of Hemasaurus (STEAM) | 13 | 2026-12-19 | 42 | 82% |  |
| 124 | [x] | Assassin's Creed Odyssey (STEAM) | 13 | 2026-12-13 | 29 | 24% | [#390](https://github.com/GameNative/gamenative-compat/issues/390) |
| 125 | [x] | Sol Cesto (STEAM) | 13 | 2026-12-08 | 28 | 53% |  |
| 126 | [x] | PAYDAY 2 (STEAM) | 13 | 2026-12-19 | 27 | 85% | [#260](https://github.com/GameNative/gamenative-compat/issues/260) |
| 127 | [x] | STAR WARS™ Episode I: Racer (GOG) | 13 | 2026-12-08 | 26 | n/a | [#162](https://github.com/GameNative/gamenative-compat/issues/162) |
| 128 | [x] | My Summer Car (STEAM) | 13 | 2026-12-30 | 26 | 61% |  |
| 129 | [x] | No Socks RPG (STEAM) | 13 | 2026-12-22 | 26 | 80% |  |
| 130 | [x] | Human Fall Flat (STEAM) | 13 | 2026-12-25 | 24 | 74% |  |
| 131 | [x] | The Outer Worlds (EPIC) | 13 | 2027-01-01 | 23 | 90% |  |
| 132 | [x] | STEINS;GATE RE:BOOT (STEAM) | 13 | 2026-12-20 | 21 | 79% | [#481](https://github.com/GameNative/gamenative-compat/issues/481) |
| 133 | [x] | Hitman 2: Silent Assassin (STEAM) | 13 | 2026-12-28 | 20 | 72% | [#275](https://github.com/GameNative/gamenative-compat/issues/275) |
| 134 | [x] | Sonic and SEGA All Stars Racing (STEAM) | 12 | 2026-12-11 | 26 | 67% | [#394](https://github.com/GameNative/gamenative-compat/issues/394) |
| 135 | [x] | Binary Domain (STEAM) | 12 | 2026-12-12 | 20 | 60% |  |
| 136 | [x] | Dark Sector (STEAM) | 12 | 2026-12-04 | 20 | 90% | [#163](https://github.com/GameNative/gamenative-compat/issues/163) |
| 137 | [x] | FINAL FANTASY VII (2013) (STEAM) | 12 | 2026-12-29 | 20 | 62% | [#102](https://github.com/GameNative/gamenative-compat/issues/102) |
| 138 | [x] | Fishing Planet (STEAM) | 12 | 2026-12-23 | 20 | 61% | [#458](https://github.com/GameNative/gamenative-compat/issues/458) |
| 139 | [x] | Gloomwood (STEAM) | 12 | 2026-12-24 | 20 | 76% |  |
| 140 | [x] | State of Decay 2 (STEAM) | 12 | 2026-12-14 | 20 | 81% | [#116](https://github.com/GameNative/gamenative-compat/issues/116) |
| 141 | [x] | LEGO® MARVEL's Avengers (STEAM) | 11 | 2026-12-14 | 30 | 76% |  |
| 142 | [x] | Asphalt Legends  (STEAM) | 11 | 2026-12-22 | 27 | 54% | [#83](https://github.com/GameNative/gamenative-compat/issues/83) |
| 143 | [x] | Barotrauma (STEAM) | 11 | 2026-12-29 | 27 | 56% | [#146](https://github.com/GameNative/gamenative-compat/issues/146) |
| 144 | [x] | LEGO® Builder's Journey (EPIC) | 11 | 2026-12-20 | 24 | 83% |  |
| 145 | [x] | Antichamber (STEAM) | 11 | 2026-12-26 | 24 | 60% |  |
| 146 | [x] | Dungeons & Dragons: Chronicles of Mystara (STEAM) | 11 | 2026-12-24 | 21 | 90% | [#71](https://github.com/GameNative/gamenative-compat/issues/71) |
| 147 | [x] | Human Resource Machine (EPIC) | 11 | 2026-12-07 | 20 | 70% |  |
| 148 | [x] | Crystar (STEAM) | 11 | 2026-12-12 | 20 | 92% |  |
| 149 | [x] | DYNASTY WARRIORS 8: Xtreme Legends Complete Edition (STEAM) | 11 | 2026-12-07 | 20 | 65% |  |
| 150 | [x] | ENDLESS Space™ 2 (STEAM) | 9 | 2026-12-25 | 26 | n/a | [#246](https://github.com/GameNative/gamenative-compat/issues/246) |
| 151 | [x] | Brothers - A Tale of Two Sons (EPIC) | 9 | 2026-12-16 | 22 | 88% |  |
| 152 | [x] | CrossCode (GOG) | 9 | 2026-12-16 | 21 | 80% | [#175](https://github.com/GameNative/gamenative-compat/issues/175) |
| 153 | [x] | Faster Than Light (EPIC) | 9 | 2026-12-17 | 20 | 90% |  |
| 154 | [x] | Outbound (STEAM) | 9 | 2026-12-21 | 20 | n/a |  |
| 155 | [x] | Sort Them Ducks (STEAM) | 8 | 2026-12-18 | 27 | 95% |  |
| 156 | [x] | Hitman: Absolution (GOG) | 8 | 2026-12-14 | 20 | 81% |  |
| 157 | [x] | Desperados III (STEAM) | 7 | 2026-12-18 | 23 | 94% |  |
| 158 | [x] | Baldur's Gate II: Enhanced Edition (STEAM) | 6 | 2026-12-10 | 20 | 100% |  |
| 159 | [x] | Touhou Koumakyou: Classic - the Embodiment of Scarlet Devil (STEAM) | 5 | 2026-12-04 | 22 | 71% | [#464](https://github.com/GameNative/gamenative-compat/issues/464) |
| 160 | [x] | Tom Clancy's Ghost Recon® Wildlands (STEAM) | 1 | 2026-12-21 | 29 | n/a | [#280](https://github.com/GameNative/gamenative-compat/issues/280) |
| 161 | [x] | Yakuza 3 Remastered (STEAM) | 1 | 2026-12-29 | 21 | 100% |  |
