--[[
IMPERIAL HUB — 99 Noites
- Emojis antigos nas categorias.
- Corrigido erro do AddTab.
- Aimbot ultra rápido na aba Config, segue oponente instantâneo.
- Bola do aimbot virou círculo linha fina (não preenchido).
]]

local function antiDetection()
    for _, gui in pairs(game:GetService("CoreGui"):GetChildren()) do
        if gui.Name:lower():find("cheat") or gui.Name:lower():find("hack") or gui.Name:lower():find("imperial") then
            gui.Name = "ScreenGui_" .. math.random(1000,9999)
        end
    end
    for k,v in pairs(getgenv()) do
        if type(k) == "string" and (k:lower():find("cheat") or k:lower():find("hack") or k:lower():find("imperial")) then
            getgenv()[k] = nil
        end
    end
    print = function() end
    warn = function() end
    if getconnections and game:GetService("Players").LocalPlayer and game:GetService("Players").LocalPlayer.Idled then
        for _, conn in pairs(getconnections(game:GetService("Players").LocalPlayer.Idled)) do
            conn:Disable()
        end
    end
end

antiDetection()
task.spawn(function()
    while true do
        antiDetection()
        task.wait(30)
    end
end)

local function safeLoad(url, name)
    local success, result = pcall(function()
        return loadstring(game:HttpGet(url))()
    end)
    if not success then
        game:GetService("StarterGui"):SetCore("SendNotification",{
            Title = "Erro",
            Text = "Falha ao carregar "..name..": "..tostring(result),
            Duration = 10
        })
        return nil
    end
    return result
end

local UIFramework = safeLoad("https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua", "UIFramework")
if not UIFramework then
    game:GetService("StarterGui"):SetCore("SendNotification",{Title="Erro",Text="Fluent não carregado. Hub não pode ser iniciado.",Duration=10})
    return
end

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

local function getGuiParent()
    local ok, _ = pcall(function() return CoreGui.Name end)
    if ok then return CoreGui end
    return LocalPlayer:WaitForChild("PlayerGui")
end

local SCRIPT_NAME = "IMPERIAL HUB — 99 Noites"
local SCRIPT_VERSION = "1.4.2"

local MainWindow, Tabs, Options
local FloatGui, BallButton

local currentWalk = 16
local currentJumpPower = 50

local autoClickEnabled = false
local autoClickCPS = 8
local autoClickConn

local woodFarmEnabled = false
local autoPromptEnabled = false

local SavedLocs = { UserLoc = nil, Base = nil, Safe = nil }

local espEnabled = false
local espTrackPlayers = true
local espTrackEnemies = true
local espFolder
local espMap = {}
local worldChildConn

-- Aimbot ultra rápido + círculo linha fina
local aimbotEnabled = false
local aimbotCircleGui
local aimbotConnection

local function showAimbotCircle()
    if aimbotCircleGui then aimbotCircleGui:Destroy() end
    aimbotCircleGui = Instance.new("ScreenGui")
    aimbotCircleGui.Name = "AimbotCircleGui"
    aimbotCircleGui.IgnoreGuiInset = true
    aimbotCircleGui.ResetOnSpawn = false
    aimbotCircleGui.Parent = getGuiParent()

    local ball = Instance.new("Frame")
    ball.AnchorPoint = Vector2.new(0.5,0.5)
    ball.Position = UDim2.new(0.5,0,0.5,0)
    ball.Size = UDim2.new(0, 260, 0, 260)
    ball.BackgroundTransparency = 1 -- transparente
    ball.BorderSizePixel = 0
    ball.Parent = aimbotCircleGui

    local circle = Instance.new("ImageLabel")
    circle.Size = UDim2.new(1,0,1,0)
    circle.BackgroundTransparency = 1
    circle.Image = "rbxassetid://4910790859" -- asset de círculo linha fina
    circle.ImageColor3 = Color3.fromRGB(80,120,255)
    circle.Parent = ball
end

local function hideAimbotCircle()
    if aimbotCircleGui then
        aimbotCircleGui:Destroy()
        aimbotCircleGui = nil
    end
end

local function getClosestEnemyToCircle()
    local enemies = {}
    for _,obj in ipairs(workspace:GetChildren()) do
        if obj:IsA("Model") and not Players:FindFirstChild(obj.Name) then
            local hum = obj:FindFirstChildOfClass("Humanoid")
            local head = obj:FindFirstChild("Head")
            if hum and hum.Health > 0 and head then
                table.insert(enemies, head)
            end
        end
    end
    local screenCenter = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    local range = 130
    local closest, dist = nil, range
    for _,head in ipairs(enemies) do
        local pos, onScreen = Camera:WorldToViewportPoint(head.Position)
        if onScreen then
            local d = (Vector2.new(pos.X,pos.Y)-screenCenter).Magnitude
            if d < dist then
                dist = d
                closest = head
            end
        end
    end
    return closest
end

local function enableAimbot()
    showAimbotCircle()
    aimbotEnabled = true
    if aimbotConnection then aimbotConnection:Disconnect() end
    aimbotConnection = RunService.RenderStepped:Connect(function()
        if not aimbotEnabled then return end
        local target = getClosestEnemyToCircle()
        if target then
            local pos, vis = Camera:WorldToViewportPoint(target.Position)
            if vis and type(mousemoverel) == "function" then
                local mousePos = UserInputService:GetMouseLocation()
                local dx = pos.X - mousePos.X
                local dy = pos.Y - mousePos.Y
                if math.abs(dx) > 1 or math.abs(dy) > 1 then
                    mousemoverel(dx, dy) -- ultra rápido, instantâneo
                end
            end
        end
    end)
end

local function disableAimbot()
    hideAimbotCircle()
    aimbotEnabled = false
    if aimbotConnection then aimbotConnection:Disconnect() aimbotConnection = nil end
end

local function getChar()
    return LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
end
local function getHumanoid()
    local c=getChar()
    return c and c:FindFirstChildOfClass("Humanoid")
end
local function getHRP()
    local c=getChar()
    return c and c:FindFirstChild("HumanoidRootPart")
end

local function applyStats()
    local hum = getHumanoid()
    if not hum then return end
    hum.WalkSpeed = currentWalk
    hum.UseJumpPower = true
    hum.JumpPower = currentJumpPower
    pcall(function() hum.JumpHeight = math.clamp((currentJumpPower-50)*0.6+7.2,7,150) end)
end
LocalPlayer.CharacterAdded:Connect(function()
    task.wait(0.4)
    applyStats()
end)

local function ensureBall()
    if FloatGui and FloatGui.Parent then return end
    FloatGui = Instance.new("ScreenGui")
    FloatGui.Name = "ScreenGui_" .. tostring(math.random(10000,99999))
    FloatGui.ResetOnSpawn = false
    FloatGui.IgnoreGuiInset = true
    FloatGui.Parent = getGuiParent()
    BallButton = Instance.new("ImageButton")
    BallButton.Name = "MainBall"
    BallButton.Size = UDim2.fromOffset(50, 50)
    BallButton.Position = UDim2.new(0.06, 0, 0.5, 0)
    BallButton.AnchorPoint = Vector2.new(0.5, 0.5)
    BallButton.BackgroundTransparency = 0
    BallButton.BackgroundColor3 = Color3.new(0, 0, 0)
    BallButton.ImageTransparency = 1
    BallButton.AutoButtonColor = true
    BallButton.ZIndex = 9999
    BallButton.Visible = false
    BallButton.Parent = FloatGui
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = BallButton
    local uiStroke = Instance.new("UIStroke")
    uiStroke.Thickness = 1
    uiStroke.Color = Color3.fromRGB(20, 20, 20)
    uiStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    uiStroke.Parent = BallButton
    local dragging, dragInput, dragStart, startPos
    local function update(input)
        local delta = input.Position - dragStart
        BallButton.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end
    BallButton.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = BallButton.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then dragging = false end
            end)
        end
    end)
    BallButton.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input == dragInput then update(input) end
    end)
    BallButton.MouseButton1Click:Connect(function()
        BallButton.Visible = false
        if not MainWindow then
            BuildHub(true)
        else
            MainWindow:Minimize(false)
        end
    end)
end

local function showBall() ensureBall(); BallButton.Visible = true end
local function hideBall() if BallButton then BallButton.Visible = false end end
local function ToggleHub(open)
    if open then
        if MainWindow then MainWindow:Minimize(false) end
        hideBall()
    else
        if MainWindow then MainWindow:Minimize(true) end
        showBall()
    end
end

local VirtualInputManager = game:FindService("VirtualInputManager")
local VirtualUser = game:FindService("VirtualUser")

local function clickOnce()
    local mousePos = UserInputService:GetMouseLocation()
    if VirtualInputManager then
        VirtualInputManager:SendMouseButtonEvent(mousePos.X, mousePos.Y, 0, true, game, 0)
        VirtualInputManager:SendMouseButtonEvent(mousePos.X, mousePos.Y, 0, false, game, 0)
        return
    end
    if VirtualUser then
        VirtualUser:Button1Down(Vector2.new(mousePos.X, mousePos.Y), Camera and Camera.CFrame or CFrame.new())
        task.wait(0.01)
        VirtualUser:Button1Up(Vector2.new(mousePos.X, mousePos.Y), Camera and Camera.CFrame or CFrame.new())
    end
    pcall(function() if mouse1click then mouse1click() end end)
end

local function startAutoClick()
    if autoClickConn then return end
    autoClickConn = RunService.Heartbeat:Connect(function()
        if not autoClickEnabled then return end
        local interval = 1 / math.clamp(autoClickCPS, 1, 30)
        if not _G.__imperial_nextClick then _G.__imperial_nextClick = tick() end
        if tick() >= _G.__imperial_nextClick then
            clickOnce()
            _G.__imperial_nextClick = tick() + interval
        end
    end)
end
local function stopAutoClick()
    if autoClickConn then autoClickConn:Disconnect(); autoClickConn = nil end
end

local TREE_HINTS = { "tree", "árvore", "arvore", "wood", "madeira", "log", "tronco" }
local function isTreeLike(inst)
    local n = string.lower(inst.Name or "")
    for _,h in ipairs(TREE_HINTS) do
        if string.find(n, h, 1, true) then return true end
    end
    return false
end

local function nearestTree(maxDist)
    maxDist = maxDist or 250
    local hrp = getHRP(); if not hrp then return end
    local best, bestPart, bd
    for _,inst in ipairs(workspace:GetDescendants()) do
        if (inst:IsA("Model") or inst:IsA("Folder") or inst:IsA("BasePart")) and isTreeLike(inst) then
            local part = inst:IsA("BasePart") and inst
                or (inst:FindFirstChild("HumanoidRootPart") or inst:FindFirstChild("PrimaryPart") or inst:FindFirstChildWhichIsA("BasePart"))
            if part and part.Position then
                local d = (part.Position - hrp.Position).Magnitude
                if d <= maxDist and (not bd or d < bd) then
                    best, bestPart, bd = inst, part, d
                end
            end
        end
    end
    return best, bestPart, bd
end

local function fireNearbyPrompts(maxDist)
    maxDist = maxDist or 16
    local hrp = getHRP(); if not hrp then return end
    for _,pp in ipairs(workspace:GetDescendants()) do
        if pp:IsA("ProximityPrompt") and pp.Enabled then
            local parent = pp.Parent
            local part = parent and (parent:IsA("BasePart") and parent or parent:FindFirstChildWhichIsA("BasePart"))
            if part then
                local d = (part.Position - hrp.Position).Magnitude
                if d <= (pp.MaxActivationDistance or maxDist) then
                    pcall(function() fireproximityprompt(pp) end)
                end
            end
        end
    end
end

task.spawn(function()
    while task.wait(0.15) do
        if woodFarmEnabled then
            local t, part = nearestTree(300)
            if t and part then
                local hrp = getHRP()
                if hrp then
                    pcall(function() hrp.CFrame = part.CFrame + Vector3.new(0, 3, 0) end)
                end
                fireNearbyPrompts(20)
                if autoClickEnabled and not autoClickConn then startAutoClick() end
            end
        end
        if autoPromptEnabled then
            fireNearbyPrompts(18)
        end
    end
end)

local function saveUserLocation()
    local hrp = getHRP(); if not hrp then return end
    SavedLocs.UserLoc = hrp.CFrame
    UIFramework:Notify({ Title = "Locais", Content = "Localização atual salva!", Duration = 4 })
end
local function tpToUserLocation()
    local cf = SavedLocs.UserLoc
    local hrp = getHRP()
    if cf and hrp then
        hrp.CFrame = cf
    else
        UIFramework:Notify({ Title = "Teleporte", Content = "Localização ainda não salva.", Duration = 5 })
    end
end

local function makeEspFolder()
    if espFolder and espFolder.Parent then return end
    espFolder = Instance.new("Folder")
    espFolder.Name = "ScreenESP_" .. tostring(math.random(10000,99999))
    espFolder.Parent = getGuiParent()
end

local ENEMY_HINTS = { "wolf", "werewolf", "lobisomem", "zombie", "zumbi", "monster", "hostil", "killer", "inimigo" }
local function looksHostileName(nl)
    for _,h in ipairs(ENEMY_HINTS) do
        if string.find(nl, h, 1, true) then return true end
    end
    return false
end

local function classify(model)
    local name = model.Name or "Entidade"
    local ln = string.lower(name)
    if Players:FindFirstChild(name) then
        return name, Color3.fromRGB(70,170,255), true
    end
    if ln:find("werewolf",1,true) or ln:find("lobisomem",1,true) or ln:find("wolf",1,true) then
        return "🐺 Lobisomem", Color3.fromRGB(255,80,80), false
    end
    if ln:find("zombie",1,true) or ln:find("zumbi",1,true) then
        return "🧟 Zumbi", Color3.fromRGB(130,255,130), false
    end
    if looksHostileName(ln) then
        return "👾 Inimigo: "..name, Color3.fromRGB(255,160,90), false
    end
    return "🤖 NPC: "..name, Color3.fromRGB(200,200,255), false
end

local function getAdornee(m)
    if m:IsA("Model") then
        return m:FindFirstChild("Head") or m:FindFirstChild("HumanoidRootPart") or m:FindFirstChildWhichIsA("BasePart")
    elseif m:IsA("BasePart") then
        return m
    end
end

local function destroyESP(model)
    local slot = espMap[model]
    if slot then
        if slot.bb then slot.bb:Destroy() end
        if slot.conn then slot.conn:Disconnect() end
        espMap[model] = nil
    end
end

local function createESP(model)
    if espMap[model] then return end
    local hum = model:FindFirstChildOfClass("Humanoid")
    local hasPart = getAdornee(model)
    if not hum and not hasPart then return end

    local label, color, isPlayer = classify(model)
    if (isPlayer and not espTrackPlayers) or ((not isPlayer) and not espTrackEnemies) then return end

    local bb = Instance.new("BillboardGui")
    bb.Name = "ESP_"..model.Name
    bb.AlwaysOnTop = true
    bb.Size = UDim2.new(0, 220, 0, 52)
    bb.StudsOffset = Vector3.new(0, 3.2, 0)
    bb.Parent = espFolder

    local tl = Instance.new("TextLabel")
    tl.BackgroundTransparency = 1
    tl.Size = UDim2.new(1,0,1,0)
    tl.Font = Enum.Font.GothamBold
    tl.TextScaled = true
    tl.TextStrokeTransparency = 0.5
    tl.TextColor3 = color
    tl.Parent = bb

    local conn; conn = RunService.RenderStepped:Connect(function()
        local hrp = getHRP(); local ador = getAdornee(model)
        if not (hrp and ador and model:IsDescendantOf(workspace)) then
            if conn then conn:Disconnect() end
            destroyESP(model)
            return
        end
        local d = (hrp.Position - ador.Position).Magnitude
        local newLabel, newColor = classify(model)
        tl.Text = ("%s\nDistância: %dm"):format(newLabel, math.floor(d))
        tl.TextColor3 = newColor
        bb.Adornee = ador
    end)
    espMap[model] = { bb=bb, conn=conn }
end

local function setESP(state)
    makeEspFolder()
    espEnabled = state
    for m,_ in pairs(espMap) do destroyESP(m) end
    if worldChildConn then worldChildConn:Disconnect(); worldChildConn = nil end
    if not state then
        espFolder:ClearAllChildren()
        table.clear(espMap)
        return
    end
    for _,obj in ipairs(workspace:GetChildren()) do
        if obj:IsA("Model") then
            if obj:FindFirstChildOfClass("Humanoid") or obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head") then
                createESP(obj)
            end
        end
    end
    worldChildConn = workspace.ChildAdded:Connect(function(obj)
        task.wait(0.4)
        if obj:IsA("Model") and (obj:FindFirstChildOfClass("Humanoid") or obj:FindFirstChild("HumanoidRootPart") or obj:FindFirstChild("Head")) then
            createESP(obj)
        end
    end)
end

function BuildHub(selectFirstTab)
    local ok, err = pcall(function()
        MainWindow = UIFramework:CreateWindow({
            Title = ("%s %s"):format(SCRIPT_NAME, UIFramework.Version or ""),
            SubTitle = "Feito com Fluent • v" .. SCRIPT_VERSION,
            TabWidth = 150,
            Size = UDim2.fromOffset(560, 420),
            Acrylic = true,
            Theme = "Dark",
            MinimizeKey = Enum.KeyCode.RightControl
        })

        if not MainWindow or not MainWindow.AddTab then
            UIFramework:Notify({Title="Erro",Content="Janela principal não criada ou método AddTab não existe!"})
            return
        end

        Tabs = {
            Main      = MainWindow:AddTab({ Title = "🏠 Main" }),
            Items     = MainWindow:AddTab({ Title = "🎒 Items" }),
            Teleports = MainWindow:AddTab({ Title = "🌀 Teleports" }),
            ESP       = MainWindow:AddTab({ Title = "👁️ ESP" }),
            Config    = MainWindow:AddTab({ Title = "⚙️ Config" }),
            Outros    = MainWindow:AddTab({ Title = "🛠️ Outros" })
        }
        Options = UIFramework.Options

        UIFramework:Notify({ Title = "IMPERIAL HUB", Content = "Carregado! Tecla I alterna, bolinha reabre.", Duration = 6 })

        do
            local originalMinimize = MainWindow.Minimize
            if typeof(originalMinimize) == "function" then
                MainWindow.Minimize = function(self, state)
                    originalMinimize(self, state)
                    if state == nil or state == true then showBall() else hideBall() end
                end
            end
        end

        task.spawn(function()
            while task.wait(0.25) do
                if not MainWindow then break end
                if UIFramework.Unloaded then
                    showBall()
                    MainWindow = nil
                    break
                end
            end
        end)

        Tabs.Main:AddParagraph({ Title = "Automação", Content = "AutoClick + Farm de Madeira + Auto-Interagir" })
        local AutoClickToggle = Tabs.Main:AddToggle("IMP_AutoClick", { Title = "AutoClick", Default = autoClickEnabled })
        AutoClickToggle:OnChanged(function(v)
            autoClickEnabled = v
            if v then startAutoClick() else stopAutoClick() end
        end)
        local CPS = Tabs.Main:AddSlider("IMP_CPS", {
            Title = "CPS (Cliques por segundo)",
            Description = "1 a 30 CPS",
            Default = autoClickCPS, Min = 1, Max = 30, Rounding = 0
        })
        CPS:OnChanged(function(v)
            autoClickCPS = v
        end)
        local FarmWoodToggle = Tabs.Main:AddToggle("IMP_FarmWood", { Title = "Farm de Madeira", Default = woodFarmEnabled })
        FarmWoodToggle:OnChanged(function(v) woodFarmEnabled = v end)
        local AutoPromptToggle = Tabs.Main:AddToggle("IMP_AutoPrompt", { Title = "Auto-Interagir (ProximityPrompt)", Default = autoPromptEnabled })
        AutoPromptToggle:OnChanged(function(v) autoPromptEnabled = v end)

        Tabs.Items:AddParagraph({ Title = "Gerenciar Itens", Content = "Traga Madeiras/Itens para Base ou Área Segura" })
        Tabs.Items:AddButton({ Title = "Trazer **Madeiras** para Base", Description = "Procura 'madeira/log/tronco' e move para Base", Callback = bringWoodToBase or function() end })
        Tabs.Items:AddButton({ Title = "Trazer **Itens** para Base", Description = "Procura 'item/loot/tool/drop' e move", Callback = function() if bringItemsTo then bringItemsTo("Base") end end })
        Tabs.Items:AddButton({ Title = "Trazer **Itens** para Área Segura", Description = "Move itens para o local 'Área Segura'", Callback = function() if bringItemsTo then bringItemsTo("Safe") end end })

        Tabs.Teleports:AddParagraph({ Title = "Teleporte", Content = "Salve sua localização e teleporte para ela." })
        Tabs.Teleports:AddButton({ Title = "Salvar minha localização", Callback = saveUserLocation })
        Tabs.Teleports:AddButton({ Title = "Teleportar para minha localização salva", Callback = tpToUserLocation })

        Tabs.ESP:AddParagraph({ Title = "ESP (Português + Distância)", Content = "Mostra tipo e distância em metros" })
        local EspToggle = Tabs.ESP:AddToggle("IMP_ESP", { Title = "Ativar ESP", Default = espEnabled })
        EspToggle:OnChanged(function(v) setESP(v) end)
        local EspPlayers = Tabs.ESP:AddToggle("IMP_ESP_PLAYERS", { Title = "Rastrear Jogadores", Default = espTrackPlayers })
        EspPlayers:OnChanged(function(v)
            espTrackPlayers = v
            if espEnabled then setESP(true) end
        end)
        local EspEnemies = Tabs.ESP:AddToggle("IMP_ESP_ENEMIES", { Title = "Rastrear Inimigos/NPCs", Default = espTrackEnemies })
        EspEnemies:OnChanged(function(v)
            espTrackEnemies = v
            if espEnabled then setESP(true) end
        end)

        Tabs.Config:AddParagraph({ Title="Tema e Interface", Content="Personalize o Hub" })
        local Keybind = Tabs.Config:AddKeybind("IMP_ToggleKey", {
            Title = "Atalho para Alternar Hub (I)", Mode = "Toggle", Default = "I",
            Callback = function(isOpen) if isOpen then ToggleHub(true) else ToggleHub(false) end end
        })

        -- AIMBOT EM CONFIG: Toggle, círculo linha fina, mira instantânea
        Tabs.Config:AddToggle("IMP_Aimbot", {
            Title = "Aimbot (Mira automática)",
            Default = false
        }):OnChanged(function(v)
            if v then
                enableAimbot()
                UIFramework:Notify({ Title = "Aimbot", Content = "Aimbot ativado!", Duration = 3 })
            else
                disableAimbot()
                UIFramework:Notify({ Title = "Aimbot", Content = "Aimbot desativado.", Duration = 2 })
            end
        end)

        Tabs.Outros:AddParagraph({ Title = "Movimentação", Content = "Ajuste sua velocidade e super pulo" })
        local SpeedSlider = Tabs.Outros:AddSlider("IMP_Walk", {
            Title = "Velocidade (WalkSpeed)", Description = "16 (padrão) até 200", Default = currentWalk, Min = 16, Max = 200, Rounding = 0
        })
        SpeedSlider:OnChanged(function(val) currentWalk = val; applyStats() end)
        local JumpSlider = Tabs.Outros:AddSlider("IMP_Jump", {
            Title = "Super Pulo (JumpPower)", Description = "50 (padrão) até 300", Default = currentJumpPower, Min = 40, Max = 300, Rounding = 0
        })
        JumpSlider:OnChanged(function(val) currentJumpPower = val; applyStats() end)

        if selectFirstTab then MainWindow:SelectTab(1) end
        task.defer(applyStats)
    end)
    if not ok then
        UIFramework:Notify({ Title = "Erro do Hub", Content = "Falha ao construir interface: "..tostring(err), Duration = 8 })
    end
end

UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.I then
        if BallButton and BallButton.Visible then ToggleHub(true) else ToggleHub(false) end
    end
end)

ensureBall()
BuildHub(true)
UIFramework:Notify({ Title = SCRIPT_NAME, Content = "Use I para minimizar e a bolinha para reabrir.", Duration = 6 })
