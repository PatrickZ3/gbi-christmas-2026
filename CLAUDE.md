# COOL Christmas Game Night — instructions for Claude

## What this is
A single-page game for a live church/community event: ~20 people, 3 teams, 40 minutes,
run by one MC on one laptop connected to a projector. Three games in order:
Jeopardy → Pictionary → Charades, then a final champion screen.
Full rules and design spec: see `README.md` / the handoff doc.

## Hard rules (do not change)
- Everything stays in ONE file: `index.html` (embedded CSS + vanilla JS).
- No frameworks, no CDN, no external fonts/images, no API calls, no backend, no build step.
  It must work offline and deploy to GitHub Pages as-is.
- Do not change the scoring rules, the question/prompt banks, or the game order
  unless I explicitly ask.
- Keep the colour palette and minimal festive style.

## Before you call any change "done", check every scenario below
Read the code and reason through each one. Fix anything that breaks.

### Jeopardy
- Fresh start: 3 team cards, all 30 tiles clickable (not just Bible).
- Any team can be chosen to start; that team picks any tile.
- Correct answer → that team gets the points AND picks next. Tile can never be replayed.
- Nobody correct → 0 points, control rotates A → B → C → A.
- Closing a question without scoring leaves the tile available.
- Weight Guess: scales render correctly; answers match the explanation maths.
- Memory: instructions → grid → hide → question → reveal shows answer + grid again.
- After 12 scored tiles, remaining tiles are disabled.
- Ending early needs at least 1 scored tile and a confirmation.
- Double-clicking an award button must not score twice.

### Pictionary & Charades
- Category chooser = highest scorer of the PREVIOUS game only; tie → MC picks.
- Prompt hidden by default; reveal/hide works; category locks once a round starts.
- Finishing order scoring 500/300/100, unselected teams 0; MC can deselect/reorder before saving.
- Saving with zero teams selected = everyone gets 0 (allowed).
- Exactly 3 rounds each; Charades formats are Solo, Duo, Reverse.

### Totals, final screen, persistence
- Score cards always equal the sum of all ledger entries.
- Final ranking correct; a tie says "It's a tie!" — never picks a winner arbitrarily.
- Copy results works, with a fallback message if clipboard is blocked.
- Restart asks for confirmation.
- Refreshing the page mid-question or mid-round restores the exact state.
- Corrupted/old localStorage data must not crash the page (fall back to fresh game).
- Team names: empty name falls back to "Team A/B/C"; names with < > & " ' or emoji
  display safely (no HTML injection); long names don't break the layout.

### Live-event realities
- Projector (1920×1080, viewed from the back of a room): text is large and readable.
- Phone (360px wide): all 6 Jeopardy columns still fit and are tappable.
- Keyboard only: every control reachable with Tab, visible focus ring, Enter/Space works.
- Accidental clicks: anything that destroys progress asks for confirmation.
- No console errors in Chrome, Safari, Edge, Firefox.
- Works when opened by double-clicking the file (file://) AND on GitHub Pages.

## How to report back
List what you changed and why, and which scenarios you verified. Flag anything
you couldn't verify (e.g. real projector, real phone).
