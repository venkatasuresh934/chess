# DEVELOPMENT_PLAN.md — Android Chess Roadmap

## Document responsibilities
- `GAME_SPEC.md`: product requirements and behaviour.
- `UI.md`: visual system, layouts, accessibility and UI acceptance.
- `CLAUDE.md`: permanent Claude Code workflow and engineering rules.
- `DEVELOPMENT_PLAN.md`: phases, acceptance criteria and verified progress.
Update all affected documents together after an approved requirement change.

## How to use
Proceed phase by phase. Claude Code reads all four documents before each task. Build and test after each phase. Do not mark a phase complete without evidence.

## Phase 0 — Environment inspection
- [x] Inspect OS, disk, JDK, Android Studio, SDK, Gradle wrapper, Git and Claude Code access.
- [x] Confirm emulator or physical device.
- [x] Record actual versions and baseline build status.
Acceptance: environment report; no user changes lost; baseline launches.

Environment record (2026-12-01): Windows 11 26300, i7-8665U (4c/8t), 16 GB RAM, 282 GB free.
Android Studio 2026.2.2 (AI-262.10968.63), Oracle JDK 25.0.2 LTS (Studio JBR 25.0.4),
Git 2.53.0, Gradle wrapper 9.6.0 (cached, sha256-pinned), AGP 9.5.3, Kotlin 2.2.10,
Compose BOM 2026.02.01. SDK at `%LOCALAPPDATA%\Android\Sdk`: platforms 34, 35, 37.0;
build-tools 35.0.1, 36.0.0; platform-tools 37.0.3; cmdline-tools latest; NDK 28.1.13356709;
CMake 3.10.2.4988404; licences accepted. Emulator 37.3.10 with WHPX usable; AVD `Pixel_6`
(API 35, x86_64, 4 cores, 2 GB RAM, 10 GB data); only system image installed is
`android-35/google_apis/x86_64`. No physical device attached. Repository at inspection held the
stock "Empty Activity (Compose)" template, package `com.suresh.chess_game`, minSdk 24,
targetSdk 37. Verified: Gradle **BUILD SUCCESSFUL in 3s** with `assembleDebug`, APK at
`app/build/outputs/apk/debug/app-debug.apk` built successfully. **Launched on Pixel_6 (API 35)
from Android Studio, 2026-12-01, shows placeholder screen.** 36 tasks, all up-to-date,
configuration cache reused.

## Phase 1 — Project baseline
- [x] Create/inspect Kotlin + Compose Android project.
- [x] Confirm package ID and min SDK based on target/dependencies.
- [x] Use compatible wrapper/AGP/Kotlin versions.
- [x] Add Git ignore and all four Markdown docs at repository root.
- [x] Build and launch.
Acceptance: clean baseline build and understood Git status.

Decisions recorded (2026-12-02):
- App display name: **ManaChess** (was "chess_game")
- Package ID: **com.suresh.chess** (was "com.suresh.chess_game")
- minSdk: **24** (kept)
- Build verified: **BUILD SUCCESSFUL in 1m 35s** (19 executed, 17 up-to-date, config cache stored)
- Package name in merged manifest: `com.suresh.chess`
- Launch verified: **Pixel_6 (API 35) shows "ManaChess" app with new package**

## Phase 2 — Architecture and UI foundation
- [ ] Establish navigation and package boundaries.
- [ ] Implement UI tokens and reusable components from `UI.md`.
- [ ] Implement exactly Home, Game and Settings; keep Game Progress within Home.
- [ ] Build responsive portrait layouts and system insets.
- [ ] Add previews for main screens/key dialogs where practical.
- [ ] Verify against `UI.md` checklist.
Acceptance: navigation and design foundation consistent with UI.md.

## Phase 3 — Chess rules dependency
- [ ] Compare maintained Android/JVM chess libraries, API, tests and licences.
- [ ] Prototype legal moves, FEN/PGN and special rules.
- [ ] Test castling, en passant, promotion, check/mate, stalemate and draw rules.
- [ ] Record exact dependency/version/licence; ask before material trade-off.
Acceptance: authoritative rules dependency works and tests pass.

## Phase 4 — Interactive board
- [ ] Render 8×8 board and licensed pieces.
- [ ] Tap-to-select/tap-to-move, legal destinations, last move and check.
- [ ] Handle promotion and terminal states.
- [ ] Add domain and UI tests.
Acceptance: legal human-vs-human game, including special moves.

## Phase 5 — Local Player vs Player
- [ ] Setup, side-to-move, restart/resign confirmation and result recording.
- [ ] Ensure no Stockfish or difficulty selection.
Acceptance: complete offline same-device games and correct results.

## Phase 6 — Stockfish
- [ ] Verify exact Android build, ABIs, UCI options and GPL obligations.
- [ ] Implement isolated engine adapter, async work, cancellation and cleanup.
- [ ] Validate engine output against rules state.
Acceptance: engine runs on target device, returns legal moves, no UI freeze; licence approach documented.

## Phase 7 — Player vs Bot
- [ ] Add Easy/Medium/Hard and White/Black setup.
- [ ] Bot opens when human chooses Black.
- [ ] Calibrate difficulty through actual games.
- [ ] Handle thinking state, stale responses and engine failures.
Acceptance: all difficulties playable and PvP remains independent.

## Phase 8 — Clocks
- [ ] No timer, 3/5/10/15 minutes; default 5.
- [ ] Monotonic clock, correct switching, lifecycle and timeout handling.
Acceptance: verified accuracy, no duplicate timeout or negative time.

## Phase 9 — Settings and progress
- [ ] Music and sound effects toggles; licensed audio.
- [ ] Persist preferences and completed-game history.
- [ ] Implement local Game Progress and accurate results.
Acceptance: settings/history survive restart and remain local.

## Phase 10 — Ads
- [ ] Integrate AdMob with test IDs.
- [ ] Count completed games once; persist count.
- [ ] Interstitial after games 2, 4, 6...; never on launch or during play.
- [ ] Skip on offline/unavailable/failure; review consent/privacy.
Acceptance: frequency verified and failure never blocks play.

## Phase 11 — QA
- [ ] Unit, engine, timer, persistence, navigation and end-to-end tests.
- [ ] Airplane mode, ad failure, lifecycle and different screen sizes.
- [ ] Accessibility and performance review.
- [ ] Verify UI.md acceptance checklist.
Acceptance: no known critical/high defects; final clean build and evidence recorded.

## Phase 12 — Release
- [ ] Final app name/icon/version and package ID.
- [ ] Licence notices, privacy and Data safety review.
- [ ] Secure release signing; never commit keys.
- [ ] Generate signed APK; AAB if publishing.
- [ ] Install and test release on real device.
Acceptance: verified release artifact and secure credentials.

## Suggested Git milestones
Use clear commits after stable tested milestones. Never commit secrets or push unless asked.

## Status tracker
| Phase | Status | Evidence |
|---|---|---|
| 0. Environment | Complete | Build verified; launched on Pixel_6 (API 35) from Android Studio, 2026-12-01, shows placeholder screen. |
| 1. Project baseline | Complete | App renamed to ManaChess, package changed to com.suresh.chess, minSdk 24 kept. Build BUILD SUCCESSFUL in 1m 35s. Launched on Pixel_6. |
| 2. Architecture/UI | Not started | |
| 3. Rules dependency | Not started | |
| 4. Interactive board | Not started | |
| 5. PvP | Not started | |
| 6. Stockfish | Not started | |
| 7. PvBot | Not started | |
| 8. Clocks | Not started | |
| 9. Settings/progress | Not started | |
| 10. Ads | Not started | |
| 11. QA | Not started | |
| 12. Release | Not started | |

Status values: Not started / In progress / Blocked / Complete. Complete requires acceptance evidence.
