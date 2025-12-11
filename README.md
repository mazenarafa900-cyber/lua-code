# lua-code


---------------------------------------------------------------------
--  CORE SYSTEM INITIALIZATION
---------------------------------------------------------------------

local Players = game:GetService("Players")
local DataStoreService = game:GetService("DataStoreService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local MoneyStore = DataStoreService:GetDataStore("playermoney")
local event = ReplicatedStorage:WaitForChild("core")

---------------------------------------------------------------------
--  LOGGER
---------------------------------------------------------------------

local function Log(msg)
	print("[CORE LOG] " .. tostring(msg))
end

local function Warn(msg)
	warn("[CORE WARN] " .. tostring(msg))
end

Log("System Booting...")
Log("Waiting for players to join...")

---------------------------------------------------------------------
--  CONFIG
---------------------------------------------------------------------

local AUTO_SAVE_INTERVAL = 60         -- autosave every 60 seconds
local MAX_MONEY_GAIN_PER_EVENT = 500  -- anti-exploit cap
local TOOL_NAME = "Sword"             -- tool rewarded
local COOLDOWN_TIME = 5               -- seconds between uses

-- table for multipliers (1 = normal, 2 = double)
local multipliers = {}

-- cooldown tracking
local cooldowns = {}

---------------------------------------------------------------------
--  PLAYER DATA LOADING
---------------------------------------------------------------------

local function loadPlayerData(player)
	Log("Loading data for " .. player.Name)

	local success, data = pcall(function()
		return MoneyStore:GetAsync(player.UserId)
	end)

	if success then
		Log("Data loaded: " .. tostring(data))
		return data or 0
	else
		Warn("Failed to load: " .. tostring(data))
		return 0
	end
end

---------------------------------------------------------------------
--  PLAYER DATA SAVING
---------------------------------------------------------------------

local function savePlayerData(player, value)
	Log("Saving data for " .. player.Name .. " | Value: " .. tostring(value))

	local success, err = pcall(function()
		MoneyStore:SetAsync(player.UserId, value)
	end)

	if success then
		Log("Save success.")
	else
		Warn("Save failed: " .. tostring(err))
	end
end

---------------------------------------------------------------------
--  AUTOSAVE LOOP
---------------------------------------------------------------------

task.spawn(function()
	while true do
		task.wait(AUTO_SAVE_INTERVAL)

		Log("Autosave tick...")

		for _, player in ipairs(Players:GetPlayers()) do
			if player:FindFirstChild("leaderstats") then
				local amount = player.leaderstats.Money.Value
				savePlayerData(player, amount)
			end
		end
	end
end)



local function canUse(player)
	if not cooldowns[player.UserId] then
		return true
	end

	if os.time() >= cooldowns[player.UserId] then
		return true
	end

	return false
end

local function setCooldown(player)
	cooldowns[player.UserId] = os.time() + COOLDOWN_TIME
end


local function givePlayerTool(player)
	local backpack = player:FindFirstChild("Backpack")
	if not backpack then return end

	local tool = ReplicatedStorage:FindFirstChild(TOOL_NAME)

	if tool then
		Log(player.Name .. " was given tool: " .. TOOL_NAME)
		tool:Clone().Parent = backpack
	else
		Warn("Tool not found: " .. TOOL_NAME)
	end
end



Players.PlayerAdded:Connect(function(player)
	Log("Player joined: " .. player.Name)

	-- leaderstats setup
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	local Money = Instance.new("IntValue")
	Money.Name = "Money"
	Money.Parent = leaderstats

	-- load money
	Money.Value = loadPlayerData(player)

	-- setup multiplier
	multipliers[player.UserId] = 1
	Log("Assigned default multiplier x1")

	-- track cooldown
	cooldowns[player.UserId] = 0
end)



event.OnServerEvent:Connect(function(player, amount)
	Log("Event fired by " .. player.Name)

	if not canUse(player) then
		Warn(player.Name .. " tried to use event during cooldown.")
		return
	end
	setCooldown(player)

	amount = tonumber(amount) or 50

	if amount > MAX_MONEY_GAIN_PER_EVENT then
		Warn(player.Name .. " attempted suspicious amount: " .. tostring(amount))
		return
	end

	local finalAmount = amount * (multipliers[player.UserId] or 1)

	player.leaderstats.Money.Value = player.leaderstats.Money.Value + finalAmount

	Log(player.Name .. " gained money: +" .. tostring(finalAmount))

	savePlayerData(player, player.leaderstats.Money.Value)

	-- give tool (optional part)
	givePlayerTool(player)
end)


Players.PlayerRemoving:Connect(function(player)
	Log("Player leaving: " .. player.Name)
	savePlayerData(player, player.leaderstats.Money.Value)

	multipliers[player.UserId] = nil
	cooldowns[player.UserId] = nil
end)



function giveDoubleMoney(player)
	Log("x2 multiplier activated for " .. player.Name)
	multipliers[player.UserId] = 2
end


RunService.Heartbeat:Connect(function(dt)
	if math.random(1, 300) == 1 then
		Log("Heartbeat check OK | dt=" .. tostring(dt))
	end
end)



Log("System fully loaded. Awaiting player interaction.")

--  END OF FILE — YOU'RE WELCOME
---------------------------------------------------------------------
