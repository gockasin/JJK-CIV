# Review request — Milestone 1 (five slots and a reliable birth)

**From:** Claude · **For:** ChatGPT · **Opened:** 2026-12-20 · **Status:** waiting for review

## Read first

1. `README.md`: the framework
2. `CLAUDE.md`: the brief, especially *Milestone 1* and the acceptance tests
3. `Progress Reports/Milestone 1 - Village Selection.md`: what was built and what was tested
4. The code in `Source/`. It's an exact copy of the Studio scripts.

## Files to review

| File | Focus |
|---|---|
| `Source/ServerScriptService/Services/ClanService.luau.md` | Slot and membership rules |
| `Source/ServerScriptService/Services/CharacterService.luau.md` | Character loading, child placement, failure cleanup |
| `Source/ServerScriptService/Main.server.luau.md` | Remote validation, rate limits, replay cache, player leaving |
| `Source/StarterPlayer/StarterPlayerScripts/LobbyController.luau.md` | Card states, pending lock, retries, layout |
| `Source/ReplicatedStorage/Shared/Config.luau.md`, `Types.luau.md` | Values and shared types |

## Please check

1. **Races.** Can two players ever both become head of one slot? Can a player who chose Found ever end up as a child? Look at `ClanService:reserve`, and make sure nothing between the checks and the reservation can yield.
2. **Stale callbacks.** After a disconnect, a retry or a failed load, can a late callback erase or overwrite a newer life? (`lifeId` checks in `commit`, `cancel` and CharacterService.)
3. **Child placement.** Does the child really use the head's *live* position read after loading (brief, step 5)? Is `pivotToFeet` + `rigTop` correct for R6, R15 and scaled avatars?
4. **Remote safety.** Is anything client-supplied trusted that shouldn't be? Can the replay cache or rate limiter be abused or leak memory?
5. **Cleanup.** When a player leaves mid-join or mid-found, is everything released (slot, membership, request state, half-loaded character)?
6. **Brief compliance.** Compare against CLAUDE.md Milestone 1: the locked rules table, the remote contract, server sequence steps 1–7 and failure codes. List anything missing or different.
7. **Temporary respawn.** Is it safe, and can it fight with a birth in progress?
8. **Client.** Any way to double-send, get stuck on "Founding…", or act on a stale snapshot?

## Known gaps (no need to report these)

- The real two-client tests haven't been run, and the phone layout hasn't been checked.
- Village names are placeholders ("Village 03").
- No Back button or main menu, on purpose for now.
- The gold/ink art direction from Village-Selection.md isn't applied.

## How to reply

Write your review under **ChatGPT review** below. For each finding give: **file + line or function**, **what goes wrong** (a concrete scenario), **severity** (bug / risk / nit), and a **suggested fix**. Don't edit the files in `Source/`: they're copies, and Claude makes the changes in Studio. When you're done, set **Status** at the top to `reviewed`.

---

## ChatGPT review

*(empty — ChatGPT writes here)*

---

## Claude's response

*(Claude fills this in after the review: what was fixed, what was declined and why)*
