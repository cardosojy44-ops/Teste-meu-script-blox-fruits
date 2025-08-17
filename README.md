--[[
Menu Educativo (somente para seus mapas no Roblox Studio)
Descrição: "Feito por Yago"
Funções:
- ESP (NPCs do seu mapa): Nome + destaque
- Linha até Waypoint (Beam)
- Auto Treino (Dummy): dano periódico em Dummies do SEU mapa
- Auto Coleta (Materiais): anda até partes "Material"
]]
-- Feito por Yago

--// Services
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CollectionService = game:GetService("CollectionService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer

-- Util
local function getChar()
	return player.Character or player.CharacterAdded:Wait()
end

local function getHRP()
	local ch = getChar()
	return ch:WaitForChild("HumanoidRootPart")
end

-- UI
local gui = Instance.new("ScreenGui")
gui.Name = "MenuEducativo_Yago"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Parent = gui
frame.BackgroundColor3 = Color3.fromRGB(25,25,25)
frame.Size = UDim2.new(0, 260, 0, 320)
frame.Position = UDim2.new(0.72, 0, 0.28, 0)
frame.BorderSizePixel = 0

local corner = Instance.new("UICorner", frame)
corner.CornerRadius = UDim.new(0, 12)

local title = Instance.new("TextLabel")
title.Parent = frame
title.BackgroundColor3 = Color3.fromRGB(45,45,45)
title.Size = UDim2.new(1, 0, 0, 40)
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextColor3 = Color3.new(1,1,1)
title.Text = "Mod Menu (Educativo)"
Instance.new("UICorner", title).CornerRadius = UDim.new(0, 12)

local desc = Instance.new("TextLabel")
desc.Parent = frame
desc.BackgroundTransparency = 1
desc.Position = UDim2.new(0, 10, 0, 48)
desc.Size = UDim2.new(1, -20, 0, 24)
desc.Font = Enum.Font.Gotham
desc.TextSize = 14
desc.TextColor3 = Color3.fromRGB(200,200,200)
desc.Text = "Feito por Yago"

local list = Instance.new("UIListLayout")
list.Parent = frame
list.Padding = UDim.new(0, 8)
list.HorizontalAlignment = Enum.HorizontalAlignment.Center
list.SortOrder = Enum.SortOrder.LayoutOrder
list.FillDirection = Enum.FillDirection.Vertical

local function makeToggle(name)
	local btn = Instance.new("TextButton")
	btn.Parent = frame
	btn.Size = UDim2.new(1, -20, 0, 36)
	btn.BackgroundColor3 = Color3.fromRGB(60,60,60)
	btn.TextColor3 = Color3.new(1,1,1)
	btn.Font = Enum.Font.GothamMedium
	btn.TextSize = 16
	btn.Text = name.." [OFF]"
	btn.AutoButtonColor = true
	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 10)
	return btn
end

-- Estados
local ESP_ON = false
local LINE_ON = false
local AUTO_TREINO_ON = false
local AUTO_MAT_ON = false

-- Recursos ESP
local espBillboards = {}   -- [Model] = BillboardGui
local espHighlights = {}   -- [Model] = Highlight

local function isNPC(model)
	if not model or not model:IsA("Model") then return false end
	if model:FindFirstChildOfClass("Humanoid") and (CollectionService:HasTag(model, "NPC") or model.Name == "Dummy") then
		-- evita marcar o próprio player
		if model ~= getChar() then return true end
	end
	return false
end

local function addESP(model)
	if espBillboards[model] then return end
	local head = model:FindFirstChild("Head") or model:FindFirstChild("HumanoidRootPart")
	if not head then return end

	-- Nome acima
	local bb = Instance.new("BillboardGui")
	bb.Name = "ESP_Name"
	bb.Size = UDim2.new(0, 200, 0, 30)
	bb.StudsOffset = Vector3.new(0, 3, 0)
	bb.AlwaysOnTop = true
	bb.Adornee = head
	bb.Parent = model

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, 0, 1, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = model.Name
	lbl.Font = Enum.Font.GothamBold
	lbl.TextScaled = true
	lbl.TextColor3 = Color3.new(1,1,1)
	lbl.Parent = bb

	-- Destaque
	local hi = Instance.new("Highlight")
	hi.FillTransparency = 1
	hi.OutlineTransparency = 0
	hi.Parent = model

	espBillboards[model] = bb
	espHighlights[model] = hi
end

local function removeESP(model)
	if espBillboards[model] then
		espBillboards[model]:Destroy()
		espBillboards[model] = nil
	end
	if espHighlights[model] then
		espHighlights[model]:Destroy()
		espHighlights[model] = nil
	end
end

local function refreshAllESP()
	for _, m in ipairs(workspace:GetDescendants()) do
		if m:IsA("Model") and isNPC(m) then
			addESP(m)
		end
	end
end

-- Linha (Beam) até Waypoint
local beam -- único beam ativo
local attPlayer, attWaypoint

local function ensureAttachments()
	local hrp = getHRP()
	if not attPlayer or not attPlayer.Parent then
		attPlayer = Instance.new("Attachment")
		attPlayer.Name = "Line_Att_Player"
		attPlayer.Parent = hrp
	end
	local wp = workspace:FindFirstChild("Waypoint")
	if not wp or not wp:IsA("BasePart") then return nil end
	if not attWaypoint or attWaypoint.Parent ~= wp then
		attWaypoint = wp:FindFirstChild("Line_Att_WP") or Instance.new("Attachment")
		attWaypoint.Name = "Line_Att_WP"
		attWaypoint.Parent = wp
	end
	return true
end

local function startLine()
	if not ensureAttachments() then return end
	if not beam or not beam.Parent then
		beam = Instance.new("Beam")
		beam.Name = "WaypointBeam"
		beam.Parent = workspace
		beam.Segments = 1
		beam.Width0 = 0.1
		beam.Width1 = 0.1
	end
	beam.Attachment0 = attPlayer
	beam.Attachment1 = attWaypoint
end

local function stopLine()
	if beam then beam:Destroy() beam = nil end
end

-- Auto Treino (Dummy)
local treinoConn
local function nearestDummy(maxDist)
	local hrp = getHRP()
	local closest, dist = nil, maxDist or 30
	for _, m in ipairs(workspace:GetDescendants()) do
		if m:IsA("Model") and isNPC(m) then
			local hum = m:FindFirstChildOfClass("Humanoid")
			local root = m:FindFirstChild("HumanoidRootPart")
			if hum and root then
				local d = (root.Position - hrp.Position).Magnitude
				if d < dist then
					closest, dist = m, d
				end
			end
		end
	end
	return closest, dist
end

local function startAutoTreino()
	if treinoConn then return end
	treinoConn = RunService.Heartbeat:Connect(function(dt)
		local target = nearestDummy(18)
		if target then
			local hum = target:FindFirstChildOfClass("Humanoid")
			if hum and hum.Health > 0 then
				-- dano leve para treino
				hum:TakeDamage(6)
			end
		end
	end)
end

local function stopAutoTreino()
	if treinoConn then
		treinoConn:Disconnect()
		treinoConn = nil
	end
end

-- Auto Coleta (Materiais)
local coletaTask
local function findNearestMaterial()
	local hrp = getHRP()
	local best, bestD
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("BasePart") and (obj.Name == "Material" or CollectionService:HasTag(obj, "Material")) then
			local d = (obj.Position - hrp.Position).Magnitude
			if not best or d < bestD then
				best, bestD = obj, d
			end
		end
	end
	return best, bestD
end

local function gotoPosition(pos)
	local hum = getChar():FindFirstChildOfClass("Humanoid")
	if hum then hum:MoveTo(pos) end
end

local function startAutoMaterial()
	if coletaTask then return end
	coletaTask = task.spawn(function()
		while AUTO_MAT_ON do
			local item, d = findNearestMaterial()
			if item and d then
				if d > 6 then
					gotoPosition(item.Position + Vector3.new(0, 0, 0))
				else
					-- tentar acionar ProximityPrompt, se existir
					local prompt = item:FindFirstChildOfClass("ProximityPrompt")
					if prompt then
						pcall(function()
							fireproximityprompt(prompt) -- em Studio funciona; se não, apenas próximo já coleta
						end)
					end
				end
			end
			task.wait(0.25)
		end
	end)
end

local function stopAutoMaterial()
	AUTO_MAT_ON = false
end

-- Botões
local btnESP = makeToggle("ESP (NPCs)")
local btnLINE = makeToggle("Linha até Waypoint")
local btnTREINO = makeToggle("Auto Treino (Dummy)")
local btnMAT = makeToggle("Auto Coleta (Materiais)")

local function toggle(btn, state)
	btn.Text = btn.Text:gsub("%s%[.-%]", "") .. (state and " [ON]" or " [OFF]")
	TweenService:Create(btn, TweenInfo.new(0.15), {
		BackgroundColor3 = state and Color3.fromRGB(80,130,80) or Color3.fromRGB(60,60,60)
	}):Play()
end

btnESP.MouseButton1Click:Connect(function()
	ESP_ON = not ESP_ON
	toggle(btnESP, ESP_ON)
	if ESP_ON then
		refreshAllESP()
	else
		for m,_ in pairs(espBillboards) do removeESP(m) end
	end
end)

btnLINE.MouseButton1Click:Connect(function()
	LINE_ON = not LINE_ON
	toggle(btnLINE, LINE_ON)
	if LINE_ON then startLine() else stopLine() end
end)

btnTREINO.MouseButton1Click:Connect(function()
	AUTO_TREINO_ON = not AUTO_TREINO_ON
	toggle(btnTREINO, AUTO_TREINO_ON)
	if AUTO_TREINO_ON then startAutoTreino() else stopAutoTreino() end
end)

btnMAT.MouseButton1Click:Connect(function()
	AUTO_MAT_ON = not AUTO_MAT_ON
	toggle(btnMAT, AUTO_MAT_ON)
	if AUTO_MAT_ON then startAutoMaterial() else stopAutoMaterial() end
end)

-- Atualiza ESP automaticamente quando novos NPCs aparecem
workspace.DescendantAdded:Connect(function(d)
	if ESP_ON and d:IsA("Model") and isNPC(d) then
		task.defer(addESP, d)
	end
end)

-- Aviso na UI
local aviso = Instance.new("TextLabel")
aviso.Parent = frame
aviso.Size = UDim2.new(1, -20, 0, 48)
aviso.Position = UDim2.new(0, 10, 0, 272)
aviso.BackgroundTransparency = 1
aviso.Font = Enum.Font.GothamSemibold
aviso.TextSize = 12
aviso.TextColor3 = Color3.fromRGB(255, 170, 100)
aviso.TextWrapped = true
aviso.Text = "Uso educacional no seu próprio mapa. Não use para trapacear em jogos públicos."
