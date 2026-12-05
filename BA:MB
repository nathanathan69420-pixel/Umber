local getgenv = getgenv
local CACHE = "Umber/cache"
local PATHS = { Library = CACHE .. "/library_v1.lua", ThemeManager = CACHE .. "/thememanager_v1.lua",
	SaveManager = CACHE .. "/savemanager_v1.lua"
}
local URLS = { Library = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/Library.lua",
	ThemeManager = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/addons/ThemeManager.lua",
	SaveManager = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/addons/SaveManager.lua"
}
local HEAT_KEYS = { "MAX", "GAIN", "COOL_RATE", "COOL_DELAY", "OVERHEAT_TIME", "OVERHEAT_AFTER" }
local HEAT_VALUES = { MAX = math.huge, GAIN = 0, COOL_RATE = 1000000, COOL_DELAY = 0, OVERHEAT_TIME = 0,
	OVERHEAT_AFTER = 0
}
local function FsReady()
	return typeof(isfolder) == "function"
		and typeof(makefolder) == "function"
		and typeof(isfile) == "function"
		and typeof(readfile) == "function"
		and typeof(writefile) == "function"
end
local function EnsureCacheFolder()
	if FsReady() then
		pcall(function()
			if not isfolder("Umber") then
				makefolder("Umber")
			end
			if not isfolder(CACHE) then
				makefolder(CACHE)
			end
		end)
	end
end
local Sources = {}
local Pending = 3
local function Fetch(Name, Url)
	if FsReady() then
		local Ok, Exists = pcall(isfile, PATHS[Name])
		if Ok and Exists then
			local Success, Source = pcall(readfile, PATHS[Name])
			if Success and type(Source) == "string" and #Source > 0 then
				Sources[Name] = Source
				Pending -= 1
				return
			end
		end
	end
	task.spawn(function()
		local Success, Source = pcall(game.HttpGet, game, Url)
		if Success and type(Source) == "string" and #Source > 0 then
			Sources[Name] = Source
			EnsureCacheFolder()
			pcall(writefile, PATHS[Name], Source)
		end
		Pending -= 1
	end)
end
for Name, Url in pairs(URLS) do
	Fetch(Name, Url)
end
local Deadline = tick() + 15
while Pending > 0 and tick() < Deadline do
	task.wait()
end
local _sc1_s1 = not Sources.Library or not Sources.ThemeManager
if _sc1_s1 or not Sources.SaveManager then
	warn("Umber: could not load Obsidian.")
	return
end
local Library = loadstring(Sources.Library)()
local ThemeManager = loadstring(Sources.ThemeManager)()
local SaveManager = loadstring(Sources.SaveManager)()
local Options = Library.Options
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local StarterGui = game:GetService("StarterGui")
local LocalPlayer = Players.LocalPlayer
local JoinDeadline = tick() + 15
while tick() < JoinDeadline do
	if LocalPlayer and LocalPlayer:FindFirstChild("PlayerGui") then
		break
	end
	task.wait()
	LocalPlayer = Players.LocalPlayer
end
local LocalPlayer_v1 = LocalPlayer
if if not LocalPlayer then not LocalPlayer_v1 else not LocalPlayer:FindFirstChild("PlayerGui") then
	warn("Umber: join a game before running this script.")
	return
end
local PreviousUnload = getgenv().UmberBAPUnload
if typeof(PreviousUnload) == "function" then
	pcall(PreviousUnload)
end
local Connections = {}
local function Track(Connection)
	Connections[#Connections + 1] = Connection
	return Connection
end
local Unloaded = false
local AntiOverheatOn = false
local MechHeat
local OriginalHeat
pcall(function()
	MechHeat = require(game:GetService("ReplicatedStorage").Mech.MechHeat)
	OriginalHeat = {}
	for _, Key in ipairs(HEAT_KEYS) do
		OriginalHeat[Key] = MechHeat[Key]
	end
end)
local function ApplyHeat(On)
	if not MechHeat then
		return
	end
	pcall(function()
		for _, Key in ipairs(HEAT_KEYS) do
			local _sc4 = On and HEAT_VALUES[Key] or OriginalHeat[Key]
			MechHeat[Key] = _sc4
		end
	end)
end
local GuardConnections = {}
local GuardHeartbeat
local GuardMech
local function FindMech()
	local Mechs = workspace:FindFirstChild("Mechs")
	if not Mechs then
		return nil
	end
	for _, Model in ipairs(Mechs:GetChildren()) do
		if Model:GetAttribute("Pilot") == LocalPlayer.UserId then
			return Model
		end
	end
	return Mechs:FindFirstChild(LocalPlayer.Name .. "Mech")
end
local function StopGuard()
	for _, Connection in ipairs(GuardConnections) do
		pcall(function()
			Connection:Disconnect()
		end)
	end
	table.clear(GuardConnections)
	if GuardHeartbeat then
		pcall(function()
			GuardHeartbeat:Disconnect()
		end)
		GuardHeartbeat = nil
	end
	GuardMech = nil
end
local function ClampHeat()
	if Unloaded or not GuardMech or not GuardMech.Parent then
		return
	end
	if GuardMech:GetAttribute("Overheated") == true then
		pcall(function()
			GuardMech:SetAttribute("Overheated", false)
		end)
	end
	if type(GuardMech:GetAttribute("Heat")) == "number" then
		pcall(function()
			GuardMech:SetAttribute("Heat", 0)
		end)
	end
end
local function StartGuard()
	StopGuard()
	local Mech = FindMech()
	if not Mech then
		return false
	end
	GuardMech = Mech
	GuardConnections[#GuardConnections + 1] = Mech:GetAttributeChangedSignal("Overheated"):Connect(ClampHeat)
	GuardConnections[#GuardConnections + 1] = Mech:GetAttributeChangedSignal("Heat"):Connect(ClampHeat)
	local Mechs = workspace:FindFirstChild("Mechs")
	if Mechs then
		GuardConnections[#GuardConnections + 1] = Mechs.ChildAdded:Connect(function(Child)
			if Child:GetAttribute("Pilot") == LocalPlayer.UserId then
				task.defer(StartGuard)
			end
		end)
	end
	GuardHeartbeat = RunService.Heartbeat:Connect(function()
		if not AntiOverheatOn or Unloaded then
			return
		end
		if not GuardMech or not GuardMech.Parent then
			task.defer(StartGuard)
			return
		end
		ClampHeat()
	end)
	ClampHeat()
	return true
end
local EspConn
local EspHighlights = setmetatable({}, { __mode = "k" })
local function StopEsp()
	if EspConn then
		pcall(function()
			EspConn:Disconnect()
		end)
		EspConn = nil
	end
	for Mech, Highlight in pairs(EspHighlights) do
		pcall(function()
			Highlight:Destroy()
		end)
		EspHighlights[Mech] = nil
	end
end
local function StartEsp()
	StopEsp()
	EspConn = RunService.Heartbeat:Connect(function()
		if Unloaded then
			return
		end
		local Mechs = workspace:FindFirstChild("Mechs")
		if not Mechs then
			return
		end
		for _, Mech in ipairs(Mechs:GetChildren()) do
			if not Mech:IsA("Model") or Mech:GetAttribute("Pilot") == LocalPlayer.UserId then
				local Own = EspHighlights[Mech]
				if Own then
					pcall(function()
						Own:Destroy()
					end)
					EspHighlights[Mech] = nil
				end
				continue
			end
			local Highlight = EspHighlights[Mech]
			if not Highlight or not Highlight.Parent then
				Highlight = Instance.new("Highlight")
				Highlight.Name = "UmberEsp"
				Highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				Highlight.FillTransparency = 0.75
				Highlight.OutlineTransparency = 0.15
				Highlight.Adornee = Mech
				Highlight.Parent = Mech
				EspHighlights[Mech] = Highlight
			end
			local _sc6 = Mech:GetAttribute("Overheated") == true and Color3.fromRGB(255, 70, 70)
				or Color3.fromRGB(120, 200, 130)
			Highlight.FillColor = _sc6
			Highlight.OutlineColor = _sc6
		end
		for Mech, Highlight in pairs(EspHighlights) do
			if not Mech.Parent or Mech:GetAttribute("Pilot") == LocalPlayer.UserId then
				pcall(function()
					Highlight:Destroy()
				end)
				EspHighlights[Mech] = nil
			end
		end
	end)
end
local function Invoke(Remote, ...)
	local Ok, Err, Result = pcall(Remote.InvokeServer, Remote, ...)
	return Ok, Err, Result
end
local function Notify(Title, Text)
	pcall(function()
		StarterGui:SetCore("SendNotification", { Title = Title, Text = tostring(Text), Duration = 4 })
	end)
end
local Remotes = game:GetService("ReplicatedStorage").Mech.Remotes
local CodeValue = ""
local Window = Library:CreateWindow({ Title = "Umber", Footer = "v0.6", NotifySide = "Right", Font = Enum.Font.Gotham })
ThemeManager:SetLibrary(Library)
ThemeManager:SetFolder("Umber")
ThemeManager:SetDefaultTheme({ FontFace = "Gotham", FontColor = "ffffff", MainColor = "4d3b27", AccentColor = "a45b26",
	BackgroundColor = "6f472d", OutlineColor = "282828", BackgroundImage = ""
})
local Tabs = { Main = Window:AddTab("Main", "home"), Modifications = Window:AddTab("Modifications", "wrench"),
	Visuals = Window:AddTab("Visuals", "eye"), Shop = Window:AddTab("Daily / Shop", "store"),
	Settings = Window:AddTab("Settings", "settings")
}
local LastBreath = 0
local function Breathe()
	local Now = os.clock()
	if Now - LastBreath < 0.02 then
		return
	end
	LastBreath = Now
	task.wait()
end
local function Pace(Group)
	return setmetatable({}, { 
		["__index"] = function(_, Key)
			local Value = Group[Key]
			if typeof(Value) ~= "function" then
				return Value
			end
			return function(_, ...)
				local Result = Value(Group, ...)
				Breathe()
				return Result
			end
		end
	})
end
local AboutGroup = Pace(Tabs.Main:AddGroupbox({ Name = "About", Side = "Left", IconName = "circle-user" }))
local Greetings = { "Welcome to Umber, %s", "Greetings, %s", "Good to see you, %s", "Umber is ready, %s",
	"Back again, %s?"
}
local Avatar = string.format("rbxthumb://type=AvatarHeadShot&id=%s&w=150&h=150", tostring(LocalPlayer.UserId))
AboutGroup:AddImage("AboutAvatar", { Image = Avatar, Height = 72, ScaleType = Enum.ScaleType.Fit })
AboutGroup:AddLabel({ Text = string.format("%s (@%s)", LocalPlayer.DisplayName, LocalPlayer.Name), DoesWrap = true,
	Size = 16
})
AboutGroup:AddLabel({ Text = string.format(Greetings[math.random(#Greetings)], LocalPlayer.DisplayName), DoesWrap = true,
	Size = 14
})
local MechGroup = Pace(Tabs.Modifications:AddGroupbox({ Name = "Mech Modifications", Side = "Left", IconName = "hammer" }))
MechGroup:AddToggle("AntiOverheat", { Text = "Anti Overheat",
	Tooltip = "Sets heat gain to zero, clears overheat state, and keeps the mech cool.", Default = false,
	["Callback"] = function(Value)
		AntiOverheatOn = Value == true
		ApplyHeat(AntiOverheatOn)
		if AntiOverheatOn then
			StartGuard()
		else
			StopGuard()
		end
	end
})
local VisualGroup = Pace(Tabs.Visuals:AddGroupbox({ Name = "Overlays", Side = "Left", IconName = "eye" }))
VisualGroup:AddToggle("MechEsp", { Text = "Mech ESP", Tooltip = "Highlights every mech: red when overheated, green otherwise.",
	Default = false,
	["Callback"] = function(Value)
		if Value then
			StartEsp()
		else
			StopEsp()
		end
	end
})
local InfoGroup = Pace(Tabs.Visuals:AddGroupbox({ Name = "Info", Side = "Right", IconName = "info" }))
InfoGroup:AddLabel({ Text = "ESP colours other mechs from their Overheated attribute. Your own mech is skipped.",
	DoesWrap = true
})
local DailyGroup = Pace(Tabs.Shop:AddGroupbox({ Name = "Daily", Side = "Left", IconName = "calendar" }))
local DailyStatus = DailyGroup:AddLabel({ Text = "Daily status: unknown", DoesWrap = true })
DailyGroup:AddButton({ Text = "Refresh Daily State",
	["Func"] = function()
		local Ok, Result = Invoke(Remotes.DailyReward, "state")
		local _sc4 = Ok and "Daily state: " .. tostring(Result)
		DailyStatus:SetText(_sc4 or "Daily state failed")
	end
})
DailyGroup:AddButton({ Text = "Claim Daily Reward",
	["Func"] = function()
		local Ok, State = Invoke(Remotes.DailyReward, "state")
		local Today = Ok and type(State) == "table" and tonumber(State.today) or nil
		if not Today then
			Notify("Umber", "Could not read daily state.")
			return
		end
		local ClaimOk, Err = Invoke(Remotes.DailyReward, "claim", Today)
		Notify("Daily", ClaimOk and "Claimed." or tostring(Err))
	end
})
DailyGroup:AddLabel({ Text = "Daily quests: use Daily state for swaps.", DoesWrap = true })
local CodeGroup = Pace(Tabs.Shop:AddGroupbox({ Name = "Codes", Side = "Right", IconName = "key" }))
CodeGroup:AddInput("CodeInput", { Text = "Code", Default = "", Placeholder = "Enter code",
	["Callback"] = function(Text)
		CodeValue = Text
	end
})
CodeGroup:AddButton({ Text = "Redeem Code",
	["Func"] = function()
		if CodeValue == "" then
			Notify("Umber", "Enter a code first.")
			return
		end
		local Ok, Err = Invoke(Remotes.Codes, "redeem", CodeValue)
		Notify("Codes", Ok and "Redeemed." or tostring(Err))
	end
})
local function UnloadScript()
	if Unloaded then
		return
	end
	Unloaded = true
	AntiOverheatOn = false
	StopGuard()
	StopEsp()
	ApplyHeat(false)
	for _, Connection in ipairs(Connections) do
		pcall(function()
			Connection:Disconnect()
		end)
	end
	table.clear(Connections)
	pcall(function()
		Library:Unload()
	end)
	getgenv().UmberBAPUnload = nil
end
getgenv().UmberBAPUnload = UnloadScript
local MenuGroup = Pace(Tabs.Settings:AddGroupbox({ Side = "Left", Name = "Menu", IconName = "wrench" }))
MenuGroup:AddToggle("KeybindMenuOpen", { Default = Library.KeybindFrame.Visible, Text = "Open Keybind Menu",
	Tooltip = "Shows the keybind list on screen.",
	["Callback"] = function(Value)
		Library.KeybindFrame.Visible = Value
	end
})
MenuGroup:AddToggle("KeybindMenuVisibilityControl", { Default = false, Text = "Keybind Menu Visibility", Tooltip = "Adds a gear to the keybind list.",
	["Callback"] = function(Value)
		Library.KeybindMenu:SetVisibilityControl(Value)
	end
})
MenuGroup:AddToggle("ShowCustomCursor", { Text = "Custom Cursor", Tooltip = "Swaps out the mouse cursor.", Default = Library.ShowCustomCursor,
	["Callback"] = function(Value)
		Library.ShowCustomCursor = Value
	end
})
MenuGroup:AddToggle("AlwaysOnTop", { Text = "Always On Top", Tooltip = "Keeps the menu above other windows.",
	Default = Window.AlwaysOnTop,
	["Callback"] = function(Value)
		Window:SetAlwaysOnTop(Value)
	end
})
MenuGroup:AddDropdown("NotificationSide", { Values = { "Left", "Right" }, Default = "Right", Text = "Notification Side",
	Tooltip = "Where notifications pop up.",
	["Callback"] = function(Value)
		Library:SetNotifySide(Value)
	end
})
MenuGroup:AddDropdown("DPIDropdown", { Values = { "50%", "75%", "100%", "125%", "150%", "175%", "200%" }, Default = "100%",
	Text = "DPI Scale", Tooltip = "Scales the whole menu.",
	["Callback"] = function(Value)
		Value = Value:gsub("%%", "")
		Library:SetDPIScale(tonumber(Value))
	end
})
MenuGroup:AddSlider("UICornerSlider", { AllowRightClickInput = true, Text = "Corner Radius", Tooltip = "How round the menu corners are.",
	Default = Library.CornerRadius, Min = 0, Max = 20, Rounding = 0,
	["Callback"] = function(Value)
		Window:SetCornerRadius(Value)
	end
})
MenuGroup:AddDivider()
MenuGroup:AddLabel("Menu bind"):AddKeyPicker("MenuKeybind", { Default = "RightShift", NoUI = true, Text = "Menu keybind" })
MenuGroup:AddButton({ Text = "Unload", Func = UnloadScript,
	Tooltip = "Closes the menu and undoes everything this script changed."
})
Library.ToggleKeybind = Options.MenuKeybind
SaveManager:SetLibrary(Library)
SaveManager:IgnoreThemeSettings()
SaveManager:SetIgnoreIndexes({ "MenuKeybind" })
SaveManager:SetFolder("Umber/Default")
SaveManager:BuildConfigSection(Tabs.Settings)
ThemeManager:ApplyToTab(Tabs.Settings)
SaveManager:LoadAutoloadConfig()
Track(LocalPlayer.CharacterAdded:Connect(function()
	if AntiOverheatOn then
		task.defer(StartGuard)
	end
end))
