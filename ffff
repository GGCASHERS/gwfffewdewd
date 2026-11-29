-- =========================================================
-- FLY v1 — полёт с 3 байпасами + перетаскиваемое меню
-- Для сервер-авторитетной игры (Bloxd-like)
-- =========================================================

if _G.__FLY_LOADED then
    pcall(function() _G.__FLY_CLEANUP() end)
    task.wait(0.1)
end
_G.__FLY_LOADED = true

local Players    = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS        = game:GetService("UserInputService")
local LP         = Players.LocalPlayer

-- =========================================================
-- 0. ПОИСК STATE И MOVEMENT CONTROLLER
-- =========================================================
local STATE_KEYS = {"pos","prevPos","vel","yaw","pitch","onGround","hotbar","health","maxHealth","eyeHeight","dead","sprinting"}
local function isStateTable(t)
    if type(t) ~= "table" then return false end
    local n = 0
    for _, k in ipairs(STATE_KEYS) do if rawget(t, k) ~= nil then n += 1 end end
    return n >= 10
end
local function isMovementController(t)
    return type(t) == "table"
        and type(rawget(t, "tick")) == "function"
        and type(rawget(t, "newState")) == "function"
end
local function myPos()
    local c = LP.Character
    if not c then return nil end
    local hrp = c:FindFirstChild("HumanoidRootPart")
    return hrp and hrp.Position or nil
end

if type(getgc) ~= "function" then
    warn("[FLY] getgc недоступен — скрипт не работает")
    return
end

print("[FLY] Сканирую State...")
local states = {}
for _, obj in pairs(getgc(true)) do
    if isStateTable(obj) then table.insert(states, obj) end
end
print("[FLY] Кандидатов:", #states)
if #states == 0 then warn("[FLY] State не найден"); return end

local function pickMyState(list)
    local mp = myPos()
    if not mp then return list[1] end
    local best, bestD = nil, math.huge
    for _, s in ipairs(list) do
        local p = rawget(s, "pos")
        if typeof(p) == "Vector3" then
            local d = (p - mp).Magnitude
            if d < bestD then best, bestD = s, d end
        end
    end
    return best
end

local State = pickMyState(states)
if not State then warn("[FLY] State не выбран"); return end
print("[FLY] State выбран, pos=", tostring(rawget(State,"pos")), "hp=", tostring(rawget(State,"health")))

local MovementController
for _, obj in pairs(getgc(true)) do
    if isMovementController(obj) then MovementController = obj; break end
end
if not MovementController then warn("[FLY] MovementController не найден"); return end
print("[FLY] MovementController найден")

-- =========================================================
-- 1. КОНФИГ
-- =========================================================
local Config = {
    ENABLED        = false,
    FLY_SPEED      = 30,      -- горизонтальная
    FLY_UP_SPEED   = 20,      -- вверх
    FLY_DOWN_SPEED = 25,      -- вниз
    STEP_MAX       = 0.5,     -- макс. vel за тик (для байпаса 1)
    USE_GLIDING_BP = true,    -- байпас 2: gliding = true
    USE_DESYNC_BP  = false,   -- байпас 3: спуф pos
    AUTO_TEST      = true,
}

-- =========================================================
-- 2. ВВОД (движение + клавиши)
-- =========================================================
local Input = {w=false, a=false, s=false, d=false, space=false, shift=false}

UIS.InputBegan:Connect(function(i, gp)
    if gp then return end
    local k = i.KeyCode
    if k == Enum.KeyCode.W then Input.w = true
    elseif k == Enum.KeyCode.A then Input.a = true
    elseif k == Enum.KeyCode.S then Input.s = true
    elseif k == Enum.KeyCode.D then Input.d = true
    elseif k == Enum.KeyCode.Space then Input.space = true
    elseif k == Enum.KeyCode.LeftShift then Input.shift = true
    end
end)

UIS.InputEnded:Connect(function(i, gp)
    if gp then return end
    local k = i.KeyCode
    if k == Enum.KeyCode.W then Input.w = false
    elseif k == Enum.KeyCode.A then Input.a = false
    elseif k == Enum.KeyCode.S then Input.s = false
    elseif k == Enum.KeyCode.D then Input.d = false
    elseif k == Enum.KeyCode.Space then Input.space = false
    elseif k == Enum.KeyCode.LeftShift then Input.shift = false
    end
end)

-- =========================================================
-- 3. БАЙПАСЫ
-- =========================================================
local bp1 = {active = true, fails = 0, name = "VelocityClamp"}
local bp2 = {active = Config.USE_GLIDING_BP, fails = 0, name = "Gliding"}
local bp3 = {active = Config.USE_DESYNC_BP, fails = 0, name = "Desync"}

-- =========================================================
-- 4. АВТОДЕТЕКТ (сервер откатывает?)
-- =========================================================
local lastTest = {
    pos = rawget(State, "pos") or Vector3.zero,
    age = rawget(State, "age") or 0,
}

local function autodetect()
    if not Config.AUTO_TEST then return end
    local p0 = rawget(State, "pos")
    local a0 = rawget(State, "age")
    if typeof(p0) ~= "Vector3" or typeof(a0) ~= "number" then return end
    local dt = a0 - lastTest.age
    if dt <= 0.05 then return end
    lastTest.age = a0

    local v = rawget(State, "vel") or Vector3.zero
    local expected = v * dt
    local actual = p0 - lastTest.pos
    local diff = (expected - actual).Magnitude

    if diff > 0.5 then
        if v.Magnitude > 5 and bp1.active then
            bp1.fails += 1
            if bp1.fails >= 5 then
                bp1.active = false
                warn("[FLY] Байпас 1 (Velocity) отключён — сервер откатывает")
            end
        end
        if rawget(State, "gliding") and bp2.active then
            bp2.fails += 1
            if bp2.fails >= 5 then
                bp2.active = false
                warn("[FLY] Байпас 2 (Gliding) отключён")
            end
        end
    end
    lastTest.pos = p0
end

-- =========================================================
-- 5. ХУК MovementController.tick — ЛОГИКА ПОЛЁТА
-- =========================================================
local origTick = MovementController.tick
if type(origTick) ~= "function" then
    warn("[FLY] MovementController.tick не функция")
    return
end

local Camera = workspace.CurrentCamera

MovementController.tick = function(state, world, input)
    -- Сначала оригинал (обычное движение — нужно, чтобы анимации/состояния работали)
    local ok, err = pcall(origTick, state, world, input)
    if not ok then warn("[FLY] origTick:", err) end

    if not Config.ENABLED then return end
    if rawget(state, "dead") then return end

    -- Направление движения по камере
    local look = Camera.CFrame.LookVector
    local right = Camera.CFrame.RightVector

    local move = Vector3.zero
    if Input.w then move += look end
    if Input.s then move -= look end
    if Input.d then move += right end
    if Input.a then move -= right end

    -- Вертикаль: Space вверх, Shift вниз (или без — если ничего не нажато, висим)
    local vy = 0
    if Input.space then vy = Config.FLY_UP_SPEED end
    if Input.shift then vy = -Config.FLY_DOWN_SPEED end

    -- Горизонталь
    local horiz = Vector3.new(move.X, 0, move.Z)
    if horiz.Magnitude > 0 then
        horiz = horiz.Unit * Config.FLY_SPEED
    end

    -- БАЙПАС 1: ограничиваем vel по компонентам (сервер не видит "прыжок")
    local targetVel = Vector3.new(horiz.X, vy, horiz.Z)
    if bp1.active then
        targetVel = Vector3.new(
            math.clamp(targetVel.X, -Config.STEP_MAX, Config.STEP_MAX),
            math.clamp(targetVel.Y, -Config.STEP_MAX, Config.STEP_MAX),
            math.clamp(targetVel.Z, -Config.STEP_MAX, Config.STEP_MAX)
        )
    end

    state.vel = targetVel

    -- Отключаем гравитацию в state
    if rawget(state, "onGround") ~= nil then
        state.onGround = false
    end

    -- БАЙПАС 2: gliding = true (сервер разрешает вертикаль)
    if bp2.active then
        if rawget(state, "gliding") ~= nil then state.gliding = true end
        if rawget(state, "slowFalling") ~= nil then state.slowFalling = true end
    end

    -- БАЙПАС 3: спуф pos вверх (накопительный)
    if bp3.active and typeof(rawget(state, "pos")) == "Vector3" then
        state.pos += Vector3.new(0, 0.05, 0)
    end
end

print("[FLY] Хук tick установлен")

-- =========================================================
-- 6. HEARTBEAT (автодетект)
-- =========================================================
local testConn = RunService.Heartbeat:Connect(function()
    pcall(autodetect)
end)

-- =========================================================
-- 7. МЕНЮ (перетаскиваемое)
-- =========================================================
local playerGui = LP:WaitForChild("PlayerGui")
local old = playerGui:FindFirstChild("FlyMenu")
if old then old:Destroy() end

local gui = Instance.new("ScreenGui")
gui.Name = "FlyMenu"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
gui.Parent = playerGui

-- Корневой фрейм
local frame = Instance.new("Frame")
frame.Name = "Root"
frame.Size = UDim2.new(0, 280, 0, 240)
frame.Position = UDim2.new(1, -300, 0, 20)
frame.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
frame.BorderSizePixel = 0
frame.Active = true          -- ← важно для получения InputBegan
frame.Draggable = false       -- свои drag-хендлеры, не стандартный
frame.Parent = gui

Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)
local stroke = Instance.new("UIStroke", frame)
stroke.Color = Color3.fromRGB(90, 90, 140)
stroke.Thickness = 1

-- Заголовок
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 32)
title.BackgroundColor3 = Color3.fromRGB(40, 40, 60)
title.Text = "FLY v1 — 3 байпаса"
title.TextColor3 = Color3.fromRGB(220, 220, 255)
title.Font = Enum.Font.GothamBold
title.TextSize = 14
title.Parent = frame
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 10)

-- Toggle
local toggle = Instance.new("TextButton")
toggle.Size = UDim2.new(1, -20, 0, 38)
toggle.Position = UDim2.new(0, 10, 0, 40)
toggle.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
toggle.BorderSizePixel = 0
toggle.Font = Enum.Font.GothamBold
toggle.TextSize = 14
toggle.TextColor3 = Color3.new(1, 1, 1)
toggle.Text = "ВЫКЛЮЧЕНО (F)"
toggle.Parent = frame
Instance.new("UICorner", toggle).CornerRadius = UDim.new(0, 8)

local function mkBtn(y, text)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -20, 0, 26)
    b.Position = UDim2.new(0, 10, 0, y)
    b.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
    b.BorderSizePixel = 0
    b.Font = Enum.Font.Gotham
    b.TextSize = 12
    b.TextColor3 = Color3.fromRGB(200, 200, 220)
    b.Text = text
    b.Parent = frame
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
    return b
end

local bp1Btn = mkBtn(88,  "Байпас 1 (Velocity): ВКЛ")
local bp2Btn = mkBtn(118, "Байпас 2 (Gliding):  ВКЛ")
local bp3Btn = mkBtn(148, "Байпас 3 (Desync):   ВЫКЛ")

local status = mkBtn(180, "")
status.BackgroundTransparency = 1
status.TextColor3 = Color3.fromRGB(150, 150, 190)
status.TextSize = 11
status.Font = Enum.Font.Code
status.TextXAlignment = Enum.TextXAlignment.Left
status.Text = "F вкл | W/S A/D | Space/Shift"

local function upd()
    if Config.ENABLED then
        toggle.BackgroundColor3 = Color3.fromRGB(60, 180, 90)
        toggle.Text = "ВКЛЮЧЕНО (F)"
    else
        toggle.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
        toggle.Text = "ВЫКЛЮЧЕНО (F)"
    end
    bp1Btn.Text = "Байпас 1 (Velocity): " .. (bp1.active and "ВКЛ" or "ВЫКЛ")
    bp2Btn.Text = "Байпас 2 (Gliding):  " .. (bp2.active and "ВКЛ" or "ВЫКЛ")
    bp3Btn.Text = "Байпас 3 (Desync):   " .. (bp3.active and "ВКЛ" or "ВЫКЛ")
    if bp1.fails >= 5 then bp1Btn.BackgroundColor3 = Color3.fromRGB(100, 50, 50) end
    if bp2.fails >= 5 then bp2Btn.BackgroundColor3 = Color3.fromRGB(100, 50, 50) end
end

toggle.MouseButton1Click:Connect(function()
    Config.ENABLED = not Config.ENABLED
    upd()
end)
bp1Btn.MouseButton1Click:Connect(function()
    bp1.active = not bp1.active
    bp1.fails = 0
    upd()
end)
bp2Btn.MouseButton1Click:Connect(function()
    bp2.active = not bp2.active
    bp2.fails = 0
    upd()
end)
bp3Btn.MouseButton1Click:Connect(function()
    bp3.active = not bp3.active
    upd()
end)

local hk = UIS.InputBegan:Connect(function(i, gp)
    if gp then return end
    if i.KeyCode == Enum.KeyCode.F then
        Config.ENABLED = not Config.ENABLED
        upd()
    end
end)

-- Статус
local statusConn = RunService.Heartbeat:Connect(function()
    status.Text = string.format("hp:%s | pos:%s",
        tostring(rawget(State, "health")),
        tostring(rawget(State, "pos")))
end)

-- =========================================================
-- ПЕРЕТАСКИВАНИЕ МЕНЮ (исправлено)
-- =========================================================
-- Тащим за заголовок, InputBegan на самом title,
-- плюс временно переключаем frame.Active = false во время drag,
-- чтобы кнопки не перехватывали.
local dragging = false
local dragStart = nil
local startPos = nil
local connInputChanged = nil
local connInputEnded = nil

local function stopDrag()
    dragging = false
    frame.Active = true
    if connInputChanged then connInputChanged:Disconnect(); connInputChanged = nil end
    if connInputEnded then connInputEnded:Disconnect(); connInputEnded = nil end
end

title.InputBegan:Connect(function(inp)
    if inp.UserInputType == Enum.UserInputType.MouseButton1
    or inp.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = inp.Position
        startPos = frame.Position
        frame.Active = false   -- чтобы кнопки не мешали
        frame.ZIndex = 10

        connInputChanged = UIS.InputChanged:Connect(function(move)
            if not dragging then return end
            if move.UserInputType == Enum.UserInputType.MouseMovement
            or move.UserInputType == Enum.UserInputType.Touch then
                local delta = move.Position - dragStart
                frame.Position = UDim2.new(
                    startPos.X.Scale, startPos.X.Offset + delta.X,
                    startPos.Y.Scale, startPos.Y.Offset + delta.Y
                )
            end
        end)

        connInputEnded = UIS.InputEnded:Connect(function(endInp)
            if endInp.UserInputType == Enum.UserInputType.MouseButton1
            or endInp.UserInputType == Enum.UserInputType.Touch then
                stopDrag()
            end
        end)
    end
end)

upd()

-- =========================================================
-- 8. CLEANUP
-- =========================================================
_G.__FLY_CLEANUP = function()
    pcall(function() MovementController.tick = origTick end)
    pcall(function() testConn:Disconnect() end)
    pcall(function() statusConn:Disconnect() end)
    pcall(function() hk:Disconnect() end)
    pcall(stopDrag)
    pcall(function() gui:Destroy() end)
    _G.__FLY_LOADED = false
end

print("[FLY] загружено. F — вкл/выкл. Тащи меню за заголовок.")
