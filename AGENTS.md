# Agent instructions

1. Read `README.md` first. It describes the game's existing framework. Don't introduce a new one for something that already exists.
2. The project brief is `CLAUDE.md`. Read it in full and follow it. It applies to every coding agent, not only Claude.

## Reviewing Claude's work (ChatGPT / Codex)

Review requests are in `Under Review/`. For each request whose status is `waiting for review`:

- Read what the request lists, and review the code in `Source/` (exact copies of the Roblox Studio scripts).
- Write your findings in that note's **ChatGPT review** section: file + function or line, a concrete failing scenario, severity (bug / risk / nit), and a suggested fix.
- Don't edit `Source/` files or Claude's sections. Claude applies the fixes in Studio.
- When done, set the request's status to `reviewed`.
