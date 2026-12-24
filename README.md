-- ============================================================
-- BLOX HUB v3.2 — Spam + Log + Wallpaper ID trocável
-- Default wallpaper: 95419570712511
-- ============================================================

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")
local Debris = game:GetService("Debris")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

for _, n in ipairs({"BloxHubUI", "BloxHubReopen"}) do
    if playerGui:FindFirstChild(n) then playerGui[n]:Destroy() end
end

-- STATE
local spamming = false
local spamLoop = nil
local spamCount = 0
local suppressCounter = 0
local logEntries = {}
local logCount = 0

-- THEME
local C_BG      = Color3.fromRGB(12, 12, 14)
local C_BG2     = Color3.fromRGB(20, 20, 24)
local C_BG3     = Color3.fromRGB(32, 32, 38)
local C_STROKE  = Color3.fromRGB(70, 45, 20)
local C_ORANGE  = Color3.fromRGB(255, 130, 30)
local C_LORANGE = Color3.fromRGB(255, 180, 90)
local C_TEXT    = Color3.fromRGB(240, 235, 225)
local C_DIM     = Color3.fromRGB(150, 130, 110)
local C_GREEN   = Color3.fromRGB(80, 255, 140)
local C_RED     = Color3.fromRGB(255, 70, 70)

local DEFAULT_BG  = "rbxassetid://95419570712511"
local CLICK_SOUND = "rbxassetid://116080744084010"

-- HELPERS
local function stroke(parent, color, thickness)
    local s = Instance.new("UIStroke", parent)
    s.Color = color or C_ORANGE
    s.Thickness = thickness or 1.5
    s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    return s
end

local function corner(parent, radius)
    local c = Instance.new("UICorner", parent)
    c.CornerRadius = UDim.new(0, radius or 10)
    return c
end

local function getTime() return os.date("%H:%M:%S") end

local function normalizeBgId(text)
    text = text:gsub("%s+", "")
    if text == "" then return nil end
    if text:match("^%d+$") then return "rbxassetid://" .. text end
    if text:match("^rbxassetid://%d+$") then return text end
    return nil
end

-- SCREENGUIS
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "BloxHubUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 5
screenGui.Parent = playerGui

local reopenGui = Instance.new("ScreenGui")
reopenGui.Name = "BloxHubReopen"
reopenGui.ResetOnSpawn = false
reopenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
reopenGui.IgnoreGuiInset = true
reopenGui.DisplayOrder = 20
reopenGui.Parent = playerGui

-- SFX
local sfx = Instance.new("Folder")
sfx.Name = "SFX"
sfx.Parent = screenGui

local function playClick(pitch)
    local s = Instance.new("Sound")
    s.SoundId = CLICK_SOUND
    s.Volume = 0.3
    s.PlaybackSpeed = pitch or 1
    s.Parent = sfx
    pcall(function() s:Play() end)
    Debris:AddItem(s, 2)
end

-- PANEL (altura 420 por causa do BG)
local panel = Instance.new("Frame")
panel.Name = "Panel"
panel.Size = UDim2.fromOffset(320, 420)
panel.AnchorPoint = Vector2.new(0.5, 0.5)
panel.Position = UDim2.new(0.5, 0, 0.5, 0)
panel.BackgroundColor3 = C_BG
panel.BackgroundTransparency = 0.15
panel.BorderSizePixel = 0
panel.Active = true
panel.ClipsDescendants = true
panel.Parent = screenGui
corner(panel, 14)
local panelStroke = stroke(panel, C_ORANGE, 2)

-- WALLPAPER (ZIndex 0, atrás de tudo)
local wallpaper = Instance.new("ImageLabel")
wallpaper.Name = "Wallpaper"
wallpaper.Size = UDim2.new(1, 0, 1, 0)
wallpaper.BackgroundTransparency = 1
wallpaper.Image = DEFAULT_BG
wallpaper.ImageColor3 = Color3.fromRGB(255, 200, 150)
wallpaper.ImageTransparency = 0.55
wallpaper.ScaleType = Enum.ScaleType.Crop
wallpaper.ZIndex = 0
wallpaper.Parent = panel
corner(wallpaper, 14)

-- Overlay escuro
local overlay = Instance.new("Frame")
overlay.Name = "Overlay"
overlay.Size = UDim2.new(1, 0, 1, 0)
overlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
overlay.BackgroundTransparency = 0.45
overlay.BorderSizePixel = 0
overlay.ZIndex = 1
overlay.Parent = panel
corner(overlay, 14)

local panelScale = Instance.new("UIScale", panel)
panelScale.Scale = 0.3
task.spawn(function()
    task.wait(0.05)
    TweenService:Create(panelScale, TweenInfo.new(0.38, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Scale = 1}):Play()
end)

-- TITLE BAR
local titleBar = Instance.new("Frame")
titleBar.Name = "TitleBar"
titleBar.Size = UDim2.new(1, 0, 0, 44)
titleBar.BackgroundColor3 = C_BG2
titleBar.BackgroundTransparency = 0.15
titleBar.BorderSizePixel = 0
titleBar.Active = true
titleBar.ZIndex = 2
titleBar.Parent = panel
corner(titleBar, 14)

local titleFill = Instance.new("Frame")
titleFill.Size = UDim2.new(1, 0, 0, 16)
titleFill.Position = UDim2.new(0, 0, 1, -16)
titleFill.BackgroundColor3 = C_BG2
titleFill.BackgroundTransparency = 0.15
titleFill.BorderSizePixel = 0
titleFill.ZIndex = 2
titleFill.Parent = titleBar

local liveDot = Instance.new("Frame")
liveDot.Size = UDim2.new(0, 9, 0, 9)
liveDot.Position = UDim2.new(0, 16, 0.5, -4)
liveDot.BackgroundColor3 = C_ORANGE
liveDot.BorderSizePixel = 0
liveDot.ZIndex = 3
liveDot.Parent = titleBar
corner(liveDot, 999)

task.spawn(function()
    while panel.Parent do
        TweenService:Create(liveDot, TweenInfo.new(1, Enum.EasingStyle.Sine), {Size = UDim2.new(0, 11, 0, 11), Position = UDim2.new(0, 15, 0.5, -5)}):Play()
        task.wait(1)
        TweenService:Create(liveDot, TweenInfo.new(1, Enum.EasingStyle.Sine), {Size = UDim2.new(0, 9, 0, 9), Position = UDim2.new(0, 16, 0.5, -4)}):Play()
        task.wait(1)
    end
end)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -80, 1, 0)
title.Position = UDim2.new(0, 34, 0, 0)
title.BackgroundTransparency = 1
title.Text = "BLOX HUB"
title.TextColor3 = C_LORANGE
title.TextStrokeColor3 = C_ORANGE
title.TextStrokeTransparency = 0.3
title.TextSize = 16
title.Font = Enum.Font.GothamBlack
title.TextXAlignment = Enum.TextXAlignment.Left
title.ZIndex = 3
title.Parent = titleBar

local closeBtn = Instance.new("TextButton")
closeBtn.Name = "CloseBtn"
closeBtn.Size = UDim2.new(0, 30, 0, 30)
closeBtn.Position = UDim2.new(1, -38, 0.5, -15)
closeBtn.BackgroundColor3 = C_BG
closeBtn.Text = "X"
closeBtn.TextColor3 = C_RED
closeBtn.TextSize = 16
closeBtn.Font = Enum.Font.GothamBlack
closeBtn.BorderSizePixel = 0
closeBtn.AutoButtonColor = false
closeBtn.Active = true
closeBtn.ZIndex = 10
closeBtn.Parent = titleBar
corner(closeBtn, 15)
stroke(closeBtn, C_RED, 1.2)

local closeBtnPressed = false
closeBtn.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
        closeBtnPressed = true
    end
end)
closeBtn.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
        closeBtnPressed = false
    end
end)

-- DRAG
local dragging, dragStart, startPos = false, nil, nil
titleBar.InputBegan:Connect(function(input)
    if closeBtnPressed then return end
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = panel.Position
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
        local d = input.Position - dragStart
        panel.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

-- TABS
local tabBar = Instance.new("Frame")
tabBar.Size = UDim2.new(1, -16, 0, 36)
tabBar.Position = UDim2.new(0, 8, 0, 50)
tabBar.BackgroundColor3 = C_BG2
tabBar.BackgroundTransparency = 0.2
tabBar.BorderSizePixel = 0
tabBar.ZIndex = 3
tabBar.Parent = panel
corner(tabBar, 8)

local spamTab = Instance.new("TextButton")
spamTab.Size = UDim2.new(0.5, -4, 1, -6)
spamTab.Position = UDim2.new(0, 3, 0, 3)
spamTab.BackgroundColor3 = C_ORANGE
spamTab.Text = "SPAM"
spamTab.TextColor3 = C_BG
spamTab.TextSize = 13
spamTab.Font = Enum.Font.GothamBlack
spamTab.BorderSizePixel = 0
spamTab.AutoButtonColor = false
spamTab.Active = true
spamTab.ZIndex = 4
spamTab.Parent = tabBar
corner(spamTab, 6)

local logTab = Instance.new("TextButton")
logTab.Size = UDim2.new(0.5, -4, 1, -6)
logTab.Position = UDim2.new(0.5, 1, 0, 3)
logTab.BackgroundColor3 = C_BG3
logTab.Text = "LOG"
logTab.TextColor3 = C_LORANGE
logTab.TextSize = 13
logTab.Font = Enum.Font.GothamBlack
logTab.BorderSizePixel = 0
logTab.AutoButtonColor = false
logTab.Active = true
logTab.ZIndex = 4
logTab.Parent = tabBar
corner(logTab, 6)

-- CONTENT
local contentArea = Instance.new("Frame")
contentArea.Size = UDim2.new(1, -16, 1, -100)
contentArea.Position = UDim2.new(0, 8, 0, 92)
contentArea.BackgroundTransparency = 1
contentArea.ZIndex = 3
contentArea.Parent = panel

-- SPAM CONTENT
local spamContent = Instance.new("Frame")
spamContent.Size = UDim2.new(1, 0, 1, 0)
spamContent.BackgroundTransparency = 1
spamContent.ZIndex = 4
spamContent.Parent = contentArea

local idLabel = Instance.new("TextLabel")
idLabel.Size = UDim2.new(1, 0, 0, 18)
idLabel.Position = UDim2.new(0, 4, 0, 4)
idLabel.BackgroundTransparency = 1
idLabel.Text = "ID do Produto:"
idLabel.TextColor3 = C_LORANGE
idLabel.TextSize = 12
idLabel.Font = Enum.Font.GothamBold
idLabel.TextXAlignment = Enum.TextXAlignment.Left
idLabel.ZIndex = 5
idLabel.Parent = spamContent

local idBox = Instance.new("TextBox")
idBox.Size = UDim2.new(1, -8, 0, 36)
idBox.Position = UDim2.new(0, 4, 0, 24)
idBox.BackgroundColor3 = C_BG3
idBox.BackgroundTransparency = 0.1
idBox.Text = ""
idBox.PlaceholderText = "Digite o ID do produto..."
idBox.PlaceholderColor3 = C_DIM
idBox.TextColor3 = C_TEXT
idBox.TextSize = 14
idBox.Font = Enum.Font.Gotham
idBox.BorderSizePixel = 0
idBox.ClearTextOnFocus = false
idBox.ZIndex = 5
idBox.Parent = spamContent
corner(idBox, 8)
stroke(idBox, C_STROKE, 1)

local delayLabel = Instance.new("TextLabel")
delayLabel.Size = UDim2.new(0, 150, 0, 18)
delayLabel.Position = UDim2.new(0, 4, 0, 68)
delayLabel.BackgroundTransparency = 1
delayLabel.Text = "Delay (segundos):"
delayLabel.TextColor3 = C_LORANGE
delayLabel.TextSize = 12
delayLabel.Font = Enum.Font.GothamBold
delayLabel.TextXAlignment = Enum.TextXAlignment.Left
delayLabel.ZIndex = 5
delayLabel.Parent = spamContent

local delayBox = Instance.new("TextBox")
delayBox.Size = UDim2.new(0, 100, 0, 36)
delayBox.Position = UDim2.new(0, 4, 0, 88)
delayBox.BackgroundColor3 = C_BG3
delayBox.BackgroundTransparency = 0.1
delayBox.Text = "1.0"
delayBox.PlaceholderText = "1.0"
delayBox.PlaceholderColor3 = C_DIM
delayBox.TextColor3 = C_TEXT
delayBox.TextSize = 14
delayBox.Font = Enum.Font.Gotham
delayBox.BorderSizePixel = 0
delayBox.ClearTextOnFocus = false
delayBox.ZIndex = 5
delayBox.Parent = spamContent
corner(delayBox, 8)
stroke(delayBox, C_STROKE, 1)

local delayHint = Instance.new("TextLabel")
delayHint.Size = UDim2.new(0, 160, 0, 36)
delayHint.Position = UDim2.new(0, 112, 0, 88)
delayHint.BackgroundTransparency = 1
delayHint.Text = "min 0.1s | recomendado 0.5s+"
delayHint.TextColor3 = C_DIM
delayHint.TextSize = 10
delayHint.Font = Enum.Font.Gotham
delayHint.TextXAlignment = Enum.TextXAlignment.Left
delayHint.TextWrapped = true
delayHint.ZIndex = 5
delayHint.Parent = spamContent

local spamBtn = Instance.new("TextButton")
spamBtn.Size = UDim2.new(1, -8, 0, 48)
spamBtn.Position = UDim2.new(0, 4, 0, 130)
spamBtn.BackgroundColor3 = C_BG3
spamBtn.BackgroundTransparency = 0.1
spamBtn.Text = "SPAM NUKE: OFF"
spamBtn.TextColor3 = C_LORANGE
spamBtn.TextSize = 15
spamBtn.Font = Enum.Font.GothamBlack
spamBtn.BorderSizePixel = 0
spamBtn.AutoButtonColor = false
spamBtn.Active = true
spamBtn.ZIndex = 5
spamBtn.Parent = spamContent
corner(spamBtn, 10)
local spamStroke = stroke(spamBtn, C_STROKE, 1.5)

local fireBtn = Instance.new("TextButton")
fireBtn.Size = UDim2.new(1, -8, 0, 36)
fireBtn.Position = UDim2.new(0, 4, 0, 184)
fireBtn.BackgroundColor3 = Color3.fromRGB(40, 28, 18)
fireBtn.BackgroundTransparency = 0.1
fireBtn.Text = "🔥 FIRE ONCE"
fireBtn.TextColor3 = C_LORANGE
fireBtn.TextSize = 13
fireBtn.Font = Enum.Font.GothamBold
fireBtn.BorderSizePixel = 0
fireBtn.AutoButtonColor = false
fireBtn.Active = true
fireBtn.ZIndex = 5
fireBtn.Parent = spamContent
corner(fireBtn, 8)
stroke(fireBtn, C_STROKE, 1)

local spamStatus = Instance.new("TextLabel")
spamStatus.Size = UDim2.new(1, -8, 0, 18)
spamStatus.Position = UDim2.new(0, 4, 0, 226)
spamStatus.BackgroundTransparency = 1
spamStatus.Text = "Desligado"
spamStatus.TextColor3 = C_DIM
spamStatus.TextSize = 12
spamStatus.Font = Enum.Font.Gotham
spamStatus.TextXAlignment = Enum.TextXAlignment.Left
spamStatus.ZIndex = 5
spamStatus.Parent = spamContent

local spamCountLabel = Instance.new("TextLabel")
spamCountLabel.Size = UDim2.new(1, -8, 0, 18)
spamCountLabel.Position = UDim2.new(0, 4, 0, 244)
spamCountLabel.BackgroundTransparency = 1
spamCountLabel.Text = "Disparos: 0"
spamCountLabel.TextColor3 = C_LORANGE
spamCountLabel.TextSize = 12
spamCountLabel.Font = Enum.Font.GothamBold
spamCountLabel.TextXAlignment = Enum.TextXAlignment.Left
spamCountLabel.ZIndex = 5
spamCountLabel.Parent = spamContent

-- ============================================================
-- BG SECTION (trocar wallpaper com ID)
-- ============================================================
local bgLabel = Instance.new("TextLabel")
bgLabel.Size = UDim2.new(0, 150, 0, 16)
bgLabel.Position = UDim2.new(0, 4, 0, 264)
bgLabel.BackgroundTransparency = 1
bgLabel.Text = "Wallpaper ID:"
bgLabel.TextColor3 = C_LORANGE
bgLabel.TextSize = 11
bgLabel.Font = Enum.Font.GothamBold
bgLabel.TextXAlignment = Enum.TextXAlignment.Left
bgLabel.ZIndex = 5
bgLabel.Parent = spamContent

local resetBgBtn = Instance.new("TextButton")
resetBgBtn.Size = UDim2.new(0, 70, 0, 16)
resetBgBtn.Position = UDim2.new(1, -74, 0, 264)
resetBgBtn.BackgroundColor3 = C_BG3
resetBgBtn.BackgroundTransparency = 0.1
resetBgBtn.Text = "RESET"
resetBgBtn.TextColor3 = C_RED
resetBgBtn.TextSize = 9
resetBgBtn.Font = Enum.Font.GothamBold
resetBgBtn.BorderSizePixel = 0
resetBgBtn.AutoButtonColor = false
resetBgBtn.Active = true
resetBgBtn.ZIndex = 5
resetBgBtn.Parent = spamContent
corner(resetBgBtn, 5)
stroke(resetBgBtn, C_STROKE, 1)

local bgBox = Instance.new("TextBox")
bgBox.Size = UDim2.new(0, 210, 0, 30)
bgBox.Position = UDim2.new(0, 4, 0, 284)
bgBox.BackgroundColor3 = C_BG3
bgBox.BackgroundTransparency = 0.1
bgBox.Text = ""
bgBox.PlaceholderText = "95419570712511"
bgBox.PlaceholderColor3 = C_DIM
bgBox.TextColor3 = C_TEXT
bgBox.TextSize = 12
bgBox.Font = Enum.Font.Gotham
bgBox.BorderSizePixel = 0
bgBox.ClearTextOnFocus = false
bgBox.ZIndex = 5
bgBox.Parent = spamContent
corner(bgBox, 8)
stroke(bgBox, C_STROKE, 1)

local applyBgBtn = Instance.new("TextButton")
applyBgBtn.Size = UDim2.new(0, 70, 0, 30)
applyBgBtn.Position = UDim2.new(1, -74, 0, 284)
applyBgBtn.BackgroundColor3 = Color3.fromRGB(40, 28, 18)
applyBgBtn.BackgroundTransparency = 0.1
applyBgBtn.Text = "APLICAR"
applyBgBtn.TextColor3 = C_LORANGE
applyBgBtn.TextSize = 11
applyBgBtn.Font = Enum.Font.GothamBold
applyBgBtn.BorderSizePixel = 0
applyBgBtn.AutoButtonColor = false
applyBgBtn.Active = true
applyBgBtn.ZIndex = 5
applyBgBtn.Parent = spamContent
corner(applyBgBtn, 8)
stroke(applyBgBtn, C_STROKE, 1)

-- LOG CONTENT
local logContent = Instance.new("Frame")
logContent.Size = UDim2.new(1, 0, 1, 0)
logContent.BackgroundTransparency = 1
logContent.Visible = false
logContent.ZIndex = 4
logContent.Parent = contentArea

local logArea = Instance.new("ScrollingFrame")
logArea.Size = UDim2.new(1, 0, 1, -32)
logArea.Position = UDim2.new(0, 0, 0, 0)
logArea.BackgroundTransparency = 1
logArea.BorderSizePixel = 0
logArea.ScrollBarThickness = 4
logArea.ScrollBarImageColor3 = C_ORANGE
logArea.CanvasSize = UDim2.new(0, 0, 0, 0)
logArea.AutomaticCanvasSize = Enum.AutomaticSize.Y
logArea.ZIndex = 5
logArea.Parent = logContent

local listLayout = Instance.new("UIListLayout", logArea)
listLayout.SortOrder = Enum.SortOrder.LayoutOrder
listLayout.Padding = UDim.new(0, 6)
listLayout.VerticalAlignment = Enum.VerticalAlignment.Top

local logPad = Instance.new("UIPadding", logArea)
logPad.PaddingLeft = UDim.new(0, 4)
logPad.PaddingRight = UDim.new(0, 4)
logPad.PaddingTop = UDim.new(0, 4)
logPad.PaddingBottom = UDim.new(0, 4)

local logCountLabel = Instance.new("TextLabel")
logCountLabel.Size = UDim2.new(1, -90, 0, 24)
logCountLabel.Position = UDim2.new(0, 0, 1, -28)
logCountLabel.BackgroundTransparency = 1
logCountLabel.Text = "0 eventos"
logCountLabel.TextColor3 = C_DIM
logCountLabel.TextSize = 11
logCountLabel.Font = Enum.Font.Gotham
logCountLabel.TextXAlignment = Enum.TextXAlignment.Left
logCountLabel.ZIndex = 5
logCountLabel.Parent = logContent

local clearLogBtn = Instance.new("TextButton")
clearLogBtn.Size = UDim2.new(0, 80, 0, 24)
clearLogBtn.Position = UDim2.new(1, -80, 1, -28)
clearLogBtn.BackgroundColor3 = C_BG3
clearLogBtn.Text = "LIMPAR"
clearLogBtn.TextColor3 = C_RED
clearLogBtn.TextSize = 11
clearLogBtn.Font = Enum.Font.GothamBold
clearLogBtn.BorderSizePixel = 0
clearLogBtn.AutoButtonColor = false
clearLogBtn.Active = true
clearLogBtn.ZIndex = 5
clearLogBtn.Parent = logContent
corner(clearLogBtn, 6)
stroke(clearLogBtn, C_STROKE, 1)

-- REOPEN
local reopenBtn = Instance.new("TextButton")
reopenBtn.Size = UDim2.new(0, 56, 0, 56)
reopenBtn.Position = UDim2.new(1, -70, 1, -70)
reopenBtn.AnchorPoint = Vector2.new(1, 1)
reopenBtn.BackgroundColor3 = C_BG
reopenBtn.Text = "BH"
reopenBtn.TextColor3 = C_LORANGE
reopenBtn.TextStrokeColor3 = C_ORANGE
reopenBtn.TextStrokeTransparency = 0.4
reopenBtn.TextSize = 18
reopenBtn.Font = Enum.Font.GothamBlack
reopenBtn.BorderSizePixel = 0
reopenBtn.AutoButtonColor = false
reopenBtn.Active = true
reopenBtn.Visible = false
reopenBtn.ZIndex = 100
reopenBtn.Parent = reopenGui
corner(reopenBtn, 28)
stroke(reopenBtn, C_ORANGE, 2)

local rDrag, rStart, rPos = false, nil, nil
reopenBtn.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
        rDrag = true
        rStart = i.Position
        rPos = reopenBtn.Position
    end
end)
UserInputService.InputChanged:Connect(function(i)
    if rDrag and (i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseMovement) then
        local d = i.Position - rStart
        reopenBtn.Position = UDim2.new(rPos.X.Scale, rPos.X.Offset + d.X, rPos.Y.Scale, rPos.Y.Offset + d.Y)
    end
end)
UserInputService.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1 then
        rDrag = false
    end
end)

-- TAB SWITCH
local function switchTab(which)
    if which == "spam" then
        spamContent.Visible = true
        logContent.Visible = false
        spamTab.BackgroundColor3 = C_ORANGE
        spamTab.TextColor3 = C_BG
        logTab.BackgroundColor3 = C_BG3
        logTab.TextColor3 = C_LORANGE
    else
        spamContent.Visible = false
        logContent.Visible = true
        spamTab.BackgroundColor3 = C_BG3
        spamTab.TextColor3 = C_LORANGE
        logTab.BackgroundColor3 = C_ORANGE
        logTab.TextColor3 = C_BG
    end
end

spamTab.Activated:Connect(function() playClick() switchTab("spam") end)
logTab.Activated:Connect(function() playClick() switchTab("log") end)

-- LOG SYSTEM
local function setEmpty(show)
    local e = logArea:FindFirstChild("EmptyState")
    if show and not e then
        local el = Instance.new("TextLabel")
        el.Name = "EmptyState"
        el.Size = UDim2.new(1, -8, 0, 100)
        el.BackgroundTransparency = 1
        el.Text = "Nenhum produto comprado ainda.\nCompras aparecerão aqui."
        el.TextColor3 = C_DIM
        el.TextSize = 12
        el.Font = Enum.Font.Gotham
        el.TextWrapped = true
        el.LayoutOrder = 99999
        el.Parent = logArea
    elseif not show and e then
        e:Destroy()
    end
end
setEmpty(true)

local function addLogEntry(id)
    setEmpty(false)
    logCount = logCount + 1

    local entry = Instance.new("Frame")
    entry.Size = UDim2.new(1, -8, 0, 42)
    entry.BackgroundColor3 = C_BG3
    entry.BackgroundTransparency = 0.1
    entry.BorderSizePixel = 0
    entry.LayoutOrder = -logCount
    entry.ZIndex = 5
    entry.Parent = logArea
    corner(entry, 8)
    stroke(entry, C_STROKE, 1)

    local dot = Instance.new("Frame")
    dot.Size = UDim2.new(0, 8, 0, 8)
    dot.Position = UDim2.new(0, 10, 0.5, -4)
    dot.BackgroundColor3 = C_GREEN
    dot.BorderSizePixel = 0
    dot.ZIndex = 6
    dot.Parent = entry
    corner(dot, 999)

    local typeLbl = Instance.new("TextLabel")
    typeLbl.Size = UDim2.new(0, 55, 1, 0)
    typeLbl.Position = UDim2.new(0, 24, 0, 0)
    typeLbl.BackgroundTransparency = 1
    typeLbl.Text = "PRODUTO"
    typeLbl.TextColor3 = C_LORANGE
    typeLbl.TextSize = 9
    typeLbl.Font = Enum.Font.GothamBold
    typeLbl.TextXAlignment = Enum.TextXAlignment.Left
    typeLbl.ZIndex = 6
    typeLbl.Parent = entry

    local idEl = Instance.new("TextLabel")
    idEl.Size = UDim2.new(0, 115, 1, 0)
    idEl.Position = UDim2.new(0, 78, 0, 0)
    idEl.BackgroundTransparency = 1
    idEl.Text = tostring(id)
    idEl.TextColor3 = C_TEXT
    idEl.TextSize = 13
    idEl.Font = Enum.Font.GothamBold
    idEl.TextXAlignment = Enum.TextXAlignment.Left
    idEl.TextTruncate = Enum.TextTruncate.AtEnd
    idEl.ZIndex = 6
    idEl.Parent = entry

    local timeEl = Instance.new("TextLabel")
    timeEl.Size = UDim2.new(0, 48, 1, 0)
    timeEl.Position = UDim2.new(0, 200, 0, 0)
    timeEl.BackgroundTransparency = 1
    timeEl.Text = getTime()
    timeEl.TextColor3 = C_DIM
    timeEl.TextSize = 10
    timeEl.Font = Enum.Font.Gotham
    timeEl.ZIndex = 6
    timeEl.Parent = entry

    local copyBtn = Instance.new("TextButton")
    copyBtn.Size = UDim2.new(0, 38, 0, 26)
    copyBtn.AnchorPoint = Vector2.new(1, 0.5)
    copyBtn.Position = UDim2.new(1, -6, 0.5, 0)
    copyBtn.BackgroundColor3 = C_BG2
    copyBtn.Text = "Copy"
    copyBtn.TextColor3 = C_LORANGE
    copyBtn.TextSize = 10
    copyBtn.Font = Enum.Font.GothamBold
    copyBtn.BorderSizePixel = 0
    copyBtn.AutoButtonColor = false
    copyBtn.Active = true
    copyBtn.ZIndex = 6
    copyBtn.Parent = entry
    corner(copyBtn, 5)
    stroke(copyBtn, C_STROKE, 1)

    copyBtn.Activated:Connect(function()
        playClick()
        pcall(setclipboard, tostring(id))
        copyBtn.Text = "✓"
        copyBtn.TextColor3 = C_GREEN
        task.wait(1.2)
        if copyBtn.Parent then
            copyBtn.Text = "Copy"
            copyBtn.TextColor3 = C_LORANGE
        end
    end)

    table.insert(logEntries, entry)
    logCountLabel.Text = logCount .. (logCount == 1 and " evento" or " eventos")
end

clearLogBtn.Activated:Connect(function()
    playClick()
    for _, e in ipairs(logEntries) do e:Destroy() end
    logEntries = {}
    logCount = 0
    logCountLabel.Text = "0 eventos"
    setEmpty(true)
end)

-- SPAM LOGIC
local function fireSignal(id)
    suppressCounter = suppressCounter + 1
    pcall(function()
        MarketplaceService:SignalPromptProductPurchaseFinished(player.UserId, id, true)
    end)
    suppressCounter = suppressCounter - 1
end

local function updateSpamUI()
    if spamming then
        spamBtn.Text = "SPAM NUKE: ON"
        spamBtn.TextColor3 = C_ORANGE
        spamBtn.BackgroundColor3 = Color3.fromRGB(45, 25, 10)
        spamStroke.Color = C_ORANGE
        spamStroke.Thickness = 2
        spamStatus.Text = "● Spammando ID " .. idBox.Text
        spamStatus.TextColor3 = C_GREEN
    else
        spamBtn.Text = "SPAM NUKE: OFF"
        spamBtn.TextColor3 = C_LORANGE
        spamBtn.BackgroundColor3 = C_BG3
        spamStroke.Color = C_STROKE
        spamStroke.Thickness = 1.5
        spamStatus.Text = "Desligado"
        spamStatus.TextColor3 = C_DIM
    end
    spamCountLabel.Text = "Disparos: " .. spamCount
end

local function startSpam()
    if spamming then return end
    local id = tonumber(idBox.Text)
    if not id then
        spamStatus.Text = "❌ ID inválido"
        spamStatus.TextColor3 = C_RED
        return
    end
    local delay = tonumber(delayBox.Text) or 1.0
    if delay < 0.1 then delay = 0.1 end
    if delay > 30 then delay = 30 end
    delayBox.Text = tostring(delay)

    spamming = true
    spamCount = 0
    updateSpamUI()
    spamLoop = task.spawn(function()
        while spamming do
            fireSignal(id)
            spamCount = spamCount + 1
            spamCountLabel.Text = "Disparos: " .. spamCount
            task.wait(delay)
        end
    end)
end

local function stopSpam()
    if not spamming then return end
    spamming = false
    if spamLoop then task.cancel(spamLoop) spamLoop = nil end
    updateSpamUI()
end

spamBtn.Activated:Connect(function()
    playClick()
    if spamming then stopSpam() else startSpam() end
end)

-- FIRE ONCE
fireBtn.Activated:Connect(function()
    playClick()
    local id = tonumber(idBox.Text)
    if not id then
        spamStatus.Text = "❌ ID inválido"
        spamStatus.TextColor3 = C_RED
        return
    end
    fireSignal(id)
    spamCount = spamCount + 1
    spamCountLabel.Text = "Disparos: " .. spamCount
    fireBtn.Text = "✓ Enviado!"
    fireBtn.TextColor3 = C_GREEN
    task.wait(0.8)
    if fireBtn.Parent then
        fireBtn.Text = "🔥 FIRE ONCE"
        fireBtn.TextColor3 = C_LORANGE
    end
end)

-- WALLPAPER APPLY / RESET
applyBgBtn.Activated:Connect(function()
    playClick()
    local norm = normalizeBgId(bgBox.Text)
    if not norm then
        bgBox.BackgroundColor3 = Color3.fromRGB(80, 30, 30)
        task.wait(0.4)
        bgBox.BackgroundColor3 = C_BG3
        return
    end
    wallpaper.Image = norm
    bgBox.Text = ""
    bgBox.PlaceholderText = norm:gsub("rbxassetid://", "")
    applyBgBtn.Text = "✓"
    applyBgBtn.TextColor3 = C_GREEN
    task.wait(0.6)
    if applyBgBtn.Parent then
        applyBgBtn.Text = "APLICAR"
        applyBgBtn.TextColor3 = C_LORANGE
    end
end)

resetBgBtn.Activated:Connect(function()
    playClick()
    wallpaper.Image = DEFAULT_BG
    bgBox.Text = ""
    bgBox.PlaceholderText = "95419570712511"
end)

-- CAPTURE PURCHASES
MarketplaceService.PromptProductPurchaseFinished:Connect(function(plr, id, bought)
    if suppressCounter == 0 and bought then
        addLogEntry(id)
    end
end)

-- CLOSE / REOPEN
local closing = false
local function doClose()
    if closing then return end
    closing = true
    playClick()
    if spamming then stopSpam() end
    panel.Visible = false
    screenGui.Enabled = false
    reopenBtn.Visible = true
    closing = false
end

local function doOpen()
    screenGui.Enabled = true
    panel.Visible = true
    reopenBtn.Visible = false
    panelScale.Scale = 0.3
    TweenService:Create(panelScale, TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out), {Scale = 1}):Play()
end

closeBtn.Activated:Connect(doClose)
closeBtn.MouseButton1Click:Connect(doClose)
reopenBtn.Activated:Connect(function() playClick() doOpen() end)
reopenBtn.MouseButton1Click:Connect(doOpen)

-- NEON PULSE
task.spawn(function()
    while panel.Parent do
        TweenService:Create(panelStroke, TweenInfo.new(1.4, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Color = C_LORANGE, Thickness = 3
        }):Play()
        task.wait(1.4)
        TweenService:Create(panelStroke, TweenInfo.new(1.4, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Color = C_ORANGE, Thickness = 2
        }):Play()
        task.wait(1.4)
    end
end)

task.spawn(function()
    while reopenBtn.Parent do
        TweenService:Create(reopenBtn, TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Size = UDim2.new(0, 62, 0, 62)
        }):Play()
        task.wait(1)
        TweenService:Create(reopenBtn, TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), {
            Size = UDim2.new(0, 56, 0, 56)
        }):Play()
        task.wait(1)
    end
end)

print("[BLOX HUB v3.2] carregado — Wallpaper ID trocável")
