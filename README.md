-- Script Local (em um jogo seu)
-- Compra automática de "bichos" que geram mais de 100000 por segundo

local player = game.Players.LocalPlayer
local money = 5000000 -- dinheiro do jogador
local limite = 100000 -- valor mínimo de geração por segundo

-- Função que aparece um "bicho"
function SpawnBicho(nome, preco, ganhoPorSegundo)
    print("Novo bicho: " .. nome .. " | Ganha: " .. ganhoPorSegundo .. " por segundo")

    -- Se o ganho for acima do limite e tiver dinheiro
    if ganhoPorSegundo >= limite and money >= preco then
        ComprarBicho(nome, preco, ganhoPorSegundo)
    end
end

-- Função de compra
function ComprarBicho(nome, preco, ganho)
    money = money - preco
    print("Comprado automaticamente: " .. nome .. " | Restante: " .. money)
end

-- Exemplos de spawn
SpawnBicho("Brainrot Fraco", 50000, 5000)
SpawnBicho("Brainrot Bom", 1000000, 120000)
SpawnBicho("Brainrot Lendário", 5000000, 500000)
