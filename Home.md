# Wiki Projeto CG

Esse projeto da matéria Computação Gráfica é composto pelos integrantes:
* Natham Coracini - R.A. 743582
* Lucas Granja Toniello - R.A.  726560
* Giovanni Alvarenga Silva - R.A. 726525

Para rodar o código é necessário rodar a partir de um servidor HTTP, já que browsers não acessam diretamente arquivos locais. Caso Python3 esteja instalado no computador, basta usar o comando:
python3 -m http.sever

Alternadamente, pode ser usado um servidor em *Node.Js*:

`npm install http-server -g`

E para rodar:

`http-server . -p 8000`

Basta então, acessar 127.0.0.1:8000 no browser.

***

# Apresentação

O tema do trabalho é de um jogo interativo de carros, em que o usuário pode mover um carro em diferentes direções em uma pista com o objetivo de completar uma volta na pista no menor tempo possível. O tempo e a forma com o que o jogo foi desenvolvido nos permitiu trabalhar em um jogo relativamente simples mas que ao mesmo tempo tinha uma mínima complexidade que envolvia aspectos relevantes de computação gráfica, como manipulação de movimento, curvas de bézier, shaders, texturas, entre outras.

# Manual
Dado controle sobre o carro o objetivo do jogo é dar uma volta na pista no menor tempo possível (Uma estrela indica o final da corrida). Sair da pista em qualquer momento faz com que o carro volte para sua posição inicial (o tempo continua correndo), também existem obstáculos que se movimentam na pista com o objetivo de parar o carro.

A movimentação do carro permite que o jogador avance para frente e para trás e mude de direção para a esquerda e a direita
Controles: 
    - w: Acelera o carro.
    - S: Desacelera o carro e da ré.
    - A: Rotaciona o carro para esquerda.
    - D: Rotaciona o carro para direita.
    - 1: Muda para a câmera posicionada na frente do carro
    - 2: Muda para a câmera perspectiva, posicionada acima do carro

# Desenvolvimento do Projeto
O projeto foi todo feito em javascript com o auxílio da biblioteca [THREE.js](https://threejs.org/). Os objetos retirados da internet vieram do site [free3d](https://free3d.com).
Inicialmente o grupo se dividiu de acordo para as 2 primeiras fases do projeto, porém, devido a problemas pessoais nem o Giovanni nem o Natham puderam contribuir muito nas duas últimas partes, e assim a maioria da implementação para a última parte ficou comigo(Lucas).
O trabalho seguiu em um fluxo decente, com algumas partes demorando mais e algumas menos, a maior dificuldade apresentada porém, foram as funções de colisão, principalmente com a pista. O carregamento de objetos de arquivos e a manipulação de aspectos destes também nos deixou bastante confuso desde a primeira parte.

# Requisitos
Nosso jogo possui um objeto carro, retirado da internet, que já veio com sua própria textura, e que é acompanhado por duas câmeras, uma na frente dele e outra com visão perspectiva acima, além disso também existem 3 objetos que agem como obstáculos e que ficam se movendo automaticamente em determinadas partes da pista, a estes foi adicionada uma textura de madeira. Todos os obstáculos possuem iluminação Phong agindo sobre eles. Por fim, um objeto estrela, também retirado da internet, indica o final da corrida. Com o uso do teclado o usuário pode interagir com o carro, movendo ele para frente, ré e rotacionando ele para os lados, além de ter a opção de mudar a câmera a qualquer momento. Nossa pista foi toda feita com curvas de bézier, como não conseguimos criar um objeto a partir delas, tivemos que simular a coloração da pista com centenas de curvas de bézier.

# Requisitos Extras
Para melhor funcionalidade do nosso jogo também foram adicionadas detecções de colisão entre o carro e a pista, para evitar que o usuário saia dessa, e do carro com os obstáculos. Devido a dificuldades, a colisão com a pista não funciona perfeitamente em todas as partes da pista e a colisão com obstáculos ficou pequena.

# Possíveis implementações futuras
Correção de bugs (principalmente de colisão), adicionar outros modelos de carros, mais pistas, melhor background...