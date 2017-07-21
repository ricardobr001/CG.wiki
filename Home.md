
# Projeto de Computação Gráfica

O projeto apresentado, orientado pelo docente Mário Lazier, tem como objetivo o desenvolvimento de um jogo. Tal jogo está sendo realizado de maneira incremental, de forma que será composto por:

- [x] Mais de cinco objetos, sendo quatro deles baseados na animação Toy Story;
- [x] Dois movimentos distintos;
- [x] Curva de bézier, aplicada em uma das bolas;
- [x] Textura;
- [x] Shader próprio, aplicado em uma das bolas;
- [x] Duas posições distintas de câmeras;
- [x] Um objeto articulado;

O jogo em questão apresentará um labirinto composto por bolas. Ao iniciar a partida, os modelos dos personagens _Woody_ e seu cavalo, _Bala no Alvo_, estarão posicionados em lados oposto do labirinto. O jogador, então, terá de percorrê-lo manipulando o personagem _Woody_. No entanto, cada movimento (esquerda ou direita) no personagem causa o movimento no sentido contrário em seu companheiro _Bala no Alvo_. 
Assim, o jogador terá como objetivo unir ambos personagens, caso realize um percurso diferente, poderá encontrar o personagem _Lotso_ e perder a partida. Além disso, durante o percurso, o jogador poderá encontrar objetos que o impeça de prosseguir.  

# Desenvolvimento do projeto e dificuldades
Para que fosse possível o desenvolvimento deste projeto, utilizamos, principalmente, a biblioteca  [ThreeJS](https://threejs.org/). Ela viabilizou a manipulação de objetos 3D, o carregamento dos mesmos juntamente com a utilização de texturas. A biblioteca permitiu a criação da curva de bézier, manipulação da câmera, e outras funcionalidades básicas apresentadas no projeto. 
Para a articulação do modelo Bala no Alvo foi utilizado o software Blender. A utilização do mesmo necessitou que fosse utilizada a extensão .js para então manipulá-lo com a biblioteca Three. Nesse processo encontramos muitas dificuldades, desde o modo correto de exportar do Blender até mesmo a manipulação utilizando a biblioteca. 

A divisão de trabalho do grupo foi feita com cada membro procurando certas funcionalidades da biblioteca conforme a nossa necessidade, como por exemplo, precisávamos da colisão de objetos, assim, todos os membros do grupo procuravam conseguir esse feito, sempre compartilhando entre os membros o que era descoberto.

# Manual do jogo

O jogador deverá utilizar as teclas `a`, `w`, `s` e `d` para movimentar o personagem. Além disso, é possível alterar o modo de visualização do jogo, utilizando as teclas `1` e `2`. O jogador poderá, também, reiniciar a partida utilizando a tecla `space`.

Caso o jogador encontre o personagem _Lotso_ perderá a partida e retornará para o ponto onde iniciou o jogo. Também, caso encontre uma bola branca e preta em movimento, retornará ao início do labirinto. Porém, quando os personagens _Woody_ e _Bala no Alvo_ se encontram, o jogador vence o jogo. 

* Requisito mínimo para funcionamento do jogo: deverá ser executado utilizando o navegador Firefox. 

# Requisitos extras contemplados no jogo

- [x] Detecção de colisão
- [x] Mais de cinco objetos

# Possíveis continuações

Fazer com que o _Woody_ e _Bala no Alvo_, rotacionem no eixo y, assim eles irão olhar para a direção que estão indo. Também, a articulação do personagem _Woody_, bem como o desenvolvimento de mais fases para o jogo. 