# CharacterService

`ServerScriptService.Services.CharacterService` · ModuleScript · source: `Source/ServerScriptService/Services/CharacterService.luau.md`

Loads characters and puts them in the right place. It asks [[ClanService]] whether a life is still current before every commit, and never changes membership itself (it only calls `commit` / `cancel`).

## Created with

`CharacterService.new(clans, Config)`

## Public methods

| Method | Result |
|---|---|
| `spawnFounder(player, life)` | Loads the character, puts it on `Workspace.FounderSpawns.Slot<N>`, commits. Returns `OK`, `LOAD_FAILED` (slot reopened) or `STALE`. |
| `spawnChild(player, life)` | Waits its turn in that slot's birth queue, loads the character, **re-reads the head's live position after loading**, checks the space above the head is clear, places the child standing on the head, commits. Returns `OK`, `HEAD_UNAVAILABLE`, `SPAWN_BLOCKED`, `LOAD_FAILED` or `STALE`. |
| `respawn(player, lifeId)` | **TEMPORARY** (until Milestone 3). Reloads the character with the same life and puts it on the village's spawn pad. |

## How placement works

- **Feet height:** `pivotToFeet(model)` = pivot Y − bottom of the bounding box. Placing the pivot at *surface + pivotToFeet* puts the feet exactly on the surface for any avatar size, with no fixed offsets.
- **Child target:** X/Z = the head's HumanoidRootPart, Y = top of the head's bounding box + the child's pivotToFeet. Facing = the head's facing, kept level.
- **Clearance:** `GetPartBoundsInBox` over the child's size above the head. Every player character is ignored and only solid parts count. A hit means `SPAWN_BLOCKED`.
- **Out of play while loading:** the new character's root is anchored right after loading and unanchored once it's placed.
- **One birth at a time per slot:** a simple lock per slotId. It waits up to 20 s, and leaves a 0.25 s gap after each birth.

## Failure handling

`_fail(...)` destroys the half-loaded character, clears `player.Character` and calls `clans:cancel(userId, lifeId)`, which removes only this request's reservation.
