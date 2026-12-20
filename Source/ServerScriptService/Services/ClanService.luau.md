Copy of Studio script `ServerScriptService/Services/ClanService.luau`. Studio is the source of truth.

```lua
--!strict
-- ClanService: the five clan slots, membership and head identity.
-- Only this module changes leadership or membership. Every method here is
-- non-yielding, so checking availability and reserving happen in one step.
-- It works on UserIds (not Player objects) so it can be tested without players.

local HttpService = game:GetService("HttpService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local Types = require(Shared:WaitForChild("Types"))

type Slot = {
	slotId: number,
	version: number, -- bumps whenever ownership or availability changes, never reset
	status: Types.SlotStatus,
	headUserId: number?,
	headName: string?,
	villageId: string?,
	members: { [number]: boolean }, -- userId -> true, includes the head and pending children
}

export type Life = {
	lifeId: string,
	userId: number,
	slotId: number,
	role: Types.Role,
	age: number,
	spawnState: "Pending" | "Alive",
	job: string?,
}

local ClanService = {}
ClanService.__index = ClanService

function ClanService.new()
	local self = setmetatable({}, ClanService)
	self.slots = {} :: { Slot }
	self.lives = {} :: { [number]: Life }
	self.revision = 0
	self.onChanged = nil :: (() -> ())?
	for i = 1, Config.SlotCount do
		self.slots[i] = { slotId = i, version = 1, status = "Empty", members = {} }
	end
	return self
end

function ClanService._changed(self: any)
	self.revision += 1
	if self.onChanged then
		self.onChanged()
	end
end

function ClanService._aliveCount(self: any, slot: Slot): number
	local count = 0
	for userId in slot.members do
		local life = self.lives[userId]
		if life and life.spawnState == "Alive" then
			count += 1
		end
	end
	return count
end

function ClanService._release(self: any, slot: Slot)
	slot.status = "Empty"
	slot.headUserId = nil
	slot.headName = nil
	slot.villageId = nil
	slot.members = {}
	slot.version += 1
end

function ClanService.getCards(self: any): { Types.Card }
	local cards = {}
	for i, slot: Slot in self.slots do
		cards[i] = {
			slotId = slot.slotId,
			version = slot.version,
			status = slot.status,
			villageName = Config.villageName(slot.slotId),
			headUserId = slot.headUserId,
			headName = slot.headName,
			memberCount = self:_aliveCount(slot),
		}
	end
	return cards
end

function ClanService.getSlot(self: any, slotId: number): Slot?
	return self.slots[slotId]
end

function ClanService.getLife(self: any, userId: number): Life?
	return self.lives[userId]
end

function ClanService.isLifeCurrent(self: any, userId: number, lifeId: string): boolean
	local life = self.lives[userId]
	return life ~= nil and life.lifeId == lifeId
end

function ClanService.toOwnLife(_self: any, life: Life): Types.OwnLife
	return {
		lifeId = life.lifeId,
		slotId = life.slotId,
		role = life.role,
		age = life.age,
		villageName = Config.villageName(life.slotId),
	}
end

-- Validate and reserve in one non-yielding step.
-- Found never turns into Join and Join never turns into Found.
function ClanService.reserve(
	self: any,
	userId: number,
	displayName: string,
	slotId: number,
	intent: Types.Intent,
	expectedVersion: number
): (Types.ResultCode, Life?)
	if self.lives[userId] then
		return "ALREADY_ASSIGNED", nil
	end
	local slot: Slot? = self.slots[slotId]
	if not slot then
		return "BAD_REQUEST", nil
	end
	if slot.version ~= expectedVersion then
		return "STALE_SLOT", nil
	end

	local life: Life
	if intent == "Found" then
		if slot.status ~= "Empty" then
			return "STALE_SLOT", nil
		end
		slot.status = "Loading"
		slot.headUserId = userId
		slot.headName = displayName
		slot.villageId = HttpService:GenerateGUID(false) -- fresh on every founding
		slot.members = { [userId] = true }
		slot.version += 1
		life = {
			lifeId = HttpService:GenerateGUID(false),
			userId = userId,
			slotId = slotId,
			role = "Head",
			age = Config.FounderAge,
			spawnState = "Pending",
		}
	else
		if slot.status == "Empty" then
			return "STALE_SLOT", nil
		elseif slot.status ~= "Active" then
			return "HEAD_UNAVAILABLE", nil
		end
		slot.members[userId] = true
		life = {
			lifeId = HttpService:GenerateGUID(false),
			userId = userId,
			slotId = slotId,
			role = "Child",
			age = Config.ChildAge,
			spawnState = "Pending",
		}
	end

	self.lives[userId] = life
	self:_changed()
	return "OK", life
end

-- The character is placed; make the life real.
function ClanService.commit(self: any, userId: number, lifeId: string): boolean
	if not self:isLifeCurrent(userId, lifeId) then
		return false
	end
	local life: Life = self.lives[userId]
	life.spawnState = "Alive"
	if life.role == "Head" then
		local slot: Slot = self.slots[life.slotId]
		slot.status = "Active"
		slot.version += 1
	end
	self:_changed()
	return true
end

-- A pending birth failed. Release only this request's reservation.
function ClanService.cancel(self: any, userId: number, lifeId: string)
	if not self:isLifeCurrent(userId, lifeId) then
		return -- a newer life owns this user now; never erase it
	end
	self:_removeLife(userId)
	self:_changed()
end

-- The player left the server.
function ClanService.removeUser(self: any, userId: number)
	if self.lives[userId] then
		self:_removeLife(userId)
		self:_changed()
	end
end

function ClanService._removeLife(self: any, userId: number)
	local life: Life = self.lives[userId]
	self.lives[userId] = nil
	local slot: Slot = self.slots[life.slotId]
	slot.members[userId] = nil

	if life.role == "Head" and slot.headUserId == userId then
		if next(slot.members) ~= nil then
			-- Members remain: keep the village, block births.
			slot.status = "Unavailable"
			slot.version += 1
		else
			self:_release(slot)
		end
	elseif slot.status == "Unavailable" and next(slot.members) == nil then
		-- Last member of a headless village left: release the slot.
		self:_release(slot)
	end
end

return ClanService
```
