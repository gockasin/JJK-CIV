Copy of Studio script `ServerScriptService/Main.server.luau`. Studio is the source of truth.

```lua
--!strict
-- Server entry point: create services and connect remotes.

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

Players.CharacterAutoLoads = false -- characters load only after a slot is chosen

local Shared = ReplicatedStorage:WaitForChild("Shared")
local Remotes = ReplicatedStorage:WaitForChild("Remotes")
local Config = require(Shared:WaitForChild("Config"))

local Services = script.Parent:WaitForChild("Services")
local ClanService = require(Services:WaitForChild("ClanService"))
local CharacterService = require(Services:WaitForChild("CharacterService"))

local RequestLobby = Remotes:WaitForChild("RequestLobby") :: RemoteEvent
local SelectSlot = Remotes:WaitForChild("SelectSlot") :: RemoteEvent
local LobbySnapshot = Remotes:WaitForChild("LobbySnapshot") :: RemoteEvent
local SelectionResult = Remotes:WaitForChild("SelectionResult") :: RemoteEvent

local clans = ClanService.new()
local characters = CharacterService.new(clans, Config)

clans.onChanged = function()
	LobbySnapshot:FireAllClients(clans.revision, clans:getCards())
end

-- Per-player request bookkeeping -------------------------------------------

type RequestState = {
	lastSelect: number,
	lastLobby: number,
	pending: { [number]: boolean },
	results: { [number]: { code: string, ownLife: any } },
	order: { number },
}

local requestStates: { [Player]: RequestState } = {}

local function stateFor(player: Player): RequestState
	local state = requestStates[player]
	if not state then
		state = { lastSelect = -math.huge, lastLobby = -math.huge, pending = {}, results = {}, order = {} }
		requestStates[player] = state
	end
	return state
end

local function reply(player: Player, requestId: number, code: string, ownLife: any?)
	if player.Parent then
		SelectionResult:FireClient(player, requestId, code, ownLife)
	end
end

local function remember(player: Player, requestId: number, code: string, ownLife: any?)
	local state = requestStates[player]
	if not state then
		return -- player left
	end
	state.pending[requestId] = nil
	if not state.results[requestId] then
		table.insert(state.order, requestId)
		if #state.order > Config.RequestCacheSize then
			local oldest = table.remove(state.order, 1)
			state.results[oldest :: number] = nil
		end
	end
	state.results[requestId] = { code = code, ownLife = ownLife }
end

local function isInteger(value: any, min: number, max: number): boolean
	return typeof(value) == "number" and value == value and value % 1 == 0 and value >= min and value <= max
end

-- Remotes -----------------------------------------------------------------

RequestLobby.OnServerEvent:Connect(function(player: Player)
	local state = stateFor(player)
	local now = os.clock()
	if now - state.lastLobby < Config.LobbyRequestCooldown then
		return
	end
	state.lastLobby = now
	LobbySnapshot:FireClient(player, clans.revision, clans:getCards())
end)

SelectSlot.OnServerEvent:Connect(function(player: Player, requestId: any, slotId: any, intent: any, expectedVersion: any)
	if not isInteger(requestId, 1, Config.MaxRequestId) then
		return -- no usable id to answer with
	end
	local state = stateFor(player)

	-- Replays never create another life.
	local cached = state.results[requestId]
	if cached then
		reply(player, requestId, cached.code, cached.ownLife)
		return
	end
	if state.pending[requestId] then
		return -- still being processed; the result will arrive
	end

	if
		not isInteger(slotId, 1, Config.SlotCount)
		or (intent ~= "Found" and intent ~= "Join")
		or not isInteger(expectedVersion, 1, math.huge)
	then
		remember(player, requestId, "BAD_REQUEST")
		reply(player, requestId, "BAD_REQUEST")
		return
	end

	local now = os.clock()
	if now - state.lastSelect < Config.SelectCooldown then
		reply(player, requestId, "RATE_LIMITED") -- not cached, so a later retry of this id can still go through
		return
	end
	state.lastSelect = now

	-- Validate and reserve in one non-yielding call.
	local code, life = clans:reserve(player.UserId, player.DisplayName, slotId, intent, expectedVersion)
	if code ~= "OK" or not life then
		remember(player, requestId, code)
		reply(player, requestId, code)
		return
	end

	state.pending[requestId] = true
	task.spawn(function()
		local spawnCode
		if life.role == "Head" then
			spawnCode = characters:spawnFounder(player, life)
		else
			spawnCode = characters:spawnChild(player, life)
		end
		if spawnCode == "STALE" then
			return -- the player left or a newer life replaced this one
		end
		local ownLife = if spawnCode == "OK" then clans:toOwnLife(life) else nil
		remember(player, requestId, spawnCode, ownLife)
		reply(player, requestId, spawnCode, ownLife)
	end)
end)

-- Players -------------------------------------------------------------------

-- TEMPORARY respawn until Milestone 3: after dying, the player comes back with
-- the same life on their village's spawn pad.
local function onCharacterAdded(player: Player, character: Model)
	local humanoid = character:WaitForChild("Humanoid", 10) :: Humanoid?
	if not humanoid then
		return
	end
	humanoid.Died:Once(function()
		local life = clans:getLife(player.UserId)
		if not life or life.spawnState ~= "Alive" then
			return
		end
		local lifeId = life.lifeId
		task.delay(Players.RespawnTime, function()
			if player.Parent and player.Character == character then
				characters:respawn(player, lifeId)
			end
		end)
	end)
end

local function onPlayerAdded(player: Player)
	stateFor(player)
	-- The lobby is client-driven: nothing loads until the player picks a slot.
	player.CharacterAdded:Connect(function(character)
		onCharacterAdded(player, character)
	end)
	if player.Character then
		task.spawn(onCharacterAdded, player, player.Character)
	end
end

Players.PlayerAdded:Connect(onPlayerAdded)
for _, player in Players:GetPlayers() do
	onPlayerAdded(player)
end

Players.PlayerRemoving:Connect(function(player: Player)
	requestStates[player] = nil
	clans:removeUser(player.UserId)
end)
```
