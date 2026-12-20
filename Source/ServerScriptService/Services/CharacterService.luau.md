Copy of Studio script `ServerScriptService/Services/CharacterService.luau`. Studio is the source of truth.

```lua
--!strict
-- CharacterService: loading characters, spawn position and life state.
-- Founders spawn on an authored marker. Children spawn directly on top of the
-- Clan Head's live position, read again after the child's character loads.

local Players = game:GetService("Players")
local Workspace = game:GetService("Workspace")

local CharacterService = {}
CharacterService.__index = CharacterService

function CharacterService.new(clans: any, config: any)
	local self = setmetatable({}, CharacterService)
	self.clans = clans
	self.config = config
	self.slotLocks = {} :: { [number]: boolean }
	return self
end

-- Distance from a model's pivot down to the bottom of its bounding box (its feet).
local function pivotToFeet(model: Model): number
	local boxCFrame, boxSize = model:GetBoundingBox()
	return model:GetPivot().Position.Y - (boxCFrame.Position.Y - boxSize.Y / 2)
end

local function rigTop(model: Model): number
	local boxCFrame, boxSize = model:GetBoundingBox()
	return boxCFrame.Position.Y + boxSize.Y / 2
end

local function yawOnly(cf: CFrame): CFrame
	local look = cf.LookVector * Vector3.new(1, 0, 1)
	if look.Magnitude < 1e-3 then
		return CFrame.identity
	end
	return CFrame.lookAt(Vector3.zero, look.Unit)
end

-- Returns root and humanoid once the rig is usable, or nil after the timeout
-- or if the character was replaced or removed.
function CharacterService._waitForRig(self: any, player: Player, character: Model): (BasePart?, Humanoid?)
	local deadline = os.clock() + self.config.CharacterReadyTimeout
	while os.clock() < deadline do
		if player.Parent == nil or player.Character ~= character or character.Parent == nil then
			return nil, nil
		end
		local root = character:FindFirstChild("HumanoidRootPart") :: BasePart?
		local humanoid = character:FindFirstChildOfClass("Humanoid")
		if root and humanoid then
			return root, humanoid
		end
		task.wait()
	end
	return nil, nil
end

local function removeCharacter(player: Player, character: Model?)
	if character and player.Character == character then
		player.Character = nil
	end
	if character then
		character:Destroy()
	end
end

-- Loads a character and holds it in place (anchored) until it is positioned.
function CharacterService._load(self: any, player: Player): (Model?, BasePart?)
	local ok, err = pcall(player.LoadCharacterAsync, player)
	if not ok then
		warn("[CharacterService] LoadCharacterAsync failed for", player.UserId, err)
		return nil, nil
	end
	local character = player.Character
	if not character then
		return nil, nil
	end
	local root = self:_waitForRig(player, character)
	if not root then
		removeCharacter(player, character)
		return nil, nil
	end
	root.Anchored = true -- out of gameplay until placed
	return character, root
end

function CharacterService._fail(self: any, player: Player, lifeId: string, character: Model?, code: string): string
	removeCharacter(player, character)
	self.clans:cancel(player.UserId, lifeId)
	return code
end

-- Puts a character's feet on the slot's founder marker. Non-yielding.
function CharacterService._placeOnMarker(_self: any, character: Model, slotId: number): boolean
	local spawns = Workspace:FindFirstChild("FounderSpawns")
	local marker = spawns and spawns:FindFirstChild("Slot" .. slotId) :: BasePart?
	if not marker then
		warn("[CharacterService] Missing Workspace.FounderSpawns.Slot" .. slotId)
		return false
	end
	local top = marker.Position + Vector3.new(0, marker.Size.Y / 2, 0)
	character:PivotTo(CFrame.new(top + Vector3.new(0, pivotToFeet(character), 0)) * yawOnly(marker.CFrame))
	return true
end

-- TEMPORARY until Milestone 3 (death and succession): bring a dead player back
-- with the same life (same slot, role and age) on their village's spawn pad.
function CharacterService.respawn(self: any, player: Player, lifeId: string): boolean
	local life = self.clans:getLife(player.UserId)
	if not life or life.lifeId ~= lifeId or life.spawnState ~= "Alive" or player.Parent == nil then
		return false
	end
	local character, root = self:_load(player)
	if not character or not root then
		return false
	end
	if not self.clans:isLifeCurrent(player.UserId, lifeId) or player.Parent == nil then
		removeCharacter(player, character)
		return false
	end
	self:_placeOnMarker(character, life.slotId)
	root.Anchored = false
	return true
end

-- Founder: spawn on the authored marker for the slot.
function CharacterService.spawnFounder(self: any, player: Player, life: any): string
	local character, root = self:_load(player)
	if not character or not root then
		return self:_fail(player, life.lifeId, nil, "LOAD_FAILED")
	end
	if not self.clans:isLifeCurrent(player.UserId, life.lifeId) or player.Parent == nil then
		removeCharacter(player, character)
		return "STALE"
	end

	if not self:_placeOnMarker(character, life.slotId) then
		return self:_fail(player, life.lifeId, character, "LOAD_FAILED")
	end
	root.Anchored = false

	if not self.clans:commit(player.UserId, life.lifeId) then
		removeCharacter(player, character)
		return "STALE"
	end
	return "OK"
end

-- Re-reads the head right now. Returns the head's character or a failure code.
function CharacterService._liveHead(self: any, slotId: number): (Model?, string?)
	local slot = self.clans:getSlot(slotId)
	if not slot or slot.status ~= "Active" or not slot.headUserId then
		return nil, "HEAD_UNAVAILABLE"
	end
	local headPlayer = Players:GetPlayerByUserId(slot.headUserId)
	local headLife = self.clans:getLife(slot.headUserId)
	if not headPlayer or not headLife or headLife.slotId ~= slotId or headLife.spawnState ~= "Alive" then
		return nil, "HEAD_UNAVAILABLE"
	end
	local headCharacter = headPlayer.Character
	local headRoot = headCharacter and headCharacter:FindFirstChild("HumanoidRootPart")
	local headHumanoid = headCharacter and headCharacter:FindFirstChildOfClass("Humanoid")
	if not headCharacter or not headCharacter.Parent or not headRoot or not headHumanoid or headHumanoid.Health <= 0 then
		return nil, "HEAD_UNAVAILABLE"
	end
	return headCharacter, nil
end

-- Births over the same head run one at a time so children don't overlap.
function CharacterService._acquire(self: any, slotId: number): boolean
	local deadline = os.clock() + self.config.BirthQueueTimeout
	while self.slotLocks[slotId] do
		if os.clock() > deadline then
			return false
		end
		task.wait(0.05)
	end
	self.slotLocks[slotId] = true
	return true
end

function CharacterService._release(self: any, slotId: number)
	task.delay(self.config.BirthGap, function()
		self.slotLocks[slotId] = nil
	end)
end

-- Child: spawn directly on top of the Clan Head's live position.
function CharacterService.spawnChild(self: any, player: Player, life: any): string
	local slotId = life.slotId
	if not self:_acquire(slotId) then
		return self:_fail(player, life.lifeId, nil, "SPAWN_BLOCKED")
	end
	local ok, result = pcall(function()
		return self:_spawnChildLocked(player, life)
	end)
	self:_release(slotId)
	if not ok then
		warn("[CharacterService] child spawn error:", result)
		return self:_fail(player, life.lifeId, player.Character, "LOAD_FAILED")
	end
	return result
end

function CharacterService._spawnChildLocked(self: any, player: Player, life: any): string
	-- Cheap early check so we don't load a character for a head that is already gone.
	local _, earlyCode = self:_liveHead(life.slotId)
	if earlyCode then
		return self:_fail(player, life.lifeId, nil, earlyCode)
	end

	local character, root = self:_load(player)
	if not character or not root then
		return self:_fail(player, life.lifeId, nil, "LOAD_FAILED")
	end
	if not self.clans:isLifeCurrent(player.UserId, life.lifeId) or player.Parent == nil then
		removeCharacter(player, character)
		return "STALE"
	end

	-- Re-read the head AFTER loading: they may have moved or left meanwhile.
	-- Nothing below yields, so the position we read is the one we use.
	local headCharacter, code = self:_liveHead(life.slotId)
	if not headCharacter then
		return self:_fail(player, life.lifeId, character, code or "HEAD_UNAVAILABLE")
	end

	local headRoot = headCharacter:FindFirstChild("HumanoidRootPart") :: BasePart
	local headPos = headRoot.Position
	local feetY = rigTop(headCharacter)
	local target = CFrame.new(headPos.X, feetY + pivotToFeet(character), headPos.Z) * yawOnly(headRoot.CFrame)

	-- Overhead clearance: only world geometry blocks a birth. Characters are
	-- ignored; physics separates stacked children.
	local _, childSize = character:GetBoundingBox()
	local ignore = {}
	for _, p in Players:GetPlayers() do
		if p.Character then
			table.insert(ignore, p.Character)
		end
	end
	local params = OverlapParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = ignore
	params.RespectCanCollide = true
	local boxCenter = CFrame.new(headPos.X, feetY + childSize.Y / 2 + 0.05, headPos.Z)
	local hits = Workspace:GetPartBoundsInBox(boxCenter, childSize * Vector3.new(0.8, 0.95, 0.8), params)
	if #hits > 0 then
		return self:_fail(player, life.lifeId, character, "SPAWN_BLOCKED")
	end

	character:PivotTo(target)
	root.Anchored = false

	if not self.clans:commit(player.UserId, life.lifeId) then
		removeCharacter(player, character)
		return "STALE"
	end
	return "OK"
end

return CharacterService
```
