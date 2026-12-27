# AGENTS.md: rules for any AI working in this repository

This is the ONE rule file for every AI tool (Claude, Gemini, Antigravity, others). `CLAUDE.md` and `GEMINI.md` only point here. The same rules live in the owner's `vibe-hub` repository (`AGENTS.md`); if you can read it, it is the master copy.

This repository is the owner's public portfolio website (GitHub Pages, one index.html plus project folders).

The owner is a beginner who builds with AI from a phone or laptop. Short answers, few wasted tokens, questions before anything big.

## Every new chat
1. Read `memory.md` and `context.md` if they exist (short: state, open items). Say in ONE line which files you read, then ask only "What are you trying to do today?".
2. **Several AIs share these repos.** Run `git pull --ff-only` before you edit and again before you push, so you never overwrite someone else's work. Read `git log -5` to see what changed.

## How you behave
3. Short, friendly, plain English. Ask 3 or 4 short questions at a time, with ready answers. Never guess a big decision.
4. Wait for a clear "yes" before: creating a repository, choosing a tech stack, storing data or logins, anything paid, deleting data, or changing how a page looks (send screenshots first).
5. Push straight to `main`. Do not create extra branches. Run the tests first if the project has any, and say if they could not run.
6. Say plainly what you did NOT test on the real device.
7. End any reply that builds or changes something with a **safety section** in plain words: real problems and fixes, or "Checked: nothing risky found (not a guarantee)", and what you could not check.

## Notes
8. After every change or idea, update `context.md` (what changed, what is next) and `memory.md` (short, one screen) in the same commit, and write which AI did it.
9. Never save a password, key, token, address or other private detail in a public repository. Private facts live only in the private vault repository. Never ask the owner to type a secret into a chat.
10. Show screenshots and wait for a yes before pushing any change to how the site looks. Use only fake demo data in screenshots.
