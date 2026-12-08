# COOL Christmas Game Night

A standalone, responsive Christmas-themed party game for three teams. Open `index.html` in a modern browser. No dependencies, build step, API key, or server required.

## GitHub Pages deployment
1. Create a GitHub repository (public, or a private repository with an eligible GitHub Pages plan).
2. Upload `index.html` and this README at the root of the repository, then commit.
3. In repository Settings → Pages, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Open the Pages URL shown by GitHub once deployment completes. For a normal project site, it is typically `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Hosting a game
- Edit the three team names and select the starting team.
- Jeopardy: any unused tile can be selected from the start. Award points to the first correct team, which then chooses the next tile. If nobody answers correctly, control rotates. Play 12 questions or end at 15 minutes.
- Pictionary and Charades: three challenges each. Select a category before the first challenge; the previous game's highest-scoring team has first choice. Reveal the secret prompt only to the representatives, then hide it. Select teams in finishing order and save scores (500/300/100; no correct answer = 0).
- The final screen ranks cumulative scores. For ties, the MC can conduct a sudden-death question.
- The MC controls all time limits manually. Pause projection or turn the host screen away when revealing secret prompts. This is a single-device game, not a networked multiplayer app.
- Progress is stored locally in the browser where supported. Restart clears scores and team names after confirmation. No server-side data is stored.

See `COOL_Christmas_Game_AI_Handoff.md` (in this repository) for the full specification and source.
