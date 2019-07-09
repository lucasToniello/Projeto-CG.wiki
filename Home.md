# Wiki Projeto CG

Esse projeto da matéria Computação Gráfica é composto pelos integrantes:
* Natham Coracini - R.A. 743582
* Lucas Granja Toniello - R.A.  726560
* Giovanni Alvarenga Silva - R.A. 726525

Foi usado o [*three.js*](https://threejs.org/) para auxiliar e facilitar a implementação das atividades.

Para rodar o código é necessário rodar a partir de um servidor HTTP, já que browsers não acessam diretamente arquivos locais. Para tal, pode ser usado um servidor em *Node.Js*:

`npm install http-server -g`

E para rodar:

`http-server . -p 8000`

Basta então, acessar 127.0.0.1:8000 no browser.

***

# Apresentação

O tema do trabalho é de um jogo interativo de carros, em que o usuário pode mover um carro em diferentes direções em uma pista com o objetivo de completar uma volta na pista no menor tempo possível. O tempo e a forma com o que o jogo foi desenvolvido nos permitiu trabalhar em um jogo relativamente simples mas que ao mesmo tempo tinha uma mínima complexidade que envolvia aspectos relevantes de computação gráfica, como manipulação de movimento, curvas de bezier, shaders e texturas, entre outras.

# Manual
Dado controle sobre o carro o objetivo do jogo é dar uma volta na pista no menor tempo possível. Sair da pista em qualquer momento faz com que o carro volte para sua posição inicial (o tempo continua correndo), também existem obstáculos que se movimentam na pista com o objetivo de parar o carro.

A movimentação do carro permite que o jogador avance para frente e para trás e mude de direção para a esquerda e a direita
Controles: 
    - w: Acelera o carro.
    - S: Desacelera o carro e da ré.
    - A: Rotaciona o carro para esquerda.
    - D: Rotaciona o carro para direita.
    - 1: Muda para a câmera posicionada na frente do carro
    - 2: Muda para a câmera perspectiva, posicionada acima do carro

# Desenvolvimento do Projeto
O projeto foi todo feito em javascript com o auxílio da biblioteca [THREE.js](https://threejs.org/)

# Possíveis continuações futuras

Futuramente o objetivo é aprimorar o visual do trabalho, expandir a pista e adicionar colisão.
