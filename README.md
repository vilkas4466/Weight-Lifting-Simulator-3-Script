local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Sean's WLS 3 Script - Minimal",
    LoadingTitle = "WLS3 Script",
    LoadingSubtitle = "Minimal Loader",
    ConfigurationSaving = { Enabled = true, FolderName = "WLS3Admin", FileName = "MinimalConfig" }
})

-- ==================== MAIN TAB ====================
local Main = Window:CreateTab("Main", 4483362458)

-- ==================== AUTO LIFT ====================
Main:CreateSection("Auto Lift / Auto Training")

getgenv().AutoLiftEnabled = false

Main:CreateToggle({
    Name = "Auto Lift / Auto Training",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().AutoLiftEnabled = Value
        if Value then
            Rayfield:Notify({Title = "Auto Lift", Content = "Started - Stand near weights!", Duration = 5})
            spawn(function()
                while getgenv().AutoLiftEnabled do
                    local rs = game:GetService("ReplicatedStorage")
                    local liftEvent = rs:FindFirstChild("Lift") or rs:FindFirstChild("lift") or rs:FindFirstChild("Exercise")
                    if liftEvent then pcall(function() liftEvent:FireServer() end) end
                    
                    local strengthEvent = game.Players.LocalPlayer:FindFirstChild("strengthEvent") or 
                                          (game.Players.LocalPlayer.Character and game.Players.LocalPlayer.Character:FindFirstChild("strengthEvent"))
                    if strengthEvent then pcall(function() strengthEvent:FireServer("rep") end) end
                    task.wait(0.1)
                end
            end)
        else
            Rayfield:Notify({Title = "Auto Lift", Content = "Stopped", Duration = 4})
        end
    end
})

-- ==================== HITBOX EXPANDER ====================
Main:CreateSection("ðŸŽ¯ Hitbox Expander")

getgenv().HitboxEnabled = false
getgenv().HitboxSize = 10
getgenv().HitboxVisible = false

local hitboxConnection = nil

Main:CreateToggle({
    Name = "Hitbox Expander",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().HitboxEnabled = Value
        if Value then
            Rayfield:Notify({Title = "Hitbox Expander", Content = "Enabled | Size: " .. getgenv().HitboxSize, Duration = 5})
            
            if hitboxConnection then hitboxConnection:Disconnect() end
            
            hitboxConnection = game:GetService("RunService").RenderStepped:Connect(function()
                if not getgenv().HitboxEnabled then return end
                for _, player in ipairs(game.Players:GetPlayers()) do
                    if player ~= game.Players.LocalPlayer and player.Character then
                        local root = player.Character:FindFirstChild("HumanoidRootPart")
                        if root then
                            root.Size = Vector3.new(getgenv().HitboxSize, getgenv().HitboxSize, getgenv().HitboxSize)
                            root.Transparency = getgenv().HitboxVisible and 0.6 or 1
                            root.Color = Color3.fromRGB(255, 0, 0)
                            root.Material = Enum.Material.ForceField
                            root.CanCollide = false
                        end
                    end
                end
            end)
        else
            if hitboxConnection then
                hitboxConnection:Disconnect()
                hitboxConnection = nil
            end
            -- Reset hitboxes
            for _, player in ipairs(game.Players:GetPlayers()) do
                if player ~= game.Players.LocalPlayer and player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
                    local root = player.Character.HumanoidRootPart
                    root.Size = Vector3.new(2, 2, 1)
                    root.Transparency = 1
                    root.Material = Enum.Material.Plastic
                end
            end
            Rayfield:Notify({Title = "Hitbox Expander", Content = "Disabled and Reset", Duration = 4})
        end
    end
})

Main:CreateSlider({
    Name = "Hitbox Size",
    Range = {5, 50},
    Increment = 1,
    CurrentValue = 10,
    Callback = function(Value)
        getgenv().HitboxSize = Value
    end
})

Main:CreateToggle({
    Name = "Hitbox Visibility",
    CurrentValue = false,
    Callback = function(Value)
        getgenv().HitboxVisible = Value
    end
})

-- ==================== ANTI-AFK ====================
Main:CreateSection("Anti-AFK")

Main:CreateButton({
    Name = "Enable Anti-AFK (Prevents Kick)",
    Callback = function()
        spawn(function()
            while task.wait(30) do
                game:GetService("VirtualUser"):Button2Down(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
                task.wait(1)
                game:GetService("VirtualUser"):Button2Up(Vector2.new(0,0), workspace.CurrentCamera.CFrame)
            end
        end)
        Rayfield:Notify({Title = "Anti-AFK", Content = "Anti-AFK Enabled - You won't get kicked", Duration = 5})
    end
})

Main:CreateButton({Name = "Force Stop All Loops", Callback = function()
    getgenv().AutoLiftEnabled = false
    getgenv().HitboxEnabled = false
    Rayfield:Notify({Title = "Loops", Content = "All stopped", Duration = 4})
end})
