
## Movement

* `GetRobotObject([x: number, y: number, z: number, side: number | sidesAPI])`

Cria objeto de referencia para o robo do mundo **Este objeto será referenciado como '_robotRef_'**. 
Ele é obrigatório para as funções.

* `LookTo(robot: robotRef ,side: number | sidesAPI)`

Define uma direção para ele olhar.

* `MoveX(robot: robotRef, direction: number)`

Move o robo (em um bloco) para uma direção no eixo X, para quesito de validação é necessário informar o local desejado e não a direção desejada. 

 _Retorna `true` caso consiga, `false` caso não (geralmente por algo bloquear o caminho)._

* `MoveY(robot: robotRef, direction: number)`

Move o robo (em um bloco) para uma direção no eixo Y, para quesito de validação é necessário informar o local desejado e não a direção desejada. 

 _Retorna `true` caso consiga, `false` caso não (geralmente por algo bloquear o caminho)._

* `MoveZ(robot: robotRef, direction: number)`

Move o robo (em um bloco) para uma direção no eixo Z, para quesito de validação é necessário informar o local desejado e não a direção desejada. 

 _Retorna `true` caso consiga, `false` caso não (geralmente por algo bloquear o caminho)._

* `MoveToX(robot: robotRef, x: number)`

Tenta mover o robo até o local desejado no eixo X.

 _Retorna `true` caso consiga, `false` caso não (geralmente por algo bloquear o caminho)._

* `MoveToY(robot: robotRef, y: number)`

Move o robo até o local desejado no eixo Y.

 _Retorna `true` caso consiga, `false` caso não (geralmente por algo bloquear o caminho)._

* `MoveToZ(robot: robotRef, z: number)`

Move o robo até o local desejado no eixo Z.

 _Retorna `true` caso consiga, `false` caso não (geralmente por algo bloquear o caminho)._

* ` MoveTo(robot: robotRef [, x: number, y: number, z: number])`

Move o robo até o local desejado, tentando mover na ordem X, Y e Z respectivamente.

_Caso falhe da primeira vez ele tentará novamente após se mover em algum dos outros eixos._

## Inventory
> Para usar isto você precisa instalar: Inventory Controller.

> No geral os "side"s aceitos são: up, down, front.

* `GetOwnItemInfo(slotIndex: number)`

Wrapper para `getStackInInternalSlot`.

* `GetItemInfo(side: number | sidesAPI, slotIndex: number)`

Wrapper para `getStackInSlot`.

* `GetOwnQuantityOf(itemName: string[, slotIndex: number])`

Busca quantidade de um item especifico no inventario interno. Se `slotIndex` informado retorna apenas do slot informado.

* `GetQuantityOf(side: number | sidesAPI, itemName: string[, slotIndex: number])`

Busca quantidade de um item especifico no inventario na direção especificada. Se `slotIndex` informado retorna apenas do slot informado.

* `GetOwnFirstSlotOf(itemName: string)`

Busca o primeiro slot do item especificado no inventario interno.

* ` GetFirstSlotOf(side, itemName)`

Busca o primeiro slot do item especificado no inventario especificado.

* `SuckItemFromInventory(side: number | sidesAPI, itemName: string, quantity: number)`

Tenta coletar certa quantidade de itens do inventário.

_Retorna quantidade de itens coletados._

* `DropItem(side: number | sidesAPI, itemName: string[, quantity: number])`

Seleciona e dropa o item especificado. Caso não informe a quantidade será 1.

_Retorna `true` caso dropado com sucesso._

* `SelectItem(itemName: string)`

Seleciona o item especificado.

_Retorna `true` caso selecionado com sucesso._

* `PlaceItem(side: number | sidesAPI, itemName: string)`

Coloca o item especificado.

_Retorna `true` caso colocado com sucesso._

* `PlaceSelected(side: number | sidesAPI)`

Coloca o item selecionado.