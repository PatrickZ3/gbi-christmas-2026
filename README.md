# COOL Toronto Christmas Game Night

A standalone, responsive Christmas-themed party game for three teams. Open `index.html` in a modern browser. No dependencies, build step, API key, or server required.

## GitHub Pages deployment
1. Create a GitHub repository (public, or a private repository with an eligible GitHub Pages plan).
2. Upload `index.html` and this README at the root of the repository, then commit.
3. In repository Settings → Pages, select **Deploy from a branch**, choose `main` and `/ (root)`, then Save.
4. Open the Pages URL shown by GitHub once deployment completes. For a normal project site, it is typically `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

## Hosting a game
- Setup screen: choose 2–6 teams and their names, which games to play, how many Jeopardy questions (default 12), seconds per Jeopardy question (default 30; 0 turns the timer off) and the Pictionary/Charades points for 1st/2nd/3rd (default 500/300/100), then press Start. Until the first points are scored you can go back with Edit setup.
- In Jeopardy, select the starting team.
- Jeopardy: any unused tile can be selected from the start. Award points to the first correct team, which then chooses the next tile. If nobody answers correctly, control rotates. Play 12 questions or stop at 15 minutes. While a question is open you can click a different tile to switch to it; no need to close it first (it asks first if the answer was already shown).
- Pictionary and Charades: three challenges each. Select a category before revealing the first prompt (it locks once revealed); the previous game's highest-scoring team has first choice. Reveal the secret prompt only to the representatives, then hide it. Select teams in finishing order and save scores (500/300/100; no correct answer = 0).
- Use the tabs at the top (Jeopardy, Pictionary, Charades, 🏆 Results) to switch between games at any time. You don't need to finish a game first, and all scores are kept.
- The Results screen ranks cumulative scores. For ties, the MC can conduct a sudden-death question.
- History tab: every game night is saved automatically (date, teams, points per game, rounds played). Entries can be copied or deleted. History lives only in this browser on this device.
- Each Jeopardy question has a countdown timer in its popup: the MC presses Start after reading the question, and can Pause/Resume or Reset it. The last 5 seconds tick and a buzzer sounds at zero (if sound is on). The timer disappears once the answer is revealed. Pictionary and Charades time limits are still kept by the MC. Pause projection or turn the host screen away when revealing secret prompts. This is a single-device game, not a networked multiplayer app.
- Progress is saved automatically in this browser (local storage), so scores survive a refresh or closing the tab. The line under Restart shows when it last saved. Scores stay on this device and browser only; a private window or clearing site data removes them. Restart clears scores and team names after confirmation. No server-side data is stored.

See `COOL_Christmas_Game_AI_Handoff.md` (in this repository) for the full specification and source.
