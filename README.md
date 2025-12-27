# Hub-da-morte-brokwaven-v2-visual
-- Hub da Morte Brookhaven V1 (VERSÃO SEGURA)
-- Apenas UI e sistema de seleção de players

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-- GUI
local ScreenGui = Instance.new("ScreenGui", LocalPlayer.PlayerGui)
ScreenGui.Name = "HubDaMorteV1"

local Frame = Instance.new("Frame", ScreenGui)
Frame.Size = UDim2.new(0, 400, 0, 300)
Frame.Position = UDim2.new(0.5, -200, 0.5, -150)
Frame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Frame.Visible = true

-- Título
local Title = Instance.new("TextLabel", Frame)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "☠ Hub da Morte Brookhaven V1 ☠"
Title.TextColor3 = Color3.new(1,1,1)
Title.BackgroundTransparency = 1
Title.TextScaled = true

-- Lista de Players
local PlayerList = Instance.new("ScrollingFrame", Frame)
PlayerList.Position = UDim2.new(0, 10, 0, 50)
PlayerList.Size = UDim2.new(1, -20, 0, 180)
PlayerList.CanvasSize = UDim2.new(0,0,0,0)
PlayerList.ScrollBarImageTransparency = 0.5
PlayerList.BackgroundColor3 = Color3.fromRGB(30,30,30)

local UIListLayout = Instance.new("UIListLayout", PlayerList)
UIListLayout.Padding = UDim.new(0, 5)

-- Botão de teste
local TestButton = Instance.new("TextButton", Frame)
TestButton.Position = UDim2.new(0.25, 0, 1, -50)
TestButton.Size = UDim2.new(0.5, 0, 0, 40)
TestButton.Text = "AÇÃO DE TESTE"
TestButton.BackgroundColor3 = Color3.fromRGB( 
