--[[
    ZoLord HvH - Sistema de Demonstração Educacional
    Versão 2.3 - CORREÇÕES APLICADAS
    - Lista de teleporte com espaçamento adequado
    - Menu totalmente preto
    - Aimbot move o mouse (não a câmera)
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

-- Aguardar character
if not LocalPlayer.Character then
    LocalPlayer.CharacterAdded:Wait()
end

-- Configurações
local Config = {
    ESP = {
        Enabled = false,
        ShowBox = false,
        ShowHighlight = false,
        ShowDistance = false,
        ShowName = false,
        TeamCheck = false,
        Color = Color3.fromRGB(255, 50, 50)
    },
    Aimbot = {
        Enabled = false,
        AimbotKey = Enum.UserInputType.MouseButton2,
        FOV = 100,
        Smoothness = 0.5,
        TeamCheck = false,
        WallCheck = false,
        Hitbox = "Head",
        FOVColor = Color3.fromRGB(255, 50, 50)
    },
    HvH = {
        HitboxExpander = false,
        ExpandSize = 10,
        Speed = 16,
        SpeedEnabled = false,
        Fly = false,
        FlySpeed = 50,
        FlyCar = false,
        FlyCarSpeed = 100,
        NoClip = false
    },
    UI = {
        AccentColor = Color3.fromRGB(255, 50, 50),
        MenuKey = Enum.KeyCode.K
    }
}

-- Variáveis de estado
local MenuVisible = false
local AimbotActive = false
local ESPObjects = {}
local FOVCircle = nil
local FlyConnection = nil
local NoClipConnection = nil

-- Criar GUI com nome aleatório para evitar detecção
local randomName = "GUI_" .. math.random(100000, 999999)
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = randomName
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.IgnoreGuiInset = true

-- Tentar proteger GUI
pcall(function()
    if gethui then
        ScreenGui.Parent = gethui()
    elseif syn and syn.protect_gui then
        syn.protect_gui(ScreenGui)
        ScreenGui.Parent = game:GetService("CoreGui")
    else
        ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
    end
end)

if not ScreenGui.Parent then
    ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

-- ============================================
-- DESIGN TOTALMENTE PRETO
-- ============================================

-- Frame Principal com Sombra
local Shadow = Instance.new("ImageLabel")
Shadow.Name = "Shadow"
Shadow.BackgroundTransparency = 1
Shadow.Position = UDim2.new(0.5, -260, 0.5, -210)
Shadow.Size = UDim2.new(0, 520, 0, 420)
Shadow.Image = "rbxasset://textures/ui/GuiImagePlaceholder.png"
Shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
Shadow.ImageTransparency = 0.3
Shadow.ScaleType = Enum.ScaleType.Slice
Shadow.SliceCenter = Rect.new(10, 10, 10, 10)
Shadow.Visible = false
Shadow.Parent = ScreenGui

local MainFrame = Instance.new("Frame")
MainFrame.Name = "MainFrame"
MainFrame.Size = UDim2.new(0, 600, 0, 450)
MainFrame.Position = UDim2.new(0.5, -300, 0.5, -225)
MainFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)  -- PRETO TOTAL
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Visible = false
MainFrame.Parent = ScreenGui
MainFrame.ClipsDescendants = true

local MainCorner = Instance.new("UICorner")
MainCorner.CornerRadius = UDim.new(0, 12)
MainCorner.Parent = MainFrame

-- Borda vermelha brilhante
local BorderFrame = Instance.new("Frame")
BorderFrame.Name = "Border"
BorderFrame.Size = UDim2.new(1, 2, 1, 2)
BorderFrame.Position = UDim2.new(0, -1, 0, -1)
BorderFrame.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
BorderFrame.BorderSizePixel = 0
BorderFrame.ZIndex = 0
BorderFrame.Parent = MainFrame

local BorderCorner = Instance.new("UICorner")
BorderCorner.CornerRadius = UDim.new(0, 12)
BorderCorner.Parent = BorderFrame

local BorderGradient = Instance.new("UIGradient")
BorderGradient.Color = ColorSequence.new{
    ColorSequenceKeypoint.new(0, Color3.fromRGB(255, 50, 50)),
    ColorSequenceKeypoint.new(0.5, Color3.fromRGB(200, 30, 30)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 50, 50))
}
BorderGradient.Parent = BorderFrame

-- Animar borda
spawn(function()
    while true do
        TweenService:Create(BorderGradient, TweenInfo.new(3, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1, true), {
            Offset = Vector2.new(1, 0)
        }):Play()
        wait(3)
    end
end)

-- Barra de Título Preta
local TitleBar = Instance.new("Frame")
TitleBar.Name = "TitleBar"
TitleBar.Size = UDim2.new(1, 0, 0, 50)
TitleBar.BackgroundColor3 = Color3.fromRGB(5, 5, 5)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

local TitleCorner = Instance.new("UICorner")
TitleCorner.CornerRadius = UDim.new(0, 12)
TitleCorner.Parent = TitleBar

-- Logo/Ícone Vermelho
local LogoFrame = Instance.new("Frame")
LogoFrame.Size = UDim2.new(0, 35, 0, 35)
LogoFrame.Position = UDim2.new(0, 10, 0.5, -17.5)
LogoFrame.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
LogoFrame.BorderSizePixel = 0
LogoFrame.Parent = TitleBar

local LogoCorner = Instance.new("UICorner")
LogoCorner.CornerRadius = UDim.new(0, 8)
LogoCorner.Parent = LogoFrame

local LogoText = Instance.new("TextLabel")
LogoText.Size = UDim2.new(1, 0, 1, 0)
LogoText.BackgroundTransparency = 1
LogoText.Text = "Z"
LogoText.TextColor3 = Color3.fromRGB(255, 255, 255)
LogoText.TextSize = 20
LogoText.Font = Enum.Font.GothamBold
LogoText.Parent = LogoFrame

-- Título
local Title = Instance.new("TextLabel")
Title.Name = "Title"
Title.Size = UDim2.new(1, -120, 1, 0)
Title.Position = UDim2.new(0, 55, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "ZoLord HvH"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.TextSize = 22
Title.Font = Enum.Font.GothamBold
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TitleBar

-- Subtitle
local Subtitle = Instance.new("TextLabel")
Subtitle.Size = UDim2.new(1, -120, 0.4, 0)
Subtitle.Position = UDim2.new(0, 55, 0.6, 0)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "Premium Edition"
Subtitle.TextColor3 = Color3.fromRGB(120, 120, 120)
Subtitle.TextSize = 11
Subtitle.Font = Enum.Font.Gotham
Subtitle.TextXAlignment = Enum.TextXAlignment.Left
Subtitle.Parent = TitleBar

-- Botão Fechar
local CloseButton = Instance.new("TextButton")
CloseButton.Size = UDim2.new(0, 35, 0, 35)
CloseButton.Position = UDim2.new(1, -45, 0.5, -17.5)
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 40, 40)
CloseButton.BorderSizePixel = 0
CloseButton.Text = "✕"
CloseButton.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseButton.TextSize = 18
CloseButton.Font = Enum.Font.GothamBold
CloseButton.Parent = TitleBar

local CloseCorner = Instance.new("UICorner")
CloseCorner.CornerRadius = UDim.new(0, 8)
CloseCorner.Parent = CloseButton

CloseButton.MouseButton1Click:Connect(function()
    MenuVisible = false
    MainFrame.Visible = false
    Shadow.Visible = false
end)

-- Hover effect no botão fechar
CloseButton.MouseEnter:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 70, 70)}):Play()
end)
CloseButton.MouseLeave:Connect(function()
    TweenService:Create(CloseButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 40, 40)}):Play()
end)

-- Sistema de arrastar pela barra de título
local dragging = false
local dragInput
local dragStart
local startPos

TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = MainFrame.Position
        
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

TitleBar.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement then
        dragInput = input
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if input == dragInput and dragging then
        local delta = input.Position - dragStart
        MainFrame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
        Shadow.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X - 10, startPos.Y.Scale, startPos.Y.Offset + delta.Y - 10)
    end
end)

-- Container de Abas (Lado Esquerdo)
local TabContainer = Instance.new("Frame")
TabContainer.Name = "TabContainer"
TabContainer.Size = UDim2.new(0, 140, 1, -60)
TabContainer.Position = UDim2.new(0, 10, 0, 55)
TabContainer.BackgroundTransparency = 1
TabContainer.Parent = MainFrame

-- Container de Conteúdo
local ContentContainer = Instance.new("Frame")
ContentContainer.Name = "ContentContainer"
ContentContainer.Size = UDim2.new(1, -160, 1, -70)
ContentContainer.Position = UDim2.new(0, 150, 0, 60)
ContentContainer.BackgroundTransparency = 1
ContentContainer.Parent = MainFrame

-- Função para criar botão de aba moderno
local function CreateTabButton(name, icon, position)
    local Button = Instance.new("TextButton")
    Button.Name = name .. "Tab"
    Button.Size = UDim2.new(1, 0, 0, 45)
    Button.Position = UDim2.new(0, 0, 0, position)
    Button.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    Button.BorderSizePixel = 0
    Button.Text = ""
    Button.AutoButtonColor = false
    Button.Parent = TabContainer
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = Button
    
    local IconLabel = Instance.new("TextLabel")
    IconLabel.Size = UDim2.new(0, 30, 0, 30)
    IconLabel.Position = UDim2.new(0, 10, 0.5, -15)
    IconLabel.BackgroundTransparency = 1
    IconLabel.Text = icon
    IconLabel.TextColor3 = Color3.fromRGB(120, 120, 120)
    IconLabel.TextSize = 18
    IconLabel.Font = Enum.Font.GothamBold
    IconLabel.Parent = Button
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -50, 1, 0)
    Label.Position = UDim2.new(0, 45, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(120, 120, 120)
    Label.TextSize = 14
    Label.Font = Enum.Font.GothamBold
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = Button
    
    Button.MouseEnter:Connect(function()
        if Button.BackgroundColor3 ~= Color3.fromRGB(255, 50, 50) then
            TweenService:Create(Button, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(20, 20, 20)}):Play()
        end
    end)
    
    Button.MouseLeave:Connect(function()
        if Button.BackgroundColor3 ~= Color3.fromRGB(255, 50, 50) then
            TweenService:Create(Button, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
        end
    end)
    
    return Button, IconLabel, Label
end

-- Função para criar toggle moderno
local function CreateToggle(parent, name, yPos, callback)
    local ToggleFrame = Instance.new("Frame")
    ToggleFrame.Name = name .. "Toggle"
    ToggleFrame.Size = UDim2.new(1, -20, 0, 35)
    ToggleFrame.Position = UDim2.new(0, 10, 0, yPos)
    ToggleFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    ToggleFrame.BorderSizePixel = 0
    ToggleFrame.Parent = parent
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = ToggleFrame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(0.65, 0, 1, 0)
    Label.Position = UDim2.new(0, 15, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(180, 180, 180)
    Label.TextSize = 13
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = ToggleFrame
    
    local ToggleButton = Instance.new("Frame")
    ToggleButton.Size = UDim2.new(0, 45, 0, 22)
    ToggleButton.Position = UDim2.new(1, -60, 0.5, -11)
    ToggleButton.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    ToggleButton.BorderSizePixel = 0
    ToggleButton.Parent = ToggleFrame
    
    local ToggleCorner = Instance.new("UICorner")
    ToggleCorner.CornerRadius = UDim.new(1, 0)
    ToggleCorner.Parent = ToggleButton
    
    local ToggleCircle = Instance.new("Frame")
    ToggleCircle.Size = UDim2.new(0, 18, 0, 18)
    ToggleCircle.Position = UDim2.new(0, 2, 0.5, -9)
    ToggleCircle.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
    ToggleCircle.BorderSizePixel = 0
    ToggleCircle.Parent = ToggleButton
    
    local CircleCorner = Instance.new("UICorner")
    CircleCorner.CornerRadius = UDim.new(1, 0)
    CircleCorner.Parent = ToggleCircle
    
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, 0, 1, 0)
    Button.BackgroundTransparency = 1
    Button.Text = ""
    Button.Parent = ToggleFrame
    
    local enabled = false
    Button.MouseButton1Click:Connect(function()
        enabled = not enabled
        
        if enabled then
            TweenService:Create(ToggleButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(255, 50, 50)}):Play()
            TweenService:Create(ToggleCircle, TweenInfo.new(0.2), {
                Position = UDim2.new(1, -20, 0.5, -9),
                BackgroundColor3 = Color3.fromRGB(255, 255, 255)
            }):Play()
        else
            TweenService:Create(ToggleButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(30, 30, 30)}):Play()
            TweenService:Create(ToggleCircle, TweenInfo.new(0.2), {
                Position = UDim2.new(0, 2, 0.5, -9),
                BackgroundColor3 = Color3.fromRGB(80, 80, 80)
            }):Play()
        end
        
        callback(enabled)
    end)
    
    return ToggleFrame
end

-- Função para criar slider moderno
local function CreateSlider(parent, name, yPos, min, max, default, callback)
    local SliderFrame = Instance.new("Frame")
    SliderFrame.Name = name .. "Slider"
    SliderFrame.Size = UDim2.new(1, -20, 0, 55)
    SliderFrame.Position = UDim2.new(0, 10, 0, yPos)
    SliderFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    SliderFrame.BorderSizePixel = 0
    SliderFrame.Parent = parent
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = SliderFrame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(0.7, 0, 0, 20)
    Label.Position = UDim2.new(0, 15, 0, 8)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(180, 180, 180)
    Label.TextSize = 13
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = SliderFrame
    
    local ValueLabel = Instance.new("TextLabel")
    ValueLabel.Size = UDim2.new(0.3, 0, 0, 20)
    ValueLabel.Position = UDim2.new(0.7, 0, 0, 8)
    ValueLabel.BackgroundTransparency = 1
    ValueLabel.Text = tostring(default)
    ValueLabel.TextColor3 = Color3.fromRGB(255, 50, 50)
    ValueLabel.TextSize = 13
    ValueLabel.Font = Enum.Font.GothamBold
    ValueLabel.TextXAlignment = Enum.TextXAlignment.Right
    ValueLabel.Parent = SliderFrame
    
    local SliderBack = Instance.new("Frame")
    SliderBack.Size = UDim2.new(1, -30, 0, 6)
    SliderBack.Position = UDim2.new(0, 15, 1, -15)
    SliderBack.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    SliderBack.BorderSizePixel = 0
    SliderBack.Parent = SliderFrame
    
    local SliderCorner = Instance.new("UICorner")
    SliderCorner.CornerRadius = UDim.new(1, 0)
    SliderCorner.Parent = SliderBack
    
    local SliderFill = Instance.new("Frame")
    SliderFill.Size = UDim2.new((default - min) / (max - min), 0, 1, 0)
    SliderFill.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
    SliderFill.BorderSizePixel = 0
    SliderFill.Parent = SliderBack
    
    local FillCorner = Instance.new("UICorner")
    FillCorner.CornerRadius = UDim.new(1, 0)
    FillCorner.Parent = SliderFill
    
    local SliderButton = Instance.new("Frame")
    SliderButton.Size = UDim2.new(0, 14, 0, 14)
    SliderButton.Position = UDim2.new((default - min) / (max - min), -7, 0.5, -7)
    SliderButton.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    SliderButton.BorderSizePixel = 0
    SliderButton.Parent = SliderBack
    
    local ButtonCorner = Instance.new("UICorner")
    ButtonCorner.CornerRadius = UDim.new(1, 0)
    ButtonCorner.Parent = SliderButton
    
    local dragging = false
    
    SliderBack.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
        end
    end)
    
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = false
        end
    end)
    
    UserInputService.InputChanged:Connect(function(input)
        if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
            local mouse = UserInputService:GetMouseLocation()
            local relativeX = math.clamp(mouse.X - SliderBack.AbsolutePosition.X, 0, SliderBack.AbsoluteSize.X)
            local percent = relativeX / SliderBack.AbsoluteSize.X
            local value = min + (max - min) * percent
            
            if (max - min) < 10 then
                value = math.floor(value * 10 + 0.5) / 10
            else
                value = math.floor(value)
            end
            
            SliderFill.Size = UDim2.new(percent, 0, 1, 0)
            SliderButton.Position = UDim2.new(percent, -7, 0.5, -7)
            ValueLabel.Text = tostring(value)
            callback(value)
        end
    end)
    
    return SliderFrame
end

-- Função para criar keybind moderno
local function CreateKeybind(parent, name, yPos, defaultKey, callback)
    local KeybindFrame = Instance.new("Frame")
    KeybindFrame.Name = name .. "Keybind"
    KeybindFrame.Size = UDim2.new(1, -20, 0, 35)
    KeybindFrame.Position = UDim2.new(0, 10, 0, yPos)
    KeybindFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    KeybindFrame.BorderSizePixel = 0
    KeybindFrame.Parent = parent
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = KeybindFrame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(0.5, 0, 1, 0)
    Label.Position = UDim2.new(0, 15, 0, 0)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(180, 180, 180)
    Label.TextSize = 13
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = KeybindFrame
    
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(0, 120, 0, 25)
    Button.Position = UDim2.new(1, -135, 0.5, -12.5)
    Button.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Button.BorderSizePixel = 0
    Button.Text = tostring(defaultKey):gsub("Enum.UserInputType.", ""):gsub("Enum.KeyCode.", "")
    Button.TextColor3 = Color3.fromRGB(180, 180, 180)
    Button.TextSize = 11
    Button.Font = Enum.Font.GothamBold
    Button.Parent = KeybindFrame
    
    local BtnCorner = Instance.new("UICorner")
    BtnCorner.CornerRadius = UDim.new(0, 6)
    BtnCorner.Parent = Button
    
    local waitingForKey = false
    
    Button.MouseButton1Click:Connect(function()
        if not waitingForKey then
            waitingForKey = true
            Button.Text = "Pressione..."
            Button.BackgroundColor3 = Config.UI.AccentColor
            
            local connection
            connection = UserInputService.InputBegan:Connect(function(input, gameProcessed)
                if input.UserInputType == Enum.UserInputType.Keyboard or 
                   input.UserInputType == Enum.UserInputType.MouseButton1 or
                   input.UserInputType == Enum.UserInputType.MouseButton2 or
                   input.UserInputType == Enum.UserInputType.MouseButton3 then
                    
                    local newKey = input.UserInputType == Enum.UserInputType.Keyboard and input.KeyCode or input.UserInputType
                    Button.Text = tostring(newKey):gsub("Enum.UserInputType.", ""):gsub("Enum.KeyCode.", "")
                    Button.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
                    waitingForKey = false
                    callback(newKey)
                    connection:Disconnect()
                end
            end)
        end
    end)
    
    return KeybindFrame
end

-- Função para criar Color Picker (SELETOR DE COR RGB)
local function CreateColorPicker(parent, name, yPos, defaultColor, callback)
    local ColorFrame = Instance.new("Frame")
    ColorFrame.Name = name .. "ColorPicker"
    ColorFrame.Size = UDim2.new(1, -20, 0, 180)
    ColorFrame.Position = UDim2.new(0, 10, 0, yPos)
    ColorFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    ColorFrame.BorderSizePixel = 0
    ColorFrame.Parent = parent
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = ColorFrame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(0.7, 0, 0, 20)
    Label.Position = UDim2.new(0, 15, 0, 8)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(180, 180, 180)
    Label.TextSize = 13
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = ColorFrame
    
    -- Preview Box
    local PreviewBox = Instance.new("Frame")
    PreviewBox.Size = UDim2.new(0, 40, 0, 20)
    PreviewBox.Position = UDim2.new(1, -55, 0, 8)
    PreviewBox.BackgroundColor3 = defaultColor
    PreviewBox.BorderSizePixel = 2
    PreviewBox.BorderColor3 = Color3.fromRGB(60, 60, 60)
    PreviewBox.Parent = ColorFrame
    
    local PreviewCorner = Instance.new("UICorner")
    PreviewCorner.CornerRadius = UDim.new(0, 4)
    PreviewCorner.Parent = PreviewBox
    
    -- RGB Sliders
    local currentColor = defaultColor
    
    -- Red Slider
    local RedLabel = Instance.new("TextLabel")
    RedLabel.Size = UDim2.new(0, 30, 0, 15)
    RedLabel.Position = UDim2.new(0, 15, 0, 38)
    RedLabel.BackgroundTransparency = 1
    RedLabel.Text = "R:"
    RedLabel.TextColor3 = Color3.fromRGB(255, 100, 100)
    RedLabel.TextSize = 12
    RedLabel.Font = Enum.Font.GothamBold
    RedLabel.TextXAlignment = Enum.TextXAlignment.Left
    RedLabel.Parent = ColorFrame
    
    local RedValue = Instance.new("TextLabel")
    RedValue.Size = UDim2.new(0, 40, 0, 15)
    RedValue.Position = UDim2.new(1, -55, 0, 38)
    RedValue.BackgroundTransparency = 1
    RedValue.Text = tostring(math.floor(defaultColor.R * 255))
    RedValue.TextColor3 = Color3.fromRGB(255, 100, 100)
    RedValue.TextSize = 11
    RedValue.Font = Enum.Font.GothamBold
    RedValue.TextXAlignment = Enum.TextXAlignment.Right
    RedValue.Parent = ColorFrame
    
    local RedSlider = Instance.new("Frame")
    RedSlider.Size = UDim2.new(1, -120, 0, 6)
    RedSlider.Position = UDim2.new(0, 45, 0, 42)
    RedSlider.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    RedSlider.BorderSizePixel = 0
    RedSlider.Parent = ColorFrame
    
    local RedSliderCorner = Instance.new("UICorner")
    RedSliderCorner.CornerRadius = UDim.new(1, 0)
    RedSliderCorner.Parent = RedSlider
    
    local RedFill = Instance.new("Frame")
    RedFill.Size = UDim2.new(defaultColor.R, 0, 1, 0)
    RedFill.BackgroundColor3 = Color3.fromRGB(255, 100, 100)
    RedFill.BorderSizePixel = 0
    RedFill.Parent = RedSlider
    
    local RedFillCorner = Instance.new("UICorner")
    RedFillCorner.CornerRadius = UDim.new(1, 0)
    RedFillCorner.Parent = RedFill
    
    -- Green Slider
    local GreenLabel = Instance.new("TextLabel")
    GreenLabel.Size = UDim2.new(0, 30, 0, 15)
    GreenLabel.Position = UDim2.new(0, 15, 0, 68)
    GreenLabel.BackgroundTransparency = 1
    GreenLabel.Text = "G:"
    GreenLabel.TextColor3 = Color3.fromRGB(100, 255, 100)
    GreenLabel.TextSize = 12
    GreenLabel.Font = Enum.Font.GothamBold
    GreenLabel.TextXAlignment = Enum.TextXAlignment.Left
    GreenLabel.Parent = ColorFrame
    
    local GreenValue = Instance.new("TextLabel")
    GreenValue.Size = UDim2.new(0, 40, 0, 15)
    GreenValue.Position = UDim2.new(1, -55, 0, 68)
    GreenValue.BackgroundTransparency = 1
    GreenValue.Text = tostring(math.floor(defaultColor.G * 255))
    GreenValue.TextColor3 = Color3.fromRGB(100, 255, 100)
    GreenValue.TextSize = 11
    GreenValue.Font = Enum.Font.GothamBold
    GreenValue.TextXAlignment = Enum.TextXAlignment.Right
    GreenValue.Parent = ColorFrame
    
    local GreenSlider = Instance.new("Frame")
    GreenSlider.Size = UDim2.new(1, -120, 0, 6)
    GreenSlider.Position = UDim2.new(0, 45, 0, 72)
    GreenSlider.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    GreenSlider.BorderSizePixel = 0
    GreenSlider.Parent = ColorFrame
    
    local GreenSliderCorner = Instance.new("UICorner")
    GreenSliderCorner.CornerRadius = UDim.new(1, 0)
    GreenSliderCorner.Parent = GreenSlider
    
    local GreenFill = Instance.new("Frame")
    GreenFill.Size = UDim2.new(defaultColor.G, 0, 1, 0)
    GreenFill.BackgroundColor3 = Color3.fromRGB(100, 255, 100)
    GreenFill.BorderSizePixel = 0
    GreenFill.Parent = GreenSlider
    
    local GreenFillCorner = Instance.new("UICorner")
    GreenFillCorner.CornerRadius = UDim.new(1, 0)
    GreenFillCorner.Parent = GreenFill
    
    -- Blue Slider
    local BlueLabel = Instance.new("TextLabel")
    BlueLabel.Size = UDim2.new(0, 30, 0, 15)
    BlueLabel.Position = UDim2.new(0, 15, 0, 98)
    BlueLabel.BackgroundTransparency = 1
    BlueLabel.Text = "B:"
    BlueLabel.TextColor3 = Color3.fromRGB(100, 150, 255)
    BlueLabel.TextSize = 12
    BlueLabel.Font = Enum.Font.GothamBold
    BlueLabel.TextXAlignment = Enum.TextXAlignment.Left
    BlueLabel.Parent = ColorFrame
    
    local BlueValue = Instance.new("TextLabel")
    BlueValue.Size = UDim2.new(0, 40, 0, 15)
    BlueValue.Position = UDim2.new(1, -55, 0, 98)
    BlueValue.BackgroundTransparency = 1
    BlueValue.Text = tostring(math.floor(defaultColor.B * 255))
    BlueValue.TextColor3 = Color3.fromRGB(100, 150, 255)
    BlueValue.TextSize = 11
    BlueValue.Font = Enum.Font.GothamBold
    BlueValue.TextXAlignment = Enum.TextXAlignment.Right
    BlueValue.Parent = ColorFrame
    
    local BlueSlider = Instance.new("Frame")
    BlueSlider.Size = UDim2.new(1, -120, 0, 6)
    BlueSlider.Position = UDim2.new(0, 45, 0, 102)
    BlueSlider.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    BlueSlider.BorderSizePixel = 0
    BlueSlider.Parent = ColorFrame
    
    local BlueSliderCorner = Instance.new("UICorner")
    BlueSliderCorner.CornerRadius = UDim.new(1, 0)
    BlueSliderCorner.Parent = BlueSlider
    
    local BlueFill = Instance.new("Frame")
    BlueFill.Size = UDim2.new(defaultColor.B, 0, 1, 0)
    BlueFill.BackgroundColor3 = Color3.fromRGB(100, 150, 255)
    BlueFill.BorderSizePixel = 0
    BlueFill.Parent = BlueSlider
    
    local BlueFillCorner = Instance.new("UICorner")
    BlueFillCorner.CornerRadius = UDim.new(1, 0)
    BlueFillCorner.Parent = BlueFill
    
    -- Hex Display
    local HexLabel = Instance.new("TextLabel")
    HexLabel.Size = UDim2.new(1, -30, 0, 25)
    HexLabel.Position = UDim2.new(0, 15, 0, 125)
    HexLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
    HexLabel.BorderSizePixel = 0
    HexLabel.Text = string.format("#%02X%02X%02X", defaultColor.R * 255, defaultColor.G * 255, defaultColor.B * 255)
    HexLabel.TextColor3 = Color3.fromRGB(180, 180, 180)
    HexLabel.TextSize = 12
    HexLabel.Font = Enum.Font.Code
    HexLabel.Parent = ColorFrame
    
    local HexCorner = Instance.new("UICorner")
    HexCorner.CornerRadius = UDim.new(0, 6)
    HexCorner.Parent = HexLabel
    
    -- Preset Colors (cores pré-definidas)
    local presetColors = {
        Color3.fromRGB(255, 50, 50),   -- Vermelho
        Color3.fromRGB(255, 150, 50),  -- Laranja
        Color3.fromRGB(255, 255, 50),  -- Amarelo
        Color3.fromRGB(50, 255, 50),   -- Verde
        Color3.fromRGB(50, 150, 255),  -- Azul
        Color3.fromRGB(150, 50, 255),  -- Roxo
        Color3.fromRGB(255, 50, 150),  -- Rosa
        Color3.fromRGB(255, 255, 255), -- Branco
    }
    
    for i, color in ipairs(presetColors) do
        local PresetButton = Instance.new("TextButton")
        PresetButton.Size = UDim2.new(0, 30, 0, 20)
        PresetButton.Position = UDim2.new(0, 15 + ((i - 1) % 8) * 35, 0, 155)
        PresetButton.BackgroundColor3 = color
        PresetButton.BorderSizePixel = 2
        PresetButton.BorderColor3 = Color3.fromRGB(60, 60, 60)
        PresetButton.Text = ""
        PresetButton.Parent = ColorFrame
        
        local PresetCorner = Instance.new("UICorner")
        PresetCorner.CornerRadius = UDim.new(0, 4)
        PresetCorner.Parent = PresetButton
        
        PresetButton.MouseButton1Click:Connect(function()
            currentColor = color
            RedFill.Size = UDim2.new(color.R, 0, 1, 0)
            GreenFill.Size = UDim2.new(color.G, 0, 1, 0)
            BlueFill.Size = UDim2.new(color.B, 0, 1, 0)
            RedValue.Text = tostring(math.floor(color.R * 255))
            GreenValue.Text = tostring(math.floor(color.G * 255))
            BlueValue.Text = tostring(math.floor(color.B * 255))
            PreviewBox.BackgroundColor3 = color
            HexLabel.Text = string.format("#%02X%02X%02X", color.R * 255, color.G * 255, color.B * 255)
            callback(color)
        end)
    end
    
    -- Slider Dragging
    local function setupSlider(slider, fill, valueLabel, component)
        local dragging = false
        
        slider.InputBegan:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging = true
            end
        end)
        
        local function updateColor()
            local mouse = UserInputService:GetMouseLocation()
            local relativeX = math.clamp(mouse.X - slider.AbsolutePosition.X, 0, slider.AbsoluteSize.X)
            local percent = relativeX / slider.AbsoluteSize.X
            
            if component == "R" then
                currentColor = Color3.new(percent, currentColor.G, currentColor.B)
            elseif component == "G" then
                currentColor = Color3.new(currentColor.R, percent, currentColor.B)
            elseif component == "B" then
                currentColor = Color3.new(currentColor.R, currentColor.G, percent)
            end
            
            fill.Size = UDim2.new(percent, 0, 1, 0)
            valueLabel.Text = tostring(math.floor(percent * 255))
            PreviewBox.BackgroundColor3 = currentColor
            HexLabel.Text = string.format("#%02X%02X%02X", currentColor.R * 255, currentColor.G * 255, currentColor.B * 255)
            callback(currentColor)
        end
        
        UserInputService.InputEnded:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseButton1 then
                dragging = false
            end
        end)
        
        UserInputService.InputChanged:Connect(function(input)
            if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
                updateColor()
            end
        end)
    end
    
    setupSlider(RedSlider, RedFill, RedValue, "R")
    setupSlider(GreenSlider, GreenFill, GreenValue, "G")
    setupSlider(BlueSlider, BlueFill, BlueValue, "B")
    
    return ColorFrame
end

-- Função para criar dropdown de teleporte COM ESPAÇAMENTO
local function CreatePlayerDropdown(parent, name, yPos, callback)
    local DropdownFrame = Instance.new("Frame")
    DropdownFrame.Name = name .. "Dropdown"
    DropdownFrame.Size = UDim2.new(1, -20, 0, 40)
    DropdownFrame.Position = UDim2.new(0, 10, 0, yPos)
    DropdownFrame.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    DropdownFrame.BorderSizePixel = 0
    DropdownFrame.Parent = parent
    
    local Corner = Instance.new("UICorner")
    Corner.CornerRadius = UDim.new(0, 8)
    Corner.Parent = DropdownFrame
    
    local Label = Instance.new("TextLabel")
    Label.Size = UDim2.new(1, -20, 0, 15)
    Label.Position = UDim2.new(0, 15, 0, 5)
    Label.BackgroundTransparency = 1
    Label.Text = name
    Label.TextColor3 = Color3.fromRGB(120, 120, 120)
    Label.TextSize = 11
    Label.Font = Enum.Font.Gotham
    Label.TextXAlignment = Enum.TextXAlignment.Left
    Label.Parent = DropdownFrame
    
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -20, 0, 25)
    Button.Position = UDim2.new(0, 10, 0, 22)
    Button.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
    Button.BorderSizePixel = 0
    Button.Text = "Selecionar Player"
    Button.TextColor3 = Color3.fromRGB(180, 180, 180)
    Button.TextSize = 12
    Button.Font = Enum.Font.Gotham
    Button.Parent = DropdownFrame
    
    local BtnCorner = Instance.new("UICorner")
    BtnCorner.CornerRadius = UDim.new(0, 6)
    BtnCorner.Parent = Button
    
    local Arrow = Instance.new("TextLabel")
    Arrow.Size = UDim2.new(0, 20, 1, 0)
    Arrow.Position = UDim2.new(1, -25, 0, 0)
    Arrow.BackgroundTransparency = 1
    Arrow.Text = "▼"
    Arrow.TextColor3 = Color3.fromRGB(120, 120, 120)
    Arrow.TextSize = 10
    Arrow.Font = Enum.Font.GothamBold
    Arrow.Parent = Button
    
    local ListFrame = Instance.new("ScrollingFrame")
    ListFrame.Size = UDim2.new(1, -20, 0, 0)
    ListFrame.Position = UDim2.new(0, 10, 0, 50)
    ListFrame.BackgroundColor3 = Color3.fromRGB(5, 5, 5)
    ListFrame.BorderSizePixel = 0
    ListFrame.ScrollBarThickness = 4
    ListFrame.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
    ListFrame.Visible = false
    ListFrame.Parent = DropdownFrame
    
    local ListCorner = Instance.new("UICorner")
    ListCorner.CornerRadius = UDim.new(0, 6)
    ListCorner.Parent = ListFrame
    
    local isOpen = false
    
    local function UpdatePlayerList()
        ListFrame:ClearAllChildren()
        local ListCorner2 = Instance.new("UICorner")
        ListCorner2.CornerRadius = UDim.new(0, 6)
        ListCorner2.Parent = ListFrame
        
        local yOffset = 5
        
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer then
                local PlayerButton = Instance.new("TextButton")
                PlayerButton.Size = UDim2.new(1, -10, 0, 30)  -- AUMENTEI DE 28 PARA 30
                PlayerButton.Position = UDim2.new(0, 5, 0, yOffset)
                PlayerButton.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
                PlayerButton.BorderSizePixel = 0
                PlayerButton.Text = player.Name
                PlayerButton.TextColor3 = Color3.fromRGB(180, 180, 180)
                PlayerButton.TextSize = 11
                PlayerButton.Font = Enum.Font.Gotham
                PlayerButton.Parent = ListFrame
                
                local PBtnCorner = Instance.new("UICorner")
                PBtnCorner.CornerRadius = UDim.new(0, 6)
                PBtnCorner.Parent = PlayerButton
                
                PlayerButton.MouseEnter:Connect(function()
                    PlayerButton.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
                end)
                PlayerButton.MouseLeave:Connect(function()
                    PlayerButton.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
                end)
                
                PlayerButton.MouseButton1Click:Connect(function()
                    callback(player)
                    Button.Text = player.Name
                    isOpen = false
                    ListFrame.Visible = false
                    DropdownFrame.Size = UDim2.new(1, -20, 0, 40)
                    Arrow.Text = "▼"
                end)
                
                yOffset = yOffset + 35  -- AUMENTEI DE 33 PARA 35 (ESPAÇAMENTO)
            end
        end
        
        ListFrame.CanvasSize = UDim2.new(0, 0, 0, yOffset + 5)
    end
    
    Button.MouseButton1Click:Connect(function()
        isOpen = not isOpen
        if isOpen then
            UpdatePlayerList()
            ListFrame.Visible = true
            local height = math.min(150, (#Players:GetPlayers() - 1) * 35 + 10)  -- AJUSTADO PARA 35
            ListFrame.Size = UDim2.new(1, -20, 0, height)
            DropdownFrame.Size = UDim2.new(1, -20, 0, 40 + height + 10)
            Arrow.Text = "▲"
        else
            ListFrame.Visible = false
            DropdownFrame.Size = UDim2.new(1, -20, 0, 40)
            Arrow.Text = "▼"
        end
    end)
    
    return DropdownFrame
end

-- Criar páginas de conteúdo
local ESPPage = Instance.new("ScrollingFrame")
ESPPage.Name = "ESPPage"
ESPPage.Size = UDim2.new(1, 0, 1, 0)
ESPPage.BackgroundTransparency = 1
ESPPage.BorderSizePixel = 0
ESPPage.ScrollBarThickness = 4
ESPPage.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
ESPPage.Visible = false
ESPPage.CanvasSize = UDim2.new(0, 0, 0, 350)
ESPPage.Parent = ContentContainer

local AimbotPage = Instance.new("ScrollingFrame")
AimbotPage.Name = "AimbotPage"
AimbotPage.Size = UDim2.new(1, 0, 1, 0)
AimbotPage.BackgroundTransparency = 1
AimbotPage.BorderSizePixel = 0
AimbotPage.ScrollBarThickness = 4
AimbotPage.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
AimbotPage.Visible = false
AimbotPage.CanvasSize = UDim2.new(0, 0, 0, 500)
AimbotPage.Parent = ContentContainer

local HvHPage = Instance.new("ScrollingFrame")
HvHPage.Name = "HvHPage"
HvHPage.Size = UDim2.new(1, 0, 1, 0)
HvHPage.BackgroundTransparency = 1
HvHPage.BorderSizePixel = 0
HvHPage.ScrollBarThickness = 4
HvHPage.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
HvHPage.Visible = false
HvHPage.CanvasSize = UDim2.new(0, 0, 0, 650)
HvHPage.Parent = ContentContainer

-- NOVA ABA: TELEPORTE
local TeleportPage = Instance.new("ScrollingFrame")
TeleportPage.Name = "TeleportPage"
TeleportPage.Size = UDim2.new(1, 0, 1, 0)
TeleportPage.BackgroundTransparency = 1
TeleportPage.BorderSizePixel = 0
TeleportPage.ScrollBarThickness = 4
TeleportPage.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
TeleportPage.Visible = false
TeleportPage.CanvasSize = UDim2.new(0, 0, 0, 400)
TeleportPage.Parent = ContentContainer

-- NOVA ABA: CONFIGURAÇÕES
local SettingsPage = Instance.new("ScrollingFrame")
SettingsPage.Name = "SettingsPage"
SettingsPage.Size = UDim2.new(1, 0, 1, 0)
SettingsPage.BackgroundTransparency = 1
SettingsPage.BorderSizePixel = 0
SettingsPage.ScrollBarThickness = 4
SettingsPage.ScrollBarImageColor3 = Color3.fromRGB(255, 50, 50)
SettingsPage.Visible = false
SettingsPage.CanvasSize = UDim2.new(0, 0, 0, 900)
SettingsPage.Parent = ContentContainer

-- Criar toggles ESP
CreateToggle(ESPPage, "ESP Habilitado", 10, function(enabled)
    Config.ESP.Enabled = enabled
    if enabled then
        EnableESP()
    else
        DisableESP()
    end
end)

CreateToggle(ESPPage, "Caixa (Box)", 55, function(enabled)
    Config.ESP.ShowBox = enabled
    if Config.ESP.Enabled then
        DisableESP()
        EnableESP()
    end
end)

CreateToggle(ESPPage, "Contorno (Highlight)", 100, function(enabled)
    Config.ESP.ShowHighlight = enabled
    if Config.ESP.Enabled then
        DisableESP()
        EnableESP()
    end
end)

CreateToggle(ESPPage, "Distância", 145, function(enabled)
    Config.ESP.ShowDistance = enabled
    if Config.ESP.Enabled then
        DisableESP()
        EnableESP()
    end
end)

CreateToggle(ESPPage, "Nome", 190, function(enabled)
    Config.ESP.ShowName = enabled
    if Config.ESP.Enabled then
        DisableESP()
        EnableESP()
    end
end)

CreateToggle(ESPPage, "Team Check", 235, function(enabled)
    Config.ESP.TeamCheck = enabled
    if Config.ESP.Enabled then
        DisableESP()
        EnableESP()
    end
end)

-- Criar toggles e sliders Aimbot
CreateToggle(AimbotPage, "Aimbot Habilitado", 10, function(enabled)
    Config.Aimbot.Enabled = enabled
end)

CreateKeybind(AimbotPage, "Tecla Aimbot", 55, Config.Aimbot.AimbotKey, function(key)
    Config.Aimbot.AimbotKey = key
end)

CreateToggle(AimbotPage, "Team Check", 100, function(enabled)
    Config.Aimbot.TeamCheck = enabled
end)

CreateToggle(AimbotPage, "Wall Check", 145, function(enabled)
    Config.Aimbot.WallCheck = enabled
end)

CreateSlider(AimbotPage, "FOV", 190, 20, 500, 100, function(value)
    Config.Aimbot.FOV = value
    if FOVCircle then
        FOVCircle.Radius = value
    end
end)

CreateSlider(AimbotPage, "Suavidade", 255, 0, 100, 50, function(value)
    Config.Aimbot.Smoothness = value / 100
end)

-- Criar toggles e sliders HvH
CreateToggle(HvHPage, "Hitbox Expander", 10, function(enabled)
    Config.HvH.HitboxExpander = enabled
end)

CreateSlider(HvHPage, "Tamanho Hitbox", 55, 0.1, 50, 10, function(value)
    Config.HvH.ExpandSize = value
end)

CreateToggle(HvHPage, "Speed", 120, function(enabled)
    Config.HvH.SpeedEnabled = enabled
end)

CreateSlider(HvHPage, "Velocidade", 165, 16, 200, 16, function(value)
    Config.HvH.Speed = value
end)

CreateToggle(HvHPage, "Fly", 230, function(enabled)
    Config.HvH.Fly = enabled
end)

CreateSlider(HvHPage, "Velocidade Fly", 275, 10, 200, 50, function(value)
    Config.HvH.FlySpeed = value
end)

CreateToggle(HvHPage, "Fly Car", 340, function(enabled)
    Config.HvH.FlyCar = enabled
end)

CreateSlider(HvHPage, "Velocidade Fly Car", 385, 10, 300, 100, function(value)
    Config.HvH.FlyCarSpeed = value
end)

CreateToggle(HvHPage, "NoClip", 450, function(enabled)
    Config.HvH.NoClip = enabled
end)

-- ============================================
-- CONTEÚDO DA ABA TELEPORTE
-- ============================================

-- Título da seção
local TeleportTitle = Instance.new("TextLabel")
TeleportTitle.Size = UDim2.new(1, -20, 0, 30)
TeleportTitle.Position = UDim2.new(0, 10, 0, 10)
TeleportTitle.BackgroundTransparency = 1
TeleportTitle.Text = "🚀 Teleporte de Jogadores"
TeleportTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
TeleportTitle.TextSize = 16
TeleportTitle.Font = Enum.Font.GothamBold
TeleportTitle.TextXAlignment = Enum.TextXAlignment.Left
TeleportTitle.Parent = TeleportPage

local TeleportSubtitle = Instance.new("TextLabel")
TeleportSubtitle.Size = UDim2.new(1, -20, 0, 20)
TeleportSubtitle.Position = UDim2.new(0, 10, 0, 35)
TeleportSubtitle.BackgroundTransparency = 1
TeleportSubtitle.Text = "Selecione um jogador para teleportar"
TeleportSubtitle.TextColor3 = Color3.fromRGB(120, 120, 120)
TeleportSubtitle.TextSize = 11
TeleportSubtitle.Font = Enum.Font.Gotham
TeleportSubtitle.TextXAlignment = Enum.TextXAlignment.Left
TeleportSubtitle.Parent = TeleportPage

-- Dropdown de Teleporte
CreatePlayerDropdown(TeleportPage, "Teleportar para Player", 65, function(player)
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and 
       player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
        LocalPlayer.Character.HumanoidRootPart.CFrame = player.Character.HumanoidRootPart.CFrame
    end
end)

-- Botões de Teleporte Rápido
local QuickTPTitle = Instance.new("TextLabel")
QuickTPTitle.Size = UDim2.new(1, -20, 0, 25)
QuickTPTitle.Position = UDim2.new(0, 10, 0, 180)
QuickTPTitle.BackgroundTransparency = 1
QuickTPTitle.Text = "Teleporte Rápido"
QuickTPTitle.TextColor3 = Color3.fromRGB(200, 200, 200)
QuickTPTitle.TextSize = 13
QuickTPTitle.Font = Enum.Font.GothamBold
QuickTPTitle.TextXAlignment = Enum.TextXAlignment.Left
QuickTPTitle.Parent = TeleportPage

-- Botão: Teleportar Todos para Mim
local TPAllToMeButton = Instance.new("TextButton")
TPAllToMeButton.Size = UDim2.new(1, -20, 0, 40)
TPAllToMeButton.Position = UDim2.new(0, 10, 0, 215)
TPAllToMeButton.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
TPAllToMeButton.BorderSizePixel = 0
TPAllToMeButton.Text = "📍 Trazer Todos para Mim"
TPAllToMeButton.TextColor3 = Color3.fromRGB(180, 180, 180)
TPAllToMeButton.TextSize = 13
TPAllToMeButton.Font = Enum.Font.GothamBold
TPAllToMeButton.Parent = TeleportPage

local TPAllCorner = Instance.new("UICorner")
TPAllCorner.CornerRadius = UDim.new(0, 8)
TPAllCorner.Parent = TPAllToMeButton

TPAllToMeButton.MouseButton1Click:Connect(function()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local myPos = LocalPlayer.Character.HumanoidRootPart.CFrame
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                player.Character.HumanoidRootPart.CFrame = myPos
            end
        end
    end
end)

TPAllToMeButton.MouseEnter:Connect(function()
    TweenService:Create(TPAllToMeButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
end)
TPAllToMeButton.MouseLeave:Connect(function()
    TweenService:Create(TPAllToMeButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
end)

-- Botão: Teleportar para Spawn
local TPToSpawnButton = Instance.new("TextButton")
TPToSpawnButton.Size = UDim2.new(1, -20, 0, 40)
TPToSpawnButton.Position = UDim2.new(0, 10, 0, 265)
TPToSpawnButton.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
TPToSpawnButton.BorderSizePixel = 0
TPToSpawnButton.Text = "🏠 Voltar ao Spawn"
TPToSpawnButton.TextColor3 = Color3.fromRGB(180, 180, 180)
TPToSpawnButton.TextSize = 13
TPToSpawnButton.Font = Enum.Font.GothamBold
TPToSpawnButton.Parent = TeleportPage

local TPSpawnCorner = Instance.new("UICorner")
TPSpawnCorner.CornerRadius = UDim.new(0, 8)
TPSpawnCorner.Parent = TPToSpawnButton

TPToSpawnButton.MouseButton1Click:Connect(function()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(0, 50, 0)
    end
end)

TPToSpawnButton.MouseEnter:Connect(function()
    TweenService:Create(TPToSpawnButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
end)
TPToSpawnButton.MouseLeave:Connect(function()
    TweenService:Create(TPToSpawnButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
end)

-- ============================================
-- CONTEÚDO DA ABA CONFIGURAÇÕES
-- ============================================

-- Título da seção
local SettingsTitle = Instance.new("TextLabel")
SettingsTitle.Size = UDim2.new(1, -20, 0, 30)
SettingsTitle.Position = UDim2.new(0, 10, 0, 10)
SettingsTitle.BackgroundTransparency = 1
SettingsTitle.Text = "⚙️ Configurações do Menu"
SettingsTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
SettingsTitle.TextSize = 16
SettingsTitle.Font = Enum.Font.GothamBold
SettingsTitle.TextXAlignment = Enum.TextXAlignment.Left
SettingsTitle.Parent = SettingsPage

-- Keybind do Menu
CreateKeybind(SettingsPage, "Tecla do Menu", 50, Config.UI.MenuKey, function(key)
    Config.UI.MenuKey = key
end)

-- Título de Cores
local ColorTitle = Instance.new("TextLabel")
ColorTitle.Size = UDim2.new(1, -20, 0, 25)
ColorTitle.Position = UDim2.new(0, 10, 0, 100)
ColorTitle.BackgroundTransparency = 1
ColorTitle.Text = "🎨 Personalização de Cores"
ColorTitle.TextColor3 = Color3.fromRGB(200, 200, 200)
ColorTitle.TextSize = 14
ColorTitle.Font = Enum.Font.GothamBold
ColorTitle.TextXAlignment = Enum.TextXAlignment.Left
ColorTitle.Parent = SettingsPage

-- Color Picker: Cor Principal (Accent)
CreateColorPicker(SettingsPage, "Cor Principal (UI)", 135, Config.UI.AccentColor, function(color)
    Config.UI.AccentColor = color
    -- Atualizar todas as cores da UI em tempo real
    UpdateUIColors(color)
end)

-- Color Picker: Cor do ESP
CreateColorPicker(SettingsPage, "Cor do ESP", 325, Config.ESP.Color, function(color)
    Config.ESP.Color = color
    if Config.ESP.Enabled then
        DisableESP()
        EnableESP()
    end
end)

-- Color Picker: Cor do FOV do Aimbot
CreateColorPicker(SettingsPage, "Cor do FOV (Aimbot)", 515, Config.Aimbot.FOVColor, function(color)
    Config.Aimbot.FOVColor = color
    if FOVCircle then
        FOVCircle.Color = color
    end
end)

-- Criar botões de aba
local ESPTabButton, ESPIcon, ESPLabel = CreateTabButton("ESP", "👁", 10)
local AimbotTabButton, AimbotIcon, AimbotLabel = CreateTabButton("Aimbot", "🎯", 65)
local HvHTabButton, HvHIcon, HvHLabel = CreateTabButton("HvH", "⚡", 120)
local TeleportTabButton, TeleportIcon, TeleportLabel = CreateTabButton("Teleporte", "🚀", 175)
local SettingsTabButton, SettingsIcon, SettingsLabel = CreateTabButton("Config", "⚙️", 230)

-- Função para atualizar cores da UI
function UpdateUIColors(color)
    Config.UI.AccentColor = color
    
    -- Atualizar borda do menu
    BorderFrame.BackgroundColor3 = color
    BorderGradient.Color = ColorSequence.new{
        ColorSequenceKeypoint.new(0, color),
        ColorSequenceKeypoint.new(0.5, Color3.new(color.R * 0.7, color.G * 0.7, color.B * 0.7)),
        ColorSequenceKeypoint.new(1, color)
    }
    
    -- Atualizar logo
    LogoFrame.BackgroundColor3 = color
    
    -- Atualizar scrollbars
    ESPPage.ScrollBarImageColor3 = color
    AimbotPage.ScrollBarImageColor3 = color
    HvHPage.ScrollBarImageColor3 = color
    TeleportPage.ScrollBarImageColor3 = color
    SettingsPage.ScrollBarImageColor3 = color
end

-- Função para trocar de aba
local function SwitchTab(tab)
    ESPPage.Visible = false
    AimbotPage.Visible = false
    HvHPage.Visible = false
    TeleportPage.Visible = false
    SettingsPage.Visible = false
    
    TweenService:Create(ESPTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
    TweenService:Create(AimbotTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
    TweenService:Create(HvHTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
    TweenService:Create(TeleportTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
    TweenService:Create(SettingsTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(10, 10, 10)}):Play()
    
    ESPIcon.TextColor3 = Color3.fromRGB(120, 120, 120)
    AimbotIcon.TextColor3 = Color3.fromRGB(120, 120, 120)
    HvHIcon.TextColor3 = Color3.fromRGB(120, 120, 120)
    TeleportIcon.TextColor3 = Color3.fromRGB(120, 120, 120)
    SettingsIcon.TextColor3 = Color3.fromRGB(120, 120, 120)
    ESPLabel.TextColor3 = Color3.fromRGB(120, 120, 120)
    AimbotLabel.TextColor3 = Color3.fromRGB(120, 120, 120)
    HvHLabel.TextColor3 = Color3.fromRGB(120, 120, 120)
    TeleportLabel.TextColor3 = Color3.fromRGB(120, 120, 120)
    SettingsLabel.TextColor3 = Color3.fromRGB(120, 120, 120)
    
    if tab == "ESP" then
        ESPPage.Visible = true
        TweenService:Create(ESPTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
        ESPIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
        ESPLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    elseif tab == "Aimbot" then
        AimbotPage.Visible = true
        TweenService:Create(AimbotTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
        AimbotIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
        AimbotLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    elseif tab == "HvH" then
        HvHPage.Visible = true
        TweenService:Create(HvHTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
        HvHIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
        HvHLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    elseif tab == "Teleport" then
        TeleportPage.Visible = true
        TweenService:Create(TeleportTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
        TeleportIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
        TeleportLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    elseif tab == "Settings" then
        SettingsPage.Visible = true
        TweenService:Create(SettingsTabButton, TweenInfo.new(0.2), {BackgroundColor3 = Config.UI.AccentColor}):Play()
        SettingsIcon.TextColor3 = Color3.fromRGB(255, 255, 255)
        SettingsLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    end
end

ESPTabButton.MouseButton1Click:Connect(function() SwitchTab("ESP") end)
AimbotTabButton.MouseButton1Click:Connect(function() SwitchTab("Aimbot") end)
HvHTabButton.MouseButton1Click:Connect(function() SwitchTab("HvH") end)
TeleportTabButton.MouseButton1Click:Connect(function() SwitchTab("Teleport") end)
SettingsTabButton.MouseButton1Click:Connect(function() SwitchTab("Settings") end)

-- Mostrar ESP por padrão
SwitchTab("ESP")

-- ============================================
-- ESP COM BILLBOARDGUI
-- ============================================

-- Criar círculo FOV VERMELHO
FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 2
FOVCircle.NumSides = 50
FOVCircle.Radius = Config.Aimbot.FOV
FOVCircle.Filled = false
FOVCircle.Color = Config.Aimbot.FOVColor
FOVCircle.Transparency = 0.7
FOVCircle.Visible = false

-- SISTEMA DE ESP COM BILLBOARDGUI (CORRIGIDO)
function CreateESP(player)
    if player == LocalPlayer then return end
    
    -- TEAM CHECK CORRIGIDO
    if Config.ESP.TeamCheck then
        if player.Team and LocalPlayer.Team and player.Team == LocalPlayer.Team then
            return
        end
    end
    
    local character = player.Character
    if not character then return end
    
    local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
    if not humanoidRootPart then return end
    
    -- Criar BillboardGui
    local billboardGui = Instance.new("BillboardGui")
    billboardGui.Name = "ESP_" .. player.Name
    billboardGui.Adornee = humanoidRootPart
    billboardGui.Size = UDim2.new(4, 0, 5, 0)
    billboardGui.StudsOffset = Vector3.new(0, 1, 0)
    billboardGui.AlwaysOnTop = true
    billboardGui.Parent = humanoidRootPart
    
    -- Box ESP (COR CONFIGURÁVEL) - CORRIGIDO
    if Config.ESP.ShowBox then
        local box = Instance.new("Frame")
        box.Name = "Box"
        box.Size = UDim2.new(1, 0, 1, 0)
        box.BackgroundTransparency = 1
        box.BorderSizePixel = 3
        box.BorderColor3 = Config.ESP.Color
        box.Parent = billboardGui
        
        -- Adicionar UIStroke para garantir visibilidade
        local stroke = Instance.new("UIStroke")
        stroke.Color = Config.ESP.Color
        stroke.Thickness = 2
        stroke.Parent = box
    end
    
    -- Name ESP (COR CONFIGURÁVEL)
    if Config.ESP.ShowName then
        local nameLabel = Instance.new("TextLabel")
        nameLabel.Name = "NameLabel"
        nameLabel.Size = UDim2.new(1, 0, 0, 20)
        nameLabel.Position = UDim2.new(0, 0, -0.15, 0)
        nameLabel.BackgroundTransparency = 1
        nameLabel.Text = player.Name
        nameLabel.TextColor3 = Config.ESP.Color
        nameLabel.TextSize = 14
        nameLabel.Font = Enum.Font.GothamBold
        nameLabel.TextStrokeTransparency = 0.5
        nameLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        nameLabel.Parent = billboardGui
    end
    
    -- Distance ESP (COR CONFIGURÁVEL) - CORRIGIDO
    if Config.ESP.ShowDistance then
        local distanceLabel = Instance.new("TextLabel")
        distanceLabel.Name = "DistanceLabel"
        distanceLabel.Size = UDim2.new(1, 0, 0, 20)
        distanceLabel.Position = UDim2.new(0, 0, 1.15, 0)
        distanceLabel.BackgroundTransparency = 1
        distanceLabel.Text = "0 studs"
        distanceLabel.TextColor3 = Config.ESP.Color
        distanceLabel.TextSize = 12
        distanceLabel.Font = Enum.Font.Gotham
        distanceLabel.TextStrokeTransparency = 0.5
        distanceLabel.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
        distanceLabel.Parent = billboardGui
        
        -- Atualizar distância em tempo real
        task.spawn(function()
            while distanceLabel and distanceLabel.Parent and Config.ESP.Enabled do
                pcall(function()
                    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") and humanoidRootPart and humanoidRootPart.Parent then
                        local distance = (LocalPlayer.Character.HumanoidRootPart.Position - humanoidRootPart.Position).Magnitude
                        distanceLabel.Text = string.format("%.0f studs", distance)
                    end
                end)
                task.wait(0.1)
            end
        end)
    end
    
    -- Highlight (COR CONFIGURÁVEL)
    if Config.ESP.ShowHighlight then
        local highlight = Instance.new("Highlight")
        highlight.Name = "ESP_Highlight"
        highlight.FillColor = Config.ESP.Color
        highlight.OutlineColor = Color3.new(
            Config.ESP.Color.R * 1.3,
            Config.ESP.Color.G * 1.3,
            Config.ESP.Color.B * 1.3
        )
        highlight.FillTransparency = 0.5
        highlight.OutlineTransparency = 0
        highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        highlight.Adornee = character
        highlight.Parent = character
    end
    
    -- Armazenar conexão
    ESPObjects[player] = billboardGui
end

function EnableESP()
    -- Limpar ESP antigo primeiro
    DisableESP()
    
    -- Criar ESP para jogadores existentes
    for _, player in pairs(Players:GetPlayers()) do
        if player.Character then
            CreateESP(player)
        end
    end
    
    -- Monitorar novos jogadores entrando
    local playerAddedConnection = Players.PlayerAdded:Connect(function(player)
        player.CharacterAdded:Connect(function()
            task.wait(0.5)
            if Config.ESP.Enabled then
                CreateESP(player)
            end
        end)
    end)
    
    -- Monitorar quando personagens spawnarem
    local characterAddedConnections = {}
    for _, player in pairs(Players:GetPlayers()) do
        characterAddedConnections[player] = player.CharacterAdded:Connect(function()
            task.wait(0.5)
            if Config.ESP.Enabled then
                CreateESP(player)
            end
        end)
    end
    
    -- Armazenar conexões para desconectar depois
    ESPObjects.Connections = {
        PlayerAdded = playerAddedConnection,
        CharacterAdded = characterAddedConnections
    }
end

function DisableESP()
    -- Desconectar eventos
    if ESPObjects.Connections then
        if ESPObjects.Connections.PlayerAdded then
            ESPObjects.Connections.PlayerAdded:Disconnect()
        end
        if ESPObjects.Connections.CharacterAdded then
            for player, connection in pairs(ESPObjects.Connections.CharacterAdded) do
                connection:Disconnect()
            end
        end
    end
    
    -- Remover todos os BillboardGuis
    for player, billboard in pairs(ESPObjects) do
        if player ~= "Connections" and billboard and billboard.Parent then
            billboard:Destroy()
        end
    end
    
    -- Limpar tabela
    ESPObjects = {}
    
    -- Remover qualquer BillboardGui e Highlight restante
    for _, player in pairs(Players:GetPlayers()) do
        if player.Character then
            -- Remover BillboardGuis
            if player.Character:FindFirstChild("HumanoidRootPart") then
                local hrp = player.Character.HumanoidRootPart
                for _, child in pairs(hrp:GetChildren()) do
                    if child:IsA("BillboardGui") and child.Name:find("ESP_") then
                        child:Destroy()
                    end
                end
            end
            
            -- Remover highlights
            for _, child in pairs(player.Character:GetChildren()) do
                if child:IsA("Highlight") and child.Name == "ESP_Highlight" then
                    child:Destroy()
                end
            end
        end
    end
end

-- Atualizar FOV Circle
RunService.RenderStepped:Connect(function()
    if Config.Aimbot.Enabled then
        FOVCircle.Visible = true
        local mouseLocation = UserInputService:GetMouseLocation()
        FOVCircle.Position = mouseLocation
        FOVCircle.Radius = Config.Aimbot.FOV
    else
        FOVCircle.Visible = false
    end
end)

-- Função para obter o jogador mais próximo (TEAM CHECK CORRIGIDO)
local function GetClosestPlayer()
    local closestPlayer = nil
    local shortestDistance = math.huge
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild("Head") then
            -- TEAM CHECK CORRIGIDO
            if Config.Aimbot.TeamCheck then
                if player.Team and LocalPlayer.Team and player.Team == LocalPlayer.Team then
                    continue
                end
            end
            
            local head = player.Character.Head
            local screenPoint, onScreen = Camera:WorldToViewportPoint(head.Position)
            
            if onScreen then
                local mousePos = UserInputService:GetMouseLocation()
                local distance = (Vector2.new(screenPoint.X, screenPoint.Y) - mousePos).Magnitude
                
                if distance < Config.Aimbot.FOV and distance < shortestDistance then
                    if Config.Aimbot.WallCheck then
                        local ray = Ray.new(Camera.CFrame.Position, (head.Position - Camera.CFrame.Position).Unit * 500)
                        local part = workspace:FindPartOnRayWithIgnoreList(ray, {LocalPlayer.Character})
                        if part and part:IsDescendantOf(player.Character) then
                            closestPlayer = player
                            shortestDistance = distance
                        end
                    else
                        closestPlayer = player
                        shortestDistance = distance
                    end
                end
            end
        end
    end
    
    return closestPlayer
end

-- ============================================
-- AIMBOT QUE MOVE O MOUSE (NÃO A CÂMERA)
-- ============================================

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if Config.Aimbot.Enabled then
        if input.UserInputType == Config.Aimbot.AimbotKey or input.KeyCode == Config.Aimbot.AimbotKey then
            AimbotActive = true
        end
    end
end)

UserInputService.InputEnded:Connect(function(input, gameProcessed)
    if input.UserInputType == Config.Aimbot.AimbotKey or input.KeyCode == Config.Aimbot.AimbotKey then
        AimbotActive = false
    end
end)

-- AIMBOT COM MOVIMENTO DE MOUSE
RunService.RenderStepped:Connect(function()
    if AimbotActive and Config.Aimbot.Enabled then
        local target = GetClosestPlayer()
        if target and target.Character and target.Character:FindFirstChild("Head") then
            local targetPos = target.Character.Head.Position
            local screenPoint = Camera:WorldToViewportPoint(targetPos)
            local mousePos = UserInputService:GetMouseLocation()
            
            -- Calcular a diferença entre o mouse atual e o alvo
            local deltaX = (screenPoint.X - mousePos.X) * Config.Aimbot.Smoothness
            local deltaY = (screenPoint.Y - mousePos.Y) * Config.Aimbot.Smoothness
            
            -- Mover o mouse suavemente em direção ao alvo
            mousemoverel(deltaX, deltaY)
        end
    end
end)

-- Hitbox Expander
RunService.Heartbeat:Connect(function()
    if Config.HvH.HitboxExpander then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character then
                local head = player.Character:FindFirstChild("Head")
                if head then
                    head.Size = Vector3.new(Config.HvH.ExpandSize, Config.HvH.ExpandSize, Config.HvH.ExpandSize)
                    head.Transparency = 0.5
                    head.CanCollide = false
                    head.Massless = true
                end
            end
        end
    else
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character then
                local head = player.Character:FindFirstChild("Head")
                if head and head.Size ~= Vector3.new(1, 1, 1) then
                    head.Size = Vector3.new(1, 1, 1)
                    head.Transparency = 0
                    head.CanCollide = false
                end
            end
        end
    end
end)

-- Speed
RunService.Heartbeat:Connect(function()
    if Config.HvH.SpeedEnabled and LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid") then
        LocalPlayer.Character.Humanoid.WalkSpeed = Config.HvH.Speed
    end
end)

-- Fly
local function StartFly()
    if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        local hrp = LocalPlayer.Character.HumanoidRootPart
        local bg = Instance.new("BodyGyro", hrp)
        bg.MaxTorque = Vector3.new(9e9, 9e9, 9e9)
        bg.P = 9e4
        
        local bv = Instance.new("BodyVelocity", hrp)
        bv.MaxForce = Vector3.new(9e9, 9e9, 9e9)
        bv.Velocity = Vector3.new(0, 0, 0)
        
        FlyConnection = RunService.Heartbeat:Connect(function()
            if not Config.HvH.Fly then
                bg:Destroy()
                bv:Destroy()
                if FlyConnection then
                    FlyConnection:Disconnect()
                end
                return
            end
            
            bg.CFrame = Camera.CFrame
            
            local velocity = Vector3.new(0, 0, 0)
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then
                velocity = velocity + Camera.CFrame.LookVector * Config.HvH.FlySpeed
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then
                velocity = velocity - Camera.CFrame.LookVector * Config.HvH.FlySpeed
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then
                velocity = velocity - Camera.CFrame.RightVector * Config.HvH.FlySpeed
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then
                velocity = velocity + Camera.CFrame.RightVector * Config.HvH.FlySpeed
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then
                velocity = velocity + Vector3.new(0, Config.HvH.FlySpeed, 0)
            end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
                velocity = velocity - Vector3.new(0, Config.HvH.FlySpeed, 0)
            end
            
            bv.Velocity = velocity
        end)
    end
end

local lastFlyState = false
RunService.Heartbeat:Connect(function()
    if Config.HvH.Fly and not lastFlyState then
        StartFly()
    end
    lastFlyState = Config.HvH.Fly
end)

-- NoClip
RunService.Stepped:Connect(function()
    if Config.HvH.NoClip and LocalPlayer.Character then
        for _, part in pairs(LocalPlayer.Character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.CanCollide = false
            end
        end
    end
end)

-- Toggle menu com tecla configurável
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if input.KeyCode == Config.UI.MenuKey and not gameProcessed then
        MenuVisible = not MenuVisible
        MainFrame.Visible = MenuVisible
        Shadow.Visible = MenuVisible
        
        if MenuVisible then
            UserInputService.MouseIconEnabled = true
        end
    end
end)

RunService.RenderStepped:Connect(function()
    if MenuVisible then
        UserInputService.MouseIconEnabled = true
    end
end)

print("=== ZoLord HvH V3.0 ULTIMATE ===")
print("Pressione " .. tostring(Config.UI.MenuKey):gsub("Enum.KeyCode.", "") .. " para abrir/fechar o menu")
print("✓ Menu totalmente PRETO")
print("✓ Lista de teleporte com ESPAÇAMENTO")
print("✓ Aimbot MOVE O MOUSE (não a câmera)")
print("✓ NOVA ABA: Teleporte dedicada")
print("✓ NOVA ABA: Configurações com Color Picker RGB")
print("✓ Cores 100% personalizáveis!")
print("✓ Keybinds personalizáveis!")
