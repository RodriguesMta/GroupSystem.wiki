# Exports

```lua
exports["BreadStore-GroupSystem"]:isGroup(NomeGrupo) -- Verifica se o grupo existe
exports["BreadStore-GroupSystem"]:isPlayerInGroup(Player, NomeGrupo) -- Verifica se o jogador está no grupo
(Em Breve) exports["BreadStore-GroupSystem"]:getGroupMoney(NomeGrupo) -- Verifica saldo do cofre
(Em Breve) exports["BreadStore-GroupSystem"]:takeGroupMoney(NomeGrupo, Valor) -- Retira Dinheiro do cofre
(Em Breve) exports["BreadStore-GroupSystem"]:giveGroupMoney(NomeGrupo, Valor) -- Deposita Dinheiro no cofre
```

***
## `Function` **isPlayerInGroup** (Player, NomeGrupo)
```
Como Funciona: Verifica se o "Player" pertence ao grupo determinado pelo nome "NomeGrupo"  
```
#### Exemplo:
```lua
"[server-side]"

local Result, Cargo = exports["BreadStore-GroupSystem"]:isPlayerInGroup(Player, "PRF")
if (Result == true ) then
  iprint("Jogador no grupo com cargo: "..Cargo)
else
  iprint("O jogador não faz parte do grupo: ".."PRF")
end
```

***
## `Function` **isGroup** (NomeGrupo)
#### Exemplo:
```lua
local IsGroup = exports["BreadStore-GroupSystem"]:IsGroup(Player, "PRF")
if (IsGroup) then
  iprint("O grupo Existe")
else
  iprint("O grupo não existe")
end
```