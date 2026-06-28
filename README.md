local ScreenGui = Instance.new("ScreenGui")
local Frame = Instance.new("Frame")
local PlusBtn = Instance.new("TextButton")
local MineBtn = Instance.new("TextButton")
local Display = Instance.new("TextLabel")

ScreenGui.Parent = game.Players.LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

Frame.Parent = ScreenGui
Frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
Frame.Position = UDim2.new(0.4, 0, 0.4, 0)
Frame.Size = UDim2.new(0, 180, 0, 120)
Frame.Active = true
Frame.Draggable = true

Display.Parent = Frame
Display.Size = UDim2.new(1, 0, 0.4, 0)
Display.Text = "Speed: 16"
Display.TextColor3 = Color3.fromRGB(255, 255, 255)
Display.BackgroundTransparency = 1
Display.TextSize = 20

PlusBtn.Parent = Frame
PlusBtn.Position = UDim2.new(0.1, 0, 0.5, 0)
PlusBtn.Size = UDim2.new(0, 60, 0, 40)
PlusBtn.Text = "+"
PlusBtn.TextSize = 20
PlusBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
PlusBtn.BackgroundColor3 = Color3.fromRGB(40, 120, 40)

MineBtn.Parent = Frame
MineBtn.Position = UDim2.new(0.55, 0, 0.5, 0)
MineBtn.Size = UDim2.new(0, 60, 0, 40)
MineBtn.Text = "-"
MineBtn.TextSize = 20
MineBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MineBtn.BackgroundColor3 = Color3.fromRGB(120, 40, 40)

local currentSpeed = 16

PlusBtn.MouseButton1Down:Connect(function()
    currentSpeed = currentSpeed + 15
    Display.Text = "Speed: " .. tostring(currentSpeed)
    if game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChild("Humanoid") then
        game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = currentSpeed
    end
end)

MineBtn.MouseButton1Down:Connect(function()
    if currentSpeed > 16 then
        currentSpeed = currentSpeed - 15
        Display.Text = "Speed: " .. tostring(currentSpeed)
        if game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChild("Humanoid") then
            game.Players.LocalPlayer.Character.Humanoid.WalkSpeed = currentSpeed
        end
    end
end)

