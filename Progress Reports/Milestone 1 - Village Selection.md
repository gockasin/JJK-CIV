# Milestone 1 — Five slots and a reliable birth

**Status:** built in Studio place *JJK CIV* on 2026-12-20. Logic tests and the single-player flow passed. The two-client tests haven't been run yet.

## What the player sees

Press Play, and the **Choose your village** screen opens straight away. There's no main menu and no character creation. The screen shows five cards, one per clan slot, styled after the mockup in [[Village-Selection.png]]:

| Slot state | Card shows | Button |
|---|---|---|
| Empty | New village · Unclaimed · + · Clan Head | **Found · Age 25** (green) |
| Occupied | Village 0N · Clan Head: name · head's avatar · N members | **Join · Age 0** (grey) |
| Head still spawning | village name and head | *Clan Head arriving…* (disabled) |
| Head left, members remain | village name and head | *Waiting for Clan Head* (disabled) |

- One click per choice. While waiting, the button reads *Founding…* / *Joining…* and every card is locked.
- If the slot changed first, the player sees "This slot changed. Choose again." and the cards refresh. Found never turns into Join.
- On success the lobby fades out, the camera goes to the character, and a small label at top-left shows e.g. *Village 03 · Clan Head · Age 25*.
- If the cards don't fit the width (phones), the row becomes a horizontal swipe strip.

## What happens

- **Founder:** becomes Clan Head at 25 and spawns on the marker for their slot (`Workspace.FounderSpawns.Slot1–5`, purple pads).
- **Child:** joins at 0 and spawns standing on top of the Clan Head, wherever the head is at that moment. The head's position is read *after* the child's character loads.
- If the head is gone, or something solid is right above them, the birth is cancelled and the player can choose again.
- Births on the same head happen one at a time.
- If a head leaves and members remain, the slot shows *Waiting for Clan Head* and the village stays. If nobody remains, the slot opens again.

## Where the code is (Studio Explorer)

How each part works is described in `Architecture/` (start at [[Overview]]). Script copies are in `Source/`. Review: [[Milestone 1 - Review Request]].

```text
ReplicatedStorage
  Shared/Config        all tuning values and player messages
  Shared/Types         shared Luau types
  Remotes/             RequestLobby, SelectSlot, LobbySnapshot, SelectionResult
ServerScriptService
  Main                 server entry point, request validation, rate limits, replay cache
  Services/ClanService       slots, membership, head identity (no yielding)
  Services/CharacterService  character loading and spawn placement
StarterPlayer/StarterPlayerScripts
  Client               client entry point
  LobbyController      the Choose your village screen
Workspace
  FounderSpawns/Slot1–5   founder spawn pads
  Villages/               empty, for Milestone 2
ServerStorage/Templates   empty, for Milestone 2
```

BarrierService, InventoryService, BuildingService and BuildController belong to Milestone 2, so they don't exist yet.

## Test results

| # | Test | Result |
|---|---|---|
| 1 | A founds Slot 3, B joins before a Barrier | **Partly passed.** Founding was tested in a real playtest (age 25, spawned on the Slot 3 pad, lobby closed, camera restored). Join logic passed as a test. The real two-client join hasn't been run. |
| 2 | Two founders race one slot | **Passed** (logic test): one head, the other gets STALE_SLOT with no life. |
| 3 | Head walks away during child load | **Passed** (stand-in child rig on the server): child landed on the head's live X/Z, feet exactly on top of the head, still standing there 1 s later. A blocked overhead gave SPAWN_BLOCKED and the character was cleaned up. |
| 4 | Head disconnects mid-join, retries, failed load | **Passed** (logic test): no orphaned life, a stale cancel can't erase a newer life, a founder failure reopens the slot. |
| 5 | Five heads, two children on Slot 3 | **Passed** (logic test): five heads, Slot 3 has three members, no sixth slot. |
| — | Phone layout | **Not run.** |

## How to run the two-player test

1. In Studio: **Test → Clients and Servers → 2 players → Start**.
2. Player 1: click **Found · Age 25** on the middle card. Check you land on the purple pad and the label says *Clan Head · Age 25*.
3. Walk Player 1 somewhere else.
4. Player 2: the middle card now shows Player 1's name, avatar and "1 member". Click **Join · Age 0**. Player 2 should appear standing on Player 1's head, with the label *Child · Age 0*.

## Open decisions

- **Village names.** Occupied cards show "Village 03" until names are designed.
- **Death (temporary rule).** A player who dies comes back after 3 seconds (Roblox's RespawnTime) on their village's spawn pad, with the same role and age. This is a stand-in until Milestone 3 (revive window, death and succession). It lives in `CharacterService.respawn` and `onCharacterAdded` in Main, both marked TEMPORARY.
- **Back button and main menu.** Left out, because Play goes straight to this screen.
- **Mockup vs. Village-Selection.md.** I followed the plain grey mockup. The gold/ink art direction in the .md file is not applied.
