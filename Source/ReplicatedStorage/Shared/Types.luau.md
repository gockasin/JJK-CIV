Copy of Studio script `ReplicatedStorage/Shared/Types.luau`. Studio is the source of truth.

```lua
--!strict
-- Public Luau types shared by server and client.

export type Intent = "Found" | "Join"

-- Empty: nobody owns it. Loading: a founder is spawning. Active: head is in the world.
-- Unavailable: head left but members remain; no births until resolved.
export type SlotStatus = "Empty" | "Loading" | "Active" | "Unavailable"

export type Role = "Head" | "Child"

export type ResultCode =
	"OK"
	| "STALE_SLOT"
	| "HEAD_UNAVAILABLE"
	| "SPAWN_BLOCKED"
	| "ALREADY_ASSIGNED"
	| "LOAD_FAILED"
	| "RATE_LIMITED"
	| "BAD_REQUEST"

-- Public summary of one slot, sent to every client.
export type Card = {
	slotId: number,
	version: number,
	status: SlotStatus,
	villageName: string,
	headUserId: number?,
	headName: string?,
	memberCount: number,
}

-- What the owner sees about their own life.
export type OwnLife = {
	lifeId: string,
	slotId: number,
	role: Role,
	age: number,
	villageName: string,
}

return {}
```
