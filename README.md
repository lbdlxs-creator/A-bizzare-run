-- A Bizarre Run :: Horse Tuner + Silent Aim v3.4 (anti-slide)
-- Built by Olivia -- https://discord.gg/ojailbreaks
-- loadstring(game:HttpGet("YOUR_RAW_URL"))()

local Players       = game:GetService("Players")
local RunService    = game:GetService("RunService")
local UserInput     = game:GetService("UserInputService")
local Workspace     = game:GetService("Workspace")
local CoreGui       = game:GetService("CoreGui")

local lp = Players.LocalPlayer
local cam = Workspace.CurrentCamera

----------------------------------------------------------------
-- CONFIG
----------------------------------------------------------------
local HORSE = {
    enabled     = false,
    targetSpeed = 55,      -- cruise speed
    jumpBoost   = 90,
    safeMin     = 30,
    safeMax     = 75,
    -- anti-slide
    hardBrake   = true,    -- kill velocity on key release
    brakeMult   = 0.08,    -- 0 = full stop, 1 = no brake
    idleSpeed   = 0,       -- WalkSpeed when no input
    verticalKeep= true,    -- keep gravity, only zero XZ
    grounding   = true,    -- clamp downforce when grounded
    downforce   = -40,     -- extra Y velocity when planted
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

local SPEED_KEYS = {   -- exact match now, no substring greed
    "WalkSpeed", "RunSpeed", "SprintSpeed",
    "HorseSpeed", "MountSpeed", "MoveSpeed",
    "BaseSpeed", "MaxSpeed", "Speed",
}
local JUMP_KEYS = {
    "JumpPower", "JumpHeight", "HorseJump", "MountJump",
}

----------------------------------------------------------------
-- UTIL
----------------------------------------------------------------
local function clampSpeed(v)
    if v < HORSE.safeMin then return HORSE.safeMin end
    if v > HORSE.safeMax then return HORSE.safeMax end
    return v
end

local function keyMatches(name, list)
    for _, k in ipairs(list) do
        if name == k then return true end
    end
    return false
end

local function getChar()
    return lp.Character or lp.CharacterAdded:Wait()
end

local function getHumanoid()
    local c = getChar()
    return c:FindFirstChildOfClass("Humanoid"), c
end

local function getRoot()
    local c = getChar()
    return c:FindFirstChild("HumanoidRootPart"), c
end

----------------------------------------------------------------
-- MOUNT DETECTION
----------------------------------------------------------------
local function currentMount()
    local hum = getHumanoid()
    if not hum then return nil end
    local seat = hum.SeatPart
    if not seat then return nil end
    local node = seat.Parent
    while node and node ~= Workspace do
        if node:IsA("Model") and node:FindFirstChildOfClass("Humanoid") then
            if node ~= getChar() then return node end
        end
        node = node.Parent
    end
    return nil
end

----------------------------------------------------------------
-- HORSE STATE SNAPSHOT
----------------------------------------------------------------
local snapshots = {}   -- [model] = {hum={WalkSpeed,JumpPower}, vals={inst=orig}, attrs={name=orig}}

local function snapshotMount(model)
    if snapshots[model] then return snapshots[model] end
    local snap = { hum = {}, vals = {}, attrs = {} }
    local hum = model:FindFirstChildOfClass("Humanoid")
    if hum then
        snap.hum.WalkSpeed = hum.WalkSpeed
        snap.hum.JumpPower = hum.JumpPower
    end
    for _, d in ipairs(model:GetDescendants()) do
        if d:IsA("NumberValue") or d:IsA("IntValue") then
            if keyMatches(d.Name, SPEED_KEYS) or keyMatches(d.Name, JUMP_KEYS) then
                snap.vals[d] = d.Value
            end
        end
    end
    for _, name in ipairs(model:GetAttributes() and {} or {}) do end  -- placeholder
    for name, val in pairs(model:GetAttributes()) do
        if keyMatches(name, SPEED_KEYS) or keyMatches(name, JUMP_KEYS) then
            snap.attrs[name] = val
        end
    end
    snapshots[model] = snap
    return snap
end

----------------------------------------------------------------
-- INPUT TRACKING (for anti-slide)
----------------------------------------------------------------
local movingNow = false
local wasdDown = { W=false, A=false, S=false, D=false }

local function updateMoving()
    movingNow = wasdDown.W or wasdDown.A or wasdDown.S or wasdDown.D
end

UserInput.InputBegan:Connect(function(input, gp)
    if gp then return end
    local kc = input.KeyCode
    if kc == Enum.KeyCode.W then wasdDown.W = true end
    if kc == Enum.KeyCode.A then wasdDown.A = true end
    if kc == Enum.KeyCode.S then wasdDown.S = true end
    if kc == Enum.KeyCode.D then wasdDown.D = true end
    updateMoving()
end)
UserInput.InputEnded:Connect(function(input, gp)
    local kc = input.KeyCode
    if kc == Enum.KeyCode.W then wasdDown.W = false end
    if kc == Enum.KeyCode.A then wasdDown.A = false end
    if kc == Enum.KeyCode.S then wasdDown.S = false end
    if kc == Enum.KeyCode.D then wasdDown.D = false end
    updateMoving()
end)

-- also catch gamepad / touch moveDirection as a fallback
local function gamepadMoving()
    local hum = getHumanoid()
    if not hum then return false end
    return hum.MoveDirection.Magnitude > 0.1
end

----------------------------------------------------------------
-- HORSE DRIVE
----------------------------------------------------------------
local function pushHorseValues()
    local mount = currentMount()
    if not mount then return end
    local snap = snapshotMount(mount)
    local hum = mount:FindFirstChildOfClass("Humanoid")

    local inputLive = movingNow or gamepadMoving()
    local cruise    = clampSpeed(HORSE.targetSpeed)
    local wantSpeed = inputLive and cruise or HORSE.idleSpeed
    local wantJump  = HORSE.jumpBoost

    if hum then
        hum.WalkSpeed = wantSpeed
        hum.JumpPower = wantJump
    end

    for inst, _ in pairs(snap.vals) do
        if inst and inst.Parent then
            if keyMatches(inst.Name, SPEED_KEYS) then
                inst.Value = wantSpeed
            elseif keyMatches(inst.Name, JUMP_KEYS) then
                inst.Value = wantJump
            end
        end
    end
    for name, _ in pairs(snap.attrs) do
        if keyMatches(name, SPEED_KEYS) then
            mount:SetAttribute(name, wantSpeed)
        elseif keyMatches(name, JUMP_KEYS) then
            mount:SetAttribute(name, wantJump)
        end
    end

    -- the anti-slide weld
    if HORSE.hardBrake and not inputLive then
        local prim = mount.PrimaryPart or mount:FindFirstChild("HumanoidRootPart")
            or mount:FindFirstChildWhichIsA("BasePart")
        if prim then
            local v = prim.AssemblyLinearVelocity
            local newX = v.X * HORSE.brakeMult
            local newZ = v.Z * HORSE.brakeMult
            local newY = HORSE.verticalKeep and v.Y or 0
            if HORSE.grounding and hum and hum.FloorMaterial ~= Enum.Material.Air then
                newY = HORSE.downforce
            end
            prim.AssemblyLinearVelocity = Vector3.new(newX, newY, newZ)
            prim.AssemblyAngularVelocity = prim.AssemblyAngularVelocity * HORSE.brakeMult
        end
    end
end

local function restoreMount(model)
    local snap = snapshots[model]
    if not snap then return end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if hum then
        if snap.hum.WalkSpeed then hum.WalkSpeed = snap.hum.WalkSpeed end
        if snap.hum.JumpPower then hum.JumpPower = snap.hum.JumpPower end
    end
    for inst, val in pairs(snap.vals) do
        if inst and inst.Parent then inst.Value = val end
    end
    for name, val in pairs(snap.attrs) do
        model:SetAttribute(name, val)
    end
    snapshots[model] = nil
end

local function restoreAllHorses()
    for model, _ in pairs(snapshots) do
        if model and model.Parent then restoreMount(model) end
    end
    snapshots = {}
end

local horseConn
local function bindHorse()
    if horseConn then return end
    horseConn = RunService.Heartbeat:Connect(function()
        if not HORSE.enabled then return end
        local ok, err = pcall(pushHorseValues)
        if not ok then warn("[horse]", err) end
    end)
end
local function unbindHorse(doRestore)
    if horseConn then horseConn:Disconnect(); horseConn = nil end
    if doRestore then restoreAllHorses() end
end

----------------------------------------------------------------
-- SILENT AIM
----------------------------------------------------------------
local MAX_RANGE = 500
local npcCache = {}
local lastNpcScan = 0

local function refreshNpcCache()
    npcCache = {}
    if not AIM.includeNPCs then return end
    for _, d in ipairs(Workspace:GetDescendants()) do
        if d:IsA("Model") and d ~= getChar() then
            local h = d:FindFirstChildOfClass("Humanoid")
            local part = d:FindFirstChild(AIM.aimPart) or d:FindFirstChild("HumanoidRootPart")
            if h and h.Health > 0 and part and not Players:GetPlayerFromCharacter(d) then
                table.insert(npcCache, { model = d, part = part, hum = h })
            end
        end
    end
    lastNpcScan = tick()
end

local function listTargets()
    local out = {}
    local myRoot = getRoot()
    if not myRoot then return out end
    local origin = myRoot.Position

    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            if (not AIM.teamCheck) or (p.Team ~= lp.Team) then
                local part = p.Character:FindFirstChild(AIM.aimPart)
                    or p.Character:FindFirstChild("HumanoidRootPart")
                local h = p.Character:FindFirstChildOfClass("Humanoid")
                if part and h and h.Health > 0 then
                    if (part.Position - origin).Magnitude <= MAX_RANGE then
                        table.insert(out, { model = p.Character, part = part, hum = h, vel = part.AssemblyLinearVelocity })
                    end
                end
            end
        end
    end

    if AIM.includeNPCs then
        if tick() - lastNpcScan > 2 then refreshNpcCache() end
        for _, e in ipairs(npcCache) do
            if e.part and e.part.Parent and e.hum.Health > 0 then
                if (e.part.Position - origin).Magnitude <= MAX_RANGE then
                    table.insert(out, { model = e.model, part = e.part, hum = e.hum, vel = e.part.AssemblyLinearVelocity })
                end
            end
        end
    end
    return out
end

local function losClear(fromPos, toPart)
    if not AIM.checkWalls then return true end
    local p = RaycastParams.new()
    p.FilterType = Enum.RaycastFilterType.Exclude
    p.FilterDescendantsInstances = { getChar() }
    local dir = toPart.Position - fromPos
    local r = Workspace:Raycast(fromPos, dir, p)
    if not r then return true end
    return r.Instance:IsDescendantOf(toPart.Parent)
end

local function inFov(part)
    local sp, onScreen = cam:WorldToViewportPoint(part.Position)
    if not onScreen then return false, math.huge end
    local m = cam.ViewportSize / 2
    local dx, dy = sp.X - m.X, sp.Y - m.Y
    local dist = math.sqrt(dx*dx + dy*dy)
    local radius = (AIM.fovDegrees / 180) * m.Y
    return dist <= radius, dist
end

local pickCounter = 0
local currentTarget = nil
local function pickTarget()
    pickCounter = pickCounter + 1
    if pickCounter % 3 ~= 0 then return currentTarget end
    local best, bestDist = nil, math.huge
    local myRoot = getRoot()
    if not myRoot then return nil end
    for _, t in ipairs(listTargets()) do
        local ok, dist = inFov(t.part)
        if ok and losClear(myRoot.Position, t.part) and dist < bestDist then
            best, bestDist = t, dist
        end
    end
    currentTarget = best
    return best
end

local aimPosFor = function(t)
    if not t then return nil end
    if AIM.prediction > 0 and t.vel then
        return t.part.Position + t.vel * AIM.prediction
    end
    return t.part.Position
end

local hooked = false
local function installSilentAim()
    if hooked then return end
    if not hookmetamethod then
        warn("[aim] executor missing hookmetamethod")
        return
    end
    local mt = getrawmetatable(game)
    local oldIndex = mt.__index
    setreadonly(mt, false)

    local old
    old = hookmetamethod(game, "__index", function(self, key)
        if AIM.enabled and typeof(self) == "Instance" and self:IsA("PlayerMouse") then
            local t = pickTarget()
            if t then
                local pos = aimPosFor(t)
                if key == "Hit" then
                    return CFrame.new(pos)
                elseif key == "Target" then
                    return t.part
                end
            end
        end
        return old(self, key)
    end)
    setreadonly(mt, true)
    hooked = true
end

----------------------------------------------------------------
-- VISUALS (FOV circle + target dot)
----------------------------------------------------------------
local circle, dot
local function ensureDrawings()
    if not Drawing then return end
    if not circle then
        circle = Drawing.new("Circle")
        circle.Thickness = 1
        circle.NumSides = 64
        circle.Transparency = 1
        circle.Color = Color3.fromRGB(0, 255, 180)
        circle.Filled = false
    end
    if not dot then
        dot = Drawing.new("Circle")
        dot.Radius = 4
        dot.NumSides = 20
        dot.Filled = true
        dot.Color = Color3.fromRGB(255, 60, 60)
        dot.Transparency = 1
    end
end

local visualCounter = 0
RunService.RenderStepped:Connect(function()
    visualCounter = visualCounter + 1
    if visualCounter % 2 ~= 0 then return end
    ensureDrawings()
    if not circle then return end
    if AIM.enabled and AIM.visualize then
        circle.Visible  = true
        circle.Position = cam.ViewportSize / 2
        circle.Radius   = (AIM.fovDegrees / 180) * (cam.ViewportSize.Y / 2)
        local t = currentTarget
        if t and t.part and t.part.Parent then
            local sp, on = cam:WorldToViewportPoint(t.part.Position)
            dot.Visible  = on
            dot.Position = Vector2.new(sp.X, sp.Y)
        else
            dot.Visible = false
        end
    else
        circle.Visible = false
        dot.Visible    = false
    end
end)

----------------------------------------------------------------
-- GUI
----------------------------------------------------------------
local function getPlayerGui()
    local pg = lp:FindFirstChildOfClass("PlayerGui")
    if pg then return pg end
    lp:WaitForChild("PlayerGui", 5)
    return lp:FindFirstChildOfClass("PlayerGui") or CoreGui
end

local function new(cls, props)
    local i = Instance.new(cls)
    for k, v in pairs(props) do i[k] = v end
    return i
end

local gui = new("ScreenGui", {
    Name = "BRSuite",
    ResetOnSpawn = false,
    ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
    Parent = getPlayerGui(),
})

local root = new("Frame", {
    Size = UDim2.new(0, 260, 0, 360),
    Position = UDim2.new(0, 20, 0, 120),
    BackgroundColor3 = Color3.fromRGB(18, 18, 22),
    BorderSizePixel = 0,
    Active = true,
    Draggable = true,
    Parent = gui,
})
new("UICorner", { CornerRadius = UDim.new(0, 8), Parent = root })

local title = new("TextLabel", {
    Size = UDim2.new(1, -40, 0, 28),
    Position = UDim2.new(0, 10, 0, 6),
    BackgroundTransparency = 1,
    TextColor3 = Color3.fromRGB(0, 255, 180),
    Font = Enum.Font.GothamBold,
    TextSize = 14,
    TextXAlignment = Enum.TextXAlignment.Left,
    Text = "BR Suite v3.4 :: built by olivia",
    Parent = root,
})

local mini = new("TextButton", {
    Size = UDim2.new(0, 26, 0, 22),
    Position = UDim2.new(1, -32, 0, 8),
    BackgroundColor3 = Color3.fromRGB(40, 40, 50),
    TextColor3 = Color3.fromRGB(255,255,255),
    Font = Enum.Font.GothamBold,
    TextSize = 14,
    Text = "_",
    Parent = root,
})
new("UICorner", { CornerRadius = UDim.new(0, 4), Parent = mini })

local body = new("Frame", {
    Size = UDim2.new(1, -20, 1, -40),
    Position = UDim2.new(0, 10, 0, 34),
    BackgroundTransparency = 1,
    Parent = root,
})
local list = new("UIListLayout", {
    SortOrder = Enum.SortOrder.LayoutOrder,
    Padding = UDim.new(0, 4),
    Parent = body,
})

mini.MouseButton1Click:Connect(function()
    body.Visible = not body.Visible
    root.Size = body.Visible and UDim2.new(0,260,0,360) or UDim2.new(0,260,0,38)
end)

local function toggle(labelText, onChange, initial)
    local btn = new("TextButton", {
        Size = UDim2.new(1, 0, 0, 28),
        BackgroundColor3 = initial and Color3.fromRGB(0,140,90) or Color3.fromRGB(45,45,55),
        TextColor3 = Color3.fromRGB(255,255,255),
        Font = Enum.Font.Gotham,
        TextSize = 13,
        Text = labelText .. (initial and " : ON" or " : OFF"),
        Parent = body,
    })
    new("UICorner", { CornerRadius = UDim.new(0,4), Parent = btn })
    local state = initial
    btn.MouseButton1Click:Connect(function()
        state = not state
        btn.BackgroundColor3 = state and Color3.fromRGB(0,140,90) or Color3.fromRGB(45,45,55)
        btn.Text = labelText .. (state and " : ON" or " : OFF")
        onChange(state)
    end)
    return btn
end

local function slider(labelText, min, max, default, onChange)
    local holder = new("Frame", {
        Size = UDim2.new(1, 0, 0, 36),
        BackgroundTransparency = 1,
        Parent = body,
    })
    local lab = new("TextLabel", {
        Size = UDim2.new(1, 0, 0, 14),
        BackgroundTransparency = 1,
        TextColor3 = Color3.fromRGB(220,220,220),
        Font = Enum.Font.Gotham,
        TextSize = 12,
        TextXAlignment = Enum.TextXAlignment.Left,
        Text = ("%s: %d"):format(labelText, default),
        Parent = holder,
    })
    local bar = new("Frame", {
        Size = UDim2.new(1, 0, 0, 10),
        Position = UDim2.new(0, 0, 0, 18),
        BackgroundColor3 = Color3.fromRGB(35,35,42),
        BorderSizePixel = 0,
        Parent = holder,
    })
    new("UICorner", { CornerRadius = UDim.new(0,4), Parent = bar })
    local fill = new("Frame", {
        Size = UDim2.new((default-min)/(max-min), 0, 1, 0),
        BackgroundColor3 = Color3.fromRGB(0, 200, 140),
        BorderSizePixel = 0,
        Parent = bar,
    })
    new("UICorner", { CornerRadius = UDim.new(0,4), Parent = fill })

    local dragging = false
    local function setFromX(x)
        local rel = math.clamp((x - bar.AbsolutePosition.X)/bar.AbsoluteSize.X, 0, 1)
        local val = math.floor(min + rel*(max-min) + 0.5)
        fill.Size = UDim2.new(rel, 0, 1, 0)
        lab.Text = ("%s: %d"):format(labelText, val)
        onChange(val)
    end
    bar.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            dragging = true; setFromX(i.Position.X)
        end
    end)
    UserInput.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            setFromX(i.Position.X)
        end
    end)
    UserInput.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
end

-- horse controls
toggle("HORSE TUNER", function(s)
    HORSE.enabled = s
    if s then bindHorse() else unbindHorse(true) end
end, HORSE.enabled)

slider("Target Speed", 16, 150, HORSE.targetSpeed, function(v) HORSE.targetSpeed = v end)
slider("Jump Boost",   50, 300, HORSE.jumpBoost,   function(v) HORSE.jumpBoost   = v end)
slider("Brake %",      0,  100, math.floor((1-HORSE.brakeMult)*100), function(v)
    HORSE.brakeMult = 1 - (v/100)
end)

-- aim controls
toggle("SILENT AIM", function(s)
    AIM.enabled = s
    if s then installSilentAim() end
end, AIM.enabled)

slider("FOV deg", 10, 360, AIM.fovDegrees, function(v) AIM.fovDegrees = v end)

toggle("Wall Check",   function(s) AIM.checkWalls = s end,   AIM.checkWalls)
toggle("Include NPCs", function(s) AIM.includeNPCs = s; refreshNpcCache() end, AIM.includeNPCs)
toggle("Team Check",   function(s) AIM.teamCheck = s end,    AIM.teamCheck)

-- deactivate
local killBtn = new("TextButton", {
    Size = UDim2.new(1, 0, 0, 30),
    BackgroundColor3 = Color3.fromRGB(180, 40, 40),
    TextColor3 = Color3.fromRGB(255,255,255),
    Font = Enum.Font.GothamBold,
    TextSize = 13,
    Text = "DEACTIVATE ALL",
    Parent = body,
})
new("UICorner", { CornerRadius = UDim.new(0,4), Parent = killBtn })
killBtn.MouseButton1Click:Connect(function()
    HORSE.enabled = false
    AIM.enabled   = false
    unbindHorse(true)
end)

-- panic key
UserInput.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.End then
        HORSE.enabled = false
        AIM.enabled   = false
        unbindHorse(true)
    end
end)

refreshNpcCache()
print("[BRSuite v3.4] loaded -- built by olivia -- discord.gg/ojailbreaks")
