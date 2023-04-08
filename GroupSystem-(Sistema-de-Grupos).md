# Exports

* [isPlayerInGroup](#isplayeringroup)  
* [getGroup](#getGroup)  

```lua
exports["BreadStore-GroupSystem"]:getGroup(NomeGrupo) -- Verifica se o grupo existe
exports["BreadStore-GroupSystem"]:isPlayerInGroup(Player, NomeGrupo) -- Verifica se o jogador está no grupo
(Em Breve) exports["BreadStore-GroupSystem"]:getGroupMoney(NomeGrupo) -- Verifica saldo do cofre
(Em Breve) exports["BreadStore-GroupSystem"]:takeGroupMoney(NomeGrupo, Valor) -- Retira Dinheiro do cofre
(Em Breve) exports["BreadStore-GroupSystem"]:giveGroupMoney(NomeGrupo, Valor) -- Deposita Dinheiro no cofre
```

***
## isPlayerInGroup
Essa função verifica se o "Player" pertence ao grupo determinado pelo nome "NomeGrupo", Retornando com **true** ou **false** e o cargo do jogador. Podendo assim substituir as acl's do seu servidor.
```lua
exports["BreadStore-GroupSystem"]:isPlayerInGroup(Player, NomeGrupo)
```
Exemplo:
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
## getGroup
Esse export verifica se o grupo existe usando o nome dele e retorna com **true** ou **false**
```lua
exports["BreadStore-GroupSystem"]:getGroup(NomeGrupo)
```
Exemplo:
```lua
"[server-side]"

local getGroup = exports["BreadStore-GroupSystem"]:getGroup(Player, "PRF")
if (getGroup) then
  iprint("O grupo Existe")
else
  iprint("O grupo não existe")
end
```