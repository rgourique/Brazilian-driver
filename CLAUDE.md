# Brazilian Driver: instruções para o Claude

Jogo satírico estilo GTA2 (cidade aberta vista de cima) sobre as idiossincrasias brasileiras. Dono: Rafael (rgourique). Ele joga no celular e dá retorno em português.

## Onde está cada coisa

- `docs/GDD.md`: design atual (formato sandbox). Leia antes de mexer no jogo.
- `docs/banco-de-piadas.md`: todas as ideias. Marque [S] no que for implementado.
- `docs/legado/gdd-fase1.md`: decisões da fase de trajetos (psicotécnico v12, regras dos minijogos, pedidos do Rafael).
- `BACKLOG.md`: o que fazer a seguir, em ordem. Sessões agendadas pegam o primeiro item aberto.
- `game/index.html`: protótipo jogável, um arquivo só, sem dependências.

## Regras do projeto

- Tom: a sátira bate no sistema **e** no próprio jogador. Humor sem freio de politicamente correto, por decisão do Rafael, mas instituições e grupos sempre genéricos (sem nomes, siglas, rostos ou casos reais). Nada de violência explícita, drogas ou armas glorificadas.
- Pouco texto na tela; a piada tem que ser visual. Texto que aparecer precisa dar tempo de ler.
- Ritmo rápido: arrancada e freada fortes, eventos frequentes, paradas curtas.
- Toda decisão de gosto (o que tem graça, o que fica) é do Rafael. Proponha, não decida.

## Como trabalhar

1. Pegue o primeiro item aberto do `BACKLOG.md`. Um item por sessão, bem feito.
2. Teste no Chrome sem tela (Playwright): carregar sem erros no console, rodar milhares de quadros com entradas aleatórias sem NaN, tirar screenshot em 844×390 (celular deitado).
3. Suba a versão (`VERSION` no topo do script) e registre em `docs/CHANGELOG.md` o que mudou, em linguagem de jogador.
4. Commit em português, push direto na `main`.
5. Republique o artifact do protótipo (slug `177b4379-88f2-485e-b870-63397a536f47`) com o novo `game/index.html`.
6. Marque o item como feito no backlog, com a data.
