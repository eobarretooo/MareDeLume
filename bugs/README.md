# Bugs corrigidos

O que estava errado em **Maré de Lume**, por que acontecia e como ficou. As fotos de cada par foram tiradas no mesmo lugar do jogo.

A versão **1.0.0** ainda tem estes bugs. As correções entram na próxima versão.

| Bug | Onde |
|---|---|
| [Câmera longe demais da Lia](#camera) | Vila do Lume |
| [Placa do cais que precisava ser lida a cada salto](#salto) | Vila do Lume |
| [Parede invisível na relva](#parede-invisivel) | Aurora, Bruma e Ébano |
| [Morro que parecia imagem colada](#morro) | Aurora, Bruma e Ébano |
| [Missão escondida atrás da placa](#placa) | Vila do Lume |
| [Baú do barco em cima da ponte](#bau) | Vila do Lume |
| [Postes virados para fora do caminho](#postes) | Vila do Lume |
| [Som que continuava depois de pular a cena](#som) | Cenas |
| [Esquiva perfeita que não contava](#esquiva) | Combate |

<a name="camera"></a>

## Câmera longe demais da Lia

**O que acontecia:** no cais e perto da oficina do Nilo, a câmera se afastava tanto que Lia ia parar no canto da tela.

**Por quê:** nesses pontos a câmera se desloca de propósito para mostrar a baleia. O deslocamento era grande demais, e o do Nilo pegava até a porta da oficina.

**Como ficou:** Lia fica perto do meio da tela, e a baleia continua à vista. O mesmo ajuste vale para a ponta leste da vila.

| Antes: no cais | Depois: no cais |
|:---:|:---:|
| <img src="imagens/camera-cais-antes.png" width="400" alt="Lia no alto da tela, com o céu ocupando quase tudo"> | <img src="imagens/camera-cais-depois.png" width="400" alt="Lia perto do meio da tela, com o cais e a baleia à vista"> |

| Antes: com o Nilo | Depois: com o Nilo |
|:---:|:---:|
| <img src="imagens/camera-nilo-antes.png" width="400" alt="Lia no canto direito e a oficina cortada"> | <img src="imagens/camera-nilo-depois.png" width="400" alt="Lia no meio da tela e a oficina inteira à vista"> |

<a name="salto"></a>

## Placa do cais que precisava ser lida a cada salto

**O que acontecia:** para saltar até Aurora, era preciso ler a placa e a fala inteira todas as vezes.

**Por quê:** o jogo não guardava que a placa já tinha sido lida.

**Como ficou:** a placa conta a história uma vez. Depois, o mesmo botão mostra **Pular do cais** e vai direto à pergunta do salto.

| Antes: ler de novo, mesmo após seis saltos | Depois: pular direto |
|:---:|:---:|
| <img src="imagens/salto-antes.png" width="400" alt="Lia no cais com o aviso Ler a placa do cais"> | <img src="imagens/salto-depois.png" width="400" alt="Lia no cais com o aviso Pular do cais"> |

<a name="parede-invisivel"></a>

## Parede invisível na relva

**O que acontecia:** Lia andava pela relva e parava de repente, sem nada na frente.

**Por quê:** o topo dos paredões era desenhado como chão comum, mas o jogo o tratava como parede. Eram 1.477 blocos assim, somando as três baleias.

**Como ficou:** o topo virou chão de verdade. Só a pedra barra o passo.

Nas duas fotos, Lia saiu do mesmo ponto e andou para a esquerda pelo mesmo tempo.

| Antes: ela trava na divisa | Depois: ela segue andando |
|:---:|:---:|
| <img src="imagens/parede-antes.png" width="400" alt="Lia parada na divisa entre a pedra e a relva roxa, sem obstáculo à vista"> | <img src="imagens/parede-depois.png" width="400" alt="Lia no meio da relva roxa, quatro blocos mais à esquerda"> |

<a name="morro"></a>

## Morro que parecia imagem colada

**O que acontecia:** o paredão era uma faixa reta de pedra com relva lisa em cima. Não dava a impressão de altura.

**Por quê:** a pedra tinha a mesma altura de ponta a ponta, a luz não mudava com a subida e o mato não nascia no topo.

**Como ficou:** a pedra baixa nas pontas, a relva clareia conforme sobe e o pé da pedra fica na sombra. Treze morros ganharam uma subida com degraus, que dá para andar.

| Antes | Depois |
|:---:|:---:|
| <img src="imagens/morro-antes.png" width="400" alt="Faixa reta de pedra no meio da relva"> | <img src="imagens/morro-depois.png" width="400" alt="Morro com pontas baixas e uma subida de terra com degraus no meio"> |

<a name="placa"></a>

## Missão escondida atrás da placa

**O que acontecia:** a placa para reconstruir o cais quase não aparecia.

**Por quê:** a placa do salto, com o desenho da baleia, ficava bem na frente dela.

**Como ficou:** a placa da obra foi para o outro lado da ponte.

| Antes: escondida atrás da baleia | Depois: à direita, com o martelo |
|:---:|:---:|
| <img src="imagens/placa-antes.png" width="400" alt="Placa da baleia cobrindo a placa da obra"> | <img src="imagens/placa-depois.png" width="400" alt="Placa com um martelo, sozinha, do lado direito da ponte"> |

<a name="bau"></a>

## Baú do barco em cima da ponte

**O que acontecia:** a carga que chega de barco ocupava boa parte da passagem.

**Por quê:** o ponto de chegada estava marcado sobre as tábuas.

**Como ficou:** o baú espera na relva, ao lado da ponte.

| Antes | Depois |
|:---:|:---:|
| <img src="imagens/bau-antes.png" width="400" alt="Baú sobre as tábuas da ponte"> | <img src="imagens/bau-depois.png" width="400" alt="Baú na relva, ao lado da ponte livre"> |

<a name="postes"></a>

## Postes virados para fora do caminho

**O que acontecia:** todos os postes apontavam para a esquerda, até os que ficam à esquerda do caminho.

**Por quê:** só existia um lado do poste.

**Como ficou:** os quatro postes à esquerda foram espelhados, com a luz e a sombra junto.

| Antes | Depois |
|:---:|:---:|
| <img src="imagens/postes-antes.png" width="400" alt="Lampiões da esquerda pendurados para o lado da horta"> | <img src="imagens/postes-depois.png" width="400" alt="Lampiões da esquerda pendurados sobre o caminho de pedra"> |

<a name="som"></a>

## Som que continuava depois de pular a cena

**O que acontecia:** ao pular o salto da baleia, a imagem acabava, mas o vento da queda seguia tocando alto.

**Por quê:** esse som dura 13 segundos e não era avisado de que a cena tinha sido pulada.

**Como ficou:** pular uma cena cala na hora os efeitos que ela começou.

<a name="esquiva"></a>

## Esquiva perfeita que não contava

**O que acontecia:** escapar do golpe na hora certa quase nunca valia como esquiva perfeita, e o Contraponto não aparecia.

**Por quê:** só contava quem avançava para dentro do golpe. Em 64 esquivas simuladas para trás e para os lados, 2 valeram.

**Como ficou:** sair do alcance de um inimigo comum no último instante também conta. No mesmo teste, passaram a valer 32 de 64. Chefes, tiros e armadilhas seguem a regra de antes.
