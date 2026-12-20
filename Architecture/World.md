# World (Workspace and ServerStorage)

The map is the default Roblox baseplate for now. Nothing is built yet: Milestone 1 is about functionality only.

| Instance | What it is |
|---|---|
| `Workspace.Baseplate`, `Workspace.SpawnLocation` | Roblox defaults. Characters briefly load at the SpawnLocation before CharacterService moves them. |
| `Workspace.FounderSpawns.Slot1–Slot5` | Purple 8×1×8 anchored pads, 40 studs apart along X at Z = −60. Founders spawn here, and so do temporary respawns. Each has a `SlotId` attribute. [[CharacterService]] finds them by name (`Slot<N>`). |
| `Workspace.Villages` | Empty. Village models go here in Milestone 2. |
| `ServerStorage.Templates` | Empty. The Barrier and building models go here in Milestone 2. The server clones from here, never from client data. |

When the real map arrives, move or replace the `Slot<N>` pads. The code only needs their names.
