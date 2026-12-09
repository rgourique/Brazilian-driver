# Brazilian Driver: Documento de Design (formato sandbox)

*Versão 1.0, 08/12/2026. Substitui o GDD da Fase 1 (guardado em `docs/legado/gdd-fase1.md`).*

## Visão em uma frase

Um GTA2 em que o crime não é o tema: o que se enfrenta é o Brasil. Uma cidade aberta vista de cima, onde o perigo vem de buracos, radares escondidos, guardas criativos, carros oficiais, resoluções do Contran que mudam no meio do dia e, claro, do próprio jogador e seus jeitinhos.

## O que mudou em relação ao GDD da Fase 1

| Antes (Fase 1) | Agora (sandbox) |
|---|---|
| Trajetos com rolagem contínua, um atrás do outro | Uma cidade aberta onde se dirige livremente |
| Fases lineares (carteira → namoro → emprego) | **Arcos de missões** espalhados pela cidade, que se destravam aos poucos |
| Obstáculos sorteados em blocos | **Sistemas vivos** que acontecem pela cidade inteira (buracos, radares, guardas, galinhas...) |
| Minijogos como etapas obrigatórias | Minijogos acontecem *dentro* de prédios da cidade (Detran, clínica, autoescola) |

O que se aproveita: o banco de piadas inteiro, o minijogo do psicotécnico (v12 aprovada), as regras para minijogos, o tom e os cuidados com as lojas.

## Pilares

1. **Dirigir tem que ser gostoso.** Física arcade como a do GTA2: arranca forte, derrapa, bate e quica. Se dirigir sem objetivo já diverte, o resto vem.
2. **A cidade é a piada.** Cada quarteirão tem alguma coisa errada para ver. O jogador ri do que encontra sem precisar ler.
3. **O Estado é o "procurado".** No GTA, as estrelas trazem a polícia. Aqui, a **Atenção do Estado** traz agente de trânsito, guincho, blitz, carro oficial e, no topo, a Receita.
4. **O jogador também é alvo.** O jogo oferece o atalho errado (molhar a mão do guarda, furar fila, andar pelo acostamento). Funciona... até não funcionar.
5. **Pouco texto, piada visual.** As regras dos minijogos valem para o jogo todo.

## Ciclo principal

```
DIRIGIR PELA CIDADE ──► MISSÕES (ganhar R$) ──► CUSTOS (multa, mecânico, taxa, resolução nova)
        ▲                                                         │
        └──────────── 20 pontos = carteira suspensa, recomeça ◄───┘
```

- **Dinheiro (R$):** ganho em missões, perdido em tudo o mais.
- **Pontos na carteira:** a "vida" do jogador. Leve 3, média 4, grave 5, gravíssima 7. Com 20, a carteira é suspensa e a partida acaba ("Você perdeu a carteira. O Brasil não.").
- **Velocidade como progressão** (pedido do Rafael em 08/12): o jogador começa como Aprendiz, com o carro limitado a 40 km/h. Cada promoção, conquistada com corridas, libera mais: Provisória 55, Habilitado 70, Motorista de app 90, Taxista 110, Carro oficial 130. *Os patamares e o critério (só corridas) são proposta, a ajustar.*
- **Dano do carro:** buracos, quebra-molas e batidas. O dano reduz a velocidade máxima. Com 100%, o carro quebra e o guincho cobra.
- **Atenção do Estado (★ a ★★★★★):** sobe a cada infração e cai com o tempo andando na linha.

| Estrelas | O que vem atrás de você |
|---|---|
| ★ | Guardas ficam mais atentos (multam mais) |
| ★★ | Agentes extras pelas esquinas |
| ★★★ | **Guincho** perseguindo. Se te pegar, o carro vai pro pátio |
| ★★★★ | Blitz fechando ruas |
| ★★★★★ | A Receita Federal. Ninguém escapa da Receita |

Os valores de multa seguem os de verdade (R$ 88,38 / 130,16 / 195,23 / 293,47; acima de 50% do limite, gravíssima ×3 = R$ 880,41). É mais engraçado quando é real.

## A cidade

- Grade de quarteirões com ruas de mão dupla. A mão é a brasileira (pela direita).
- Prédios com altura falsa no estilo GTA2: o telhado se desloca conforme a câmera.
- **Pontos de interesse:** Detran (e pátio do guincho), Farmácia, Posto, Oficina do Vixe, Boteco, Escola (sempre fechada), Autoescola, Clínica do exame médico.
- **Bairros (depois do protótipo):** Centro (repartições, carro oficial, fila dupla), Bairro nobre (asfalto até a casa do vereador), Periferia (rua de terra que o GPS jura ser avenida), Comunidade (caricata, para a Fase 2), Rodovia (pedágio, caminhão soltando brita).

## Sistemas vivos (o "trânsito" do jogo)

Cada item do banco de piadas marcado como (obs) vira um sistema que aparece pela cidade. Os primeiros:

- **Buracos com nome e idade** ("Buraco do Seu Zé, 7 anos"). Alguns têm galho e pneu de sinalização.
- **Quebra-molas sem pintura**, em sequência, invisíveis até a hora da pancada.
- **Limite de velocidade absurdo por rua** (110, 80, 40, 20, 30 de escola fechada). Às vezes a placa está escondida.
- **Radares** que pegam quem passa acima do limite.
- **Guardas de trânsito** que multam por motivos criativos. O jogador pode pagar ou "molhar a mão".
- **Pedestre no celular** que atravessa sem olhar. Atropelar faz ele sair voando e custa uma gravíssima.
- **Galinhas** (no lugar do caramelo, por decisão do Rafael em 13/11) que atravessam em bando.
- **Trânsito de NPCs** que segue as faixas, buzina 0,2 s depois do sinal e fecha sem olhar.
- **Carro oficial com sirene**, a caminho do almoço, que atropela o que estiver na frente. Ele é anunciado com antecedência, porque o Rafael achou curto o tempo de reação no trajeto.
- **"NOVA RESOLUÇÃO DO CONTRAN!"**: regras globais que mudam no meio da partida (farol baixo de dia, kit de primeiros socorros comprado na farmácia, extintor). Quem não se adapta é multado. Minutos depois, a resolução é revogada.

## Arcos de missões (as antigas fases)

| Arco | Onde começa | Conteúdo |
|---|---|---|
| **Corridas de aplicativo** (protótipo) | Qualquer lugar | Buscar o passageiro e levar no prazo. O app fica com 40%, a gorjeta é R$ 0,50 e a nota é uma estrela porque "freou demais" |
| **A carteira** (Fase 1) | Autoescola / Detran | Exame médico (cartão de piada), psicotécnico (v12), prova teórica, simulador travado, baliza e prova de rua dentro da cidade |
| **Entregas de bike** | App de entregas | A bike como modo de jogo, para quem perdeu a carteira |
| **Namoro** (Fase 2) | Boteco / baile | Encontros, sogro que avalia pelo carro, GPS que manda pra rua errada (caricato) |
| **Emprego** (Fase 3) | Agência | Chefe, vale-transporte, IPVA que vence antes do salário cair |
| **Repartição, Judiciário, Escola** | Prédios do centro | Minijogos de fila, carimbo, recurso indeferido em 3 segundos, faixa escolar em frente à escola em greve |

**Questão aberta:** o jogo começa com o jogador já na Permissão para Dirigir (como no protótipo) ou a pé/de bike, tendo que tirar a carteira dentro da cidade? A segunda opção é mais fiel ao GDD antigo; a primeira põe o jogador no carro em 5 segundos.

## Controles

- **Celular deitado**, com os dois polegares (confirmado pelo Rafael em 08/12).
- Polegar esquerdo: **volante desenhado no canto esquerdo**, que se gira com o dedo (pedido do Rafael em 08/12). Tocar longe do volante e arrastar para os lados também funciona.
- Polegar direito: **acelerador em cursor vertical** (pedido do Rafael em 08/12). A altura do cursor define a velocidade-alvo, e ele volta para baixo ao soltar. Ao lado ficam freio/ré, freio de mão e os botões pequenos de buzina e farol.
- No computador: setas ou WASD, espaço para o freio de mão, H para buzina e F para o farol.

## Direção de arte e câmera

- Câmera de cima. **O mapa gira em volta do carro**, que aponta sempre para cima (pedido do Rafael em 08/12). O minimapa gira junto.
- **Zoom atrelado à velocidade**, como no GTA2: parado, a câmera fica perto; acelerando, ela se afasta (pedido do Rafael em 08/12).
- Protótipo com formas geométricas e cores chapadas. Na versão final, estilo charge (cabeças grandes, cores chapadas), como já decidido.

## Tecnologia

- **Protótipo:** HTML5 Canvas num arquivo só, sem dependências (`game/index.html`). Roda no navegador do celular por um link.
- **Engine final:** o GDD antigo escolheu o Godot. **Questão reaberta:** com o Claude programando a maior parte, HTML5/TypeScript pode ser melhor. O Claude consegue testar sozinho (navegador sem tela), cada versão vira um link para o Rafael jogar, e dá para publicar na Play Store empacotando com Capacitor. O Godot exporta melhor para celular e tem desempenho superior. A decisão pode esperar o protótipo provar a diversão.

## Cuidados (mantidos do GDD antigo)

- Lojas de aplicativo: nada de violência explícita nem de drogas e armas glorificadas. O assalto e a comunidade devem ser caricatos.
- Instituições e grupos satirizados de forma genérica, sem nomes, siglas, rostos ou casos de pessoas e movimentos reais.
- Classificação etária: o psicotécnico, o pedestre voando e o guisado sobem a classificação. Conferir as regras da Play Store antes de publicar.

## Histórico

- **11 a 13/11/2026:** Fase 1 como trajetos com rolagem e minijogos (ver `docs/legado/gdd-fase1.md`).
- **08/12/2026:** Rafael define o GTA2 como referência. O jogo vira sandbox. Protótipo v0.1 da cidade.
- **08/12/2026, primeiras impressões do Rafael na v0.1:** carro rápido demais (quer nível de aprendiz, ficando mais rápido com a evolução), o mapa deve girar em vez do carro, volante no canto esquerdo com a tela deitada, zoom atrelado à velocidade. Tudo feito na v0.2.
