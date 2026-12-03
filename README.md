-- A Bizarre Run :: BR Suite v4.2
-- Built by Olivia -- https://discord.gg/ojailbreaks
-- Potassium / UNC-compatible executor expected.

if getgenv().BRSuite then pcall(getgenv().BRSuite.unload) end
local Suite = {}
getgenv().BRSuite = Suite

----------------------------------------------------------------
local Players    = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInput  = game:GetService("UserInputService")
local Workspace  = game:GetService("Workspace")
local CoreGui    = game:GetService("CoreGui")
local ReplStor   = game:GetService("ReplicatedStorage")

local lp  = Players.LocalPlayer
local cam = Workspace.CurrentCamera

----------------------------------------------------------------
-- CONFIG
----------------------------------------------------------------
local HORSE = {
    enabled       = false,
    targetSpeed   = 80,
    jumpBoost     = 90,
    mode          = "auto",     -- "auto" | "humanoid" | "velocity"
    keepGravity   = true,
    stickToGround = true,
    maxAirborne   = 6,
    downforce     = -80,
    hardBrake     = true,
    brakeMult     = 0.02,
    restoreOnIdle = true,
}

local AIM = {
    enabled            = false,
    fovDegrees         = 110,
    aimPart            = "Head",
    includeNPCs        = true,
    teamCheck          = false,
    checkWalls         = false,
    prediction         = 0.25,
    visualize          = true,
    mouseHook          = true,
    remoteHook         = true,
    useAdvancedPredict = true,
    projectileSpeed    = 180,
    remotePat          = "hit damage shoot fire attack bullet throw ball spin launch release steel stand use skill ability projectile cast activate barrage rush zoom",
}

local SPEED_KEYS = {
    "WalkSpeed","RunSpeed","SprintSpeed","HorseSpeed","MountSpeed",
    "MoveSpeed","BaseSpeed","MaxSpeed","Speed","CurrentSpeed",
    "TopSpeed","GallopSpeed","TrotSpeed","Stamina",
}
local JUMP_KEYS = { "JumpPower","JumpHeight","HorseJump","MountJump","JumpBoost" }

local function matches(name, list)
    for _, k in ipairs(list) do if name == k then return true end end
    return false
end

----------------------------------------------------------------
-- CHAR / MOUNT
----------------------------------------------------------------
local function getChar() return lp.Character or lp.CharacterAdded:Wait() end
local function getHum()  return getChar():FindFirstChildOfClass("Humanoid") end
local function getRoot()
    local c = getChar()
    return c:FindFirstChild("HumanoidRootPart")
        or c:FindFirstChild("Torso")
        or c:FindFirstChildWhichIsA("BasePart")
end

local function findSeatedMount()
    local h = getHum(); if not h or not h.SeatPart then return nil end
    local n = h.SeatPart.Parent
    while n and n ~= Workspace do
        if n:IsA("Model") and n ~= getChar()
        and (n:FindFirstChildOfClass("Humanoid") or n.PrimaryPart or n:FindFirstChildWhichIsA("BasePart")) then
            return n
        end
        n = n.Parent
    end
    return nil
end

local function findWeldedMount()
    local c = getChar()
    for _, d in ipairs(c:GetChildren()) do
        local nm = d.Name:lower()
        if d:IsA("Model") and d:FindFirstChildWhichIsA("BasePart")
        and (nm:find("horse") or nm:find("mount") or nm:find("steed")) then return d end
    end
    for _, d in ipairs(Workspace:GetDescendants()) do
        if d:IsA("Model") and d:GetAttribute("Owner") == lp.UserId then return d end
    end
    return nil
end

local function resolveMount()
    local m = findSeatedMount() or findWeldedMount()
    if m then
        local r = m.PrimaryPart or m:FindFirstChild("HumanoidRootPart")
            or m:FindFirstChild("Torso") or m:FindFirstChildWhichIsA("BasePart")
        return { model=m, root=r, hum=m:FindFirstChildOfClass("Humanoid"), isChar=false }
    end
    return { model=getChar(), root=getRoot(), hum=getHum(), isChar=true }
end

local function clientOwns(part)
    if not part then return false end
    if part.Anchored then return false end
    local ok, owner = pcall(part.GetNetworkOwner, part)
    if not ok then return false end
    return owner == lp
end

----------------------------------------------------------------
-- GROUND / RAYCAST
----------------------------------------------------------------
local rc = RaycastParams.new()
rc.FilterType = Enum.RaycastFilterType.Exclude
rc.IgnoreWater = true

local function groundInfo(root)
    if not root then return nil, math.huge end
    rc.FilterDescendantsInstances = { getChar(), root.Parent }
    local hit = Workspace:Raycast(root.Position, Vector3.new(0, -500, 0), rc)
    if hit then return hit, (root.Position.Y - hit.Position.Y) end
    return nil, math.huge
end

----------------------------------------------------------------
-- INPUT SIGNAL (MoveDirection covers all input types)
----------------------------------------------------------------
local function wishDir()
    local hum = getHum()
    if not hum then return Vector3.zero, false end
    local md = hum.MoveDirection
    if md.Magnitude < 0.05 then return Vector3.zero, false end
    return Vector3.new(md.X, 0, md.Z).Unit, true
end

----------------------------------------------------------------
-- SNAPSHOTS / RESTORE
----------------------------------------------------------------
local snapshots = {}

local function snapshot(mount)
    if not mount or not mount.model then return end
    if snapshots[mount.model] then return end
    local snap = { hum = {}, vals = {}, attrs = {} }
    if mount.hum then
        snap.hum.WalkSpeed     = mount.hum.WalkSpeed
        snap.hum.JumpPower     = mount.hum.JumpPower
        snap.hum.UseJumpPower  = mount.hum.UseJumpPower
        snap.hum.PlatformStand = mount.hum.PlatformStand
    end
    for _, d in ipairs(mount.model:GetDescendants()) do
        if (d:IsA("NumberValue") or d:IsA("IntValue"))
        and (matches(d.Name, SPEED_KEYS) or matches(d.Name, JUMP_KEYS)) then
            snap.vals[d] = d.Value
        end
    end
    for name, val in pairs(mount.model:GetAttributes()) do
        if matches(name, SPEED_KEYS) or matches(name, JUMP_KEYS) then
            snap.attrs[name] = val
        end
    end
    snapshots[mount.model] = snap
end

local function restoreAll()
    for model, snap in pairs(snapshots) do
        if model and model.Parent then
            local hum = model:FindFirstChildOfClass("Humanoid")
            if hum then
                if snap.hum.WalkSpeed     then hum.WalkSpeed     = snap.hum.WalkSpeed     end
                if snap.hum.JumpPower     then hum.JumpPower     = snap.hum.JumpPower     end
                if snap.hum.UseJumpPower  ~= nil then hum.UseJumpPower  = snap.hum.UseJumpPower end
                if snap.hum.PlatformStand ~= nil then hum.PlatformStand = snap.hum.PlatformStand end
            end
            for inst, val in pairs(snap.vals) do
                if inst and inst.Parent then inst.Value = val end
            end
            for name, val in pairs(snap.attrs) do model:SetAttribute(name, val) end
        end
    end
    snapshots = {}
end

----------------------------------------------------------------
-- HORSE DRIVE
----------------------------------------------------------------
local function driveHumanoid(mount, want)
    if mount.hum then
        mount.hum.WalkSpeed    = want
        mount.hum.JumpPower    = HORSE.jumpBoost
        mount.hum.UseJumpPower = true
    end
    local snap = snapshots[mount.model]; if not snap then return end
    for inst, _ in pairs(snap.vals) do
        if inst and inst.Parent then
            if matches(inst.Name, SPEED_KEYS) then inst.Value = want
            elseif matches(inst.Name, JUMP_KEYS) then inst.Value = HORSE.jumpBoost end
        end
    end
    for name, _ in pairs(snap.attrs) do
        if matches(name, SPEED_KEYS) then mount.model:SetAttribute(name, want)
        elseif matches(name, JUMP_KEYS) then mount.model:SetAttribute(name, HORSE.jumpBoost) end
    end
end

local function driveVelocity(mount, want, live, dir)
    local root = mount.root
    if not root then return end
    local vel = root.AssemblyLinearVelocity
    local _, dist = groundInfo(root)
    local grounded = dist <= HORSE.maxAirborne

    if live and dir then
        if mount.hum and HORSE.restoreOnIdle then mount.hum.PlatformStand = true end
        local push = dir * want
        local newY = vel.Y
        if HORSE.keepGravity and grounded and newY > 5 then newY = 0 end
        if HORSE.stickToGround and grounded and not UserInput:IsKeyDown(Enum.KeyCode.Space) then
            newY = HORSE.downforce
        end
        root.AssemblyLinearVelocity = Vector3.new(push.X, newY, push.Z)
    else
        if mount.hum and HORSE.restoreOnIdle then mount.hum.PlatformStand = false end
        if HORSE.hardBrake then
            local nx = vel.X * HORSE.brakeMult
            local nz = vel.Z * HORSE.brakeMult
            local ny = HORSE.keepGravity and vel.Y or 0
            if HORSE.stickToGround and grounded then ny = HORSE.downforce end
            root.AssemblyLinearVelocity = Vector3.new(nx, ny, nz)
            root.AssemblyAngularVelocity = root.AssemblyAngularVelocity * HORSE.brakeMult
        end
    end
end

local function drive()
    local mount = resolveMount()
    if not mount or not mount.root then return end
    snapshot(mount)
    local dir, live = wishDir()
    local want = live and HORSE.targetSpeed or 0

    local mode = HORSE.mode
    if mode == "auto" then
        mode = clientOwns(mount.root) and "velocity" or "humanoid"
    end

    if mode == "humanoid" then
        driveHumanoid(mount, want)
    else
        driveHumanoid(mount, want)
        driveVelocity(mount, HORSE.targetSpeed, live, dir)
    end
end

local driveConn
local function startHorse()
    if driveConn then return end
    driveConn = RunService.Heartbeat:Connect(function()
        if not HORSE.enabled then return end
        local ok, err = pcall(drive)
        if not ok then warn("[horse]", err) end
    end)
end

local function stopHorse(restore)
    if driveConn then driveConn:Disconnect(); driveConn = nil end
    local m = resolveMount()
    if m.hum then m.hum.PlatformStand = false end
    if restore then restoreAll() end
end

----------------------------------------------------------------
-- SILENT AIM
----------------------------------------------------------------
local MAX_RANGE = 1000
local npcCache, lastScan, currentTarget, pickTick = {}, 0, nil, 0

local function scanNPCs()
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
    local out, root = {}, getRoot()
    if not root then return out end
    local origin = root.Position
    for _, p in ipairs(Players:GetPlayers()) do
        if p ~= lp and p.Character then
            if (not AIM.teamCheck) or (p.Team ~= lp.Team) then
                local part = p.Character:FindFirstChild(AIM.aimPart)
                    or p.Character:FindFirstChild("HumanoidRootPart")
                local h = p.Character:FindFirstChildOfClass("Humanoid")
                if part and h and h.Health > 0 and (part.Position-origin).Magnitude <= MAX_RANGE then
                    table.insert(out, { part=part, hum=h, model=p.Character, vel=part.AssemblyLinearVelocity })
                end
            end
        end
    end
    if AIM.includeNPCs then
        if tick()-lastScan > 2 then scanNPCs() end
        for _, e in ipairs(npcCache) do
            if e.part and e.part.Parent and e.hum.Health > 0
            and (e.part.Position-origin).Magnitude <= MAX_RANGE then
                table.insert(out, { part=e.part, hum=e.hum, model=e.model, vel=e.part.AssemblyLinearVelocity })
            end
        end
    end
    return out
end

local function inFov(part)
    local sp, on = cam:WorldToViewportPoint(part.Position)
    if not on then return false, math.huge end
    local m = cam.ViewportSize / 2
    local dx, dy = sp.X - m.X, sp.Y - m.Y
    local d = math.sqrt(dx*dx + dy*dy)
    local r = (AIM.fovDegrees / cam.FieldOfView) * m.Y
    return d <= r, d
end

local function losClear(from, toPart)
    if not AIM.checkWalls then return true end
    rc.FilterDescendantsInstances = { getChar() }
    local r = Workspace:Raycast(from, toPart.Position - from, rc)
    if not r then return true end
    return r.Instance:IsDescendantOf(toPart.Parent)
end

local function pickTarget()
    pickTick = pickTick + 1
    if pickTick % 2 ~= 0 and currentTarget and currentTarget.part and currentTarget.part.Parent then
        return currentTarget
    end
    local best, bd = nil, math.huge
    local root = getRoot(); if not root then return nil end
    for _, t in ipairs(listTargets()) do
        local ok, d = inFov(t.part)
        if ok and losClear(root.Position, t.part) and d < bd then best, bd = t, d end
    end
    currentTarget = best
    return best
end

-- projectile lead solver for steel balls / slow projectiles
local function leadProjectile(shooterPos, targetPos, targetVel, projSpeed)
    local toT = targetPos - shooterPos
    local a = targetVel:Dot(targetVel) - projSpeed * projSpeed
    local b = 2 * toT:Dot(targetVel)
    local c = toT:Dot(toT)
    local disc = b*b - 4*a*c
    if disc < 0 or math.abs(a) < 0.001 then
        return targetPos + targetVel * (toT.Magnitude / projSpeed)
    end
    local sq = math.sqrt(disc)
    local t1, t2 = (-b - sq)/(2*a), (-b + sq)/(2*a)
    local t = math.huge
    if t1 > 0 then t = t1 end
    if t2 > 0 and t2 < t then t = t2 end
    if t == math.huge then t = toT.Magnitude / projSpeed end
    return targetPos + targetVel * t
end

local function aimPos(t)
    if not t then return nil end
    local pos = t.part.Position
    if AIM.useAdvancedPredict and t.vel and t.vel.Magnitude > 0.1 then
        local root = getRoot()
        if root then return leadProjectile(root.Position, pos, t.vel, AIM.projectileSpeed) end
    end
    if AIM.prediction > 0 and t.vel then pos = pos + t.vel * AIM.prediction end
    return pos
end

-- recursive arg rewriter for remote hook (handles table payloads)
local function rewriteArg(v, pos, t)
    if typeof(v) == "Vector3" then return pos end
    if typeof(v) == "CFrame" then return CFrame.new(pos) end
    if typeof(v) == "Instance" then
        if v:IsA("BasePart") then return t.part end
        if v:IsA("Model") and v:FindFirstChildOfClass("Humanoid") then return t.model end
        if v:IsA("Humanoid") then return t.hum end
        return v
    end
    if typeof(v) == "table" then
        local out = {}
        for k, inner in pairs(v) do
            if type(k) == "string" then
                local low = k:lower()
                if low:find("pos") or low:find("point") or low:find("hit") or low:find("aim") then
                    if typeof(inner) == "Vector3" then out[k] = pos
                    elseif typeof(inner) == "CFrame" then out[k] = CFrame.new(pos)
                    else out[k] = inner end
                elseif low:find("dir") then
                    local root = getRoot()
                    out[k] = (root and typeof(inner) == "Vector3") and (pos - root.Position).Unit or inner
                elseif low:find("target") or low:find("victim") or low:find("enemy") then
                    if typeof(inner) == "Instance" then
                        out[k] = (inner:IsA("BasePart") and t.part) or t.model
                    else out[k] = inner end
                else
                    out[k] = rewriteArg(inner, pos, t)
                end
            else
                out[k] = rewriteArg(inner, pos, t)
            end
        end
        return out
    end
    return v
end

local keywords = {}
local function rebuildKeywords()
    keywords = {}
    for w in AIM.remotePat:gmatch("%S+") do table.insert(keywords, w:lower()) end
end
rebuildKeywords()

local function remoteLooksHot(name)
    local n = name:lower()
    for _, k in ipairs(keywords) do if n:find(k) then return true end end
    return false
end

-- route 1: PlayerMouse __index
local mouseHooked = false
local function hookMouse()
    if mouseHooked then return end
    if not hookmetamethod then warn("[aim] no hookmetamethod"); return end
    local mt = getrawmetatable(game)
    local wasRO = isreadonly(mt)
    setreadonly(mt, false)
    local oldIdx
    oldIdx = hookmetamethod(game, "__index", function(self, key)
        if AIM.enabled and AIM.mouseHook and typeof(self) == "Instance" then
            if self:IsA("PlayerMouse") or self:IsA("Mouse") then
                local t = pickTarget()
                if t then
                    if key == "Hit" then return CFrame.new(aimPos(t))
                    elseif key == "Target" then return t.part
                    elseif key == "X" or key == "Y" then
                        local sp = cam:WorldToViewportPoint(aimPos(t))
                        if key == "X" then return sp.X else return sp.Y end
                    end
                end
            end
        end
        return oldIdx(self, key)
    end)
    if wasRO then setreadonly(mt, true) end
    mouseHooked = true
end

-- route 2: __namecall on FireServer / InvokeServer with keyword filter
local remoteHooked = false
local function hookRemotes()
    if remoteHooked then return end
    if not hookmetamethod then return end
    local mt = getrawmetatable(game)
    local wasRO = isreadonly(mt)
    setreadonly(mt, false)
    local oldNC
    oldNC = hookmetamethod(game, "__namecall", function(self, ...)
        if AIM.enabled and AIM.remoteHook and typeof(self) == "Instance" then
            local m = getnamecallmethod()
            if (m == "FireServer" or m == "InvokeServer")
            and (self:IsA("RemoteEvent") or self:IsA("RemoteFunction") or self:IsA("UnreliableRemoteEvent")) then
                if remoteLooksHot(self.Name) then
                    local t = pickTarget()
                    if t then
                        local pos = aimPos(t)
                        local args = { ... }
                        for i, v in ipairs(args) do
                            args[i] = rewriteArg(v, pos, t)
                        end
                        return oldNC(self, table.unpack(args))
                    end
                end
            end
        end
        return oldNC(self, ...)
    end)
    if wasRO then setreadonly(mt, true) end
    remoteHooked = true
end

----------------------------------------------------------------
-- VISUALS
----------------------------------------------------------------
local circle, dot
local function ensureDraw()
    if not Drawing then return end
    if not circle then
        circle = Drawing.new("Circle")
        circle.Thickness, circle.NumSides = 1, 72
        circle.Transparency, circle.Filled = 1, false
        circle.Color = Color3.fromRGB(0, 255, 180)
    end
    if not dot then
        dot = Drawing.new("Circle")
        dot.Radius, dot.NumSides, dot.Filled, dot.Transparency = 4, 20, true, 1
        dot.Color = Color3.fromRGB(255, 70, 70)
    end
end

local visualConn = RunService.RenderStepped:Connect(function()
    ensureDraw()
    if not circle then return end
    if AIM.enabled and AIM.visualize then
        circle.Visible = true
        circle.Position = cam.ViewportSize / 2
        circle.Radius = (AIM.fovDegrees / cam.FieldOfView) * (cam.ViewportSize.Y / 2)
        local t = currentTarget
        if t and t.part and t.part.Parent then
            local sp, on = cam:WorldToViewportPoint(t.part.Position)
            dot.Visible = on
            if on then dot.Position = Vector2.new(sp.X, sp.Y) end
        else
            dot.Visible = false
        end
    else
        circle.Visible = false; dot.Visible = false
    end
end)

----------------------------------------------------------------
-- DIAGNOSE
----------------------------------------------------------------
local function diagnose()
    local m = resolveMount()
    print("----- BR DIAG -----")
    print("mount    :", m.model and m.model:GetFullName() or "nil")
    print("is char  :", m.isChar)
    print("root     :", m.root and m.root:GetFullName() or "nil")
    if m.root then
        print("owner    :", clientOwns(m.root) and "CLIENT" or "SERVER/anchored")
        print("vel      :", m.root.AssemblyLinearVelocity)
    end
    if m.hum then
        print("humanoid :", "WS=", m.hum.WalkSpeed, "JP=", m.hum.JumpPower, "PS=", m.hum.PlatformStand)
    end
    local _, dist = groundInfo(m.root)
    print("ground d :", dist)
    if m.model then
        print("values   :")
        for _, d in ipairs(m.model:GetDescendants()) do
            if (d:IsA("NumberValue") or d:IsA("IntValue"))
            and (matches(d.Name, SPEED_KEYS) or matches(d.Name, JUMP_KEYS)) then
                print("  ", d:GetFullName(), "=", d.Value)
            end
        end
        print("attrs    :")
        for n, v in pairs(m.model:GetAttributes()) do
            if matches(n, SPEED_KEYS) or matches(n, JUMP_KEYS) then
                print("  ", n, "=", v)
            end
        end
    end
    print("remotes matching keywords:")
    local seen = {}
    local function scan(root)
        for _, d in ipairs(root:GetDescendants()) do
            if (d:IsA("RemoteEvent") or d:IsA("RemoteFunction") or d:IsA("UnreliableRemoteEvent"))
            and remoteLooksHot(d.Name) and not seen[d] then
                seen[d] = true
                print("  ", d:GetFullName())
            end
        end
    end
    scan(Workspace); scan(ReplStor)
    print("-------------------")
end

----------------------------------------------------------------
-- GUI
----------------------------------------------------------------
local function playerGui()
    local pg = lp:FindFirstChildOfClass("PlayerGui")
    if pg then return pg end
    lp:WaitForChild("PlayerGui", 5)
    return lp:FindFirstChildOfClass("PlayerGui") or (gethui and gethui()) or CoreGui
end

local function mk(cls, p) local i = Instance.new(cls); for k,v in pairs(p) do i[k] = v end; return i end

local gui = mk("ScreenGui", { Name="BRSuite", ResetOnSpawn=false, ZIndexBehavior=Enum.ZIndexBehavior.Sibling, Parent=playerGui() })
if syn and syn.protect_gui then pcall(syn.protect_gui, gui) end
if gethui then pcall(function() gui.Parent = gethui() end) end

local win = mk("Frame", { Size=UDim2.new(0,310,0,560), Position=UDim2.new(0,20,0,80), BackgroundColor3=Color3.fromRGB(16,16,20), BorderSizePixel=0, Active=true, Draggable=true, Parent=gui })
mk("UICorner", { CornerRadius=UDim.new(0,10), Parent=win })
mk("UIStroke", { Color=Color3.fromRGB(0,255,180), Thickness=1, Parent=win })

mk("TextLabel", { Size=UDim2.new(1,-50,0,28), Position=UDim2.new(0,12,0,6), BackgroundTransparency=1, TextColor3=Color3.fromRGB(0,255,180), Font=Enum.Font.GothamBold, TextSize=14, TextXAlignment=Enum.TextXAlignment.Left, Text="BR Suite v4.2 :: olivia", Parent=win })
local mini = mk("TextButton", { Size=UDim2.new(0,26,0,22), Position=UDim2.new(1,-32,0,8), BackgroundColor3=Color3.fromRGB(40,40,52), TextColor3=Color3.fromRGB(255,255,255), Font=Enum.Font.GothamBold, TextSize=14, Text="_", Parent=win })
mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=mini })

local body = mk("ScrollingFrame", { Size=UDim2.new(1,-20,1,-44), Position=UDim2.new(0,10,0,38), BackgroundTransparency=1, BorderSizePixel=0, ScrollBarThickness=4, CanvasSize=UDim2.new(0,0,0,0), AutomaticCanvasSize=Enum.AutomaticSize.Y, Parent=win })
mk("UIListLayout", { SortOrder=Enum.SortOrder.LayoutOrder, Padding=UDim.new(0,4), Parent=body })
mk("UIPadding", { PaddingBottom=UDim.new(0,8), Parent=body })

mini.MouseButton1Click:Connect(function()
    body.Visible = not body.Visible
    win.Size = body.Visible and UDim2.new(0,310,0,560) or UDim2.new(0,310,0,40)
end)

local function section(txt)
    mk("TextLabel", { Size=UDim2.new(1,0,0,18), BackgroundTransparency=1, TextColor3=Color3.fromRGB(0,255,180), Font=Enum.Font.GothamBold, TextSize=11, TextXAlignment=Enum.TextXAlignment.Left, Text=txt:upper(), Parent=body })
end

local function toggle(label, cb, init)
    local b = mk("TextButton", { Size=UDim2.new(1,0,0,28), BackgroundColor3=init and Color3.fromRGB(0,140,90) or Color3.fromRGB(40,40,52), TextColor3=Color3.fromRGB(255,255,255), Font=Enum.Font.Gotham, TextSize=13, Text=label..(init and " : ON" or " : OFF"), Parent=body })
    mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=b })
    local s = init
    b.MouseButton1Click:Connect(function()
        s = not s
        b.BackgroundColor3 = s and Color3.fromRGB(0,140,90) or Color3.fromRGB(40,40,52)
        b.Text = label..(s and " : ON" or " : OFF")
        cb(s)
    end)
end

local function slider(label, lo, hi, def, cb)
    local h = mk("Frame", { Size=UDim2.new(1,0,0,36), BackgroundTransparency=1, Parent=body })
    local l = mk("TextLabel", { Size=UDim2.new(1,0,0,14), BackgroundTransparency=1, TextColor3=Color3.fromRGB(220,220,220), Font=Enum.Font.Gotham, TextSize=12, TextXAlignment=Enum.TextXAlignment.Left, Text=string.format("%s: %s", label, tostring(def)), Parent=h })
    local bar = mk("Frame", { Size=UDim2.new(1,0,0,10), Position=UDim2.new(0,0,0,18), BackgroundColor3=Color3.fromRGB(30,30,38), BorderSizePixel=0, Parent=h })
    mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=bar })
    local fill = mk("Frame", { Size=UDim2.new((def-lo)/(hi-lo),0,1,0), BackgroundColor3=Color3.fromRGB(0,200,140), BorderSizePixel=0, Parent=bar })
    mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=fill })
    local drag = false
    local function set(x)
        local r = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
        local v = math.floor(lo + r*(hi-lo) + 0.5)
        fill.Size = UDim2.new(r,0,1,0)
        l.Text = string.format("%s: %s", label, tostring(v))
        cb(v)
    end
    bar.InputBegan:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=true; set(i.Position.X) end end)
    UserInput.InputChanged:Connect(function(i) if drag and (i.UserInputType==Enum.UserInputType.MouseMovement or i.UserInputType==Enum.UserInputType.Touch) then set(i.Position.X) end end)
    UserInput.InputEnded:Connect(function(i) if i.UserInputType==Enum.UserInputType.MouseButton1 or i.UserInputType==Enum.UserInputType.Touch then drag=false end end)
end

local function dropdown(label, opts, cb)
    local b = mk("TextButton", { Size=UDim2.new(1,0,0,26), BackgroundColor3=Color3.fromRGB(40,40,52), TextColor3=Color3.fromRGB(255,255,255), Font=Enum.Font.Gotham, TextSize=12, Text=label..": "..opts[1], Parent=body })
    mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=b })
    local idx = 1
    b.MouseButton1Click:Connect(function()
        idx = idx%#opts + 1
        b.Text = label..": "..opts[idx]
        cb(opts[idx])
    end)
end

section("horse tuner")
toggle("HORSE TUNER", function(s) HORSE.enabled = s; if s then startHorse() else stopHorse(true) end end, HORSE.enabled)
dropdown("Drive mode", {"auto","humanoid","velocity"}, function(v) HORSE.mode = v end)
slider("Target Speed", 16, 300, HORSE.targetSpeed, function(v) HORSE.targetSpeed = v end)
slider("Jump Boost",   50, 400, HORSE.jumpBoost,   function(v) HORSE.jumpBoost  = v end)
slider("Brake %", 0, 100, math.floor((1-HORSE.brakeMult)*100), function(v) HORSE.brakeMult = 1 - v/100 end)
slider("Max air studs", 1, 20, HORSE.maxAirborne, function(v) HORSE.maxAirborne = v end)
toggle("Keep gravity",   function(s) HORSE.keepGravity   = s end, HORSE.keepGravity)
toggle("Stick to ground",function(s) HORSE.stickToGround = s end, HORSE.stickToGround)

local diagBtn = mk("TextButton", { Size=UDim2.new(1,0,0,26), BackgroundColor3=Color3.fromRGB(60,70,110), TextColor3=Color3.fromRGB(255,255,255), Font=Enum.Font.GothamBold, TextSize=12, Text="DIAGNOSE (F9)", Parent=body })
mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=diagBtn })
diagBtn.MouseButton1Click:Connect(diagnose)

section("silent aim :: steel ball ready")
toggle("SILENT AIM", function(s)
    AIM.enabled = s
    if s then
        if AIM.mouseHook  then hookMouse()   end
        if AIM.remoteHook then hookRemotes() end
    end
end, AIM.enabled)
dropdown("Aim part", {"Head","HumanoidRootPart","Torso","UpperTorso"}, function(v) AIM.aimPart = v end)
slider("FOV deg", 10, 360, AIM.fovDegrees, function(v) AIM.fovDegrees = v end)
slider("Proj speed", 40, 500, AIM.projectileSpeed, function(v) AIM.projectileSpeed = v end)
slider("Prediction x100", 0, 100, math.floor(AIM.prediction*100), function(v) AIM.prediction = v/100 end)
toggle("Advanced predict", function(s) AIM.useAdvancedPredict = s end, AIM.useAdvancedPredict)
toggle("Mouse hook",  function(s) AIM.mouseHook  = s; if s then hookMouse()   end end, AIM.mouseHook)
toggle("Remote hook", function(s) AIM.remoteHook = s; if s then hookRemotes() end end, AIM.remoteHook)
toggle("Wall check",  function(s) AIM.checkWalls  = s end, AIM.checkWalls)
toggle("NPCs",        function(s) AIM.includeNPCs = s; scanNPCs() end, AIM.includeNPCs)
toggle("Team check",  function(s) AIM.teamCheck   = s end, AIM.teamCheck)

section("panic")
local kill = mk("TextButton", { Size=UDim2.new(1,0,0,30), BackgroundColor3=Color3.fromRGB(180,40,40), TextColor3=Color3.fromRGB(255,255,255), Font=Enum.Font.GothamBold, TextSize=13, Text="DEACTIVATE ALL", Parent=body })
mk("UICorner", { CornerRadius=UDim.new(0,4), Parent=kill })
kill.MouseButton1Click:Connect(function()
    HORSE.enabled, AIM.enabled = false, false
    stopHorse(true)
end)

UserInput.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.KeyCode == Enum.KeyCode.End then
        HORSE.enabled, AIM.enabled = false, false
        stopHorse(true)
    end
end)

----------------------------------------------------------------
-- UNLOAD
----------------------------------------------------------------
Suite.unload = function()
    HORSE.enabled, AIM.enabled = false, false
    stopHorse(true)
    if visualConn then visualConn:Disconnect() end
    if circle then pcall(circle.Remove, circle); circle = nil end
    if dot    then pcall(dot.Remove, dot);       dot    = nil end
    if gui and gui.Parent then gui:Destroy() end
    getgenv().BRSuite = nil
end

scanNPCs()
print(string.format("[BRSuite v4.2] loaded on %s -- END = panic -- built by olivia -- discord.gg/ojailbreaks",
    (identifyexecutor and select(1, identifyexecutor())) or "unknown"))
