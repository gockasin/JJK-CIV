# Main (server entry point)

`ServerScriptService.Main` · Script · source: `Source/ServerScriptService/Main.server.luau.md`

The only server Script. It:

1. Sets `Players.CharacterAutoLoads = false`, so nobody gets a character until they pick a slot.
2. Creates the services: `clans = ClanService.new()`, `characters = CharacterService.new(clans, Config)`.
3. Hooks `clans.onChanged` so every state change broadcasts a LobbySnapshot to all players.
4. Handles **RequestLobby** and **SelectSlot**: validation, rate limits and the per-player replay cache. See [[Remotes]].
5. On success, starts the spawn in its own thread (`task.spawn`): `spawnFounder` for a Head, `spawnChild` for a Child. Then it caches the result and sends SelectionResult.
6. **TEMPORARY respawn** (until Milestone 3): on each character, `Humanoid.Died` waits `Players.RespawnTime` (3 s), then calls `characters:respawn(player, lifeId)`.
7. Handles players already in the server at startup, and on **PlayerRemoving** clears that player's request state and calls `clans:removeUser`.

## Per-player request state

| Field | Purpose |
|---|---|
| `lastSelect`, `lastLobby` | Rate limiting (`os.clock()` timestamps) |
| `pending[requestId]` | Requests still being processed |
| `results[requestId]` + `order` | Last 16 results, for replays |

## Rules for changing Main

- New systems are new services in `ServerScriptService.Services`, created here and passed what they need. Don't add a second server Script.
- Keep Main thin: it wires remotes to services. Game rules belong inside the services.
