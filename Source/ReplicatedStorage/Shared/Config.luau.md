Copy of Studio script `ReplicatedStorage/Shared/Config.luau`. Studio is the source of truth.

```lua
--!strict
-- Shared display and tuning values for Jujutsu Civilization.
-- Change values here, not in the services.

local Config = {
	SlotCount = 5,
	FounderAge = 25,
	ChildAge = 0,

	-- Server limits
	SelectCooldown = 0.5, -- seconds between SelectSlot requests per player
	LobbyRequestCooldown = 0.25, -- seconds between RequestLobby calls per player
	RequestCacheSize = 16, -- recent results remembered per player for replays
	MaxRequestId = 2 ^ 31 - 1,
	CharacterReadyTimeout = 10, -- seconds to wait for a loaded rig
	BirthQueueTimeout = 20, -- seconds a child may wait behind other births on the same head
	BirthGap = 0.25, -- pause between births on the same head

	-- Client
	ClientRetryAfter = 6, -- seconds before the lobby re-sends an unanswered request
	ClientMaxRetries = 2,

	Messages = {
		STALE_SLOT = "This slot changed. Choose again.",
		HEAD_UNAVAILABLE = "That Clan Head isn't available right now. Choose again.",
		SPAWN_BLOCKED = "Couldn't reach the Clan Head. Try again.",
		ALREADY_ASSIGNED = "You already belong to a village.",
		LOAD_FAILED = "Couldn't load your character. Try again.",
		RATE_LIMITED = "One moment, then try again.",
		BAD_REQUEST = "Something went wrong. Choose again.",
		NO_RESPONSE = "The server didn't answer. Choose again.",
	} :: { [string]: string },
}

-- Village names are not designed yet; fall back to the slot number.
function Config.villageName(slotId: number): string
	return string.format("Village %02d", slotId)
end

return Config
```
