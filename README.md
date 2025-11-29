 local Players = game:GetService("Players")
local TeleportService = game:GetService("TeleportService")

-- ⚔️ ID do PLACE DA CAÇADA
local HUNT_PLACE_ID = 115525981413323

-- CONFIG DA FILA
local MIN_PLAYERS   = 4      -- mínimo pra mandar
local MAX_PLAYERS   = 15     -- máximo por leva
local CHECK_INTERVAL = 5     -- em segundos

-- === REFERÊNCIAS DO PORTAL ===
-- modelo PortalRed > parte Portal > ProximityPrompt JoinPrompt
local portalModel = workspace:WaitForChild("PortalRed")
local portalPart  = portalModel:WaitForChild("Portal")
local prompt      = portalPart:WaitForChild("JoinPrompt")

-- TABELAS DE FILA
local queue  = {}    -- {player1, player2, ...}
local inQueue = {}   -- inQueue[player] = true/false

----------------------------------------------------
-- ATUALIZAR TEXTO DO PORTAL
----------------------------------------------------
local function updatePromptText()
	prompt.ObjectText = "Jogadores na fila: " .. tostring(#queue)
end

----------------------------------------------------
-- REMOVER DA FILA
----------------------------------------------------
local function removeFromQueue(player)
	if not inQueue[player] then return end

	inQueue[player] = nil

	for i = #queue, 1, -1 do
		if queue[i] == player then
			table.remove(queue, i)
			break
		end
	end

	updatePromptText()
end

-- Se o jogador sair do jogo, tira ele da fila
Players.PlayerRemoving:Connect(function(player)
	removeFromQueue(player)
end)

----------------------------------------------------
-- QUANDO O JOGADOR USA O PORTAL (E)
----------------------------------------------------
prompt.Triggered:Connect(function(player)
	-- se já tá na fila, sair (toggle)
	if inQueue[player] then
		removeFromQueue(player)
		player:SetAttribute("InQueue", false)
		return
	end

	-- entrar na fila
	table.insert(queue, player)
	inQueue[player] = true
	player:SetAttribute("InQueue", true)

	updatePromptText()
end)

----------------------------------------------------
-- TENTAR INICIAR UMA PARTIDA
----------------------------------------------------
local function tryStartMatch()
	-- limpa da fila quem já saiu
	for i = #queue, 1, -1 do
		local plr = queue[i]
		if not plr or plr.Parent ~= Players then
			table.remove(queue, i)
		end
	end
	updatePromptText()

	if #queue < MIN_PLAYERS then
		return
	end

	-- monta grupo que vai ser teleportado
	local group = {}
	for i = 1, math.min(#queue, MAX_PLAYERS) do
		local plr = queue[i]
		if plr and plr.Parent == Players then
			table.insert(group, plr)
		end
	end

	if #group < MIN_PLAYERS then
		return
	end

	-- tira do array principal
	for _, plr in ipairs(group) do
		removeFromQueue(plr)
	end

	print("[HuntPortalQueue] Teleportando", #group, "jogadores para a caçada")

	local ok, err = pcall(function()
		TeleportService:TeleportAsync(HUNT_PLACE_ID, group)
	end)

	if not ok then
		warn("[HuntPortalQueue] Erro ao teleportar:", err)
		-- devolve pra fila se der erro
		for _, plr in ipairs(group) do
			if plr.Parent == Players then
				table.insert(queue, plr)
				inQueue[plr] = true
			end
		end
		updatePromptText()
	end
end

----------------------------------------------------
-- LOOP PERIÓDICO
----------------------------------------------------
task.spawn(function()
	while true do
		task.wait(CHECK_INTERVAL)
		tryStartMatch()
	end
end)
