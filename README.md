-- A Bizarre Run :: Horse Tuner + Silent Aim FOV v3.2
-- modules: cavalo (speed + quick-brake) + silent aim p/ M1 e Steel Balls
-- FPS-tuned: 30Hz target pick, 500-stud range filter, cached NPC list, LOS raycast only on winner.
-- GUI tem minimize (clique no "—"). DEACTIVATE ALL restaura tudo ao stock.

local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Workspace        = game:GetService("Workspace")

local lp     = Players.LocalPlayer
local camera = Workspace.CurrentCamera

local HORSE = {
    enabled     = false,
    targetSpeed = 55,
    jumpBoost   = 90,
    safeMin     = 40,
    safeMax     = 75,
    autoBrake   = true,
    brakePower  = 0.35,
    brakeDelay  = 0.08,
}

local AIM = {
    enabled     = false,
    fovDegrees  = 120,
    includeNPCs = true,
    checkWalls  = false,
    prediction  = 0.00,
    aimPart     = "Head",
    teamCheck   = false,
    visualize   = true,
}

local SPEED_KEYS = {
    "speed","walk","walkspeed","velocity","run","gallop","horse","mount",
    "maxspeed","topspeed","sprint","boost"
}

local horseSnapshots   = {}
local horseConnections = {}
local horseBound       = false
local idleSince

local aimTarget, aimTargetPart     = nil, nil
local silentAimInstalled            = false
local origIndex, origNamecall

local npcCache, lastNpcScan = {}, 0
local pickTick   = 0
local MAX_RANGE  = 500

local mainConn, gui

local function round(n, d) d = d or 1; return math.floor(n/d + 0.5) * d end
local function isAlive(char)
    if not char or not char.Parent then return false end
    local h = char:FindFirstChildOfClass("Humanoid")
    return h and h.Health > 0
end
local function partOf(char)
    return char:FindFirstChild(AIM.aimPart)
        or char:FindFirstChild("Head")
        or char:FindFirstChild("HumanoidRootPart")
        or char.PrimaryPart
end
local function notify(msg) print("[BRSuite]", msg) end

----------------------------------------------------------------
-- HORSE MODULE
----------------------------------------------------------------
local function currentMount()
    local char = lp.Character; if not char then return nil end
    local hum = char:FindFirstChildOfClass("Humanoid"); if not hum then return nil end
    local seat = hum.SeatPart; if not seat then return nil end
    local node = seat
    while node and node ~= Workspace do
        if node:IsA("Model") and node:FindFirstChildOfClass("Humanoid") then return node end
        node = node.Parent
    end
end

local function snapshotMount(mount)
    if horseSnapshots[mount] then return horseSnapshots[mount] end
    local snap = { values = {}, attrs = {} }
    local hum = mount:FindFirstChildOfClass("Humanoid")
    if hum then snap.ws = hum.WalkSpeed; snap.jp = hum.JumpPower end
    for _, d in ipairs(mount:GetDescendants()) do
        if d:IsA("NumberValue") or d:IsA("IntValue") then
            local name = string.lower(d.Name)
            for _, key in ipairs(SPEED_KEYS) do
                if string.find(name, key, 1, true) then snap.values[d] = d.Value; break end
            end
        end
    end
    for name, val in pairs(mount:GetAttributes()) do
        if type(val) == "number" then
            local low = string.lower(name)
            for _, key in ipairs(SPEED_KEYS) do
                if string.find(low, key, 1, true) then snap.attrs[name] = val; break end
            end
        end
    end
    horseSnapshots[mount] = snap
    return snap
end

local function pushHorseValues(mount)
    if not mount then idleSince = nil; return end
    local snap = snapshotMount(mount)
    local hum = mount:FindFirstChildOfClass("Humanoid")
    local target = math.clamp(HORSE.targetSpeed, HORSE.safeMin, HORSE.safeMax)
    if hum then
        if hum.WalkSpeed ~= target then hum.WalkSpeed = target end
        if hum.JumpPower ~= HORSE.jumpBoost then hum.JumpPower = HORSE.jumpBoost end
    end
    for v, _ in pairs(snap.values) do
        if v.Parent and v.Value ~= target then v.Value = target end
    end
    for name, _ in pairs(snap.attrs) do
        if mount:GetAttribute(name) ~= target then mount:SetAttribute(name, target) end
    end
    if HORSE.autoBrake and hum then
        local hrp = mount:FindFirstChild("HumanoidRootPart") or mount.PrimaryPart
        local pushing = hum.MoveDirection.Magnitude > 0.05
        if pushing then
            idleSince = nil
        else
            idleSince = idleSince or os.clock()
            if hrp and (os.clock() - idleSince) >= HORSE.brakeDelay then
                local v = hrp.AssemblyLinearVelocity
                if v and (v.X*v.X + v.Z*v.Z) > 4 then
                    local k = math.clamp(1 - HORSE.brakePower, 0, 1)
                    hrp.AssemblyLinearVelocity = Vector3.new(v.X * k, v.Y, v.Z * k)
                end
            end
        end
    else
        idleSince = nil
    end
end

local function restoreHorse(mount)
    local snap = horseSnapshots[mount]
    if not snap or not mount or not mount.Parent then return end
    local hum = mount:FindFirstChildOfClass("Humanoid")
    if hum then
        if snap.ws then hum.WalkSpeed = snap.ws end
        if snap.jp then hum.JumpPower = snap.jp end
    end
    for v, orig in pairs(snap.values) do if v.Parent then v.Value = orig end end
    for name, orig in pairs(snap.attrs) do mount:SetAttribute(name, orig) end
    horseSnapshots[mount] = nil
end

local function bindHorse()
    if horseBound then return end
    horseBound = true
    horseConnections[#horseConnections+1] = RunService.Heartbeat:Connect(function()
        if not HORSE.enabled then return end
        pushHorseValues(currentMount())
    end)
end

local function unbindHorse(restoreAll)
    horseBound = false
    for _, c in ipairs(horseConnections) do c:Disconnect() end
    horseConnections = {}
    if restoreAll then
        for mount, _ in pairs(horseSnapshots) do restoreHorse(mount) end
        horseSnapshots = {}
    end
end

----------------------------------------------------------------
-- AIM MODULE
----------------------------------------------------------------
local function refreshNpcCache()
    npcCache = {}
    local lpChar = lp.Character
    for _, m in ipairs(Workspace:GetDescendants()) do
        if m:IsA("Model") and m ~= lpChar and not Players:GetPlayerFromCharacter(m)
           and m:FindFirstChildOfClass("Humanoid") then
            npcCache[#npcCache+1] = m
        end
    end
end

local function listTargets()
    local out = {}
    local camPos = camera.CFrame.Position
    local maxDistSq = MAX_RANGE * MAX_RANGE

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character and isAlive(p.Character) then
            if not (AIM.teamCheck and lp.Team and p.Team == lp.Team) then
                local part = partOf(p.Character)
                if part and (part.Position - camPos).Magnitude <= MAX_RANGE then
                    out[#out+1] = { char = p.Character, part = part }
                end
            end
        end
    end

    if AIM.includeNPCs then
        if os.clock() - lastNpcScan > 2 then
            refreshNpcCache()
            lastNpcScan = os.clock()
        end
        for i = #npcCache, 1, -1 do
            local m = npcCache[i]
            if not m or not m.Parent or not isAlive(m) then
                table.remove(npcCache, i)
            else
                local part = partOf(m)
                if part then
                    local d = part.Position - camPos
                    if (d.X*d.X + d.Y*d.Y + d.Z*d.Z) <= maxDistSq then
                        out[#out+1] = { char = m, part = part }
                    end
                end
            end
        end
    end
    return out
end

local function losClear(fromPos, toPart)
    if not AIM.checkWalls then return true end
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = { lp.Character, toPart.Parent }
    local res = Workspace:Raycast(fromPos, toPart.Position - fromPos, params)
    return res == nil
end

local function predicted(part)
    if AIM.prediction <= 0 then return part.Position end
    local vel = part.AssemblyLinearVelocity
    if typeof(vel) ~= "Vector3" then return part.Position end
    return part.Position + vel * AIM.prediction
end

local function pickTarget()
    local center = camera.ViewportSize / 2
    local vpY    = camera.ViewportSize.Y
    local fovPx  = (AIM.fovDegrees * 0.5) * (vpY / camera.FieldOfView)
    local originPos = camera.CFrame.Position

    local best, bestDist, bestPart
    for _, t in ipairs(listTargets()) do
        local pos = predicted(t.part)
        local screen, onScreen = camera:WorldToViewportPoint(pos)
        if onScreen and screen.Z > 0 then
            local pix = Vector2.new(screen.X, screen.Y) - center
            local dist = pix.Magnitude
            if dist <= fovPx and (not bestDist or dist < bestDist) then
                best, bestDist, bestPart = t, dist, t.part
            end
        end
    end
    if best and AIM.checkWalls and not losClear(originPos, bestPart) then
        best, bestPart = nil, nil
    end
    aimTarget, aimTargetPart = best, bestPart
end

local function installSilentAim()
    if silentAimInstalled then return end
    if typeof(hookmetamethod) ~= "function" then
        warn("[BRSuite] executor sem hookmetamethod — silent aim indisponivel")
        return
    end
    local success = pcall(function()
        origIndex = hookmetamethod(game, "__index", function(self, key)
            if AIM.enabled and aimTargetPart and typeof(self) == "Instance" and self.ClassName == "PlayerMouse" then
                if key == "Hit" then
                    return CFrame.new(predicted(aimTargetPart))
                elseif key == "Target" then
                    return aimTargetPart
                elseif key == "X" then
                    local s = camera:WorldToViewportPoint(predicted(aimTargetPart))
                    return math.floor(s.X)
                elseif key == "Y" then
                    local s = camera:WorldToViewportPoint(predicted(aimTargetPart))
                    return math.floor(s.Y)
                end
            end
            return origIndex(self, key)
        end)

        origNamecall = hookmetamethod(game, "__namecall", function(self, ...)
            local method = getnamecallmethod()
            if AIM.enabled and aimTargetPart and method == "Raycast" and typeof(self) == "Instance" then
                local args = { ... }
                local origin, dir = args[1], args[2]
                if typeof(origin) == "Vector3" and typeof(dir) == "Vector3" then
                    args[2] = (predicted(aimTargetPart) - origin).Unit * dir.Magnitude
                    return origNamecall(self, table.unpack(args))
                end
            end
            return origNamecall(self, ...)
        end)
    end)
    if success then
        silentAimInstalled = true
        notify("silent aim hooks installed")
    end
end

local function neutralizeAim() aimTarget, aimTargetPart = nil, nil end

----------------------------------------------------------------
-- VISUALIZE
----------------------------------------------------------------
local fovCircle, tgtDot
local function initDraw()
    if not Drawing then return end
    fovCircle = Drawing.new("Circle")
    fovCircle.Thickness = 2; fovCircle.NumSides = 64
    fovCircle.Color = Color3.fromRGB(255,100,255)
    fovCircle.Filled = false; fovCircle.Transparency = 1; fovCircle.Visible = false
    tgtDot = Drawing.new("Circle")
    tgtDot.Thickness = 2; tgtDot.NumSides = 24; tgtDot.Radius = 6
    tgtDot.Color = Color3.fromRGB(0,255,170)
    tgtDot.Filled = true; tgtDot.Transparency = 1; tgtDot.Visible = false
end

local function updateDraw()
    if not fovCircle then return end
    local show = AIM.enabled and AIM.visualize
    local center = camera.ViewportSize / 2
    local vpY = camera.ViewportSize.Y
    fovCircle.Position = center
    fovCircle.Radius = (AIM.fovDegrees * 0.5) * (vpY / camera.FieldOfView)
    fovCircle.Visible = show
    if show and aimTargetPart then
        local s, on = camera:WorldToViewportPoint(predicted(aimTargetPart))
        if on then tgtDot.Position = Vector2.new(s.X, s.Y); tgtDot.Visible = true
        else tgtDot.Visible = false end
    else tgtDot.Visible = false end
end

----------------------------------------------------------------
-- MAIN LOOP
----------------------------------------------------------------
local function bindMain()
    if mainConn then return end
    mainConn = RunService.RenderStepped:Connect(function()
        if AIM.enabled then
            pickTick = pickTick + 1
            if pickTick >= 2 then
                pickTick = 0
                pickTarget()
            end
        end
        updateDraw()
    end)
end

----------------------------------------------------------------
-- GUI
----------------------------------------------------------------
local existing = lp:FindFirstChildOfClass("PlayerGui"):FindFirstChild("BRSuite")
if existing then existing:Destroy() end

gui = Instance.new("ScreenGui")
gui.Name = "BRSuite"
gui.ResetOnSpawn = false; gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = lp:FindFirstChildOfClass("PlayerGui")

local FULL_H, COMPACT_H = 520, 44

local root = Instance.new("Frame")
root.Size = UDim2.fromOffset(300, FULL_H)
root.Position = UDim2.fromOffset(40, 120)
root.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
root.BorderSizePixel = 0; root.Active = true; root.Draggable = true
root.ClipsDescendants = true; root.Parent = gui
Instance.new("UICorner", root).CornerRadius = UDim.new(0, 10)
local stroke = Instance.new("UIStroke", root)
stroke.Color = Color3.fromRGB(80,80,110); stroke.Thickness = 1

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -60, 0, 24); title.Position = UDim2.fromOffset(10, 6)
title.BackgroundTransparency = 1
title.Text = "A Bizarre Run Suite v3.2"
title.Font = Enum.Font.GothamBold; title.TextSize = 15
title.TextColor3 = Color3.fromRGB(240,240,255); title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = root

local subtitle = Instance.new("TextLabel")
subtitle.Size = UDim2.new(1, -60, 0, 14); subtitle.Position = UDim2.fromOffset(10, 28)
subtitle.BackgroundTransparency = 1
subtitle.Text = "horse tuner + silent aim FOV"
subtitle.Font = Enum.Font.Gotham; subtitle.TextSize = 11
subtitle.TextColor3 = Color3.fromRGB(150,150,170); subtitle.TextXAlignment = Enum.TextXAlignment.Left
subtitle.Parent = root

local minBtn = Instance.new("TextButton")
minBtn.Size = UDim2.fromOffset(28, 28); minBtn.Position = UDim2.new(1, -36, 0, 6)
minBtn.BackgroundColor3 = Color3.fromRGB(45,50,70); minBtn.BorderSizePixel = 0
minBtn.Text = "—"; minBtn.Font = Enum.Font.GothamBold; minBtn.TextSize = 18
minBtn.TextColor3 = Color3.fromRGB(240,240,255); minBtn.AutoButtonColor = false
minBtn.Parent = root
Instance.new("UICorner", minBtn).CornerRadius = UDim.new(0, 6)

local minimized = false
local body
minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    root.Size = UDim2.fromOffset(300, minimized and COMPACT_H or FULL_H)
    minBtn.Text = minimized and "+" or "—"
    subtitle.Visible = not minimized
    if body then body.Visible = not minimized end
end)

body = Instance.new("Frame")
body.Size = UDim2.new(1, 0, 1, -46); body.Position = UDim2.fromOffset(0, 46)
body.BackgroundTransparency = 1; body.Parent = root

local function makeToggle(parent, y, label, default, onChange)
    local btn = Instance.new("TextButton")
    btn.Size = UDim2.new(1, -16, 0, 28); btn.Position = UDim2.fromOffset(8, y)
    btn.BackgroundColor3 = default and Color3.fromRGB(45,130,90) or Color3.fromRGB(45,50,65)
    btn.BorderSizePixel = 0
    btn.Text = (default and "[ON]  " or "[OFF] ") .. label
    btn.Font = Enum.Font.GothamBold; btn.TextSize = 13
    btn.TextColor3 = Color3.fromRGB(240,240,255); btn.AutoButtonColor = false
    btn.Parent = parent
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
    local state = default
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.BackgroundColor3 = state and Color3.fromRGB(45,130,90) or Color3.fromRGB(45,50,65)
        btn.Text = (state and "[ON]  " or "[OFF] ") .. label
        onChange(state)
    end)
end

local function makeSlider(parent, y, label, minV, maxV, default, step, onChange)
    local lab = Instance.new("TextLabel")
    lab.Size = UDim2.new(1, -16, 0, 16); lab.Position = UDim2.fromOffset(8, y)
    lab.BackgroundTransparency = 1; lab.Text = string.format("%s: %s", label, tostring(default))
    lab.Font = Enum.Font.Gotham; lab.TextSize = 12
    lab.TextColor3 = Color3.fromRGB(200,200,220); lab.TextXAlignment = Enum.TextXAlignment.Left
    lab.Parent = parent

    local bar = Instance.new("Frame")
    bar.Size = UDim2.new(1, -16, 0, 6); bar.Position = UDim2.fromOffset(8, y+18)
    bar.BackgroundColor3 = Color3.fromRGB(40,42,55); bar.BorderSizePixel = 0; bar.Parent = parent
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1,0)

    local fill = Instance.new("Frame")
    fill.BackgroundColor3 = Color3.fromRGB(150,110,255); fill.BorderSizePixel = 0
    fill.Size = UDim2.fromScale((default-minV)/(maxV-minV), 1); fill.Parent = bar
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1,0)

    local dragging = false
    local function setFromX(xAbs)
        local rel = math.clamp((xAbs - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
        local val = minV + rel * (maxV - minV)
        if step then val = round(val, step) end
        val = math.clamp(val, minV, maxV)
        fill.Size = UDim2.fromScale((val-minV)/(maxV-minV), 1)
        lab.Text = string.format("%s: %s", label, tostring(val))
        onChange(val)
    end
    bar.InputBegan:Connect(function(io)
        if io.UserInputType == Enum.UserInputType.MouseButton1 or io.UserInputType == Enum.UserInputType.Touch then
            dragging = true; setFromX(io.Position.X)
        end
    end)
    UserInputService.InputEnded:Connect(function(io)
        if io.UserInputType == Enum.UserInputType.MouseButton1 or io.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(io)
        if dragging and (io.UserInputType == Enum.UserInputType.MouseMovement or io.UserInputType == Enum.UserInputType.Touch) then
            setFromX(io.Position.X)
        end
    end)
end

local function sectionLabel(parent, y, text)
    local l = Instance.new("TextLabel")
    l.Size = UDim2.new(1, -16, 0, 14); l.Position = UDim2.fromOffset(8, y)
    l.BackgroundTransparency = 1; l.Text = text
    l.Font = Enum.Font.GothamBold; l.TextSize = 11
    l.TextColor3 = Color3.fromRGB(120,255,200); l.TextXAlignment = Enum.TextXAlignment.Left
    l.Parent = parent
end

sectionLabel(body, 4,  "CAVALO NORMAL")
makeToggle (body, 20, "Enable horse tuner", false, function(v)
    HORSE.enabled = v
    if v then bindHorse() else unbindHorse(true) end
end)
makeSlider (body, 54, "target speed", HORSE.safeMin, HORSE.safeMax, HORSE.targetSpeed, 1, function(v) HORSE.targetSpeed = v end)
makeSlider (body, 90, "jump power",   50, 150, HORSE.jumpBoost, 1, function(v) HORSE.jumpBoost = v end)
makeToggle (body, 122,"Quick-stop (auto brake)", HORSE.autoBrake, function(v) HORSE.autoBrake = v end)
makeSlider (body, 156,"brake power", 0.05, 0.8, HORSE.brakePower, 0.05, function(v) HORSE.brakePower = v end)

sectionLabel(body, 198, "SILENT AIM (M1 + Gyro Balls)")
makeToggle (body, 214, "Enable aim FOV", false, function(v)
    AIM.enabled = v
    if v then installSilentAim() else neutralizeAim() end
end)
makeSlider (body, 248, "FOV (deg)",      30, 360, AIM.fovDegrees, 5, function(v) AIM.fovDegrees = v end)
makeSlider (body, 284, "prediction (s)", 0, 0.5, AIM.prediction, 0.05, function(v) AIM.prediction = v end)
makeToggle (body, 318, "Include NPCs",   AIM.includeNPCs, function(v) AIM.includeNPCs = v end)
makeToggle (body, 350, "Wall check (LOS)", AIM.checkWalls, function(v) AIM.checkWalls = v end)

local offBtn = Instance.new("TextButton")
offBtn.Size = UDim2.new(1, -16, 0, 36); offBtn.Position = UDim2.fromOffset(8, 420)
offBtn.BackgroundColor3 = Color3.fromRGB(180, 50, 60); offBtn.BorderSizePixel = 0
offBtn.Text = "DEACTIVATE ALL"
offBtn.Font = Enum.Font.GothamBold; offBtn.TextSize = 14
offBtn.TextColor3 = Color3.fromRGB(255,255,255); offBtn.Parent = body
Instance.new("UICorner", offBtn).CornerRadius = UDim.new(0, 6)
offBtn.MouseButton1Click:Connect(function()
    HORSE.enabled = false; AIM.enabled = false
    unbindHorse(true); neutralizeAim()
    if fovCircle then fovCircle.Visible = false end
    if tgtDot then tgtDot.Visible = false end
    notify("deactivated (horse restored, aim neutralized)")
end)

initDraw()
bindMain()
notify("v3.2 live — horse tuner + silent aim (FPS-tuned: 30Hz pick, 500-stud range, cached NPCs).")
