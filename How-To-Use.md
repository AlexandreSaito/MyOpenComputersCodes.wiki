## Movement
### GetRobotObject

* `GetRobotObject([x: number, y: number, z: number, side: number | sidesAPI])`

Cria objeto de referencia para o robo do mundo **Este objeto será referenciado como '_robotRef_'**. 
Ele é obrigatório para as funções.

* `LookTo(robot: robotRef ,side: number | sidesAPI)`

Define uma direção para ele olhar.

* `MoveX(robot: robotRef, direction: number)`

Move o robo (em um bloco) para uma direção no eixo X, para quesito de validação é necessário informar o local desejado e não a direção desejada

* `MoveY(robot: robotRef, direction: number)`

Move o robo (em um bloco) para uma direção no eixo Y, para quesito de validação é necessário informar o local desejado e não a direção desejada

* `MoveZ(robot: robotRef, direction: number)`

Move o robo (em um bloco) para uma direção no eixo Z, para quesito de validação é necessário informar o local desejado e não a direção desejada

## Inventory