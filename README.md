-- A Bizarre Run :: Horse Tuner v3.5 (dual-mode + raw velocity)
-- Built by Olivia -- https://discord.gg/ojailbreaks

local Players    = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInput  = game:GetService("UserInputService")
local Workspace  = game:GetService("Workspace")
local CoreGui    = game:GetService("CoreGui")

local lp  = Players.LocalPlayer
local cam = Workspace.CurrentCamera

----------------------------------------------------------------
-- CONFIG
----------------------------------------------------------------
local HORSE = {
    enabled      = false,
    targetSpeed  = 80,
    jumpBoost    = 120,
    -- override mode: "auto" | "humanoid" | "velocity" | "both"
    mode         = "both",
    -- anti-slide
    hardBrake    = true,
    brakeMult    = 0.05,   -- 0.05 = kill 95% of XZ on release
    idleSpeed    = 0,
    downforce    = -60,
    -- velocity push (pushes mount forward on W)
    velocityPush = true,
    pushScale    = 1.0,    -- multiplier on target speed
    keepY        = true,
}

-- list of every name we consider a speed/jump key (exact match)
local SPEED_KEYS = {
    "WalkSpeed","RunSpeed","SprintSpeed","HorseSpeed","MountSpeed",
    "MoveSpeed","BaseSpeed","MaxSpeed","Speed","CurrentSpeed",
    "TopSpeed","GallopSpeed","TrotSpeed","Stamina",
}
local JUMP_KEYS = {
    "JumpPower","JumpHeight","HorseJump","MountJump","JumpBoost",
}

local function keyMatches(name, list)
    for _, k in ipairs(list) do if name == k then return true end end
    return false
end

----------------------------------------------------------------
-- CHAR / MOUNT RESOLVER (handles seated + character-is-mount)
----------------------------------------------------------------
local function getChar() return lp.Character or lp.CharacterAdded:Wait() end

local function getCharHumanoid()
    local c = getChar()
    return c:FindFirstChildOfClass("Humanoid"), c
end

local function getCharRoot()
    local c = getChar()
    return c:FindFirstChild("HumanoidRootPart")
        or c:FindFirstChild("Torso")
        or c:FindFirstChildWhichIsA("BasePart"), c
end

-- find a mount model: seated vehicle OR a Model in character tree with "horse" tag
local function findSeatedMount()
    local hum = getCharHumanoid()
    if not hum or not hum.SeatPart then return nil end
    local node = hum.SeatPart.Parent
    while node and node ~= Workspace do
        if node:IsA("Model") and node ~= getChar() then
            if node:FindFirstChildOfClass("Humanoid") or node.PrimaryPart or node:FindFirstChildWhichIsA("BasePart") then
                return node
            end
        end
        node = node.Parent
    end
    return nil
end

-- some bizarre-run variants have horse welded to character or as a child model
local function findWeldedMount()
    local c = getChar()
    for _, d in ipairs(c:GetChildren()) do
        if d:IsA("Model") and d:FindFirstChildWhichIsA("BasePart") then
            local n = d.Name:lower()
            if n:find("horse") or n:find("mount") or n:find("steed") then
                return d
            end
        end
    end
    for _, d in ipairs(Workspace:GetDescendants()) do
        if d:IsA("Model") and d:GetAttribute("Owner") == lp.UserId then
            return d
        end
    end
    return nil
end

-- resolver: returns {model, root, humanoid}; falls back to the character itself
local function resolveMount()
    local m = findSeatedMount() or findWeldedMount()
    if m then
        local h = m:FindFirstChildOfClass("Humanoid")
        local r = m.PrimaryPart
            or m:FindFirstChild("HumanoidRootPart")
            or m:FindFirstChild("Torso")
            or m:FindFirstChildWhichIsA("BasePart")
        return { model = m, root = r, hum = h, isChar = false }
    end
    -- fallback: you ARE the horse
    local hum, c = getCharHumanoid()
    local root   = getCharRoot()
    return { model = c, root = root, hum = hum, isChar = true }
end

----------------------------------------------------------------
-- SNAPSHOT
----------------------------------------------------------------
local snapshots = {}

local function snapshotTarget(mount)
    if not mount or not mount.model then return end
    if snapshots[mount.model] then return snapshots[mount.model] end
    local snap = { hum = {}, vals = {}, attrs = {} }
    if mount.hum then
        snap.hum.WalkSpeed = mount.hum.WalkSpeed
        snap.hum.JumpPower = mount.hum.JumpPower
    end
    for _, d in ipairs(mount.model:GetDescendants()) do
        if d:IsA("NumberValue") or d:IsA("IntValue") then
            if keyMatches(d.Name, SPEED_KEYS) or keyMatches(d.Name, JUMP_KEYS) then
                snap.vals[d] = d.Value
            end
        end
    end
    for name, val in pairs(mount.model:GetAttributes()) do
        if keyMatches(name, SPEED_KEYS) or keyMatches(name, JUMP_KEYS) then
            snap.attrs[name] = val
        end
    end
    -- also scan character for when you ARE the horse
    if not mount.isChar then
        local c = getChar()
        snap._char = { vals = {}, attrs = {} }
        for _, d in ipairs(c:GetDescendants()) do
            if (d:IsA("NumberValue") or d:IsA("IntValue"))
            and (keyMatches(d.Name, SPEED_KEYS) or keyMatches(d.Name, JUMP_KEYS)) then
                snap._char.vals[d] = d.Value
            end
        end
        for name, val in pairs(c:GetAttributes()) do
            if keyMatches(name, SPEED_KEYS) or keyMatches(name, JUMP_KEYS) then
                snap._char.attrs[name] = val
            end
        end
    end
    snapshots[mount.model] = snap
    return snap
end

----------------------------------------------------------------
-- INPUT TRACKING
----------------------------------------------------------------
local wasd = { W=false,A=false,S=false,D=false }
local function inputMoving()
    if wasd.W or wasd.A or wasd.S or wasd.D then return true end
    local hum = getCharHumanoid()
    return hum and hum.MoveDirection.Magnitude > 0.1 or false
end

UserInput.InputBegan:Connect(function(i, gp)
    if gp then return end
    local kc = i.KeyCode
    if kc == Enum.KeyCode.W then wasd.W = true end
    if kc == Enum.KeyCode.A then wasd.A = true end
    if kc == Enum.KeyCode.S then wasd.S = true end
    if kc == Enum.KeyCode.D then wasd.D = true end
end)
UserInput.InputEnded:Connect(function(i)
    local kc = i.KeyCode
    if kc == Enum.KeyCode.W then wasd.W = false end
    if kc == Enum.KeyCode.A then wasd.A = false end
    if kc == Enum.KeyCode.S then wasd.S = false end
    if kc == Enum.KeyCode.D then wasd.D = false end
end)

-- wish direction from WASD relative to camera (for velocity push)
local function wishDir()
    local f = cam.CFrame.LookVector
    local r = cam.CFrame.RightVector
    f = Vector3.new(f.X, 0, f.Z).Unit
    r = Vector3.new(r.X, 0, r.Z).Unit
    local v = Vector3.zero
    if wasd.W then v = v + f end
    if wasd.S then v = v - f end
    if wasd.D then v = v + r end
    if wasd.A then v = v - r end
    local hum = getCharHumanoid()
    if v.Magnitude < 0.01 and hum and hum.MoveDirection.Magnitude > 0.1 then
        v = Vector3.new(hum.MoveDirection.X, 0, hum.MoveDirection.Z)
    end
    if v.Magnitude < 0.01 then return nil end
    return v.Unit
end

----------------------------------------------------------------
-- DRIVE (humanoid + raw velocity, dual push)
----------------------------------------------------------------
local function drive()
    local mount = resolveMount()
    if not mount or not mount.root then return end
    snapshotTarget(mount)
    local snap  = snapshots[mount.model]
    local alive = inputMoving()
    local want  = alive and HORSE.targetSpeed or HORSE.idleSpeed

    -- humanoid push
    if HORSE.mode == "humanoid" or HORSE.mode == "both" or HORSE.mode == "auto" then
        if mount.hum then
            mount.hum.WalkSpeed = want
            mount.hum.JumpPower = HORSE.jumpBoost
            mount.hum.UseJumpPower = true
        end
        if snap then
            for inst,_ in pairs(snap.vals) do
                if inst and inst.Parent then
                    if keyMatches(inst.Name, SPEED_KEYS) then inst.Value = want
                    elseif keyMatches(inst.Name, JUMP_KEYS) then inst.Value = HORSE.jumpBoost end
                end
            end
            for name,_ in pairs(snap.attrs) do
                if keyMatches(name, SPEED_KEYS) then mount.model:SetAttribute(name, want)
                elseif keyMatches(name, JUMP_KEYS) then mount.model:SetAttribute(name, HORSE.jumpBoost) end
            end
            if snap._char then
                local c = getChar()
                for inst,_ in pairs(snap._char.vals) do
                    if inst and inst.Parent then
                        if keyMatches(inst.Name, SPEED_KEYS) then inst.Value = want
                        elseif keyMatches(inst.Name, JUMP_KEYS) then inst.Value = HORSE.jumpBoost end
                    end
                end
                for name,_ in pairs(snap._char.attrs) do
                    if keyMatches(name, SPEED_KEYS) then c:SetAttribute(name, want)
                    elseif keyMatches(name, JUMP_KEYS) then c:SetAttribute(name, HORSE.jumpBoost) end
                end
            end
        end
    end

    -- raw velocity push
    if HORSE.velocityPush and (HORSE.mode == "velocity" or HORSE.mode == "both") then
        local root = mount.root
        local v = root.AssemblyLinearVelocity
        local dir = alive and wishDir() or nil
        if dir and alive then
            local speed = HORSE.targetSpeed * HORSE.pushScale
            local newXZ = dir * speed
            root.AssemblyLinearVelocity = Vector3.new(newXZ.X, HORSE.keepY and v.Y or newXZ.Y, newXZ.Z)
        elseif HORSE.hardBrake and not alive then
            local nx = v.X * HORSE.brakeMult
            local nz = v.Z * HORSE.brakeMult
            local ny = HORSE.keepY and v.Y or 0
            if mount.hum and mount.hum.FloorMaterial ~= Enum.Material.Air then
                ny = HORSE.downforce
            end
            root.AssemblyLinearVelocity = Vector3.new(nx, ny, nz)
            root.AssemblyAngularVelocity = root.AssemblyAngularVelocity * HORSE.brakeMult
        end
    end
end

local function restoreAll()
    for model, snap in pairs(snapshots) do
        if model and model.Parent then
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
            if snap._char then
                local c = getChar()
                for inst, val in pairs(snap._char.vals) do
                    if inst and inst.Parent then inst.Value = val end
                end
                for name, val in pairs(snap._char.attrs) do
                    c:SetAttribute(name, val)
                end
            end
        end
    end
    snapshots = {}
end

local conn
local function bind()
    if conn then return end
    conn = RunService.Heartbeat:Connect(function()
        if not HORSE.enabled then return end
        local ok, err = pcall(drive)
        if not ok then warn("[horse]", err) end
    end)
end
local function unbind(restore)
    if conn then conn:Disconnect(); conn = nil end
    if restore then restoreAll() end
end

----------------------------------------------------------------
-- DIAGNOSTIC: what the mount actually is
----------------------------------------------------------------
local function diagnose()
    local m = resolveMount()
    print("------ BR DIAG ------")
    print("mount model :", m.model and m.model:GetFullName() or "nil")
    print("is character:", m.isChar)
    print("root part   :", m.root and m.root:GetFullName() or "nil")
    print("humanoid    :", m.hum and (m.hum.WalkSpeed .. " / " .. m.hum.JumpPower) or "nil")
    if m.model then
        local hits = {}
        for _, d in ipairs(m.model:GetDescendants()) do
            if (d:IsA("NumberValue") or d:IsA("IntValue")) and
               (keyMatches(d.Name, SPEED_KEYS) or keyMatches(d.Name, JUMP_KEYS)) then
                table.insert(hits, d:GetFullName() .. " = " .. tostring(d.Value))
            end
        end
        print("values      :", #hits)
        for _, h in ipairs(hits) do print("  ", h) end
        print("attributes  :")
        for name, val in pairs(m.model:GetAttributes()) do
            if keyMatches(name, SPEED_KEYS) or keyMatches(name, JUMP_KEYS) then
                print("  ", name, "=", val)
            end
        end
    end
    print("----------------------")
end

----------------------------------------------------------------
-- SILENT AIM (unchanged from v3.4, kept as module)
----------------------------------------------------------------
local AIM = {
    enabled = false, fovDegrees = 120, includeNPCs = true, checkWalls = false,
    prediction = 0.00, aimPart = "Head", teamCheck = false, visualize = true,
}
local MAX_RANGE = 500
local npcCache, lastScan, currentTarget, pickCounter = {}, 0, nil, 0

local function refreshNpcs()
    npcCache = {}
    if not AIM.includeNPCs then return end
    for _, d in ipairs(Workspace:GetDescendants()) do
        if d:IsA("Model") and d ~= getChar() then
            local h = d:FindFirstChildOfClass("Humanoid")
            local p = d:FindFirstChild(AIM.aimPart) or d:FindFirstChild("HumanoidRootPart")
            if h and h.Health > 0 and p and not Players:GetPlayerFromCharacter(d) then
                table.insert(npcCache, { model=d, part=p, hum=h })
            end
        end
    end
    lastScan = tick()
end

local function listTargets()
    local out, root = {}, getCharRoot()
    if not root then return out end
    local origin = root.Position
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            if (not AIM.teamCheck) or (p.Team ~= lp.Team) then
                local part = p.Character:FindFirstChild(AIM.aimPart) or p.Character:FindFirstChild("HumanoidRootPart")
                local h    = p.Character:FindFirstChildOfClass("Humanoid")
                if part and h and h.Health > 0 and (part.Position-origin).Magnitude <= MAX_RANGE then
                    table.insert(out, { part=part, hum=h, vel=part.AssemblyLinearVelocity, model=p.Character })
                end
            end
        end
    end
    if AIM.includeNPCs then
        if tick()-lastScan > 2 then refreshNpcs() end
        for _, e in ipairs(npcCache) do
            if e.part and e.part.Parent and e.hum.Health > 0 and (e.part.Position-origin).Magnitude <= MAX_RANGE then
                table.insert(out, { part=e.part, hum=e.hum, vel=e.part.AssemblyLinearVelocity, model=e.model })
            end
        end
    end
    return out
end

local function inFov(part)
    local sp, on = cam:WorldToViewportPoint(part.Position)
    if not on then return false, math.huge end
    local m = cam.ViewportSize/2
    local dx, dy = sp.X-m.X, sp.Y-m.Y
    local d = math.sqrt(dx*dx+dy*dy)
    return d <= (AIM.fovDegrees/180)*m.Y, d
end

local function losClear(fromPos, toPart)
    if not AIM.checkWalls then return true end
    local p = RaycastParams.new()
    p.FilterType = Enum.RaycastFilterType.Exclude
    p.FilterDescendantsInstances = { getChar() }
    local r = Workspace:Raycast(fromPos, toPart.Position-fromPos, p)
    if not r then return true end
    return r.Instance:IsDescendantOf(toPart.Parent)
end

local function pickTarget()
    pickCounter = pickCounter + 1
    if pickCounter % 3 ~= 0 then return currentTarget end
    local best, bd = nil, math.huge
    local root = getCharRoot()
    if not root then return nil end
    for _, t in ipairs(listTargets()) do
        local ok, d = inFov(t.part)
        if ok and losClear(root.Position, t.part) and d < bd then best, bd = t, d end
    end
    currentTarget = best
    return best
end

local hooked = false
local function installAim()
    if hooked or not hookmetamethod then
        if not hookmetamethod then warn("[aim] executor missing hookmetamethod") end
        return
    end
    local mt = getrawmetatable(game)
    setreadonly(mt, false)
    local old
    old = hookmetamethod(game, "__index", function(self, key)
        if AIM.enabled and typeof(self)=="Instance" and self:IsA("PlayerMouse") then
            local t = pickTarget()
            if t then
                local pos = (AIM.prediction>0 and t.vel) and (t.part.Position + t.vel*AIM.prediction) or t.part.Position
                if key == "Hit" then return CFrame.new(pos)
                elseif key == "Target" then return t.part end
            end
        end
        return old(self, key)
    end)
    setreadonly(mt, true)
    hooked = true
end

----------------------------------------------------------------
-- VISUALS
----------------------------------------------------------------
local circle, dot
RunService.RenderStepped:Connect(function()
    if not Drawing then return end
    if not circle then
        circle = Drawing.new("Circle")
        circle.Thickness, circle.NumSides, circle.Transparency = 1, 64, 1
        circle.Color, circle.Filled = Color3.fromRGB(0,255,180), false
        dot = Drawing.new("Circle")
        dot.Radius, dot.NumSides, dot.Filled, dot.Transparency = 4, 20, true, 1
        dot.Color = Color3.fromRGB(255,60,60)
    end
    if AIM.enabled and AIM.visualize then
        circle.Visible = true
        circle.Position = cam.ViewportSize/2
        circle.Radius = (AIM.fovDegrees/180)*(cam.ViewportSize.Y/2)
        local t = currentTarget
        if t and t.part and t.part.Parent then
            local sp, on = cam:WorldToViewportPoint(t.part.Position)
            dot.Visible, dot.Position = on, Vector2.new(sp.X, sp.Y)
        else dot.Visible = false end
    else circle.Visible, dot.Visible = false, false end
end)

----------------------------------------------------------------
-- GUI
----------------------------------------------------------------
local function playerGui()
    local pg = lp:FindFirstChildOfClass("PlayerGui")
    if pg then return pg end
    lp:WaitForChild("PlayerGui", 5)
    return lp:FindFirstChildOfClass("PlayerGui") or CoreGui
end

local function mk(cls, p)
    local i = Instance.new(cls)
    for k,v in pairs(p) do i[k]=v end
    return i
end

local gui = mk("ScreenGui",{Name="BRSuite",ResetOnSpawn=false,ZIndexBehavior=Enum.ZIndexBehavior.Sibling,Parent=playerGui()})
local root = mk("Frame",{Size=UDim2.new(0,280,0,460),Position=UDim2.new(0,20,0,100),BackgroundColor3=Color3.fromRGB(18,18,22),BorderSizePixel=0,Active=true,Draggable=true,Parent=gui})
mk("UICorner",{CornerRadius=UDim.new(0,8),Parent=root})
mk("TextLabel",{Size=UDim2.new(1,-40,0,28),Position=UDim2.new(0,10,0,6),BackgroundTransparency=1,TextColor3=Color3.fromRGB(0,255,180),Font=Enum.Font.GothamBold,TextSize=14,TextXAlignment=Enum.TextXAlignment.Left,Text="BR Suite v3.5 :: olivia",Parent=root})
local mini = mk("TextButton",{Size=UDim2.new(0,26,0,22),Position=UDim2.new(1,-32,0,8),BackgroundColor3=Color3.fromRGB(40,40,50),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.GothamBold,TextSize=14,Text="_",Parent=root})
mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=mini})
local body = mk("Frame",{Size=UDim2.new(1,-20,1,-40),Position=UDim2.new(0,10,0,34),BackgroundTransparency=1,Parent=root})
mk("UIListLayout",{SortOrder=Enum.SortOrder.LayoutOrder,Padding=UDim.new(0,4),Parent=body})
mini.MouseButton1Click:Connect(function()
    body.Visible = not body.Visible
    root.Size = body.Visible and UDim2.new(0,280,0,460) or UDim2.new(0,280,0,38)
end)

local function toggle(label, cb, init)
    local b = mk("TextButton",{Size=UDim2.new(1,0,0,28),BackgroundColor3=init and Color3.fromRGB(0,140,90) or Color3.fromRGB(45,45,55),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.Gotham,TextSize=13,Text=label..(init and " : ON" or " : OFF"),Parent=body})
    mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=b})
    local s = init
    b.MouseButton1Click:Connect(function()
        s = not s
        b.BackgroundColor3 = s and Color3.fromRGB(0,140,90) or Color3.fromRGB(45,45,55)
        b.Text = label..(s and " : ON" or " : OFF")
        cb(s)
    end)
end

local function slider(label, lo, hi, def, cb)
    local h = mk("Frame",{Size=UDim2.new(1,0,0,36),BackgroundTransparency=1,Parent=body})
    local l = mk("TextLabel",{Size=UDim2.new(1,0,0,14),BackgroundTransparency=1,TextColor3=Color3.fromRGB(220,220,220),Font=Enum.Font.Gotham,TextSize=12,TextXAlignment=Enum.TextXAlignment.Left,Text=string.format("%s: %d", label, def),Parent=h})
    local bar = mk("Frame",{Size=UDim2.new(1,0,0,10),Position=UDim2.new(0,0,0,18),BackgroundColor3=Color3.fromRGB(35,35,42),BorderSizePixel=0,Parent=h})
    mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=bar})
    local fill = mk("Frame",{Size=UDim2.new((def-lo)/(hi-lo),0,1,0),BackgroundColor3=Color3.fromRGB(0,200,140),BorderSizePixel=0,Parent=bar})
    mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=fill})
    local dragging = false
    local function setX(x)
        local r = math.clamp((x-bar.AbsolutePosition.X)/bar.AbsoluteSize.X,0,1)
        local v = math.floor(lo + r*(hi-lo) + 0.5)
        fill.Size = UDim2.new(r,0,1,0)
        l.Text = string.format("%s: %d", label, v)
        cb(v)
    end
    bar.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dragging=true; setX(i.Position.X) end end)
    UserInput.InputChanged:Connect(function(i) if dragging and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then setX(i.Position.X) end end)
    UserInput.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then dragging=false end end)
end

local function dropdown(label, opts, cb)
    local b = mk("TextButton",{Size=UDim2.new(1,0,0,26),BackgroundColor3=Color3.fromRGB(45,45,55),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.Gotham,TextSize=12,Text=label..": "..opts[1],Parent=body})
    mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=b})
    local idx = 1
    b.MouseButton1Click:Connect(function()
        idx = idx%#opts + 1
        b.Text = label..": "..opts[idx]
        cb(opts[idx])
    end)
end

-- horse
toggle("HORSE TUNER", function(s)
    HORSE.enabled = s
    if s then bind() else unbind(true) end
end, HORSE.enabled)

dropdown("Mode", {"both","humanoid","velocity"}, function(v) HORSE.mode = v end)
slider("Target Speed", 16, 250, HORSE.targetSpeed, function(v) HORSE.targetSpeed = v end)
slider("Jump Boost",   50, 400, HORSE.jumpBoost,   function(v) HORSE.jumpBoost = v end)
slider("Brake %", 0, 100, math.floor((1-HORSE.brakeMult)*100), function(v) HORSE.brakeMult = 1 - v/100 end)
toggle("Velocity Push", function(s) HORSE.velocityPush = s end, HORSE.velocityPush)

local diagBtn = mk("TextButton",{Size=UDim2.new(1,0,0,26),BackgroundColor3=Color3.fromRGB(60,60,90),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.GothamBold,TextSize=12,Text="DIAGNOSE MOUNT (F9 log)",Parent=body})
mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=diagBtn})
diagBtn.MouseButton1Click:Connect(diagnose)

-- aim
toggle("SILENT AIM", function(s) AIM.enabled = s; if s then installAim() end end, AIM.enabled)
slider("FOV deg", 10, 360, AIM.fovDegrees, function(v) AIM.fovDegrees = v end)
toggle("Wall Check",   function(s) AIM.checkWalls  = s end, AIM.checkWalls)
toggle("Include NPCs", function(s) AIM.includeNPCs = s; refreshNpcs() end, AIM.includeNPCs)
toggle("Team Check",   function(s) AIM.teamCheck   = s end, AIM.teamCheck)

-- deactivate
local kill = mk("TextButton",{Size=UDim2.new(1,0,0,30),BackgroundColor3=Color3.fromRGB(180,40,40),TextColor3=Color3.fromRGB(255,255,255),Font=Enum.Font.GothamBold,TextSize=13,Text="DEACTIVATE ALL",Parent=body})
mk("UICorner",{CornerRadius=UDim.new(0,4),Parent=kill})
kill.MouseButton1Click:Connect(function()
    HORSE.enabled = false
    AIM.enabled   = false
    unbind(true)
end)

-- panic
UserInput.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.KeyCode == Enum.KeyCode.End then
        HORSE.enabled = false; AIM.enabled = false; unbind(true)
    end
end)

refreshNpcs()
print("[BRSuite v3.5] loaded -- diagnose button logs mount shape -- built by olivia")
