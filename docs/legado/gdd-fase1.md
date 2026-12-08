# Legado: GDD da Fase 1 (resumo)

*Resumo do GDD v0.7 de 13/11/2026, quando o jogo era uma sequência de trajetos com rolagem e minijogos. O documento completo continua no projeto "Brazilian Driver" do claude.ai (`claude/gdd-fase1.md`). Aqui ficam só as decisões que valem para o sandbox.*

## Tom e referências

- A sátira bate no sistema (burocracia, regras absurdas, infraestrutura) **e** no próprio jogador, que também dá seus jeitinhos. Humor sem freio de politicamente correto, por decisão do Rafael.
- Referências: *WarioWare* e *Papers, Please* para os minijogos; Hermes e Renato e Casseta & Planeta para o humor. Desde 08/12/2026, o GTA2 é a referência principal.

## Regras para qualquer minijogo (testes de 12/11)

- Pouco texto. Se houver texto, ele fica parado na tela até o jogador ter lido e entendido a piada.
- Um gesto só, e a piada tem que ser visual.
- Precisa ter graça **e** jogabilidade. Etapa que não consegue as duas não vira minijogo.

## Exame médico

Dois protótipos foram rejeitados pelo Rafael: um questionário de verdade ou mentira (texto demais) e quatro testes rápidos ("não tem graça, não tem jogabilidade"). Proposta em aberto: virar um cartão de piada de poucos segundos (doutor no celular, carimbo, preço, paga).

## Psicotécnico: "Ligue os pontos" (v12 aprovada pelo Rafael em 13/11)

Protótipo: https://claude.ai/artifact/TEJMsQZt2kmf9U65b7HJyT

- A folha mostra pontos que sugerem, de forma inequívoca, uma bandalheira.
- Instrução no começo: passar por todos os pontos com uma linha só, sem tirar o dedo.
- O desenho óbvio também sai com uma linha só, mas está errado. O gabarito usa todos os pontos e revela outra coisa.
- Errar mostra o gabarito, "Você foi reprovado" e cobra a taxa de novo (R$ 180).
- Três folhas em rodízio; a folha errada não se repete em seguida. Uma folha certa aprova.
- O gabarito é o desenho óbvio com **uma única mudança** (um cruzamento ou um fechamento), para ser fácil de lembrar.
- Correção pela ordem em que a linha liga os pontos, em qualquer sentido, com tolerância para traço torto.

| Pontos sugerem | Gabarito | A única mudança |
|---|---|---|
| Pênis com escroto (21 pontos) | Tesoura | Cruzar na base: cada bola liga na haste do lado oposto |
| Par de seios (17 pontos) | Morcego | Contornar por fora e voltar por dentro, passando pelos mamilos e pelo ponto do meio |
| Bunda (15 pontos, os mesmos dos seios sem os mamilos) | Óculos escuros de gatinho | Contornar por fora e ligar as duas pontas de cima ao ponto mais alto do meio |

**Lições:** pontos desenhados pelo Claude não convenceram; os do Rafael (rabisco à mão) resolveram na primeira. Para folhas novas, pedir um rabisco a ele. O gabarito precisa de uma silhueta reconhecível na revelação. Descartados: cata-ventos, peixe, cobra, saco de dinheiro, bigode, gravata-borboleta, dente.

## Trajeto da provisória (v1 a v5, 11 a 13/11)

- **Ritmo:** o jogo precisa ser rápido. Eventos quase na velocidade da troca de faixa, arrancada e freada fortes, paradas curtas.
- **Pedidos do Rafael em 13/11:** tirar a blitz do bafômetro; pedestre atropelado sai voando e encerra a partida; motoboy; carro oficial com sirene vindo por trás (achou curto demais o tempo de reação, precisa de aviso); resolução do kit de primeiros socorros obrigando a parar na farmácia; o cavalo da carroça também pode ser atropelado; trocar o caramelo por umas três galinhas que aparecem em momentos diferentes; talvez tráfego, com o carro oficial cortando a frente.
- **Protesto dos desocupados** (genérico, sem bandeira nem sigla): extintor contra pneus queimando ou desvio pelo GPS.

## Monetização (proposta)

- Gratuito, sem anúncios forçados.
- Anúncio recompensado como piada: "Assista a um anúncio para recorrer da multa".
- Compra opcional "Despachante": pula uma etapa da burocracia.

## Decisões técnicas da época

- Engine final: Godot. **Reaberto em 08/12** (ver `docs/GDD.md`).
- Publicação: Play Store primeiro.
