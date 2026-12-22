local OrionLib = loadstring(game:HttpGet(('https://raw.githubusercontent.com/shlexware/Orion/main/source')))()

-- [DRAGGABLE PHILIPPINES TIME UI]
local function CreateTimeUI()
    local sg = Instance.new("ScreenGui", game.CoreGui)
    sg.Name = "PH_Time_Overlay"
    sg.ResetOnSpawn = false

    local frame = Instance.new("Frame", sg)
    frame.Size = UDim2.new(0, 150, 0, 40)
    frame.Position = UDim2.new(0, 10, 0, 50) 
    frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
    frame.BackgroundTransparency = 0.3
    frame.BorderSizePixel = 0
    frame.Active = true
    frame.Draggable = true 
    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 8)

    local tLabel = Instance.new("TextLabel", frame)
    tLabel.Size = UDim2.new(1, 0, 1, 0)
    tLabel.BackgroundTransparency = 1
    tLabel.TextColor3 = Color3.fromRGB(255, 140, 0)
    tLabel.TextSize = 16
    tLabel.Font = Enum.Font.GothamBold
    tLabel.Text = "PH Time: 00:00 AM"

    task.spawn(function()
        while true do
            local d = os.date("*t")
            local ampm = d.hour >= 12 and "PM" or "AM"
            local h = d.hour % 12
            if h == 0 then h = 12 end
            tLabel.Text = string.format("PH Time: %02d:%02d %s", h, d.min, ampm)
            task.wait(1)
        end
    end)
end

CreateTimeUI()

-- [BOOTING WINDOW]
local Window = OrionLib:MakeWindow({Name = "KurtKPZ Ultimate Troll V4", HidePremium = false, SaveConfig = true, ConfigFolder = "KurtKPZ_Orion"})

local LP = game.Players.LocalPlayer
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera

local InfJumpEnabled = false
local AimbotEnabled = false
local CurrentTarget = nil 
local NoclipEnabled = false
local SpinEnabled = false
local KillAuraEnabled = false
local HitboxEnabled = false
local HitboxSizeValue = 20
local FakeLagEnabled = false
local FakeLagLimit = 0.1

-- [[ MOVEMENT TAB ]]
local MainTab = Window:MakeTab({ Name = "Movement", Icon = "rbxassetid://4483345998" })

MainTab:AddSlider({
	Name = "WalkSpeed",
	Min = 16, Max = 500, Default = 16, Color = Color3.fromRGB(255,255,255), Increment = 1,
	Callback = function(Value) if LP.Character and LP.Character:FindFirstChild("Humanoid") then LP.Character.Humanoid.WalkSpeed = Value end end    
})

MainTab:AddSlider({
	Name = "Jump Power",
	Min = 50, Max = 500, Default = 50, Color = Color3.fromRGB(255,255,255), Increment = 1,
	Callback = function(Value) if LP.Character and LP.Character:FindFirstChild("Humanoid") then LP.Character.Humanoid.UseJumpPower = true LP.Character.Humanoid.JumpPower = Value end end    
})

MainTab:AddToggle({
	Name = "Noclip",
	Default = false,
	Callback = function(Value) NoclipEnabled = Value end
})

MainTab:AddToggle({
	Name = "Spinbot",
	Default = false,
	Callback = function(Value) SpinEnabled = Value end
})

MainTab:AddToggle({
	Name = "Infinite Jump",
	Default = false,
	Callback = function(Value) InfJumpEnabled = Value end
})

-- [[ COMBAT TAB ]]
local CombatTab = Window:MakeTab({ Name = "Combat & Aim", Icon = "rbxassetid://4483345998" })

CombatTab:AddToggle({
	Name = "Aimbot (Lock Camera)",
	Default = false,
	Callback = function(Value) AimbotEnabled = Value if not Value then CurrentTarget = nil end end
})

CombatTab:AddToggle({
	Name = "Kill Aura (15 Studs)",
	Default = false,
	Callback = function(Value) KillAuraEnabled = Value end
})

CombatTab:AddToggle({
	Name = "Hitbox Extender",
	Default = false,
	Callback = function(Value) HitboxEnabled = Value end
})

CombatTab:AddSlider({
	Name = "Hitbox Size",
	Min = 2, Max = 50, Default = 20, Color = Color3.fromRGB(255,0,0), Increment = 1,
	Callback = function(Value) HitboxSizeValue = Value end    
})

-- [[ VISUALS TAB ]]
local VisualTab = Window:MakeTab({ Name = "Visuals & FPS", Icon = "rbxassetid://4483345998" })

VisualTab:AddButton({
	Name = "ULTRA FPS BOOST",
	Callback = function()
		for _, v in pairs(game:GetDescendants()) do
			if v:IsA("Part") or v:IsA("MeshPart") then v.Material = Enum.Material.SmoothPlastic v.Color = Color3.fromRGB(163, 162, 165)
			elseif v:IsA("Decal") or v:IsA("Texture") or v:IsA("ParticleEmitter") then v:Destroy() end
		end
	end
})

VisualTab:AddButton({
	Name = "Adidas Community Animations",
	Callback = function()
		local function Apply(character)
			local anim = character:WaitForChild("Animate")
			anim.idle.Animation1.AnimationId = "rbxassetid://122257458498464"
			anim.walk.WalkAnim.AnimationId = "rbxassetid://122150855457006"
			anim.run.RunAnim.AnimationId = "rbxassetid://82598234841035"
		end
		if LP.Character then Apply(LP.Character) end
		LP.CharacterAdded:Connect(Apply)
	end
})

-- [[ MISC TAB ]]
local MiscTab = Window:MakeTab({ Name = "Misc & World", Icon = "rbxassetid://4483345998" })

MiscTab:AddButton({
	Name = "Rejoin Server",
	Callback = function() game:GetService("TeleportService"):Teleport(game.PlaceId, LP) end
})

MiscTab:AddButton({
	Name = "Server Hop",
	Callback = function()
		local Http = game:GetService("HttpService")
		local TPS = game:GetService("TeleportService")
		local Api = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Desc&limit=100"
		local _Servers = Http:JSONDecode(game:HttpGet(Api))
		for _, s in pairs(_Servers.data) do
			if s.playing < s.maxPlayers and s.id ~= game.JobId then
				TPS:TeleportToPlaceInstance(game.PlaceId, s.id, LP)
				break
			end
		end
	end
})

MiscTab:AddButton({
    Name = "Open KurtKPZ ESP Menu",
    Callback = function()
        local ESP_ENABLED = false
        local ESPObjects = {}
        local function updateESP()
            if ESP_ENABLED then
                for _, plr in pairs(Players:GetPlayers()) do
                    if plr ~= LP and plr.Character and not ESPObjects[plr] then
                        local h = Instance.new("Highlight", plr.Character)
                        h.FillColor = Color3.fromRGB(255, 0, 0)
                        ESPObjects[plr] = h
                    end
                end
            else
                for _, h in pairs(ESPObjects) do h:Destroy() end
                table.clear(ESPObjects)
            end
        end

        local gui = Instance.new("ScreenGui", game.CoreGui)
        local frame = Instance.new("Frame", gui)
        frame.Size = UDim2.new(0, 200, 0, 100)
        frame.Position = UDim2.new(0.05, 0, 0.4, 0)
        frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
        frame.Active = true
        frame.Draggable = true
        Instance.new("UICorner", frame)

        local button = Instance.new("TextButton", frame)
        button.Size = UDim2.new(1, -20, 0, 50)
        button.Position = UDim2.new(0, 10, 0, 25)
        button.Text = "ESP: OFF"
        button.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
        button.TextColor3 = Color3.new(1,1,1)
        Instance.new("UICorner", button)

        button.MouseButton1Click:Connect(function()
            ESP_ENABLED = not ESP_ENABLED
            button.Text = ESP_ENABLED and "ESP: ON" or "ESP: OFF"
            button.BackgroundColor3 = ESP_ENABLED and Color3.fromRGB(60,180,60) or Color3.fromRGB(180,60,60)
            updateESP()
        end)
    end
})

-- [[ LOGIC LOOPS ]]
RunService.Stepped:Connect(function()
    if NoclipEnabled and LP.Character then
        for _, v in pairs(LP.Character:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide = false end end
    end
    if SpinEnabled and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
        LP.Character.HumanoidRootPart.CFrame = LP.Character.HumanoidRootPart.CFrame * CFrame.Angles(0, math.rad(50), 0)
    end
end)

UIS.JumpRequest:Connect(function()
    if InfJumpEnabled and LP.Character and LP.Character:FindFirstChildOfClass("Humanoid") then
        LP.Character:FindFirstChildOfClass("Humanoid"):ChangeState("Jumping")
    end
end)

task.spawn(function()
    while task.wait(0.2) do
        for _, v in pairs(Players:GetPlayers()) do
            if v ~= LP and v.Character then
                if HitboxEnabled then
                    local p = v.Character:FindFirstChild("HumanoidRootPart") or v.Character:FindFirstChild("Head")
                    if p then p.Size = Vector3.new(HitboxSizeValue, HitboxSizeValue, HitboxSizeValue) p.Transparency = 0.5 p.CanCollide = false end
                end
                if KillAuraEnabled and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then
                    local hrp = v.Character:FindFirstChild("HumanoidRootPart")
                    if hrp and (LP.Character.HumanoidRootPart.Position - hrp.Position).Magnitude < 15 then
                        local tool = LP.Character:FindFirstChildOfClass("Tool")
                        if tool then tool:Activate() end
                    end
                end
            end
        end
    end
end)

OrionLib:Init()
