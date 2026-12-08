# COOL Christmas Game Night — instructions for Claude

## What this is
A single-page game for a live church/community event: ~20 people, 3 teams by default
(2–6 allowed), 40 minutes, run by one MC on one laptop connected to a projector.
A setup screen, then up to three games in order: Jeopardy → Pictionary → Charades,
then a final champion screen. Section tabs allow switching games freely; a History
tab keeps past game nights.
Full rules and design spec: see `README.md` / the handoff doc.

## Hard rules (do not change)
- Everything stays in ONE file: `index.html` (embedded CSS + vanilla JS).
- No frameworks, no CDN, no external fonts/images, no API calls, no backend, no build step.
  It must work offline and deploy to GitHub Pages as-is.
- Do not change the scoring rules, the question/prompt banks, or the game order
  unless I explicitly ask. (Team count, games played, Jeopardy question limit and
  1st/2nd/3rd points are MC settings on the setup screen; keep their defaults
  3 teams / all games / 12 / 500-300-100.)
- Keep the colour palette and minimal festive style.

## Before you call any change "done", check every scenario below
Read the code and reason through each one. Fix anything that breaks.

### Setup screen
- Fresh start shows setup with defaults: 3 teams, all 3 games, 12 questions, 500/300/100.
- 2–6 teams; name boxes follow the count; Tab between names and typing replaces the name.
- At least one game must be chosen (Start disabled otherwise); number inputs clamp
  (limit 1–30, points 0–5000).
- Edit setup works only until the first points are scored; Restart keeps settings,
  resets names and scores.
- Tabs, section numbers and "Continue to…" buttons follow the chosen games.

### Jeopardy
- After Start (default settings): 3 team cards, all 30 tiles clickable (not just Bible).
- Any team can be chosen to start; that team picks any tile.
- Correct answer → that team gets the points AND picks next. Tile can never be replayed.
- Nobody correct → 0 points, control rotates to the next team in order, wrapping
  around (A → B → C → A with 3 teams; through all teams with more).
- Closing a question without scoring leaves the tile available.
- Weight Guess: scales render correctly; answers match the explanation maths.
- Memory: instructions → grid → hide → question → reveal shows answer + grid again.
- After the question limit (default 12) is reached, remaining tiles are disabled.
- Ending early needs at least 1 scored tile and a confirmation.
- Double-clicking an award button must not score twice.

### Pictionary & Charades
- Category chooser = highest scorer of the PREVIOUS played game only; tie or no
  previous game → MC picks.
- Prompt hidden by default; reveal/hide works; category locks once a round starts.
- Finishing order scoring uses the setup points (default 500/300/100); 4th place or
  lower and unselected teams get 0; MC can deselect/reorder before saving.
- Saving with zero teams selected = everyone gets 0 (allowed).
- Exactly 3 rounds each; Charades formats are Solo, Duo, Reverse.

### Totals, final screen, persistence
- Score cards always equal the sum of all ledger entries.
- Final ranking correct; a tie says "It's a tie!" — never picks a winner arbitrarily.
- Copy results works, with a fallback message if clipboard is blocked.
- Restart asks for confirmation.
- Refreshing the page mid-question or mid-round restores the exact state.
- Corrupted/old localStorage data must not crash the page (fall back to fresh game).
- Team names: empty name falls back to "Team A/B/C…"; names with < > & " ' or emoji
  display safely (no HTML injection); long names don't break the layout.

### History
- The game in progress is auto-saved to History after every score and rename;
  it survives reload and Restart.
- Entries show date, winner/tie (or leader if unfinished), totals, per-game points for
  played games, rounds played. Copy works; delete and Clear all ask for confirmation;
  the game in progress can't be deleted.
- Corrupted History data is ignored without errors.

### Live-event realities
- Projector (1920×1080, viewed from the back of a room): text is large and readable.
- Phone (360px wide): all 6 Jeopardy columns still fit and are tappable; 6 teams fit
  without sideways scrolling.
- Keyboard only: every control reachable with Tab, visible focus ring, Enter/Space works.
- Accidental clicks: anything that destroys progress asks for confirmation.
- No console errors in Chrome, Safari, Edge, Firefox.
- Works when opened by double-clicking the file (file://) AND on GitHub Pages.

## How to report back
List what you changed and why, and which scenarios you verified. Flag anything
you couldn't verify (e.g. real projector, real phone).
