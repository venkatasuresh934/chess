# GAME_SPEC.md — Android Chess

## Document relationships
- `GAME_SPEC.md` defines product scope and behaviour.
- `UI.md` defines visual design and screen presentation.
- `CLAUDE.md` defines Claude Code working and engineering rules.
- `DEVELOPMENT_PLAN.md` defines implementation phases and verified progress.

`GAME_SPEC.md` is the product/behaviour authority. `UI.md` is the visual authority. If they conflict, preserve required product behaviour and ask before material changes.

## Product vision
Build a polished, offline-first Android chess game with Player vs Computer and same-device Player vs Player. Design: premium dark navy, restrained gold accents, classic wooden chessboard.

## Main areas
Exactly three main areas: Home, Game, Settings. Game Progress is an in-Home section/panel/sheet, not a fourth top-level destination.

## Modes
- Player vs Computer: local Stockfish; Easy, Medium, Hard; difficulty shown only here; player chooses White or Black.
- Player vs Player: two people on one device; no bot and no difficulty setting.
- No online play, login or matchmaking in Version 1.0.

## Screens and features
Home: Play vs Computer, Play with Friend, Game Progress, Settings.
Settings: independent Music (default Off) and Sound Effects (default On), persisted locally; default time control 5 minutes.
Game: legal interactive board, player labels, active clock, turn indicator, selection/legal move/last move/check highlights, restart/resign and result handling.

## Chess correctness
Use a maintained, compatible chess-rules library as the authority. Support legal moves, check/checkmate, stalemate, castling, en passant, all four promotions, repetition and move-count draws, insufficient material, resignation and timeout. Preserve full position state. Never use movement-only rules.

## Bot
Use a locally available Stockfish engine via UCI, off the main thread. Validate engine moves against the rules library. Verify exact Android ABI support, engine options and GPL obligations before release. Handle cancellation, errors and shutdown.

## Timer
Options: no timer, 3, 5, 10, 15 minutes per player; default 5. Use monotonic time, switch after a legal move, stop at game end, handle lifecycle/restoration and correct timeout draw cases.

## Game Progress
Store completed results locally. Show total games, wins/losses/draws and mode-specific results; do not imply online rating. Define perspective clearly for local PvP.

## Ads
AdMob interstitial after every two completed games (2, 4, 6...). No launch ads, no ads during active games. Count each completed game once across both modes; persist counter. If unavailable/offline/fails, skip without blocking play. Use test IDs in development and review consent/privacy/Play policies.

## Design
Follow `UI.md`: deep navy, muted gold, warm off-white, classic wooden board, readable accessible controls and consistent Compose theme tokens.

## Technical baseline
Kotlin, Jetpack Compose, Material 3, ViewModel/unidirectional state, coroutines/Flow, DataStore; Room or justified local storage for history. Separate UI, rules, game controller, engine, timer, repositories, audio and ads.

## Non-goals
No online multiplayer, accounts, chat, leaderboards, cloud sync, purchases, lessons, puzzles, tournament mode or unapproved extra features.

## Definition of Done
All modes and rules work offline; bot difficulties are tested; timer and settings persist correctly; progress is accurate; ads obey frequency and never interrupt play; release build is tested on a real device; licences/privacy are reviewed.

## Decisions requiring confirmation
Final app name/package ID, min SDK, rules library/licence, Stockfish build/licence approach, unfinished-game restoration, PvP result perspective, licensed assets, and production ad IDs.
