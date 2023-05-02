1. [Movement](https://github.com/AlexandreSaito/MyOpenComputersCodes/wiki/How-To-Use#movement)
2. [Inventory](https://github.com/AlexandreSaito/MyOpenComputersCodes/wiki/How-To-Use#inventory)

## Movement
### GetRobotObject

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

_Caso falhe da primeira vez ele tentará novamente após se mover em algum dos outros eixos_

## Inventory