# Architecture overview

How the game's code fits together. Each part has its own note; this page shows how they connect.

## The shape of it

```text
            CLIENT (one per player)                          SERVER (one per game server)
 ┌──────────────────────────────────────┐        ┌───────────────────────────────────────────┐
 │ Client (LocalScript, entry point)    │        │ Main (Script, entry point)                │
 │   └─ LobbyController (ModuleScript)  │        │   ├─ ClanService      slots + membership  │
 │        cards, camera, life label     │        │   └─ CharacterService spawning + placing  │
 └──────────────┬───────────────────────┘        └───────────────┬───────────────────────────┘
                │      ReplicatedStorage.Remotes (RemoteEvents)  │
                │  RequestLobby / SelectSlot  ───────────────►   │
                │  ◄───────────────  LobbySnapshot / SelectionResult
                └──────────── ReplicatedStorage.Shared ──────────┘
                              Config (values) · Types (shapes)
```

- **The server owns all game state.** Clients only ask for things and show what the server sends back. A client never decides its own age, role, head or spawn position.
- **One entry point per side.** `ServerScriptService.Main` on the server, `StarterPlayerScripts.Client` on the client. Everything else is a ModuleScript that an entry point requires.
- **Services are objects created by Main** and passed into each other (`CharacterService.new(clans, Config)`). They never require each other in a circle.
- **Shared code lives in `ReplicatedStorage.Shared`.** Config holds every tunable number and player-facing message; Types holds the record shapes both sides use.

## Explorer map (what exists now)

```text
ReplicatedStorage
  Shared
    Config                 ModuleScript   values + messages            → [[Config and Types]]
    Types                  ModuleScript   shared Luau types            → [[Config and Types]]
  Remotes                  Folder         the four RemoteEvents        → [[Remotes]]
ServerScriptService
  Main                     Script         server entry point           → [[Main]]
  Services
    ClanService            ModuleScript   slots, membership, heads     → [[ClanService]]
    CharacterService       ModuleScript   load, place, respawn         → [[CharacterService]]
ServerStorage
  Templates                Folder         empty (Milestone 2 models)
StarterPlayer
  StarterPlayerScripts
    Client                 LocalScript    client entry point           → [[LobbyController]]
    LobbyController        ModuleScript   Choose your village screen   → [[LobbyController]]
Workspace
  FounderSpawns            Folder         Slot1–Slot5 spawn pads       → [[World]]
  Villages                 Folder         empty (Milestone 2)          → [[World]]
```

Planned for Milestone 2, not built yet: BarrierService, InventoryService, BuildingService (server) and BuildController (client).

## A full round trip: joining a village

1. The client starts, connects its listeners, then fires **RequestLobby**.
2. Main replies with **LobbySnapshot** (revision + five cards) from `ClanService:getCards()`.
3. The player clicks *Join · Age 0*. LobbyController fires **SelectSlot**(requestId, slotId, "Join", version) and locks every card.
4. Main validates the request, then calls `ClanService:reserve(...)`. This does not yield, so nobody else can take the slot between the check and the reservation. Every client gets a fresh snapshot.
5. Main starts `CharacterService:spawnChild(...)` in a new thread. The child's character loads, the head's live position is read again, and the child is placed on top of the head.
6. `ClanService:commit(...)` marks the life Alive. Snapshots go out again.
7. Main fires **SelectionResult**(requestId, "OK", ownLife). The lobby fades out, and the camera and life label switch to the new character.

The records behind all this are on [[Data Model]].
