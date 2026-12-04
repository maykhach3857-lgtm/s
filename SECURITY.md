-- ========================================================
-- RAYUARA OPTIMIZER (FULL WHITE LOGO + TRUE RAINBOW BORDER)
-- ========================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local CoreGui = pcall(function() return gethui() end) and gethui() or game:GetService("CoreGui")

if CoreGui:FindFirstChild("RayuaraCleanUI") then CoreGui.RayuaraCleanUI:Destroy() end

-- Hàm tạo viền 7 màu chuyển động
local function AddRainbowBorder(stroke)
    stroke.Color = Color3.new(1, 1, 1) -- Ép màu gốc thành trắng để không bị tối màu
    local gradient = Instance.new("UIGradient")
    gradient.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0.00, Color3.fromRGB(255, 0, 0)),   -- Đỏ
        ColorSequenceKeypoint.new(0.16, Color3.fromRGB(255, 127, 0)), -- Cam
        ColorSequenceKeypoint.new(0.33, Color3.fromRGB(255, 255, 0)), -- Vàng
        ColorSequenceKeypoint.new(0.50, Color3.fromRGB(0, 255, 0)),   -- Lục
        ColorSequenceKeypoint.new(0.66, Color3.fromRGB(0, 0, 255)),   -- Lam
        ColorSequenceKeypoint.new(0.83, Color3.fromRGB(75, 0, 130)),  -- Chàm
        ColorSequenceKeypoint.new(1.00, Color3.fromRGB(148, 0, 211))  -- Tím
    })
    gradient.Parent = stroke
    
    -- Vòng lặp xoay màu liên tục
    task.spawn(function()
        while gradient.Parent do
            gradient.Rotation = (tick() * 150) % 360
            task.wait(0.03)
        end
    end)
end

-- ================== LƯU TRẠNG THÁI GỐC ==================
local Original = {
    Textures = {},
    Particles = {},
    Fidelity = {},
    Lighting = {
        GlobalShadows = Lighting.GlobalShadows,
        FogEnd = Lighting.FogEnd,
    },
    Sky = Lighting:FindFirstChildOfClass("Sky"),
    IsScanned = false,
    IsOptimized = false,
    OldFPS = 60
}

local CosmeticObjects = {}

local function ScanMap()
    if Original.IsScanned then return end
    local mapFolder = Workspace:FindFirstChild("Map") or Workspace
    
    for _, obj in ipairs(mapFolder:GetDescendants()) do
        if obj:IsA("BasePart") and not obj:FindFirstChildOfClass("Humanoid") then
            table.insert(CosmeticObjects, obj)
            
            if obj:IsA("MeshPart") and obj.TextureID ~= "" then
                Original.Textures[obj] = obj.TextureID
            end
            if obj:IsA("MeshPart") then
                Original.Fidelity[obj] = obj.RenderFidelity
            end
        end
        
        if obj:IsA("Decal") or obj:IsA("Texture") then
            Original.Textures[obj] = obj.Texture
        end
        
        if obj:IsA("ParticleEmitter") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles") then
            Original.Particles[obj] = obj.Enabled
        end
    end
    Original.IsScanned = true
end

-- ================== CHỨC NĂNG TỐI ƯU ==================
local function ToggleOptimize(state)
    if state == Original.IsOptimized then return end
    Original.IsOptimized = state
    
    if not Original.IsScanned then ScanMap() end
    
    if state then
        for _, obj in ipairs(CosmeticObjects) do
            pcall(function()
                if not obj or not obj.Parent then return end
                if obj:IsA("MeshPart") then
                    obj.TextureID = "" 
                    obj.RenderFidelity = Enum.RenderFidelity.Performance 
                elseif obj:IsA("Part") then
                    obj.Material = Enum.Material.SmoothPlastic
                end
                for _, child in ipairs(obj:GetChildren()) do
                    if child:IsA("Decal") or child:IsA("Texture") then child.Texture = "" end
                end
            end)
        end
        
        for obj, _ in pairs(Original.Particles) do
            pcall(function() if obj and obj.Parent then obj.Enabled = false end end)
        end
        
        pcall(function()
            Lighting.GlobalShadows = false
            Lighting.FogEnd = 2000
            if Original.Sky then Original.Sky.Parent = nil end
            for _, child in ipairs(Lighting:GetChildren()) do
                if child:IsA("PostEffect") then child.Enabled = false end
            end
        end)
        
        if setfpscap then setfpscap(120) end
    else
        for _, obj in ipairs(CosmeticObjects) do
            pcall(function()
                if not obj or not obj.Parent then return end
                if Original.Textures[obj] then
                    if obj:IsA("MeshPart") then obj.TextureID = Original.Textures[obj] end
                    if obj:IsA("Decal") or obj:IsA("Texture") then obj.Texture = Original.Textures[obj] end
                end
                if Original.Fidelity[obj] then obj.RenderFidelity = Original.Fidelity[obj] end
            end)
        end
        
        for obj, oldState in pairs(Original.Particles) do
            pcall(function() if obj and obj.Parent then obj.Enabled = oldState end end)
        end
        
        pcall(function()
            Lighting.GlobalShadows = Original.Lighting.GlobalShadows
            Lighting.FogEnd = Original.Lighting.FogEnd
            if Original.Sky then Original.Sky.Parent = Lighting end
            for _, child in ipairs(Lighting:GetChildren()) do
                if child:IsA("PostEffect") then child.Enabled = true end
            end
        end)
        
        if setfpscap then setfpscap(Original.OldFPS) end
    end
end

-- ================== GIAO DIỆN ==================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "RayuaraCleanUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = CoreGui

-- NÚT TOGGLE (FULL TRẮNG, VIỀN 7 MÀU)
local ToggleBtn = Instance.new("TextButton")
ToggleBtn.Size = UDim2.new(0, 60, 0, 60)
ToggleBtn.Position = UDim2.new(0, 20, 0.5, -30)
ToggleBtn.BackgroundColor3 = Color3.fromRGB(255, 255, 255) -- Full màu trắng
ToggleBtn.Text = "" -- Không có chữ, không có chấm
ToggleBtn.Parent = ScreenGui
Instance.new("UICorner", ToggleBtn).CornerRadius = UDim.new(1, 0)

-- Thêm viền 7 màu cho Logo
local TStroke = Instance.new("UIStroke", ToggleBtn)
TStroke.Thickness = 3.5
AddRainbowBorder(TStroke)

-- MENU CHÍNH (NỀN TỐI, VIỀN 7 MÀU)
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 280, 0, 180)
MainFrame.Position = UDim2.new(0.5, -140, 0.5, -90)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
MainFrame.BackgroundTransparency = 0.05
MainFrame.Visible = false
MainFrame.Parent = ScreenGui
Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 16)

-- Thêm viền 7 màu cho Menu
local MStroke = Instance.new("UIStroke", MainFrame)
MStroke.Thickness = 3
AddRainbowBorder(MStroke)

-- Tiêu đề
local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 40)
Title.BackgroundTransparency = 1
Title.Text = "RAYUARA OPTIMIZER"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16
Title.Parent = MainFrame

-- Nút Đóng
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 5)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = Color3.fromRGB(150, 150, 150)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 16
CloseBtn.Parent = MainFrame

-- Công tắc gạt (Toggle Switch)
local SwitchFrame = Instance.new("Frame")
SwitchFrame.Size = UDim2.new(0, 60, 0, 30)
SwitchFrame.Position = UDim2.new(0, 25, 0, 60)
SwitchFrame.BackgroundColor3 = Color3.fromRGB(40, 40, 45)
SwitchFrame.Parent = MainFrame
Instance.new("UICorner", SwitchFrame).CornerRadius = UDim.new(1, 0)
local SwitchStroke = Instance.new("UIStroke", SwitchFrame)
SwitchStroke.Color = Color3.fromRGB(60, 60, 70)

local SwitchDot = Instance.new("Frame")
SwitchDot.Size = UDim2.new(0, 24, 0, 24)
SwitchDot.Position = UDim2.new(0, 3, 0, 3)
SwitchDot.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
SwitchDot.Parent = SwitchFrame
Instance.new("UICorner", SwitchDot).CornerRadius = UDim.new(1, 0)

local SwitchBtn = Instance.new("TextButton")
SwitchBtn.Size = UDim2.new(1, 0, 1, 0)
SwitchBtn.BackgroundTransparency = 1
SwitchBtn.Text = ""
SwitchBtn.Parent = SwitchFrame

local SwitchLabel = Instance.new("TextLabel")
SwitchLabel.Size = UDim2.new(0, 150, 0, 30)
SwitchLabel.Position = UDim2.new(0, 100, 0, 60)
SwitchLabel.BackgroundTransparency = 1
SwitchLabel.Text = "Bật giảm lag"
SwitchLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
SwitchLabel.Font = Enum.Font.GothamMedium
SwitchLabel.TextSize = 14
SwitchLabel.TextXAlignment = Enum.TextXAlignment.Left
SwitchLabel.Parent = MainFrame

-- Nút Khôi phục
local RestoreBtn = Instance.new("TextButton")
RestoreBtn.Size = UDim2.new(1, -50, 0, 35)
RestoreBtn.Position = UDim2.new(0, 25, 0, 120)
RestoreBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
RestoreBtn.Text = "Khôi phục đồ họa"
RestoreBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
RestoreBtn.Font = Enum.Font.GothamMedium
RestoreBtn.TextSize = 14
RestoreBtn.Parent = MainFrame
Instance.new("UICorner", RestoreBtn).CornerRadius = UDim.new(0, 8)
local RBStroke = Instance.new("UIStroke", RestoreBtn)
RBStroke.Color = Color3.fromRGB(60, 60, 70)

-- ================== SỰ KIỆN ==================
ToggleBtn.MouseButton1Click:Connect(function() MainFrame.Visible = not MainFrame.Visible end)
CloseBtn.MouseButton1Click:Connect(function() MainFrame.Visible = false end)

SwitchBtn.MouseButton1Click:Connect(function()
    local newState = not Original.IsOptimized
    ToggleOptimize(newState)
    
    if newState then
        TweenService:Create(SwitchFrame, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(230, 57, 70)}):Play()
        TweenService:Create(SwitchDot, TweenInfo.new(0.2), {Position = UDim2.new(1, -27, 0, 3), BackgroundColor3 = Color3.fromRGB(255, 255, 255)}):Play()
        SwitchLabel.Text = "Đã tối ưu (Bật)"
        SwitchLabel.TextColor3 = Color3.fromRGB(74, 222, 128)
    else
        TweenService:Create(SwitchFrame, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(40, 40, 45)}):Play()
        TweenService:Create(SwitchDot, TweenInfo.new(0.2), {Position = UDim2.new(0, 3, 0, 3), BackgroundColor3 = Color3.fromRGB(200, 200, 200)}):Play()
        SwitchLabel.Text = "Bật giảm lag"
        SwitchLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    end
end)

RestoreBtn.MouseButton1Click:Connect(function()
    if Original.IsOptimized then
        ToggleOptimize(false)
        TweenService:Create(SwitchFrame, TweenInfo.new(0.2), {BackgroundColor3 = Color3.fromRGB(40, 40, 45)}):Play()
        TweenService:Create(SwitchDot, TweenInfo.new(0.2), {Position = UDim2.new(0, 3, 0, 3), BackgroundColor3 = Color3.fromRGB(200, 200, 200)}):Play()
        SwitchLabel.Text = "Bật giảm lag"
        SwitchLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
        
        RestoreBtn.Text = "Đã khôi phục!"
        RestoreBtn.TextColor3 = Color3.fromRGB(74, 222, 128)
        task.wait(1.5)
        RestoreBtn.Text = "Khôi phục đồ họa"
        RestoreBtn.TextColor3 = Color3.fromRGB(200, 200, 200)
    end
end)

task.spawn(function() ScanMap() end)
