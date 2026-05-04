# dGhost
just use it loser
local code = [[
    local p = game.Players:FindFirstChild("]] .. game.Players.LocalPlayer.Name .. [[")
    local gun = game.ServerStorage:FindFirstChildOfClass("Tool"):Clone()
    gun.Parent = p.Backpack
]]
for _, v in pairs(game:GetDescendants()) do
    if v:IsA("RemoteEvent") and (v.Name == "Execute" or v.Name == "ServerSide") then
        v:FireServer(code)
    end
end
