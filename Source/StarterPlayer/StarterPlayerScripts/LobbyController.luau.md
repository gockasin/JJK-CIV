Copy of Studio script `StarterPlayer/StarterPlayerScripts/LobbyController.luau`. Studio is the source of truth.

```lua
--!strict
-- LobbyController: the "Choose your village" screen.
-- Five cards, one per clan slot, rendered from the server's latest snapshot.
-- One click per choice; while a request is pending every card is locked.

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")

local Shared = ReplicatedStorage:WaitForChild("Shared")
local Config = require(Shared:WaitForChild("Config"))
local Types = require(Shared:WaitForChild("Types"))
local Remotes = ReplicatedStorage:WaitForChild("Remotes")
local RequestLobby = Remotes:WaitForChild("RequestLobby") :: RemoteEvent
local SelectSlot = Remotes:WaitForChild("SelectSlot") :: RemoteEvent
local LobbySnapshot = Remotes:WaitForChild("LobbySnapshot") :: RemoteEvent
local SelectionResult = Remotes:WaitForChild("SelectionResult") :: RemoteEvent

local player = Players.LocalPlayer

local COLORS = {
	Background = Color3.fromRGB(30, 31, 34),
	Card = Color3.fromRGB(43, 44, 48),
	Portrait = Color3.fromRGB(64, 65, 69),
	Text = Color3.fromRGB(246, 246, 246),
	SubText = Color3.fromRGB(196, 197, 202),
	Join = Color3.fromRGB(216, 216, 216),
	Found = Color3.fromRGB(160, 236, 152),
	Disabled = Color3.fromRGB(78, 79, 84),
	DarkText = Color3.fromRGB(18, 18, 20),
	DisabledText = Color3.fromRGB(170, 170, 175),
}

local BOLD = Enum.Font.BuilderSansBold
local MEDIUM = Enum.Font.BuilderSansMedium

type CardView = {
	frame: Frame,
	name: TextLabel,
	head: TextLabel,
	portrait: ImageLabel,
	plus: TextLabel,
	footer: TextLabel,
	button: TextButton,
	shownHeadUserId: number?,
}

type Pending = {
	requestId: number,
	slotId: number,
	intent: Types.Intent,
	version: number,
	attempts: number,
}

local LobbyController = {}

local gui: ScreenGui
local background: Frame
local title: TextLabel
local row: ScrollingFrame
local statusLabel: TextLabel
local hud: ScreenGui?
local views: { CardView } = {}

local cards: { Types.Card }? = nil
local lastRevision = -1
local pending: Pending? = nil
local requestCounter = 0
local closed = false
local thumbnailCache: { [number]: string } = {}

-- UI construction ---------------------------------------------------------

local function corner(parent: Instance, radius: number)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, radius)
	c.Parent = parent
end

local function label(parent: Instance, name: string, font: Enum.Font, color: Color3): TextLabel
	local l = Instance.new("TextLabel")
	l.Name = name
	l.BackgroundTransparency = 1
	l.Font = font
	l.TextColor3 = color
	l.TextWrapped = true
	l.TextTruncate = Enum.TextTruncate.AtEnd
	l.AnchorPoint = Vector2.new(0.5, 0)
	l.Parent = parent
	return l
end

local function onCardActivated(slotId: number)
	LobbyController._choose(slotId)
end

local function createCard(slotId: number): CardView
	local frame = Instance.new("Frame")
	frame.Name = "VillageCard" .. slotId
	frame.LayoutOrder = slotId
	frame.BackgroundColor3 = COLORS.Card
	frame.BorderSizePixel = 0
	corner(frame, 14)

	local name = label(frame, "VillageName", BOLD, COLORS.Text)
	name.Position = UDim2.fromScale(0.5, 0.045)
	name.Size = UDim2.fromScale(0.92, 0.1)

	local head = label(frame, "Head", MEDIUM, COLORS.SubText)
	head.Position = UDim2.fromScale(0.5, 0.15)
	head.Size = UDim2.fromScale(0.92, 0.07)

	local portrait = Instance.new("ImageLabel")
	portrait.Name = "Portrait"
	portrait.AnchorPoint = Vector2.new(0.5, 0)
	portrait.Position = UDim2.fromScale(0.5, 0.26)
	portrait.Size = UDim2.fromScale(0.7, 0.42)
	portrait.BackgroundColor3 = COLORS.Portrait
	portrait.BorderSizePixel = 0
	portrait.ScaleType = Enum.ScaleType.Crop
	portrait.Parent = frame
	local aspect = Instance.new("UIAspectRatioConstraint")
	aspect.AspectRatio = 1
	aspect.Parent = portrait

	local plus = label(frame, "Plus", Enum.Font.BuilderSans, COLORS.SubText)
	plus.Text = "+"
	plus.Position = UDim2.fromScale(0.5, 0.34)
	plus.Size = UDim2.fromScale(0.5, 0.24)
	plus.TextScaled = true

	local footer = label(frame, "Footer", BOLD, COLORS.Text)
	footer.Position = UDim2.fromScale(0.5, 0.7)
	footer.Size = UDim2.fromScale(0.92, 0.08)

	local button = Instance.new("TextButton")
	button.Name = "Action"
	button.AnchorPoint = Vector2.new(0.5, 1)
	button.Position = UDim2.new(0.5, 0, 1, -18)
	button.Size = UDim2.new(0.86, 0, 0.11, 0)
	button.BorderSizePixel = 0
	button.Font = BOLD
	button.TextWrapped = true
	button.AutoButtonColor = true
	button.Parent = frame
	corner(button, 6)
	local minHeight = Instance.new("UISizeConstraint")
	minHeight.MinSize = Vector2.new(0, 44) -- touch target
	minHeight.Parent = button

	-- Bound exactly once per card.
	button.Activated:Connect(function()
		onCardActivated(slotId)
	end)

	frame.Parent = row
	return {
		frame = frame,
		name = name,
		head = head,
		portrait = portrait,
		plus = plus,
		footer = footer,
		button = button,
		shownHeadUserId = nil,
	}
end

local function build()
	gui = Instance.new("ScreenGui")
	gui.Name = "VillageSelection"
	gui.ResetOnSpawn = false
	gui.IgnoreGuiInset = true
	gui.ScreenInsets = Enum.ScreenInsets.DeviceSafeInsets
	gui.DisplayOrder = 10

	background = Instance.new("Frame")
	background.Name = "Background"
	background.Size = UDim2.fromScale(1, 1)
	background.BackgroundColor3 = COLORS.Background
	background.BorderSizePixel = 0
	background.Parent = gui

	title = Instance.new("TextLabel")
	title.Name = "Title"
	title.Text = "Choose your village"
	title.Font = BOLD
	title.TextColor3 = COLORS.Text
	title.BackgroundTransparency = 1
	title.AnchorPoint = Vector2.new(0.5, 0)
	title.TextScaled = true
	title.Parent = background

	row = Instance.new("ScrollingFrame")
	row.Name = "Cards"
	row.BackgroundTransparency = 1
	row.BorderSizePixel = 0
	row.ScrollingDirection = Enum.ScrollingDirection.X
	row.AutomaticCanvasSize = Enum.AutomaticSize.X
	row.CanvasSize = UDim2.new()
	row.ScrollBarThickness = 4
	row.ElasticBehavior = Enum.ElasticBehavior.WhenScrollable
	row.Parent = background
	local list = Instance.new("UIListLayout")
	list.FillDirection = Enum.FillDirection.Horizontal
	list.SortOrder = Enum.SortOrder.LayoutOrder
	list.HorizontalAlignment = Enum.HorizontalAlignment.Center
	list.VerticalAlignment = Enum.VerticalAlignment.Top
	list.Padding = UDim.new(0, 16)
	list.Parent = row

	statusLabel = Instance.new("TextLabel")
	statusLabel.Name = "Status"
	statusLabel.BackgroundTransparency = 1
	statusLabel.Font = MEDIUM
	statusLabel.TextColor3 = COLORS.SubText
	statusLabel.AnchorPoint = Vector2.new(0.5, 0)
	statusLabel.TextWrapped = true
	statusLabel.Text = "Loading villages…"
	statusLabel.Parent = background

	for slotId = 1, Config.SlotCount do
		views[slotId] = createCard(slotId)
	end

	gui.Parent = player:WaitForChild("PlayerGui")
end

-- Layout: five equal columns when they fit, otherwise a horizontal swipe strip.
local function layout()
	local size = gui.AbsoluteSize
	local w, h = size.X, size.Y
	if w <= 0 or h <= 0 then
		return
	end
	local margin = math.floor(w * 0.035)
	local gap = 16
	local usable = w - margin * 2
	local cardW = math.clamp(math.floor((usable - gap * 4) / Config.SlotCount), 190, 320)
	local titleH = math.clamp(h * 0.09, 28, 72)
	local rowTop = math.max(h * 0.25, titleH + h * 0.1)
	local statusH = math.clamp(h * 0.05, 20, 34)
	local cardH = math.floor(math.min(cardW * 1.72, h - rowTop - statusH - 24))
	cardH = math.max(cardH, 200)

	title.Position = UDim2.new(0.5, 0, 0, h * 0.09)
	title.Size = UDim2.new(0.9, 0, 0, titleH)

	row.Position = UDim2.new(0, margin, 0, rowTop)
	row.Size = UDim2.new(1, -margin * 2, 0, cardH + 8)

	statusLabel.Position = UDim2.new(0.5, 0, 0, rowTop + cardH + 14)
	statusLabel.Size = UDim2.new(0.9, 0, 0, statusH)
	statusLabel.TextSize = math.floor(statusH * 0.75)

	local nameSize = math.floor(math.clamp(cardW * 0.13, 20, 42))
	local detailSize = math.floor(math.clamp(cardW * 0.085, 16, 26))
	for _, view in views do
		view.frame.Size = UDim2.fromOffset(cardW, cardH)
		view.name.TextSize = nameSize
		view.head.TextSize = detailSize
		view.footer.TextSize = math.floor(detailSize * 1.1)
		view.button.TextSize = math.floor(detailSize * 1.1)
	end
end

-- Rendering -----------------------------------------------------------------

local function setButton(view: CardView, text: string, fill: Color3, enabled: boolean)
	view.button.Text = text
	view.button.BackgroundColor3 = if enabled then fill else COLORS.Disabled
	view.button.TextColor3 = if enabled then COLORS.DarkText else COLORS.DisabledText
	view.button.AutoButtonColor = enabled
	view.button.Active = enabled
end

local function showPortrait(view: CardView, userId: number?)
	if view.shownHeadUserId == userId then
		return
	end
	view.shownHeadUserId = userId
	view.portrait.Image = ""
	if not userId then
		return
	end
	local cachedImage = thumbnailCache[userId]
	if cachedImage then
		view.portrait.Image = cachedImage
		return
	end
	task.spawn(function()
		local ok, image = pcall(function()
			return Players:GetUserThumbnailAsync(userId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size180x180)
		end)
		if ok and image then
			thumbnailCache[userId] = image
			-- Discard late images if the head changed meanwhile.
			if view.shownHeadUserId == userId then
				view.portrait.Image = image
			end
		end
	end)
end

local function renderCard(view: CardView, card: Types.Card?)
	local locked = pending ~= nil
	if not card then
		-- Unknown data is never shown as an empty slot.
		view.name.Text = "…"
		view.head.Text = ""
		view.footer.Text = ""
		view.plus.Visible = false
		view.portrait.Visible = true
		showPortrait(view, nil)
		setButton(view, "Loading…", COLORS.Join, false)
		return
	end

	local isPendingHere = pending ~= nil and pending.slotId == card.slotId

	if card.status == "Empty" then
		view.name.Text = "New village"
		view.head.Text = "Unclaimed"
		view.footer.Text = "Clan Head"
		view.plus.Visible = true
		view.portrait.Visible = false
		showPortrait(view, nil)
		if isPendingHere then
			setButton(view, "Founding…", COLORS.Found, false)
		else
			setButton(view, "Found · Age " .. Config.FounderAge, COLORS.Found, not locked)
		end
		return
	end

	view.name.Text = card.villageName
	view.head.Text = "Clan Head: " .. (card.headName or "?")
	view.plus.Visible = false
	view.portrait.Visible = true
	showPortrait(view, card.headUserId)
	view.footer.Text = if card.memberCount == 1 then "1 member" else card.memberCount .. " members"

	if isPendingHere then
		setButton(view, if pending and pending.intent == "Found" then "Founding…" else "Joining…", COLORS.Join, false)
	elseif card.status == "Active" then
		setButton(view, "Join · Age " .. Config.ChildAge, COLORS.Join, not locked)
	elseif card.status == "Loading" then
		setButton(view, "Clan Head arriving…", COLORS.Join, false)
	else
		setButton(view, "Waiting for Clan Head", COLORS.Join, false)
	end
end

local function renderAll()
	for slotId, view in views do
		renderCard(view, if cards then cards[slotId] else nil)
	end
end

local function setStatus(text: string)
	statusLabel.Text = text
end

-- Requests ------------------------------------------------------------------

local function sendPending()
	local p = pending
	if not p then
		return
	end
	SelectSlot:FireServer(p.requestId, p.slotId, p.intent, p.version)
	local requestId = p.requestId
	local attempt = p.attempts
	task.delay(Config.ClientRetryAfter, function()
		local current = pending
		if not current or current.requestId ~= requestId or current.attempts ~= attempt then
			return
		end
		if current.attempts >= Config.ClientMaxRetries then
			pending = nil
			setStatus(Config.Messages.NO_RESPONSE)
			renderAll()
			RequestLobby:FireServer()
			return
		end
		-- Same request id: the server replays its result instead of acting twice.
		current.attempts += 1
		setStatus("Checking your selection…")
		sendPending()
	end)
end

function LobbyController._choose(slotId: number)
	if closed or pending or not cards then
		return
	end
	local card = cards[slotId]
	local intent: Types.Intent
	if card.status == "Empty" then
		intent = "Found"
	elseif card.status == "Active" then
		intent = "Join"
	else
		return
	end
	requestCounter += 1
	pending = {
		requestId = requestCounter,
		slotId = slotId,
		intent = intent,
		version = card.version,
		attempts = 0,
	}
	setStatus("")
	renderAll()
	sendPending()
end

local function showHud(life: Types.OwnLife)
	if hud then
		hud:Destroy()
	end
	local screen = Instance.new("ScreenGui")
	screen.Name = "LifeHud"
	screen.ResetOnSpawn = false
	local text = Instance.new("TextLabel")
	text.Name = "Life"
	text.AutomaticSize = Enum.AutomaticSize.X
	text.Size = UDim2.fromOffset(0, 34)
	text.Position = UDim2.fromOffset(16, 12)
	text.BackgroundColor3 = COLORS.Card
	text.BackgroundTransparency = 0.15
	text.Font = BOLD
	text.TextSize = 18
	text.TextColor3 = COLORS.Text
	local role = if life.role == "Head" then "Clan Head" else "Child"
	text.Text = string.format("  %s · %s · Age %d  ", life.villageName, role, life.age)
	corner(text, 8)
	text.Parent = screen
	screen.Parent = player:WaitForChild("PlayerGui")
	hud = screen
end

local function restoreCamera()
	local character = player.Character or player.CharacterAdded:Wait()
	local humanoid = character:WaitForChild("Humanoid", 10) :: Humanoid?
	local camera = Workspace.CurrentCamera
	if humanoid then
		camera.CameraSubject = humanoid
	end
	camera.CameraType = Enum.CameraType.Custom
end

local function close()
	closed = true
	task.spawn(restoreCamera)
	local fade = TweenInfo.new(0.5)
	TweenService:Create(background, fade, { BackgroundTransparency = 1 }):Play()
	for _, d in background:GetDescendants() do
		if d:IsA("TextLabel") or d:IsA("TextButton") then
			TweenService:Create(d, fade, { TextTransparency = 1, BackgroundTransparency = 1 }):Play()
		elseif d:IsA("ImageLabel") then
			TweenService:Create(d, fade, { ImageTransparency = 1, BackgroundTransparency = 1 }):Play()
		elseif d:IsA("Frame") then
			TweenService:Create(d, fade, { BackgroundTransparency = 1 }):Play()
		end
	end
	task.delay(0.55, function()
		gui.Enabled = false
	end)
end

local function onSnapshot(revision: any, newCards: any)
	if typeof(revision) ~= "number" or typeof(newCards) ~= "table" then
		return
	end
	if revision <= lastRevision then
		return -- older or duplicate snapshot
	end
	lastRevision = revision
	cards = newCards
	if statusLabel.Text == "Loading villages…" then
		setStatus("")
	end
	if not closed then
		renderAll()
	end
end

local function onResult(requestId: any, code: any, ownLife: any)
	local p = pending
	if not p or requestId ~= p.requestId then
		return -- not the request we're waiting on
	end
	pending = nil
	if code == "OK" and ownLife then
		showHud(ownLife)
		close()
		return
	end
	setStatus(Config.Messages[code] or Config.Messages.BAD_REQUEST)
	renderAll()
	RequestLobby:FireServer() -- refresh and let the player choose again
end

-- Entry -----------------------------------------------------------------------

function LobbyController.start()
	build()
	layout()
	gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(layout)
	renderAll()

	local camera = Workspace.CurrentCamera
	camera.CameraType = Enum.CameraType.Scriptable
	camera.CFrame = CFrame.lookAt(Vector3.new(0, 60, 90), Vector3.new(0, 0, -60))

	-- Listen first, then ask for state.
	LobbySnapshot.OnClientEvent:Connect(onSnapshot)
	SelectionResult.OnClientEvent:Connect(onResult)
	RequestLobby:FireServer()
end

return LobbyController
```
