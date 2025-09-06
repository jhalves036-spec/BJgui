-- LocalScript (StarterPlayerScripts)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local player = Players.LocalPlayer

local humanoid
local block = nil
local subindo = false

-- Configurações padrões
local normalSpeed = 16
local boostSpeed = 50
local highJumpPower = 100
local normalJumpPower = 50
local noclip = false
local speedBoost = false
local jumpBoost = false
local playerInvisivel = false

-- Atualiza humanoid após respawn
local function atualizarHumanoid()
    local char = player.Character or player.CharacterAdded:Wait()
    humanoid = char:WaitForChild("Humanoid")
    humanoid.WalkSpeed = speedBoost and boostSpeed or normalSpeed
    humanoid.JumpPower = jumpBoost and highJumpPower or normalJumpPower
end
player.CharacterAdded:Connect(atualizarHumanoid)
atualizarHumanoid()

-- GUI
local screenGui = player:WaitForChild("PlayerGui"):FindFirstChild("MeuMenu")
if not screenGui then
    screenGui = Instance.new("ScreenGui")
    screenGui.Name = "MeuMenu"
    screenGui.ResetOnSpawn = false
    screenGui.Parent = player:WaitForChild("PlayerGui")
end

-- Frame principal
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 350, 0, 450)
frame.Position = UDim2.new(0, 20, 0, 50)
frame.BackgroundColor3 = Color3.fromRGB(128, 0, 128)
frame.BorderSizePixel = 2
frame.Active = true
frame.Draggable = true
frame.Parent = screenGui

-- Barra de título
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1,0,0,30)
titleBar.BackgroundColor3 = Color3.fromRGB(90,0,90)
titleBar.Parent = frame

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1,-30,1,0)
titleLabel.Position = UDim2.new(0,5,0,0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "BJgui" -- Título fixo
titleLabel.TextColor3 = Color3.fromRGB(255,255,255)
titleLabel.TextSize = 18
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Parent = titleBar

-- Botão minimizar
local minimizeBtn = Instance.new("TextButton")
minimizeBtn.Size = UDim2.new(0,30,1,0)
minimizeBtn.Position = UDim2.new(1,-30,0,0)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(120,0,120)
minimizeBtn.Text = "-"
minimizeBtn.TextColor3 = Color3.fromRGB(255,255,255)
minimizeBtn.TextSize = 20
minimizeBtn.Font = Enum.Font.SourceSansBold
minimizeBtn.Parent = titleBar

-- ScrollingFrame para o conteúdo
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(1, -20, 1, -30) -- deixa espaço para a barra lateral
scrollFrame.Position = UDim2.new(0,0,0,30)
scrollFrame.BackgroundTransparency = 1
scrollFrame.CanvasSize = UDim2.new(0,0,0,0)
scrollFrame.ScrollBarThickness = 0 -- barra invisível original
scrollFrame.Parent = frame

local uiListLayout = Instance.new("UIListLayout")
uiListLayout.SortOrder = Enum.SortOrder.LayoutOrder
uiListLayout.Padding = UDim.new(0,10)
uiListLayout.Parent = scrollFrame

-- Barra lateral de navegação
local scrollBar = Instance.new("Frame")
scrollBar.Size = UDim2.new(0, 20, 1, -30)
scrollBar.Position = UDim2.new(1,-20,0,30)
scrollBar.BackgroundColor3 = Color3.fromRGB(80,0,80)
scrollBar.Parent = frame

local upBtn = Instance.new("TextButton")
upBtn.Size = UDim2.new(1,0,0,20)
upBtn.Position = UDim2.new(0,0,0,0)
upBtn.BackgroundColor3 = Color3.fromRGB(120,0,120)
upBtn.Text = "▲"
upBtn.TextColor3 = Color3.fromRGB(255,255,255)
upBtn.Parent = scrollBar

local downBtn = Instance.new("TextButton")
downBtn.Size = UDim2.new(1,0,0,20)
downBtn.Position = UDim2.new(0,0,1,-20)
downBtn.BackgroundColor3 = Color3.fromRGB(120,0,120)
downBtn.Text = "▼"
downBtn.TextColor3 = Color3.fromRGB(255,255,255)
downBtn.Parent = scrollBar

-- Funções de criar botões e caixas
local function criarBotao(nome)
    local botao = Instance.new("TextButton")
    botao.Size = UDim2.new(0, 300, 0, 40)
    botao.BackgroundColor3 = Color3.fromRGB(160,0,160)
    botao.TextColor3 = Color3.fromRGB(255,255,255)
    botao.TextSize = 18
    botao.Font = Enum.Font.SourceSansBold
    botao.Text = nome
    botao.Parent = scrollFrame
    return botao
end

local function criarCaixaTexto(valorPadrao)
    local caixa = Instance.new("TextBox")
    caixa.Size = UDim2.new(0,100,0,40)
    caixa.BackgroundColor3 = Color3.fromRGB(180,0,180)
    caixa.TextColor3 = Color3.fromRGB(255,255,255)
    caixa.TextSize = 18
    caixa.Font = Enum.Font.SourceSans
    caixa.Text = tostring(valorPadrao)
    caixa.Parent = scrollFrame
    return caixa
end

-- Botões
local noclipBtn = criarBotao("Noclip [OFF]")
local speedBtn = criarBotao("Speed [OFF]")
local speedBox = criarCaixaTexto(boostSpeed)
local jumpBtn = criarBotao("Pulo Alto [OFF]")
local blocoBtn = criarBotao("Criar/Resetar Bloco")
local excluirBtn = criarBotao("Excluir Bloco")
local invisivelPlayerBtn = criarBotao("Player Invisível [OFF]")

-- Atualiza CanvasSize dinamicamente
scrollFrame.CanvasSize = UDim2.new(0,0,0,uiListLayout.AbsoluteContentSize.Y)
uiListLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    scrollFrame.CanvasSize = UDim2.new(0,0,0,uiListLayout.AbsoluteContentSize.Y)
end)

-- Função criar bloco
local function criarBloco()
    local char = player.Character or player.CharacterAdded:Wait()
    local root = char:WaitForChild("HumanoidRootPart")
    local novoBloco = Instance.new("Part")
    novoBloco.Size = Vector3.new(6,1,6)
    novoBloco.Anchored = true
    novoBloco.Position = root.Position - Vector3.new(0,3,0)
    novoBloco.BrickColor = BrickColor.new("Bright green")
    novoBloco.Parent = workspace
    return novoBloco
end

-- Botões lógicos
noclipBtn.MouseButton1Click:Connect(function()
    noclip = not noclip
    noclipBtn.Text = "Noclip ["..(noclip and "ON" or "OFF").."]"
end)

speedBtn.MouseButton1Click:Connect(function()
    speedBoost = not speedBoost
    boostSpeed = tonumber(speedBox.Text) or boostSpeed
    if humanoid then humanoid.WalkSpeed = speedBoost and boostSpeed or normalSpeed end
    speedBtn.Text = "Speed ["..(speedBoost and "ON" or "OFF").."]"
end)

jumpBtn.MouseButton1Click:Connect(function()
    jumpBoost = not jumpBoost
    if humanoid then humanoid.JumpPower = jumpBoost and highJumpPower or normalJumpPower end
    jumpBtn.Text = "Pulo Alto ["..(jumpBoost and "ON" or "OFF").."]"
end)

blocoBtn.MouseButton1Click:Connect(function()
    if block then block:Destroy() end
    block = criarBloco()
    subindo = true
end)

excluirBtn.MouseButton1Click:Connect(function()
    if block then block:Destroy(); block=nil; subindo=false end
end)

invisivelPlayerBtn.MouseButton1Click:Connect(function()
    local char = player.Character
    if not char then return end
    playerInvisivel = not playerInvisivel
    invisivelPlayerBtn.Text = "Player Invisível ["..(playerInvisivel and "ON" or "OFF").."]"
    for _, part in pairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Transparency = playerInvisivel and 1 or 0
            if part.Name == "HumanoidRootPart" then part.Transparency=1 end
        elseif part:IsA("Accessory") then
            if part:FindFirstChild("Handle") then
                part.Handle.Transparency = playerInvisivel and 1 or 0
            end
        end
    end
end)

-- Scroll manual pelos botões
upBtn.MouseButton1Click:Connect(function()
    scrollFrame.CanvasPosition = scrollFrame.CanvasPosition - Vector2.new(0,40)
end)
downBtn.MouseButton1Click:Connect(function()
    scrollFrame.CanvasPosition = scrollFrame.CanvasPosition + Vector2.new(0,40)
end)

-- Loops
RunService.Stepped:Connect(function()
    if noclip and player.Character then
        for _, part in pairs(player.Character:GetDescendants()) do
            if part:IsA("BasePart") and part.CanCollide then part.CanCollide=false end
        end
    end
end)

RunService.Heartbeat:Connect(function()
    if block and subindo then
        block.CFrame = block.CFrame + Vector3.new(0,0.1,0)
    end
end)

-- Minimizar/Maximizar
local minimizado = false
minimizeBtn.MouseButton1Click:Connect(function()
    minimizado = not minimizado
    scrollFrame.Visible = not minimizado
    scrollBar.Visible = not minimizado
    if minimizado then
        minimizeBtn.Text = "+"
        frame.Size = UDim2.new(0,350,0,30)
    else
        minimizeBtn.Text = "-"
        frame.Size = UDim2.new(0,350,0,450)
    end
end)
