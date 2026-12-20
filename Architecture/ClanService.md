# ClanService

`ServerScriptService.Services.ClanService` · ModuleScript · source: `Source/ServerScriptService/Services/ClanService.luau.md`

Owns the five slots and every player's life. **Only ClanService changes leadership or membership.** The records are described on [[Data Model]].

## Design rules

- **Never yields.** Every method runs start to finish without waiting, so checking a slot and reserving it can't be interrupted by another player.
- **Works on UserIds, not Player objects.** It can be tested without real players (see *Testing* below).
- **Calls `onChanged` after every change.** [[Main]] uses it to broadcast snapshots.

## Methods

| Method | What it does |
|---|---|
| `ClanService.new()` | Five Empty slots, version 1. |
| `reserve(userId, name, slotId, intent, expectedVersion)` → `code, life?` | The only way to get a life. Checks: no existing life, version matches, intent fits the status. Found: slot → Loading, new villageId, life Head at 25. Join: slot must be Active, life Child at 0, added to members. |
| `commit(userId, lifeId)` → `bool` | Character is placed: life → Alive. A Head's slot → Active (version +1). Returns false if the life is no longer current. |
| `cancel(userId, lifeId)` | A birth failed: removes only that life. Does nothing if a newer life exists. A cancelled founder reopens the slot. |
| `removeUser(userId)` | Player left. Head with members left → Unavailable. Head alone → slot released. Last member of an Unavailable slot → released. |
| `getCards()` | Public card list for snapshots. |
| `getSlot(slotId)`, `getLife(userId)`, `isLifeCurrent(userId, lifeId)` | Reads. |
| `toOwnLife(life)` | The owner-only view sent with SelectionResult. |

## Testing

Logic tests run in Edit mode by cloning the module and calling it with made-up UserIds. The Milestone 1 tests are listed in [[Milestone 1 - Village Selection]].
