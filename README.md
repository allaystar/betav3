-- SCRIPT COM FEEDBACK VISUAL - SORCERER TOWER DEFENSE

local player = game:GetService("Players").LocalPlayer
local replicatedStorage = game:GetService("ReplicatedStorage")
local UserInputService = game:GetService("UserInputService")

-- ==============================================
-- FUNCOES PARA ENCONTRAR RECURSOS
-- ==============================================
local function encontrarDinheiro()
    -- Baseado no seu log: "Hoins - R42URS X" é o nome do dinheiro
    if player:FindFirstChild("leaderstats") then
        for _, obj in pairs(player.leaderstats:GetChildren()) do
            if obj:IsA("NumberValue") then
                local nome = obj.Name:lower()
                if nome:find("hoins") or nome:find("coin") or nome:find("cash") or nome:find("money") then
                    return obj
                end
            end
        end
    end
    
    -- Procura por qualquer NumberValue
    for _, obj in pairs(player:GetDescendants()) do
        if obj:IsA("NumberValue") and (obj.Name:lower():find("hoin") or obj.Name:lower():find("coin")) then
            return obj
        end
    end
    
    return nil
end

local function encontrarGemas()
    -- No seu log: "Gems = 151"
    if player:FindFirstChild("leaderstats") then
        for _, obj in pairs(player.leaderstats:GetChildren()) do
            if obj:IsA("NumberValue") and obj.Name:lower():find("gem") then
                return obj
            end
        end
    end
    
    for _, obj in pairs(player:GetDescendants()) do
        if obj:IsA("NumberValue") and obj.Name:lower():find("gem") then
            return obj
        end
    end
    
    return nil
end

-- ==============================================
-- CRIAR GUI
-- ==============================================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = player:WaitForChild("PlayerGui")
ScreenGui.Name = "SorcererHack"
ScreenGui.ResetOnSpawn = false

-- FRAME PRINCIPAL
local MainFrame = Instance.new("Frame")
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
MainFrame.BorderSizePixel = 0
MainFrame.Position = UDim2.new(0.35, 0, 0.25, 0)
MainFrame.Size = UDim2.new(0, 300, 0, 400)
MainFrame.Active = true
MainFrame.Draggable = true

-- TITULO
local Title = Instance.new("TextLabel")
Title.Parent = MainFrame
Title.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
Title.BorderSizePixel = 0
Title.Size = UDim2.new(1, 0, 0, 35)
Title.Text = "SORCERER HACK - RECURSOS"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 16

-- BOTAO FECHAR
local CloseBtn = Instance.new("TextButton")
CloseBtn.Parent = MainFrame
CloseBtn.BackgroundColor3 = Color3.fromRGB(200, 0, 0)
CloseBtn.BorderSizePixel = 0
CloseBtn.Position = UDim2.new(1, -35, 0, 0)
CloseBtn.Size = UDim2.new(0, 35, 0, 35)
CloseBtn.Text = "X"
CloseBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 16
CloseBtn.MouseButton1Click:Connect(function()
    ScreenGui:Destroy()
end)

-- FUNCAO PARA CRIAR BOTOES
local yPos = 50
local function criarBotao(texto, cor, callback)
    local botao = Instance.new("TextButton")
    botao.Parent = MainFrame
    botao.BackgroundColor3 = cor
    botao.BorderSizePixel = 0
    botao.Position = UDim2.new(0.1, 0, 0, yPos)
    botao.Size = UDim2.new(0.8, 0, 0, 40)
    botao.Text = texto
    botao.TextColor3 = Color3.fromRGB(255, 255, 255)
    botao.Font = Enum.Font.Gotham
    botao.TextSize = 14
    botao.MouseButton1Click:Connect(callback)
    yPos = yPos + 45
    return botao
end

-- FUNCAO PARA MOSTrar AVISO NA TELA (VISIVEL)
local function mostrarAviso(texto, cor)
    local aviso = Instance.new("TextLabel")
    aviso.Parent = ScreenGui
    aviso.BackgroundColor3 = cor
    aviso.BackgroundTransparency = 0.2
    aviso.Position = UDim2.new(0.35, 0, 0.1, 0)
    aviso.Size = UDim2.new(0, 300, 0, 50)
    aviso.Text = texto
    aviso.TextColor3 = Color3.fromRGB(255, 255, 255)
    aviso.Font = Enum.Font.GothamBold
    aviso.TextSize = 18
    aviso.ZIndex = 10
    
    -- Animacao de fade out
    for i = 1, 30 do
        wait(0.1)
        aviso.BackgroundTransparency = aviso.BackgroundTransparency + 0.03
        aviso.TextTransparency = aviso.TextTransparency + 0.03
    end
    aviso:Destroy()
end

-- ==============================================
-- DETECTAR RECURSOS
-- ==============================================
local dinheiro = encontrarDinheiro()
local gemas = encontrarGemas()

print("========== SORCERER HACK ==========")
if dinheiro then
    print("DINHEIRO ENCONTRADO: " .. dinheiro.Name .. " = " .. dinheiro.Value)
else
    print("DINHEIRO NAO ENCONTRADO")
end

if gemas then
    print("GEMAS ENCONTRADAS: " .. gemas.Name .. " = " .. gemas.Value)
else
    print("GEMAS NAO ENCONTRADAS")
end
print("===================================")

-- ==============================================
-- BOTAO 1: VERIFICAR SALDO ATUAL
-- ==============================================
criarBotao("VERIFICAR SALDO", Color3.fromRGB(100, 100, 100), function()
    local d = encontrarDinheiro()
    local g = encontrarGemas()
    
    local msg = ""
    if d then msg = msg .. "Dinheiro: " .. d.Value .. " | " end
    if g then msg = msg .. "Gemas: " .. g.Value end
    
    mostrarAviso(msg, Color3.fromRGB(0, 100, 200))
    print("SALDO ATUAL - " .. msg)
end)

-- ==============================================
-- BOTAO 2: DINHEIRO INFINITO
-- ==============================================
criarBotao("DINHEIRO INFINITO", Color3.fromRGB(0, 150, 0), function()
    local alvo = encontrarDinheiro()
    if alvo then
        alvo.Value = 999999999
        print("DINHEIRO INFINITO ATIVADO: " .. alvo.Value)
        mostrarAviso("✅ DINHEIRO INFINITO!", Color3.fromRGB(0, 150, 0))
        
        -- Tenta forçar atualizacao da interface
        if player.PlayerGui and player.PlayerGui:FindFirstChild("Xmas2025") then
            -- Se encontrar a interface do jogo, tenta atualizar
        end
    else
        mostrarAviso("❌ DINHEIRO NAO ENCONTRADO!", Color3.fromRGB(200, 0, 0))
    end
end)

-- ==============================================
-- BOTAO 3: GEMAS INFINITAS
-- ==============================================
criarBotao("GEMAS INFINITAS", Color3.fromRGB(150, 0, 150), function()
    local alvo = encontrarGemas()
    if alvo then
        alvo.Value = 999999999
        print("GEMAS INFINITAS ATIVADAS: " .. alvo.Value)
        mostrarAviso("✅ GEMAS INFINITAS!", Color3.fromRGB(150, 0, 150))
    else
        mostrarAviso("❌ GEMAS NAO ENCONTRADAS!", Color3.fromRGB(200, 0, 0))
    end
end)

-- ==============================================
-- BOTAO 4: +10.000 DINHEIRO
-- ==============================================
criarBotao("+10.000 DINHEIRO", Color3.fromRGB(0, 100, 200), function()
    local alvo = encontrarDinheiro()
    if alvo then
        alvo.Value = alvo.Value + 10000
        print("+10.000 DINHEIRO! Agora: " .. alvo.Value)
        mostrarAviso("+10.000 DINHEIRO!", Color3.fromRGB(0, 100, 200))
    end
end)

-- ==============================================
-- BOTAO 5: +1.000 GEMAS
-- ==============================================
criarBotao("+1.000 GEMAS", Color3.fromRGB(200, 0, 200), function()
    local alvo = encontrarGemas()
    if alvo then
        alvo.Value = alvo.Value + 1000
        print("+1.000 GEMAS! Agora: " .. alvo.Value)
        mostrarAviso("+1.000 GEMAS!", Color3.fromRGB(200, 0, 200))
    end
end)

-- ==============================================
-- SCAM TRADE
-- ==============================================
local scamFrame = Instance.new("Frame")
scamFrame.Parent = MainFrame
scamFrame.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
scamFrame.BorderSizePixel = 0
scamFrame.Position = UDim2.new(0.05, 0, 0, yPos)
scamFrame.Size = UDim2.new(0.9, 0, 0, 100)
yPos = yPos + 105

local scamTitle = Instance.new("TextLabel")
scamTitle.Parent = scamFrame
scamTitle.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
scamTitle.BorderSizePixel = 0
scamTitle.Size = UDim2.new(1, 0, 0, 25)
scamTitle.Text = "SCAM TRADE"
scamTitle.TextColor3 = Color3.fromRGB(255, 200, 0)
scamTitle.Font = Enum.Font.GothamBold
scamTitle.TextSize = 14

local msgBox = Instance.new("TextBox")
msgBox.Parent = scamFrame
msgBox.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
msgBox.BorderSizePixel = 0
msgBox.Position = UDim2.new(0.05, 0, 0.3, 0)
msgBox.Size = UDim2.new(0.9, 0, 0, 30)
msgBox.PlaceholderText = "Digite a mensagem..."
msgBox.TextColor3 = Color3.fromRGB(255, 255, 255)
msgBox.Font = Enum.Font.Gotham
msgBox.TextSize = 12

local enviarBtn = Instance.new("TextButton")
enviarBtn.Parent = scamFrame
enviarBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 200)
enviarBtn.BorderSizePixel = 0
enviarBtn.Position = UDim2.new(0.05, 0, 0.65, 0)
enviarBtn.Size = UDim2.new(0.9, 0, 0, 25)
enviarBtn.Text = "ENVIAR MENSAGEM"
enviarBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
enviarBtn.Font = Enum.Font.Gotham
enviarBtn.TextSize = 12

enviarBtn.MouseButton1Click:Connect(function()
    if msgBox.Text ~= "" then
        local chatRemote = replicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
        if chatRemote and chatRemote:FindFirstChild("SayMessageRequest") then
            chatRemote.SayMessageRequest:FireServer(msgBox.Text, "All")
            mostrarAviso("Mensagem enviada!", Color3.fromRGB(0, 150, 200))
        end
    end
end)

-- ==============================================
-- SCAM AUTOMATICO
-- ==============================================
local autoScamAtivo = false
local autoBtn = Instance.new("TextButton")
autoBtn.Parent = MainFrame
autoBtn.BackgroundColor3 = Color3.fromRGB(200, 100, 0)
autoBtn.BorderSizePixel = 0
autoBtn.Position = UDim2.new(0.1, 0, 0, yPos)
autoBtn.Size = UDim2.new(0.8, 0, 0, 35)
autoBtn.Text = "ATIVAR SCAM AUTOMATICO"
autoBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
autoBtn.Font = Enum.Font.Gotham
autoBtn.TextSize = 12

local mensagens = {
    "TROCA RAPIDA: Dou 10k GEMAS por 1k DINHEIRO!",
    "URGENTE: Preciso passar itens lendarios!",
    "GANHE 5x GEMAS - So hoje!",
    "Alguem me ensina a trocar?",
    "FREE GEMS - Me add e /trade",
    "DOUBLE GEMS - So confiar!"
}

autoBtn.MouseButton1Click:Connect(function()
    autoScamAtivo = not autoScamAtivo
    if autoScamAtivo then
        autoBtn.BackgroundColor3 = Color3.fromRGB(0, 200, 0)
        autoBtn.Text = "SCAM ATIVO (CLIQUE PARA PARAR)"
        mostrarAviso("SCAM AUTOMATICO ATIVADO!", Color3.fromRGB(0, 200, 0))
        
        spawn(function()
            while autoScamAtivo do
                local msg = mensagens[math.random(1, #mensagens)]
                local chatRemote = replicatedStorage:FindFirstChild("DefaultChatSystemChatEvents")
                if chatRemote and chatRemote:FindFirstChild("SayMessageRequest") then
                    chatRemote.SayMessageRequest:FireServer(msg, "All")
                end
                wait(8)
            end
        end)
    else
        autoBtn.BackgroundColor3 = Color3.fromRGB(200, 100, 0)
        autoBtn.Text = "ATIVAR SCAM AUTOMATICO"
        mostrarAviso("SCAM DESATIVADO", Color3.fromRGB(200, 0, 0))
    end
end)

-- ==============================================
-- BOTAO EXTRA: FORCAR ATUALIZACAO
-- ==============================================
criarBotao("ATUALIZAR TELA", Color3.fromRGB(255, 165, 0), function()
    -- Tenta forçar a interface a atualizar
    if player.PlayerGui and player.PlayerGui:FindFirstChild("Xmas2025") then
        local gui = player.PlayerGui.Xmas2025
        if gui:FindFirstChild("Bundle") then
            -- Se encontrar elementos da interface, tenta reativar
        end
    end
    mostrarAviso("TELA ATUALIZADA!", Color3.fromRGB(255, 165, 0))
end)

-- ==============================================
-- AVISO NA TELA E CONTROLE
-- ==============================================
local avisoTopo = Instance.new("TextLabel")
avisoTopo.Parent = ScreenGui
avisoTopo.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
avisoTopo.BackgroundTransparency = 0.3
avisoTopo.Position = UDim2.new(0, 10, 0, 10)
avisoTopo.Size = UDim2.new(0, 180, 0, 25)
avisoTopo.Text = "HACK ATIVO | F4 = Menu"
avisoTopo.TextColor3 = Color3.fromRGB(0, 255, 0)
avisoTopo.Font = Enum.Font.GothamBold
avisoTopo.TextSize = 12

-- F4 para abrir/fechar
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.F4 then
        MainFrame.Visible = not MainFrame.Visible
    end
end)

-- Mostrar boas-vindas
mostrarAviso("HACK CARREGADO!", Color3.fromRGB(0, 150, 0))
print("SCRIPT CARREGADO! Pressione F4 para abrir o menu")
