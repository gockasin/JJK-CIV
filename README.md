# Jujutsu Civilization — README

**Read this before changing anything.** It describes the framework the game already has, so new work builds on it instead of adding a second way of doing the same thing. Claude and ChatGPT/Codex both start here.

## The framework in one minute

- **Roblox Studio place:** *JJK CIV* (placeId 118433965273050). The code lives in Studio. `Source/` in this vault is a copy, re-exported after every change.
- **Server-authoritative.** The server owns all game state. Clients send requests and show what the server sends back.
- **One entry point per side:** `ServerScriptService.Main` (server) and `StarterPlayerScripts.Client` (client). Everything else is a ModuleScript.
- **Services** (`ServerScriptService.Services.*`) are objects created in Main with `Service.new(deps…)`, and receive the other services they need. No circular requires, and no globals.
- **Controllers** (`StarterPlayerScripts.*Controller`) own one piece of client UI or input. Client creates them.
- **Remotes** are RemoteEvents in `ReplicatedStorage.Remotes`. Every client→server request is validated on the server, and retried requests carry a requestId so a retry never acts twice.
- **Shared** values and types live in `ReplicatedStorage.Shared` (`Config`, `Types`). All tunable numbers and player-facing text go in Config.
- **State changes never yield.** Check and change state in one step (see ClanService), and run slow work (loading characters) afterwards, rechecking with an id (`lifeId`) before committing.
- **`--!strict`** at the top of every new module.

Full details: [[Overview]].

## What exists (and what to reuse)

| Need | Use this — don't rebuild it |
|---|---|
| Who is in which village, who is head, slot state | [[ClanService]] (the only thing that changes membership) |
| Loading or placing a character, spawn rules | [[CharacterService]] |
| A new client→server action | Same pattern as SelectSlot: validate, rate-limit, requestId replay cache ([[Remotes]]) |
| A tuning number or UI message | [[Config and Types]] |
| Telling clients about slot changes | `clans.onChanged` → LobbySnapshot broadcast ([[Main]]) |
| The start screen | [[LobbyController]] |
| Spawn pads, map folders | [[World]] |

Records (Slot, Life, Card, OwnLife) are on [[Data Model]].

## Status

- **Milestone 1** (five slots, reliable birth): built → [[Milestone 1 - Village Selection]]
- **Milestone 2** (Barrier, stations, test economy): not started. Planned modules: BarrierService, InventoryService, BuildingService, BuildController.
- **Temporary code:** respawn on death (`CharacterService.respawn`, Main `onCharacterAdded`), to be replaced in Milestone 3.

History: [[Changelog]].

## Vault map

| Folder | What goes there |
|---|---|
| `README.md` | This page. Update it whenever the framework changes. |
| `CLAUDE.md` | The build brief: game rules, milestones, acceptance tests. |
| `AGENTS.md` | Points other AI agents to CLAUDE.md and this README. |
| `Architecture/` | One note per script or system: what it owns, its methods, its rules. |
| `Source/` | Copies of every Studio script as notes (`Name.luau.md`, code in a lua block), laid out like the Explorer. Studio is the source of truth. |
| `Progress Reports/` | One report per milestone (what was built, test results, open decisions) and the Changelog. |
| `Under Review/` | Review requests for ChatGPT: what to review, plus ChatGPT's findings. |
| `Design/` | Game design document and UI specs. |

## Rules for every change

1. Read this README and the Architecture notes for the area you touch.
2. Extend existing services and patterns. If something new really is needed, explain why in the progress report and add it here.
3. The vault is updated **only when the developer asks**. Then, for the Studio scripts that changed: re-export them to `Source/`, update the matching Architecture note, and update this README if the framework changed.
4. When a milestone or large change is done: write or update its report in `Progress Reports/`, add a line to the Changelog, and open a review request in `Under Review/`.
