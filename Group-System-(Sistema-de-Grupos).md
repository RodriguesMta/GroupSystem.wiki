
# Exports

```lua
exports["BreadStore-GroupSystem"]:isPlayerInGroup(element *Player*, element `NomeGrupo`) -- Verifica se o jogador está em um determinado grupo
exports["BreadStore-GroupSystem"]:isPlayerInGroup(element `NomeGrupo`) -- Verifica saldo do cofre de um determinado grupo
```

***
### _function_ **playerInGroup** (_element _`Player`, _element _`GroupName`)

Exemplo:
local Result, Cargo = playerInGroup(Player, "PRF")
if (Result == true ) then
  iprint(O jogador está no grupo)
else
  iprint(O jogador não está no grupo)
end