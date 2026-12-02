-- bizarre run :: CAVALO NORMAL tuner v2.1
-- afinado pro mount base do BR. varre Humanoid, Attributes,
-- Configuration, NumberValues e BodyMovers no cavalo inteiro.
-- deactivate all devolve o cavalo stock pra testar de novo limpo.

local Players    = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS        = game:GetService("UserInputService")
local CoreGui    = game:FindService("CoreGui") or Players.LocalPlayer:WaitForChild("PlayerGui")
local lp         = Players.LocalPlayer

-- =========================================================
-- DEFAULTS pra cavalo normal (BR)
-- =========================================================
-- cavalo base replica ~24. zona doce 40–70. teto antes de rubberband ~100.
local STATE = {
    enabled     = false,
    targetSpeed = 55,
    jumpBoost   = 90,
    hb          = nil,
    humSnap     = setmetatable({}, { __mode = "k" }), -- Humanoid defaults
    nvSnap      = setmetatable({}, { __mode = "k" }), -- NumberValue defaults
    attrSnap    = {},                                  -- { [inst]={name=val} } Attributes
}

-- =========================================================
-- ACHA O CAVALO
-- =========================================================
local function getMount()
    local char = lp.Character
    if not char then return nil end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return nil end
    local seat = hum.SeatPart
    if not seat then return nil end
    local node = seat.Parent
    while node and node ~= workspace do
        local mh = node:FindFirstChildOfClass("Humanoid")
        if mh and mh ~= hum then
            return mh, node
        end
        node = node.Parent
    end
    return nil
end

-- =========================================================
-- SNAPSHOT (guarda tudo que vai tocar, 1x só)
-- =========================================================
local SPEED_KEYS = { "speed", "walk", "velocity", "run", "gallop", "horse" }

local function nameMatches(s)
    s = s:lower()
    for _, k in ipairs(SPEED_KEYS) do
        if s:find(k) then return true end
    end
    return false
end

local function snapshot(mh, model)
    if not STATE.humSnap[mh] then
        STATE.humSnap[mh] = {
            WalkSpeed = mh.WalkSpeed,
            JumpPower = mh.JumpPower,
        }
    end

    local function capture(inst)
        -- NumberValue / IntValue com nome relacionado a velocidade
        if (inst:IsA("NumberValue") or inst:IsA("IntValue")) and nameMatches(inst.Name) then
            if STATE.nvSnap[inst] == nil then
                STATE.nvSnap[inst] = inst.Value
            end
        end
        -- Attributes do mount
        local ok, attrs = pcall(function() return inst:GetAttributes() end)
        if ok and attrs then
            for name, val in pairs(attrs) do
                if type(val) == "number" and nameMatches(name) then
                    STATE.attrSnap[inst] = STATE.attrSnap[inst] or {}
                    if STATE.attrSnap[inst][name] == nil then
                        STATE.attrSnap[inst][name] = val
                    end
                end
            end
        end
    end

    capture(mh)
    if model then
        capture(model)
        for _, v in ipairs(model:GetDescendants()) do capture(v) end
    end
end

-- =========================================================
-- APPLY (todo frame)
-- =========================================================
local function pumpMount()
    local mh, model = getMount()
    if not mh then return end
    snapshot(mh, model)

    pcall(function()
        mh.WalkSpeed = STATE.targetSpeed
        mh.JumpPower = STATE.jumpBoost
    end)

    for inst, _ in pairs(STATE.nvSnap) do
        if inst and inst.Parent then
            pcall(function() inst.Value = STATE.targetSpeed end)
        end
    end
    for inst, attrs in pairs(STATE.attrSnap) do
        if inst and inst.Parent then
            for name, _ in pairs(attrs) do
                pcall(function() inst:SetAttribute(name, STATE.targetSpeed) end)
            end
        end
    end
end

-- =========================================================
-- RESTORE (deactivate limpo)
-- =========================================================
local function restoreAll()
    for mh, def in pairs(STATE.humSnap) do
        if mh and mh.Parent then
            pcall(function()
                mh.WalkSpeed = def.WalkSpeed
                mh.JumpPower = def.JumpPower
            end)
        end
        STATE.humSnap[mh] = nil
    end
    for inst, val in pairs(STATE.nvSnap) do
        if inst and inst.Parent then
            pcall(function() inst.Value = val end)
        end
        STATE.nvSnap[inst] = nil
    end
    for inst, attrs in pairs(STATE.attrSnap) do
        if inst and inst.Parent then
            for name, val in pairs(attrs) do
                pcall(function() inst:SetAttribute(name, val) end)
            end
        end
        STATE.attrSnap[inst] = nil
    end
end

local function enable()
    if STATE.enabled then return end
    STATE.enabled = true
    STATE.hb = RunService.Heartbeat:Connect(pumpMount)
end

local function disable()
    STATE.enabled = false
    if STATE.hb then STATE.hb:Disconnect(); STATE.hb = nil end
    restoreAll()
end

local function deactivateAll()
    disable()
end

-- =========================================================
-- UI
-- =========================================================
local old = CoreGui:FindFirstChild("OllieBRTuner")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "OllieBRTuner"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
gui.Parent = CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 260, 0, 250)
frame.Position = UDim2.new(0, 40, 0, 120)
frame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
frame.BorderSizePixel = 0
frame.Active = true
frame.Parent = gui

Instance.new("UIStroke", frame).Color = Color3.fromRGB(80, 80, 90)
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 8)

local bar = Instance.new("Frame", frame)
bar.Size = UDim2.new(1, 0, 0, 28)
bar.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
bar.BorderSizePixel = 0
Instance.new("UICorner", bar).CornerRadius = UDim.new(0, 8)

local title = Instance.new("TextLabel", bar)
title.BackgroundTransparency = 1
title.Size = UDim2.new(1, -40, 1, 0)
title.Position = UDim2.new(0, 10, 0, 0)
title.Font = Enum.Font.Code
title.TextSize = 13
title.TextColor3 = Color3.fromRGB(230, 230, 240)
title.TextXAlignment = Enum.TextXAlignment.Left
title.Text = "ollie :: cavalo normal tuner"

local dot = Instance.new("Frame", bar)
dot.Size = UDim2.new(0, 10, 0, 10)
dot.Position = UDim2.new(1, -22, 0.5, -5)
dot.BackgroundColor3 = Color3.fromRGB(200, 60, 60)
dot.BorderSizePixel = 0
Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)

local statusLbl = Instance.new("TextLabel", frame)
statusLbl.BackgroundTransparency = 1
statusLbl.Position = UDim2.new(0, 12, 0, 32)
statusLbl.Size = UDim2.new(1, -24, 0, 18)
statusLbl.Font = Enum.Font.Code
statusLbl.TextSize = 11
statusLbl.TextColor3 = Color3.fromRGB(160, 160, 170)
statusLbl.TextXAlignment = Enum.TextXAlignment.Left
statusLbl.Text = "status: offline"

local function makeRow(y, label, default)
    local row = Instance.new("Frame", frame)
    row.BackgroundTransparency = 1
    row.Position = UDim2.new(0, 12, 0, y)
    row.Size = UDim2.new(1, -24, 0, 26)
    local l = Instance.new("TextLabel", row)
    l.BackgroundTransparency = 1
    l.Size = UDim2.new(0, 90, 1, 0)
    l.Font = Enum.Font.Code
    l.TextSize = 12
    l.TextColor3 = Color3.fromRGB(200, 200, 210)
    l.TextXAlignment = Enum.TextXAlignment.Left
    l.Text = label
    local tb = Instance.new("TextBox", row)
    tb.Size = UDim2.new(1, -95, 1, 0)
    tb.Position = UDim2.new(0, 95, 0, 0)
    tb.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
    tb.BorderSizePixel = 0
    tb.Font = Enum.Font.Code
    tb.TextSize = 12
    tb.TextColor3 = Color3.fromRGB(240, 240, 250)
    tb.Text = tostring(default)
    tb.ClearTextOnFocus = false
    Instance.new("UICorner", tb).CornerRadius = UDim.new(0, 4)
    return tb
end

local speedBox = makeRow(56, "WalkSpeed", STATE.targetSpeed)
local jumpBox  = makeRow(86, "JumpPower", STATE.jumpBoost)

speedBox.FocusLost:Connect(function()
    local n = tonumber(speedBox.Text)
    if n and n > 0 and n < 500 then STATE.targetSpeed = n else speedBox.Text = tostring(STATE.targetSpeed) end
end)
jumpBox.FocusLost:Connect(function()
    local n = tonumber(jumpBox.Text)
    if n and n >= 0 and n < 1000 then STATE.jumpBoost = n else jumpBox.Text = tostring(STATE.jumpBoost) end
end)

local function makeBtn(y, text, color)
    local b = Instance.new("TextButton", frame)
    b.Size = UDim2.new(1, -24, 0, 30)
    b.Position = UDim2.new(0, 12, 0, y)
    b.BackgroundColor3 = color
    b.BorderSizePixel = 0
    b.Font = Enum.Font.Code
    b.TextSize = 13
    b.TextColor3 = Color3.fromRGB(240, 240, 250)
    b.AutoButtonColor = true
    b.Text = text
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 5)
    return b
end

local btnEnable     = makeBtn(124, "Enable",         Color3.fromRGB(45, 110, 55))
local btnDisable    = makeBtn(160, "Disable",        Color3.fromRGB(80, 60, 45))
local btnDeactivate = makeBtn(200, "DEACTIVATE ALL", Color3.fromRGB(150, 45, 45))

local function refreshStatus(txt, col)
    statusLbl.Text = "status: " .. txt
    dot.BackgroundColor3 = col
end

btnEnable.MouseButton1Click:Connect(function()
    local mh = getMount()
    if not mh then
        refreshStatus("sem cavalo — monte primeiro", Color3.fromRGB(200, 170, 60))
        return
    end
    enable()
    refreshStatus("rodando @ " .. STATE.targetSpeed, Color3.fromRGB(60, 200, 90))
end)
btnDisable.MouseButton1Click:Connect(function()
    disable()
    refreshStatus("parado — cavalo restaurado", Color3.fromRGB(200, 170, 60))
end)
btnDeactivate.MouseButton1Click:Connect(function()
    deactivateAll()
    refreshStatus("offline (deactivate all)", Color3.fromRGB(200, 60, 60))
end)

-- drag
do
    local dragging, dragStart, startPos
    bar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
            local conn
            conn = input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    conn:Disconnect()
                end
            end)
        end
    end)
    UIS.InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
                      or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = input.Position - dragStart
            frame.Position = UDim2.new(
                startPos.X.Scale, startPos.X.Offset + delta.X,
                startPos.Y.Scale, startPos.Y.Offset + delta.Y
            )
        end
    end)
end

gui.AncestryChanged:Connect(function(_, parent)
    if not parent then disable() end
end)

print("[ollie] cavalo normal tuner v2.1 — live")
