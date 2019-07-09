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

# Informações

O tema do trabalho é de um jogo interativo de carros, em que o usuário pode mover um carro em diferentes direções em uma pista com o objetivo de completar uma volta na pista no menor tempo possível. O tempo e a forma com o que o jogo foi desenvolvido nos permitiu trabalhar em um jogo relativamente simples mas que ao mesmo tempo tinha uma mínima complexidade que envolvia aspectos relevantes de computação gráfica, como manipulação de movimento, curvas de bezier, shaders e texturas, entre outras.

# Manual

O jogo possui duas câmeras, que podem ser substituídas durante o jogo, uma é fixa e mostra toda a pixa, a outra acompanha o carro. 

A movimentação do carro permite que o jogador avance para frente e para trás e mude de direção para a esquerda e a direita
Controles: As teclas W, S, A e D movimentam o carro na pista e movimentam também a câmera 1 que acompanha o carro. As teclas 1 e 2 alternam a câmera. Os controles também aparecem na tela do jogo.

Futuramente o objetivo é aprimorar o visual do trabalho, expandir a pista e adicionar colisão.
