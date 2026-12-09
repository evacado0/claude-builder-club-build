README
 · MD
# Schelling Point 🎯
 
A pass-and-play party game about **coordinating without communicating**.
 
Everyone answers the same open-ended question in secret ("Pick a number from 1 to 10", "Where do you meet a stranger in NYC?"). You score a point for every other player who gave the same answer. The goal isn't to be clever. It's to guess what everyone else will guess.
 
The game is named after Thomas Schelling's *focal points* from *The Strategy of Conflict* (1960). Focal points also show up in AI safety: models that can't communicate may still coordinate on shared defaults.
 
## Play
 
Open `index.html` in any browser. There's no install, no server and no dependencies. You can also enable GitHub Pages on this repo and play from your phone.
 
1. Add 2–10 players and choose the number of rounds.
2. Pass the phone around. Each player answers privately.
3. On the reveal, see who matched, the group's focal point, and a note on the classic answer.
4. At the end you get a leaderboard and a **group sync score**.
 
Answers are normalized (case, punctuation, a few aliases such as `12pm` → `noon` and `grand central station` → `grand central terminal`), so near-identical answers count as a match.
 
## Built with
 
Built in one short session with Claude (Claude.ai chat, running Claude Code's agentic tools). It's a single self-contained HTML file with vanilla JS and CSS.
 
