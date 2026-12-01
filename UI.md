# UI.md — Android Chess Visual Design System

**Direction:** Premium dark navy, restrained gold, classic wooden chessboard. **Framework:** Kotlin + Jetpack Compose + Material 3.

## Authority
This is the visual authority. `GAME_SPEC.md` governs product behaviour; `CLAUDE.md` governs engineering; `DEVELOPMENT_PLAN.md` governs phases. Preserve product behaviour if a visual conflict arises and ask before material changes.

## Identity and tokens
Suggested palette:
- Background `#101827`
- Surface `#182438`
- Elevated surface `#202F45`
- Gold `#D6AD55`
- Muted gold `#A9853D`
- Primary text `#F5F1E8`
- Secondary text `#AAB5C5`
- Light wood `#E8D3AE`
- Dark wood `#9A6946`
- Legal move marker `#385D48`
Centralize tokens in the Compose theme. Gold is an accent, not a large-area fill. Check contrast on devices.

## Typography and spacing
Use readable sans-serif, tabular numerals for clocks, restrained hierarchy (app title 28–32sp, screen title 24sp, section 18–20sp, body 14–16sp). Use a 4dp spacing scale. Touch targets ideally at least 48dp. Respect font scaling.

## Navigation
Exactly three main areas: Home, Game, Settings. Game Progress is an in-Home section, panel or sheet. Use dialogs/sheets for setup, promotion, confirmations and results. Avoid a fourth top-level destination.

## Home
Show app identity, prominent Play vs Computer, secondary Play with Friend, Game Progress and Settings. Deep navy background, gold primary action, restrained surfaces. No ad on launch.
- Computer setup: Easy/Medium/Hard, White/Black, time control.
- Friend setup: time control only; never show difficulty.
- Game Progress opens within Home.

## Game
Prioritize board and clock. Layout: opponent panel/clock, optional captured pieces, square board, player panel/clock, controls/status.
Board is an equal 8×8 grid with consistent licensed piece artwork, square scaling and correct orientation. White-at-bottom by default; if flipped for human Black, preserve coordinates and semantics.
States must distinguish normal, selected, legal destination, legal capture, last move, check, promotion and disabled/bot-thinking. Do not rely on colour alone. Tap-to-select/tap-to-move is mandatory; drag is optional.
Clocks use large tabular numerals; active clock is clear. Controls: New/Restart, Resign, Leave/Home; confirm destructive actions. Result dialog states outcome/reason and offers next action. Never place ads over active play.

## Settings
Show independent Music and Sound Effects switches, clear ON/OFF states and immediate persistence. Optional default timer and board appearance only if approved. Switches must work and be accessible.

## Game Progress
Compact stats and recent-game list; local-only, no implied online rating. Empty state offers Play. PvP results must have a clearly defined perspective.

## Dialogs and motion
Navy elevated surfaces, clear title, short explanation, gold primary action and muted secondary action. Avoid stacked dialogs. Use subtle purposeful transitions only; never delay move/clock updates.

## Responsive/accessibility
Portrait-first, square board, safe insets, no clipping, adaptable narrow screens, font scaling, accessible labels, TalkBack support, sufficient contrast and comfortable targets. Colour is not the sole state signal. Test narrow and larger devices.

## Compose guidance
Central theme tokens and reusable composables. Keep rules/state out of UI. Hoist state to ViewModel. Avoid unnecessary board recomposition. Add previews for Home, Game, Settings and key dialogs; previews do not replace emulator/device tests.

## UI acceptance
- Consistent navy/gold/wood theme and readable contrast.
- Exactly three main areas; Game Progress within Home.
- Home actions work; no launch ad.
- Board square, interactive and accessible; states distinguishable.
- PvBot shows difficulty; PvP does not.
- Clock and game controls are clear.
- Settings switches work and persist.
- Progress is accurate and local.
