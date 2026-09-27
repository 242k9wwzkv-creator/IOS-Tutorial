# Neon Arcade

Neon Arcade is a SwiftUI mini-game collection for iOS. The Xcode project is named **IOS Tutorial** (`nibm.IOS-Tutorial`, version 1.0). On screen the app is **Neon Arcade**: a local player profile, three arcade games, daily challenges, stats, and a map of where each session was played.

| | |
|---|---|
| Author | Nuwan Jeewantha |
| Module | NIBM iOS — COBSCCOMP251P-045 |
| Language | Swift 5 |
| UI | SwiftUI |
| Minimum OS | iOS 26.2 |
| Persistence | `UserDefaults` (JSON-encoded records) |

## Architecture overview

The app is a single SwiftUI target. Screens stay thin where a view model exists, and shared services are process-wide singletons. There is no network account and no database.

```
IOS_TutorialApp
  └─ RootView                         player name gate (@AppStorage)
       ├─ PlayerRegistrationView      first launch
       └─ MainTabView                 Home · Stats · Map · Settings
            └─ HomeTab
                 └─ LevelSelectView   10 levels per game
                      ├─ TapFrenzyView
                      ├─ LightItUpView
                      └─ QuizRushView + QuizRushVM
```

`AppNavigationStore` owns the selected tab. Leaving Home and coming back bumps a reset token so the level stack pops to the game list.

### Layers

| Layer | Role | Main types |
|---|---|---|
| App shell | Launch, registration gate, tabs | `IOS_TutorialApp`, `RootView`, `MainTabView` |
| Games | Timed play loops and results | `TapFrenzyView`, `LightItUpView`, `QuizRushView` |
| View model | Quiz state, async load, hints, timer | `QuizRushVM` |
| Stats view model | Derived totals from saved sessions | `StatsVM` |
| Level data | 10 configs per mode, star thresholds, worlds | `GameLevelConfig`, `LevelWorld`, per-mode `*LevelSettings` |
| Progress | Stars, unlocks, sessions, daily targets | `LevelProgressStore`, `SessionStore`, `DailyChallengeManager` |
| Device services | Audio, location, local notifications | `AudioManager`, `LocationService`, `NotificationService` |
| Remote | Multiple-choice trivia | `TriviaAPI` → Open Trivia DB |
| Theme | Neon colours, glass cards, animated backgrounds | `Theme`, `BackgroundPalette`, background views |

### Navigation

`GameMode` is the shared identity for Tap Frenzy, Light It Up, and Quiz Rush. Home builds a `GameInfo` card per mode. Tapping a card pushes `LevelSelectView`. Choosing an unlocked level pushes a `GameLevelRoute` into the matching game view.

A level unlocks when the previous level has at least **3 of 5 stars**. Level 1 is always open. Star bands live on each `GameLevelConfig`. Worlds cycle every five levels: Neon Meadow, Crystal cian, Sunset Arena, Volcano Core, Cosmos Void.

### Persistence

Everything durable is `UserDefaults`:

| Key | Contents |
|---|---|
| `currentPlayer` | Display name. Empty name shows registration again. |
| `levelProgressStore` | Best stars and best score per `mode-level`. |
| `gameSessions` | Finished runs: mode, score, time, latitude, longitude. |
| `dailyChallengeStore` | Per-game target, streak, today’s best, master streak. |
| `audioSfxEnabled`, `audioMusicEnabled`, `audioVolume` | Sound preferences. |
| `dailyChallengeEnabled` plus hour and minute | Daily reminder schedule. |
| `HighestScore`, `LightItUpHighestScore` | Legacy global highs used by two result screens. |

`SessionStore.recordSession` also feeds `DailyChallengeManager`. A daily target starts at a fixed base (Tap Frenzy 20, Light It Up 12, Quiz Rush 40) and later scales to about 55% of that mode’s personal best. Completing all three games on the same day advances the master streak. A missed day breaks streaks.

### Device and network

- **Location.** On launch the app asks for When-In-Use location and keeps updates running. Each saved session stores the current coordinate. If location is missing, the pin falls back to Colombo and the map camera opens on Sri Lanka.
- **Notifications.** Settings can schedule one repeating local notification for the daily challenge.
- **Audio.** `AudioManager` uses an ambient `AVAudioSession` and looks for per-mode music plus sound effects as `.wav` files in the bundle.
- **Trivia.** `TriviaAPI` calls `https://opentdb.com/api.php` for multiple-choice questions. `QuizRushVM` loads them with `async/await`. HTML entities in question text are decoded locally.

Tap Frenzy and Light It Up keep their play state inside the view. Quiz Rush is the one game with a dedicated view model (`QuizRushVM`): loading, answering, streak, speed bonus, and hint mode.

## Features

### Shell

- First-launch name entry, then a four-tab arcade (Home, Stats, Map, Settings).
- Change player from Settings, which returns to registration.
- Neon animated backgrounds, glass cards, and an in-game guide sheet per mode.
- Background music and sound effects, with a volume slider. Music track follows the current screen (menu, or the active game).
- Share sheet that renders a score card (mode, level, stars, points).

### Tap Frenzy — speed challenge

- Ten levels. The emoji target moves and shrinks as the round gets harder.
- Correct taps score with a combo multiplier, up to ×10, when taps land within 0.5 seconds.
- Bonus emojis add extra points. Trap emojis subtract the current combo value.
- Round length shortens from 13 seconds on level 1 to 7.5 seconds on level 10.

### Light It Up — memory / reflex grid

- A cell lights briefly. Tap the lit cell before it hides.
- Normal cells score +1. Green bonus cells score extra. Red trap cells subtract points. A dark cell costs −1.
- Early levels are a small grid with no traps. Later levels use a 3×3 grid, shorter flashes, and a higher trap chance.
- Round length shortens from 80 seconds to 45 seconds.

### Quiz Rush — live trivia

- Questions come from Open Trivia DB. Count rises from 5 to 10. Time per question falls from 20 seconds to 7.
- A correct answer is 10 base points, plus streak × 2, plus a speed bonus for time left.
- A wrong answer or a timeout is −5 and resets the streak.
- Hints: levels 1–3 let the player spend up to three hints (category, first letter, 50/50). Levels 4–7 attach three hints to random questions. Levels 8–10 have no hints.
- Failed loads show a retry state.

### Progression, stats, and map

- Five-star rating per level. Three stars unlock the next level. Result screen offers Play Again and Next Level.
- Home shows one daily challenge per game, today’s progress (`n/3`), and streaks.
- Stats shows games played, total points, personal bests, a Swift Charts series of recent scores, and the last 10 sessions. Empty state until the first recorded run.
- Map drops a marker per session (mode and score). Selecting a marker shows the date and coordinate.
- Settings can reset stats, daily challenges, or level progress (level 1 stays open), and can turn the daily reminder on or off.

## Known limitations

- **Quiz Rush level 10 is stored as level 9.** In `quizRushLevels`, the last config uses `number: 9`, the same as the level before it. Both share the id `quizRush-9`, so the level grid can treat them as the same row, and stars for “level 10” can collide with level 9.
- **One profile, shared saves.** The name is a label. Sessions, stars, and daily streaks are not keyed by player. Changing the name does not start a fresh record book.
- **`UserDefaults` only.** Session history grows without a cap. There is no iCloud sync, export, or migration path. A failed decode of `gameSessions` returns an empty list.
- **Zero scores are dropped** for Tap Frenzy and Light It Up (`score > 0`). A finished round at 0 does not appear in Stats, on the map, or toward the daily target. Quiz Rush still records a 0.
- **Global high-score keys sit beside per-level records.** Tap Frenzy and Light It Up result screens read `HighestScore` and `LightItUpHighestScore`, which are not per level. Level select uses `LevelProgressStore`, so the two “best” numbers can disagree.
- **Location fallback looks like a real pin.** Denied or unavailable location saves Colombo (`6.9271, 79.8612`). Many sessions then stack on one marker. Updates use best accuracy for the whole session and are not stopped when the player leaves a game.
- **Quiz Rush needs the network.** There is no offline question bank. The request does not send a difficulty or category, so a “hard” level can still receive easy trivia. Open Trivia DB rate limits and non-200 payloads surface as a generic load failure. HTML decoding covers a fixed entity list and may leave rare entities intact.
- **Music and effects are missing from the project tree.** `AudioManager` expects bundle files such as `menu_theme.wav` and `sfx_tap.wav`. With those files absent, playback logs a missing-file message and the games stay silent.
- **Timers are `Timer` / `Task` loops inside the view.** Leaving a Tap Frenzy or Light It Up round without the game-over path can leave a scheduled timer running until the view disappears and invalidates it. They do not use a single game clock, so backgrounding the app can desync the countdown.
- **The daily reminder clears every pending notification** when it is rescheduled, including any future local notifications this app might add.
- **Deployment target is iOS 26.2.** The project will not run on older systems.
- **No automated tests.** Stores, star math, streak day-rollover, and trivia decoding are not covered.
- **Copy in `Const` still has typos** that reach the UI (`Archade`, `colpleted`, `permenetly`, `lvel`, `hort by`).

## Reflection

This module started as a single tap game and grew into a small arcade. The useful split was keeping **rules** (`GameLevelConfig` and the three `*LevelSettings` types) separate from **screens**. Once a level was a data value — duration, grid size, star bands, world — Home, the level grid, daily targets, and the result screen could all read the same mode without each game inventing its own progress system.

SwiftUI navigation carried more of the product than I expected. `NavigationStack` plus a `GameLevelRoute` was enough to host three games behind one level picker, and the tab store’s reset token was a small fix for a real bug: a pushed level surviving a tab change. Quiz Rush was the right place for a view model. Its state (load, lock, streak, hint budget, per-question timer) does not belong in `body`. Tap Frenzy and Light It Up stayed in the view because their state is a tight input loop; that was faster to build and harder to test.

`UserDefaults` plus `Codable` was the right scope for a coursework app: sessions, stars, and streaks survive a relaunch with no server. It also set the ceiling. There is no player partition, no history limit, and two high-score systems. Singletons (`SessionStore`, `LevelProgressStore`, `AudioManager`, `LocationService`) made call sites short and made those types awkward to substitute. A later version would pass stores in, or hide them behind small protocols, before adding tests around unlock rules and the day-change streak logic.

The Open Trivia DB integration is the feature that feels least owned. Decoding HTML entities, hint tiers, and the speed bonus are local work, but the questions, difficulty, and offline behaviour are whatever the API returns that minute. A short cached bank, chosen by level difficulty, would make Quiz Rush as predictable as the other two games.

Location and notifications were the clearest “device API” outcomes: a When-In-Use prompt, a map of past runs, and a calendar trigger the player can turn off. The Colombo fallback was a convenience that weakens the map. Recording “no location” as an absent pin would be more honest than a default coordinate.

What I would change first, in order: fix the duplicate Quiz Rush level number, stop writing a fake coordinate, bundle the audio files the manager already names, and key progress by player. The arcade loop — play, stars, unlock, daily target, see it on a chart and a map — is already the shape of the app. Those four fixes would make that loop trustworthy.
