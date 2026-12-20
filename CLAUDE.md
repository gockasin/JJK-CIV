# Jujutsu Civilization — Roblox build brief for Claude

**Companion to Game Design v0.2 · Platform Roblox Studio · Language Luau**

## Start here

You are implementing a multiplayer civilization game. Start with **Milestone 1 only** unless the developer names another milestone. Deliver a working piece of the game that two players can test. Keep the existing project structure where possible.

1. Inspect the available place, scripts, project mapping and dependencies. State what you can actually access. If the project is empty, use the Studio layout below and simple placeholder geometry.
2. Summarize the milestone in three lines. Identify the scripts you will touch and the multiplayer behavior you will prove.
3. Implement the whole milestone. With file access, edit the project directly. With chat access only, give complete scripts, their exact Explorer paths, instance types and any Studio setup. Never claim to have edited a place you cannot access.
4. Run available checks. Report **passed**, **failed** and **not run** separately. Give short Studio reproduction steps and expected results for anything you could not run.
5. Stop at the requested milestone. Keep unrelated systems and player data intact. Leave a short handoff with changed paths, outstanding decisions and the next playable goal.

## Vault rules (always)

This folder is the project's Obsidian vault. **Only change the vault when the developer asks you to** ("update the vault"). Then bring everything up to date with rules 2–4.

1. **Read `README.md` first, every session.** It describes the framework that already exists. Reuse its services, remotes pattern and Config instead of adding a new framework for the same job.
2. **Studio script changes:** re-export the changed scripts to `Source/` as `Name.luau.md` notes (code in a lua block, laid out like the Explorer), update the matching note in `Architecture/`, and update `README.md` if the framework changed.
3. **After a milestone or large change:** write or update its report in `Progress Reports/` (what was built, tests as passed / failed / not run, open decisions) and add a line to `Progress Reports/Changelog.md`.
4. **Then open a review request** in `Under Review/` for ChatGPT: what to read, which files, and what specifically to check, with empty *ChatGPT review* and *Claude's response* sections. Once ChatGPT has reviewed, fix or answer each finding and fill in *Claude's response*.

## The game in one minute

The first player selects Slot 3, becomes a 25-year-old Clan Head and places a Barrier beside a grove. They walk into the trees. A second player selects Slot 3 and appears at age 0 directly on top of the founder in the grove. They gather wood together, open the chest, make tools and finish a gate. Later they upgrade the Barrier to enclose more land.

**The first success is two people building one village.** Design the opening around finding each other and choosing a shared project. Combat, rarity rolls and endgame content can wait.

### Locked rules

| Decision | Required behavior |
|---|---|
| Server lobby | Exactly five shared clan slots per running server. Each represents one possible civilization. Five limits the number of Clan Heads, not the number of players. |
| Empty slot | Selecting it immediately makes the player its Clan Head at age **25**. Only this head can place the founding Barrier. |
| Occupied slot | Selecting it joins that civilization as a child at age **0**. No second family picker or separate role selection. |
| Birth position | Spawn directly above the current Clan Head at their live position, even before a Barrier exists. Never silently substitute the Barrier, a random spawn or a nearby offset. |
| Barrier | The town hall. Placement gives the clan a workbench, shared chest, upgrade altar and building blueprint board together. |
| Progress | Children can help gather and build immediately. Village members share projects and expand their settlement together. |

Treat this table as authoritative if an older draft conflicts. Keep ages 0 and 25 separate from the adjustable aging rate. Do not introduce age 12, personal save slots or paid founder access.

### Prototype choices that can change

Use server-local villages for the first build. Keep each village for the lifetime of that server. No cross-server clan ownership or permanent currency. If a head disconnects with members remaining, temporarily mark that slot unavailable for births and preserve the village. If no members remain, release the slot and clean up its village. Treat succession, reconnect grace and permanent abandonment as open design decisions before release.

## Milestone 1 — Five slots and a reliable birth

### Player experience

Show five large cards before character creation. An empty card reads **Found clan · Age 25**. An occupied card shows the head’s display name, member count and **Join as child · Age 0**. A temporarily unavailable head gets a disabled card with a reason. Keep all five visible or scrollable on a phone. Use text as well as color.

Use one tap or click per choice. While waiting, show progress and block duplicate presses. On a stale choice, refresh the cards and let the player choose again. A player intending to found a clan must never become someone else’s child because they lost a race.

### Roblox Studio layout

Use this as an Explorer map. Create the modules needed for the current milestone only. If a Rojo project already exists, follow its mapping. A plain Studio project needs no package manager.

```text
ReplicatedStorage
  Shared
    Types                  ModuleScript   Public Luau types
    Config                 ModuleScript   Shared display and tuning values
  Remotes
    RequestLobby           RemoteEvent    Client → server
    SelectSlot             RemoteEvent    Client → server
    LobbySnapshot          RemoteEvent    Server → client
    SelectionResult        RemoteEvent    Server → client
ServerScriptService
  Main                     Script         Initialize services and connect events
  Services
    ClanService            ModuleScript   Slots, membership and head identity
    CharacterService       ModuleScript   Loading, spawn position and life state
    BarrierService         ModuleScript   Placement, stations, upgrades and fuel
    InventoryService       ModuleScript   Items, transfers and crafting
    BuildingService        ModuleScript   Plans, contributions and completion
ServerStorage
  Templates                Folder         Authoritative Barrier and building models
StarterPlayer
  StarterPlayerScripts
    Client                 LocalScript    Connect listeners, then request state
    LobbyController        ModuleScript   Cards, camera, pending and retry UI
    BuildController        ModuleScript   Local preview, rotate, confirm and cancel
Workspace
  FounderSpawns            Folder         Authored starting markers
  Villages                 Folder         Server-created village models
```

Use one server entry point and one client entry point. Use `--!strict` for new Luau modules. Pass dependencies into services, avoid circular requires and clean up connections when players or characters leave. Keep the **Clan Head** leadership role separate from a resident’s job.

### State and ownership

| Record | Server-owned fields | Visible to |
|---|---|---|
| Slot | slotId 1–5, version, status, headUserId, memberUserIds, villageId | Everyone sees a summary with head name and count. |
| Life | userId, slotId, role, age, spawnState, lifeId, job | Owner sees their life. Share only information needed by others. |
| Village | villageId, slotId, anchor, level, charge, chest, projects | Members see resources. Other players see world geometry. |
| Project | projectId, villageId, blueprintId, transform, remaining items, status | Members see outstanding costs and the build site. |

Key membership by UserId, never by display name. Generate a fresh villageId on every founding, even when reusing a slot. Keep slot versions increasing through reuse. Each player can have one pending or active membership. Only ClanService changes leadership or membership.

### Remote contract

| Direction and event | Payload | Expected outcome |
|---|---|---|
| Client → RequestLobby | No arguments | Return all five public cards to that player. |
| Server → LobbySnapshot | revision, cards | On a newer revision replace all cards, including empty ones. |
| Client → SelectSlot | requestId, slotId, intent, expectedSlotVersion | Intent is Found or Join. Resolve the real sender from OnServerEvent. |
| Server → SelectionResult | requestId, resultCode, optional ownLife | On success show role and age. On failure restore controls and refresh. |

Use bounded request IDs and cache recent results per player. Replaying a request must never create another life. Validate types, finite integers, allowed intent, index range, version, availability and membership on the server. Rate-limit per player. Never accept a client-supplied age, head identity, inventory balance or spawn position.

### Server sequence

1. Set `Players.CharacterAutoLoads = false` on startup. Build the lobby from StarterPlayerScripts into PlayerGui without waiting for CharacterAdded. Give the lobby a camera view and restore the camera to the new Humanoid after success. Reconcile UI after character loading.
2. Connect client listeners before requesting the snapshot. Handle players already present when server scripts initialize. A later arrival must see existing clans immediately.
3. On selection, validate and reserve in one **non-yielding** operation. For Found, reserve the slot and mark its head as loading. For Join, reserve only the new membership against the current head and village. Broadcast updated cards. Never yield between checking availability and reserving it.
4. Load the character on the server with `Player:LoadCharacterAsync()` under error handling. Keep loading characters out of gameplay until placed. Bind the operation to a unique lifeId. Bound readiness waits and reject stale callbacks after disconnects or retries.
5. For a founder, use an authored starting marker. For a child, re-read the current head’s live character **after** loading. Check the head, village, life and both rigs again. Use the head’s current horizontal center and the top of their rig plus the child’s pivot-to-feet distance. Place with `Model:PivotTo()`. Avoid fixed offsets that break with different avatar sizes.
6. If the head is gone or overhead space is blocked, cancel the pending birth and offer a retry. Clean up the unfinished character and release only this request’s reservation. Serialize simultaneous births over the same head so children do not overlap. If a founder fails to load, reopen their slot.
7. Commit the life, update card versions, send success and refresh snapshots. On PlayerRemoving, clear pending state, membership and request caches. A late callback must never erase a newer owner.

Suggested failure codes include `STALE_SLOT`, `HEAD_UNAVAILABLE`, `SPAWN_BLOCKED`, `ALREADY_ASSIGNED`, `LOAD_FAILED` and `RATE_LIMITED`. Map them to human-readable messages. Example — “Someone just claimed this slot. Choose again.”

**Milestone 1 passes** when two clients can found and join before a Barrier exists, see the correct ages and meet at the moving head’s current position. Also pass tests 1–5 below.

## Milestone 2 — Build a village together

**Target session:** two players place one Barrier, craft a tool, share materials, finish a gate and expand the Veil. Use plain parts and labels first. Make the four stations easy to distinguish at a glance.

### Placement

The founder sees a local transparent preview. Let them move, rotate, confirm or cancel with mouse or touch. Send a proposed position and rotation only on confirmation. The server verifies leadership, one Barrier per village, distance, finite coordinates, buildable ground, slope, boundaries and clearance from existing structures. Recheck the footprint at commit. Clone the approved model from ServerStorage. Other clients should see only confirmed buildings.

Use the same placement rules for blueprints, with a clan territory check. Use a server raycast for ground and a spatial overlap check for clearance. Ignore preview parts. Keep the four stations usable before any walls or gates exist.

### Station contracts

| Station | Player action | Server responsibility |
|---|---|---|
| Workbench | Pick a known recipe and craft. | Verify proximity, membership and ingredients. Deduct inputs and award one result together. |
| Shared chest | Deposit or withdraw an item and quantity. | Verify ownership, capacity, integer quantity and stock. Update both inventories once. Send the new balance to members. |
| Upgrade altar | View the next expansion, contribute and confirm. | Proposed rule: members contribute, head confirms. Charge only once, increase level, expand the Veil and unlock the next blueprint. |
| Blueprint board | Choose a building, place its outline and supply materials. | Create one project ID. Accept only remaining costs. Replace the outline with one finished building when complete. |

Use `ProximityPrompt.Triggered` to open a station. Revalidate the player’s distance, live character, clan and target on **every** server action, even if a menu remains open. Derive village ownership from membership. Keep prices and rewards under server control. Broadcast chest contents only to that village.

### A repeatable test economy

These values are test fixtures. Put them in configuration so the designer can change them without rewriting services.

| Resource or recipe | Prototype value |
|---|---|
| Nearby tree / stone node | 2 wood / 2 stone per successful gather. Allow gathering by hand. |
| Axe | 2 wood + 2 stone at the workbench |
| Gate | 6 wood + 2 stone at the building site |
| First altar upgrade | 8 wood + 4 stone to expand the radius from 60 to 90 studs and unlock a workshop |

Give the two testers a combined **16 wood and 8 stone** through gathering. Have the child deposit materials and the head withdraw some. Craft one axe, complete one gate and purchase one upgrade. Expect zero leftover materials, one axe, one gate and a level 2 Barrier. Two attempts to spend the final stone cannot both succeed. Keep the Veil powered during this milestone.

## Milestones 3 and 4 — Extend the working village

| Priority | Feature | Definition of done |
|---|---|---|
| 3A | Veil and curses | The server tracks charge. Residents can refuel. Low power warns members. At zero, a Grade 2 curse can enter. Restoration cancels pending threats and leaves existing enemies alive. |
| 3B | Jobs and progression | Add Scavenger, Cursed Tool Crafter, Barrier Master, Medic and Hunter. Leadership stays separate. Test one inherited trait, one technique and an age 15–25 awakening window. A 25-year-old founder can attempt the trial. |
| 3C | Death and succession | Add a revive window and designated heir. Transfer the existing slot to the successor without losing buildings or storage. New births target the successor. Resolve the no-heir case with the designer. |
| 4 | Rival clans and events | Test two villages, a declared raid, an alliance and one original roaming curse. Reward support alongside damage. Add complex bloodlines, vows and rare powers after the core loop works. |

**Veil tuning from the design draft:** capacity 100, initial charge 60, drain 5 per minute, warning at 20, shard refill 20. A fresh Veil lasts 12 minutes. One shard adds up to four minutes. Keep village charge separate from personal Cursed Energy. Use a server clock instead of a separate frame loop for each structure.

**Saving:** do not persist active slot claims. If permanent progression is approved later, define what survives death and server shutdown first. Use server-side DataStoreService, versioned data, protected calls and bounded retries. Use UpdateAsync for shared updates and keep its callback free of yields and side effects. Never substitute an empty profile after a failed read and then save over real progress. Test with an isolated development experience.

## Studio acceptance checklist

Use **Server & Clients** in Roblox Studio. Start with two clients. For the seven-player scenario use five founders and two children. Check the server view and each relevant client. Record actual results separately from these expectations.

| # | Test | Expected result |
|---|---|---|
| 1 | Launch two clients. A claims Slot 3. B joins it before any Barrier exists. | Both see five cards. A is 25. B is 0 and lands on A. Only A is head. |
| 2 | Two clients choose Found on the same empty slot from the same snapshot. | Exactly one head. The other player gets a refreshed choice and no character assignment. |
| 3 | Walk the head away from the original position during child loading. | At placement the child shares the head’s live X/Z center, above the rig. Check immediately before physics moves them. |
| 4 | Disconnect the head mid-join. Retry a request and simulate a failed load. | No orphaned child, duplicate life or permanent reservation. A stale callback cannot clear another claim. |
| 5 | Claim all five slots. Two more clients join Slot 3. | Five heads and two children. Both births target the correct head. No sixth slot appears. |
| 6 | Try to place a second Barrier, overlap a gate or open another clan’s chest. | Server rejects the action. No materials disappear. No outside player receives chest contents. |
| 7 | Complete the test economy. Simultaneously contribute the last material twice. | One completion, no negative stock, correct balance and matching views on both clients. |
| 8 | Test the lobby, station menus and building controls in the phone emulator. | Cards, costs, cancel and confirm are readable and reachable without hover or keyboard input. |
| 9 | After succession, join the same slot from a fresh client. | Birth occurs on the heir. Existing buildings and chest remain in the original village. |

## Prompts for the developer to paste into Claude

**Start the project**

> Read CLAUDE.md and the attached game design document if available. Implement Milestone 1 only in Roblox Luau. Inspect what exists, preserve working code and build the five-card lobby through successful player placement. Give me the exact Studio setup, a two-player walkthrough and the status of tests 1–5. Do not start the Barrier yet.

**Continue after the lobby works**

> Keep the working lobby and spawn behavior intact. Implement Milestone 2 using the four station contracts and the test economy. Show me how to test the complete gate and upgrade loop with two players. Report any regression in the previous tests.

**Fix a bug without rewriting the game**

> Reproduce the issue I describe below. Trace the client action, server decision and replicated result. Identify the first incorrect state, make the smallest reliable fix and add a regression test. Explain what you verified and what still needs Roblox Studio.

## Official Roblox references

- [Data model](https://create.roblox.com/docs/projects/data-model) — Explorer placement and replication boundaries.
- [Players](https://create.roblox.com/docs/reference/engine/classes/Players) and [Player](https://create.roblox.com/docs/reference/engine/classes/Player) — manual loading and character lifecycle.
- [PVInstance](https://create.roblox.com/docs/reference/engine/classes/PVInstance) — model pivots and placement.
- [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote) and [Securing the client-server boundary](https://create.roblox.com/docs/scripting/security/client-server-boundary) — message direction, validation and rate limits.
- [Raycasting](https://create.roblox.com/docs/workspace/raycasting) — placement checks and limits of client visibility.
- [Studio testing modes](https://create.roblox.com/docs/studio/testing-modes) — multiplayer simulation and device emulation.
- [Data stores](https://create.roblox.com/docs/cloud-services/data-stores) — later persistence and testing precautions.

The Creator Hub documents engine behavior. This brief proposes the module names, messages, test economy and development order for Jujutsu Civilization.
