
# Projeto de Computação Gráfica

O projeto apresentado, orientado pelo docente Mário Lazier, tem como objetivo o desenvolvimento de um jogo. Tal jogo está sendo realizado de forma incremental, de forma que será composto por:

- [x] Cinco objetos, sendo quatro deles baseados na animação Toy Story;
- [x] Dois movimentos distintos;
- [x] Curva de bézier;
- [x] Textura;
- [x] Shader próprio;
- [x] Duas posições distintas de câmeras;
- [x] Um objeto articulado;

O jogo em questão apresentará um labirinto composto por bolas. Ao iniciar a partida, os modelos dos personagens Woody e seu cavalo, Bala no Alvo, estarão posicionados no início do labirinto. O jogador, então, terá de percorrê-lo manipulando o personagem Woody. No entanto, cada movimento no personagem causa o movimento no sentido contrário em seu companheiro Bala no Alvo. Assim, o jogador terá como objetivo unir ambos personagens em um ponto específico e, caso realize um percurso diferente, poderá encontrar o personagem Lotso e perder a partida.

# Divisão de tarefas, dificuldades, biblioteca

Uma dificuldade foi aprender a manipular os dados através da biblioteca [@threeJS](https://threejs.org/), e também conseguir fazer a modelagem e consequentemente a animação do personagem Bala no Alvo no blender. Onde foi necessário aprender a exportar o objeto em formato de JSON e manipulá-lo com a biblioteca.

A divisão de trabalho do grupo foi feita com cada membro procurando certas funcionalidades da biblioteca conforme a nossa necessidade, como por exemplo, precisávamos da colisão de objetos, assim, todos os membros do grupo procuraram conseguir esse feito, sempre compartilhando entre os membros o que era descoberto.

# Manual do jogo

O jogador devera utilizar as teclas `a`, `w`, `s` e `d` para movimentar o personagem. Além de poder mudar o tipo de visão do jogo, alternando entre as duas câmeras, clicando no botão no canto superior esquerdo da tela.

O jogador deverá executar o jogo utilizando o navegador Mozilla Firefox, ele poderá entrar diretamente no jogo executando o arquivo `atividade.html` diretamente, ou abrir o arquivo `inicio.html` e clicar no botão play para iniciar o jogo.

# Requisitos extras

- [x] Detecção de colisão
- [x] Mais de cinco objetos

# Possíveis continuações

Fazer com que o Woody e Bala no Alvo, rotacionem no eixo y, assim eles irão olhar para a direção que estão indo.