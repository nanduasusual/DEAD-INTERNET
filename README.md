# DEAD INTERNET — AFTERNET

A desktop-first psychological mystery game. You connect to an abandoned network, question six digital identities, recover evidence, compare contradictory memories, and decide what the network is preserving.

## Play
Open `index.html` in a modern browser. No build step, package manager, server, API key, or paid service is required.

## Features
- Cinematic connection / recovery boot sequence
- Six distinct NPCs with authored personalities and branching topic responses
- Conversation history and local session persistence
- Eight recoverable evidence fragments
- Deduction board with six hypotheses to evaluate
- Network event log and investigation timeline
- Three final hypotheses, including a hidden identity conclusion
- Responsive layout; designed primarily for desktop
- LocalStorage save; no personal data is transmitted

## Controls
Use the left navigation to switch between Overview, Active Accounts, Messages, Evidence, Deduction Board, Timeline, and Final Protocol. Select an account to chat. Use suggested questions or type your own.

## Deployment (GitHub Pages)
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select `main` and `/(root)`, then Save.
4. Wait for the Pages deployment and open the published URL.

## Tech
Vanilla HTML, CSS, and JavaScript. Google Fonts are optional; the game falls back to system fonts. All game logic runs locally.

## Note on NPC intelligence
NPC conversations use authored dialogue, topic matching, flags, and saved state. They are not live generative AI agents. This keeps the game playable offline and avoids external API keys.

## Project
**Title:** DEAD INTERNET  
**In-world interface:** AFTERNET  
**Genre:** Psychological mystery / narrative investigation  
**Build:** 1.0.0
