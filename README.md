-- สร้าง UI ขนาดเล็ก
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local Title = Instance.new("TextLabel")
local SpeedInput = Instance.new("TextBox")
local HeightInput = Instance.new("TextBox")
local LaunchBtn = Instance.new("TextButton")
local ToggleBtn = Instance.new("TextButton")

ScreenGui.Parent = game.CoreGui
ScreenGui.ResetOnSpawn = false

-- ปุ่มเปิด/ปิด UI ขนาดเล็ก (Toggle Button)
ToggleBtn.Name = "ToggleBtn"
ToggleBtn.Parent = ScreenGui
ToggleBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
ToggleBtn.Position = UDim2.new(0, 10, 0, 10)
ToggleBtn.Size = UDim2.new(0, 60, 0, 30)
ToggleBtn.Font = Enum.Font.SourceSansBold
ToggleBtn.Text = "เปิด/ปิด"
ToggleBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ToggleBtn.TextSize = 14
ToggleBtn.Active = true
ToggleBtn.Draggable = true

-- หน้าต่างหลัก (Main Frame)
MainFrame.Name = "MainFrame"
MainFrame.Parent = ScreenGui
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
MainFrame.Position = UDim2.new(0, 10, 0, 50)
MainFrame.Size = UDim2.new(0, 150, 0, 180)
MainFrame.Visible = true

Title.Parent = MainFrame
Title.Size = UDim2.new(1, 0, 0, 30)
Title.Text = "Menu"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.BackgroundColor3 = Color3.fromRGB(40, 40, 40)

-- ช่องปรับความเร็ววิ่ง
SpeedInput.Parent = MainFrame
SpeedInput.Position = UDim2.new(0, 10, 0, 40)
SpeedInput.Size = UDim2.new(0, 130, 0, 30)
SpeedInput.PlaceholderText = "ความเร็ววิ่ง (ปกติ 16)"
SpeedInput.Text = "100"

-- ช่องปรับความสูงตอนดีดตัว
HeightInput.Parent = MainFrame
HeightInput.Position = UDim2.new(0, 10, 0, 80)
HeightInput.Size = UDim2.new(0, 130, 0, 30)
HeightInput.PlaceholderText = "ความสูงดีด (ปกติ 100)"
HeightInput.Text = "200"

-- ปุ่มกดดีดตัวขึ้นฟ้า
LaunchBtn.Parent = MainFrame
LaunchBtn.Position = UDim2.new(0, 10, 0, 130)
LaunchBtn.Size = UDim2.new(0, 130, 0, 40)
LaunchBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
LaunchBtn.Text = "ดีดตัวขึ้นฟ้า!"
LaunchBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
LaunchBtn.Font = Enum.Font.SourceSansBold
LaunchBtn.TextSize = 16

-- ระบบเปิด/ปิดหน้าต่าง
ToggleBtn.MouseButton1Click:Connect(function()
    MainFrame.Visible = not MainFrame.Visible
end)

-- ระบบปรับความเร็ววิ่งอัตโนมัติเมื่อเปลี่ยนตัวเลข
local player = game.Players.LocalPlayer
task.spawn(function()
    while task.wait(0.5) do
        pcall(function()
            local speed = tonumber(SpeedInput.Text) or 16
            if player.Character and player.Character:FindFirstChild("Humanoid") then
                player.Character.Humanoid.WalkSpeed = speed
            end
        end)
    end
end)

-- ระบบดีดตัวขึ้นฟ้า (Launch)
LaunchBtn.MouseButton1Click:Connect(function()
    pcall(function()
        local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
        local height = tonumber(HeightInput.Text) or 100
        if hrp then
            hrp.Velocity = Vector3.new(hrp.Velocity.X, height, hrp.Velocity.Z)
        end
    end)
end
