# Brazilian Driver: Banco de Piadas

*Iniciado em 12/11/2026. Aqui entra tudo, sem filtro de viabilidade. Quem decide o que vai para o jogo são os testes. Cópia do doc do projeto no claude.ai; esta versão no repo é a de referência para o desenvolvimento.*

**Como usar:** despeje ideias na seção certa, em uma linha. Marque com **[T]** o que já foi testado e fez rir, e com **[X]** o que foi testado e passou batido. Marque com **[S]** o que já está implementado no sandbox.

**Etiquetas de uso:** (obs) obstáculo/sistema da cidade · (mini) minijogo · (texto) placa, fala ou tela · (regra) mecânica · (F2/F3) guardado para arcos futuros

---

## 1. Ruas e infraestrutura

- Buraco com nome, idade e festa de aniversário organizada pelos moradores (obs) [S: nome e idade]
- Buraco com um galho e um pneu dentro servindo de sinalização (obs) [S]
- Morador que plantou uma bananeira no buraco (obs)
- Remendo de asfalto que vira lombada; lombada que afunda e vira buraco (obs)
- Asfalto novo só até a casa do vereador (obs, texto)
- Operação tapa-buraco que só acontece em ano de eleição (regra: o mapa melhora por uma partida e piora em seguida)
- Recapearam a rua e uma semana depois a companhia de água abriu de novo (obs)
- Tampa de bueiro roubada; tampa de bueiro 15 cm acima do asfalto; tampa 15 cm abaixo (obs)
- Quebra-molas sem pintura, em sequência, e o quebra-molas clandestino feito pelo morador com cimento e raiva (obs) [S: sem pintura]
- Poste no meio da pista porque alargaram a rua e ninguém tirou o poste (obs)
- Fiação pendurada na altura do para-brisa (obs)
- Semáforo apagado depois de qualquer chuva; semáforo piscando amarelo desde 2019 (obs)
- Semáforo de três tempos em cruzamento vazio às 3 da manhã: parar é pedir pra ser assaltado, passar é multa (regra de dilema)
- Enchente anual "imprevisível" no mesmo lugar, todo verão (obs, texto: "chuva atípica pelo 14º ano seguido")
- Ponte que liga nada a lugar nenhum; viaduto inaugurado pela metade (cenário)
- Obra com placa: "Prazo: 180 dias. Início: 2011" (texto)
- Obra inaugurada três vezes por três prefeitos diferentes (texto)
- Ciclovia que termina num muro, num poste ou num ponto de ônibus (obs, bike)
- Calçada tomada por mesa de bar, carro estacionado e entulho; o pedestre anda na pista (obs)
- Rua que muda de nome a cada quadra e de mão a cada mês (regra com GPS)
- Rua de terra que o GPS jura ser avenida (obs)
- Pedágio a cada 30 km em estrada esburacada (obs, custo)
- Praça de pedágio com uma cabine aberta de doze (obs)

## 2. Placas, radares e fiscalização

- Limite que despenca sem motivo: 110 → 80 → 40 → 20 (obs) [S]
- Placa escondida atrás de árvore, de outdoor, de propaganda política, de outra placa (obs)
- Radar logo depois da placa, na descida (obs)
- Radar móvel dentro do mato, agente camuflado atrás do tapume (obs)
- Radar quebrado que multa todo mundo; radar quebrado que não multa ninguém, e você nunca sabe qual é qual (regra)
- "Indústria da multa": a meta mensal do agente aparece num placar na tela (texto)
- Agente que multa o carro parado no trânsito por "parar na pista" (texto)
- Multa por estacionar onde a placa foi pintada depois que você estacionou (regra)
- Zona azul sem parquímetro, sem vendedor de talão e com fiscal (mini)
- Guincho que leva o carro em 40 segundos, mas o pátio demora três dias pra devolver (mini) [S: guincho perseguindo com 3 estrelas]
- Pátio: diária, taxa de guincho, taxa de vistoria, e o carro volta sem o estepe (texto) [S]
- Multa que chega no endereço antigo e já vem com juros (texto)
- Recurso de multa: formulário de cinco páginas, resposta automática "indeferido" em 3 segundos (mini)
- Blitz que só para carro velho; a caminhonete de luxo passa acenando (obs)
- Blitz do bafômetro na esquina da balada; grupo de mensagens avisando onde está a blitz (regra: alerta que pode ser falso)
- "Sabe com quem está falando?": carteirada funciona para o NPC, nunca para o jogador (texto)
- Carro oficial de placa preta pelo acostamento, na contramão, com sirene, a caminho do almoço (obs) [S]
- Viatura parada em fila dupla na frente da padaria (obs)
- Lei seca: o jogador não bebeu, mas o bafômetro está sem bocal e ele espera uma hora (obs)

## 3. Fauna motorizada

- Motoboy no corredor, na calçada, na contramão, e a culpa do retrovisor quebrado é sua (obs)
- Moto com pai, mãe, duas crianças, um cachorro e um botijão (obs)
- Moto com escada, vidro ou porta de geladeira atravessada (obs)
- Motorista que liga o pisca-alerta e ganha o direito de parar em qualquer lugar (obs)
- Fila dupla na porta da escola: "é rapidinho" (obs)
- Tiozão a 40 km/h na faixa da esquerda, convicto (obs)
- O que cola na traseira piscando farol alto (obs)
- O que nunca usa seta; o que usa seta para um lado e vira para o outro (obs)
- O que acelera quando você dá seta pra entrar (obs)
- Fila do retorno: os espertos furam pela direita. O jogador pode furar também, e leva buzinada e xingamento (regra de jeitinho)
- Acostamento como terceira faixa no feriadão (regra de jeitinho, com risco de multa)
- Ônibus que fecha sem olhar porque é maior (obs)
- Ônibus que para no meio da pista, fora do ponto (obs)
- Van de lotação parando a cada 20 metros (obs)
- Caminhão de mudança com sofá amarrado com barbante (obs: sofá cai)
- Caminhão soltando brita no seu para-brisa (obs, custo)
- Caminhão tombado com carga de cerveja e a população "ajudando" (obs, evento)
- Kombi do ovo, carro da pamonha, caminhão do gás com musiquinha (obs, som)
- Carro de som de candidato a 5 km/h ocupando duas faixas (obs)
- Paredão de som abrindo o porta-malas no posto de gasolina (obs, som)
- Carro rebaixado que atravessa o quebra-molas na diagonal, em câmera lenta (obs)
- Carro com neon, aerofólio e três parcelas atrasadas (texto)
- SUV gigante dirigido com uma mão, celular na outra, ocupando duas vagas (obs)
- Motorista de aplicativo que para onde o passageiro está, e o passageiro está no meio da avenida (obs)
- Carroça, charrete, cavalo solto, boi na pista (obs)
- Carreata, passeata, procissão, enterro, trio elétrico, bloco fora de época (obs: bloqueio total)
- Corrida de rua no domingo fechando a única saída do bairro (obs)
- Acidente na outra pista e todo mundo freando pra olhar e filmar (obs)
- Buzina 0,2 segundo depois de o sinal abrir (som)

## 4. Pedestres, bichos e vendedores

- Pedestre no celular atravessando fora da faixa, a 10 metros da passarela vazia (obs) [S]
- Pedestre que para no meio da rua pra decidir se atravessa (obs)
- Vira-lata caramelo dono da rua, dormindo no asfalto quente (obs: não sai, você desvia). *No trajeto, o Rafael trocou o caramelo por galinhas (13/11).*
- Galinhas em bando atravessando em momentos diferentes (obs) [S]
- Matilha que só corre atrás de moto e de bike (obs, bike)
- Galinha, pato, capivara, urubu no lixo (obs)
- Vendedor de sinal: bala, pano de prato, carregador que não funciona, água (regra: comprar dá bônus pequeno e atrasa)
- Malabarista de semáforo que termina o número depois que o sinal abriu (obs)
- Limpador de para-brisa que limpa mesmo você dizendo que não (custo)
- Flanelinha: "tá bem cuidado aí, doutor". Não pagar tem consequência (regra, custo)
- Panfleteiro enfiando folheto pela janela (obs)
- Criança empinando pipa com cerol na avenida (obs)
- Pelada na rua: o jogo para, o carro passa, o jogo volta, e sempre tem uma bola a mais (obs)

## 5. Autoescola e Detran

- Exame de vista: "consegue ler?" "Não." "Aprovado, próximo." (mini)
- Médico que carimba sem levantar os olhos do celular (mini)
- Exame médico de 40 segundos que custa meio salário (texto)
- Psicotécnico: ligue os pontos (v12 aprovada, ver `docs/legado/gdd-fase1.md`) (mini)
- Psicólogo que avalia sua personalidade pela força do lápis (texto)
- Biometria que não lê seu dedo: "esfrega na testa e tenta de novo" (mini)
- Foto da carteira: o flash dispara sempre no pior momento, e é essa que fica por dez anos (mini)
- Aula teórica: o instrutor liga um vídeo de 1997 e sai da sala (mini)
- Presença por biometria numa aula em que ninguém aprende nada (mini: ficar acordado)
- Prova teórica com perguntas que ninguém usa: valor da multa em unidade fiscal extinta, distância exata do triângulo (mini)
- Colega que passa cola errada (regra de jeitinho)
- Simulador travado, tela azul, mas as horas contam (mini)
- Carro da autoescola: embreagem no fim, volante torto, cheiro de cigarro (obs)
- Instrutor no celular, instrutor dormindo, instrutor mandando passar na padaria pra ele (mini)
- Macete da baliza: "quando o cone sumir no adesivo do vidro, vira tudo". Na prova é outro carro, sem o adesivo (mini)
- Examinador que reprova por "insegurança", "excesso de segurança" e "olhou demais no retrovisor" (texto)
- Reprovado porque o carro morreu; o carro morre sozinho (mini)
- "Tem um jeito de garantir a aprovação...": a caixinha oferecida pela autoescola. Pagar funciona, mas às vezes cai a fiscalização e você perde tudo (regra de jeitinho)
- Remarcação da prova: próxima vaga daqui a 47 dias (texto)
- Taxa de reteste, taxa de aluguel do carro pra prova, taxa de emissão, taxa da taxa (custo)
- Carteira definitiva: chega pelo correio. O correio está em greve (texto)

## 6. Repartição, cartório e burocracia

- "O sistema caiu." (regra: evento aleatório que zera a fila)
- "Só com a Marlene, e a Marlene está de férias." (texto)
- "Faltou um documento." Sempre um, sempre outro (mini estilo Papers, Please ao contrário: o jogador é a vítima)
- "Volte amanhã." (texto)
- Senha 847; painel chamando a 012; três guichês, um funcionando (mini)
- Atendimento das 10h às 14h30, com almoço das 11h às 13h30 (texto)
- Guichê que fecha na sua vez (mini)
- Fila para pegar a senha da fila (mini)
- Cafezinho, bolo de aniversário e amigo-secreto acontecendo atrás do vidro enquanto a fila espera (cenário)
- Paletó na cadeira: o funcionário "já volta" desde terça (cenário)
- Ponto facultativo, feriado emendado, recesso, dia do servidor, greve por reajuste (regra: calendário com mais vermelho que preto)
- Estabilidade: o pior atendente do jogo não pode ser demitido, só promovido (texto)
- Firma reconhecida, cópia autenticada, cópia autenticada da cópia (mini)
- Cartório: carimbo de R$ 80 para provar que você é você (custo)
- Comprovante de residência no seu nome, com menos de 90 dias, que você não tem porque mora com a mãe (mini)
- Site do governo que só abre num navegador de 2009 e pede para instalar um plugin (mini)
- Aplicativo oficial que pede reconhecimento facial e não reconhece sua cara (mini)
- Boleto que vence hoje e o sistema só gera amanhã (texto)
- Despachante: o único que entende o sistema, porque ajudou a complicar (compra opcional)
- Protocolo com 34 dígitos que ninguém nunca vai consultar (texto)

## 7. O custo de ter carro

- IPVA, licenciamento, seguro obrigatório que acaba, volta com outro nome e acaba de novo (regra Contran)
- Carro popular custando o preço de um apartamento, em 72 parcelas (texto)
- Metade do preço do carro é imposto; a estrada continua de terra (texto)
- Gasolina: o preço sobe durante o abastecimento (mini)
- "Completa?" "Põe vinte." (texto)
- Posto com gasolina batizada: barato, e o carro engasga três quarteirões depois (regra de jeitinho)
- Frentista empurrando aditivo, palheta, fluido e cheirinho (mini: recusar tudo)
- Mecânico: "vixe...". Orçamento que dobra depois que o carro está desmontado (mini) [S: Oficina do Vixe]
- Peça "original" de procedência duvidosa (regra de jeitinho)
- Seguro mais caro que o carro porque você mora no bairro errado (texto)
- Estacionamento de shopping: a primeira hora custa um almoço (custo)
- Lava-jato que devolve o carro com o banco em outra posição e a rádio trocada (texto)
- Estepe, macaco e som roubados com o carro trancado (evento)
- Pneu careca passando na vistoria com pneu emprestado do vizinho (regra de jeitinho)
- Insulfilm mais escuro que o permitido: protege de assalto, rende multa (dilema)

## 8. Entregador de bike

- Cliente no 10º andar sem elevador; porteiro que não deixa subir; porteiro que não deixa deixar na portaria (mini)
- Condomínio com entrada de serviço a 400 metros da entrada social (obs)
- Endereço "casa dos fundos, bater palma" (mini)
- Cliente que não atende, não desce e reclama (texto)
- Gorjeta de R$ 0,50 e uma estrela (texto) [S: nas corridas de aplicativo]
- Aplicativo que muda a taxa no meio da corrida e chama de "novidade" (regra)
- Aplicativo bloqueia sua conta sem explicar; o suporte é um robô (mini)
- Restaurante que demora 40 minutos e o atraso conta pra você (regra)
- Pedido com refrigerante de 2 litros e sopa, na mochila, em rua de paralelepípedo (obs)
- Chuva: a demanda triplica, o valor não (regra)
- Porta de carro abrindo na sua frente (obs)
- Corrente da bike caindo na subida (obs)
- Bike trancada com dois cadeados: levaram a roda da frente (evento)
- Pedido que é assalto: "perdeu a bike e o celular, volte amanhã" (evento caricato)

## 9. "NOVA RESOLUÇÃO DO CONTRAN!"

Regras que entram no meio da partida. Algumas já existiram de verdade, o que é a melhor parte.

- Kit de primeiros socorros obrigatório: todo mundo compra. Revogado. (regra) [S]
- Extintor obrigatório, depois facultativo, depois de outro tipo (regra) [S]
- Farol baixo de dia (regra) [S]
- Simulador obrigatório, depois opcional, depois ninguém sabe (regra)
- Placa nova: troque a sua. Modelo novo da placa nova: troque de novo (regra, custo)
- Adesivo obrigatório no para-brisa, proibido na semana seguinte por atrapalhar a visão (regra)
- Cadeirinha, assento de elevação, banquinho: muda conforme a idade, o peso e a lua (regra)
- Rodízio de placas: hoje não circula final 3. Amanhã, final 3 e 4. Depois, só quem tem final 3 (regra)
- Inventadas: colete refletivo para o cachorro; buzina só em dó maior; curso de reciclagem para quem nunca foi multado; taxa de uso do acostamento que você não pode usar
- Toda resolução nova vem com um produto que só uma empresa vende (texto)
- Resolução suspensa por liminar, liminar cassada, resolução volta, tudo na mesma partida (regra)

## 10. Política (genérica, de todos os lados)

- Vereador que inaugura quebra-molas com fita, banda e discurso (cenário)
- Placa da obra maior que a obra (cenário)
- Santinho forrando o chão no dia da eleição: pista escorregadia (obs)
- Cavalete de candidato tapando a placa de pare (obs)
- Candidato que promete asfalto há seis eleições na mesma rua de terra (texto)
- Político que grava vídeo indignado dentro do buraco e vai embora sem tapar (obs)
- Deputado que muda de partido mais rápido que você muda de faixa (texto)
- Comitiva oficial fechando a avenida para um almoço (obs)
- Verba da pavimentação que virou praça, que virou estátua, que virou nada (texto)
- Nome de rua: todo beco homenageia o pai de algum prefeito (texto)
- Promessa de campanha como power-up que desaparece ao ser coletado (regra)
- CPI do buraco: dura dois anos, conclui que o buraco existe (texto)

## 11. Judiciário, serviço público, escola e cultura

**Judiciário**
- Seu recurso de multa: julgamento previsto para 2041 (texto)
- "Pedido de vista": o processo some dentro de uma gaveta e reaparece prescrito (mini)
- Recesso, férias de 60 dias, feriado forense: o fórum abre nos intervalos (texto)
- Auxílio-moradia, auxílio-paletó, auxílio-livro, auxílio-auxílio: contracheque com mais penduricalho que árvore de Natal (texto)
- Punição máxima para autoridade que apronta: aposentadoria com salário integral (texto)
- Filho, sobrinho e afilhado, todos trabalhando no mesmo gabinete por pura coincidência (cenário)
- Liminar de madrugada para quem tem advogado caro; fila de dez anos para quem não tem (regra F3)
- Sentença com 90 páginas em latim para dizer "indefiro" (texto)

**Serviço público**
- Supersalário acima do teto, graças a verbas que "não contam" (texto)
- Carro oficial, motorista, combustível e a reclamação de que o trânsito está ruim (obs)
- Concurseiro: estuda oito anos para nunca mais precisar estudar (texto F3)
- Hospital público: senha de trânsito parece rápida perto dessa (F3)

**Escola (liga com a faixa escolar de 30 km/h)**
- Faixa escolar valendo na frente de escola fechada por greve, férias, conselho de classe, dedetização (obs)
- Aprovação automática: o aluno passa de ano sem saber ler a placa de pare (texto)
- Professor que passa filme, aluno que finge assistir, diretor que finge não ver (cenário)
- Merenda: a verba era para carne, chegou biscoito (texto)
- Escola sem papel higiênico, mas com lousa digital que ninguém sabe ligar (cenário)
- O futuro motorista que não entende a prova teórica porque nunca precisou ler uma pergunta até o fim (texto)

**Cultura e artistas**
- Show "gratuito" na praça: cachê milionário pago pela prefeitura de uma cidade sem esgoto. O show fecha a avenida (obs)
- Artista que discursa sobre desigualdade do camarote, entre um edital e outro (texto)
- Filme nacional financiado com dinheiro público, visto por 300 pessoas, 200 delas da equipe (texto)
- Influenciador gravando dancinha no meio do cruzamento (obs)
- Coach vendendo curso "fique rico dirigindo" no outdoor que tapa a placa de limite (obs)
- Celebridade com carteira suspensa dirigindo normalmente, enquanto a sua some por um farol queimado (texto)

## 12. O jeitinho do próprio jogador

O jogo oferece o atalho errado, e o jogador escolhe. Cada um tem vantagem imediata e risco.

- Molhar a mão do guarda: funciona quase sempre; quando não funciona, a corregedoria dobra a multa (regra) [S]
- Passar os pontos da multa para a avó, que não dirige desde 1987 (regra)
- Mentir no exame médico (regra)
- Furar a fila do retorno, andar pelo acostamento, estacionar na vaga de idoso "só um minutinho" (regra)
- Frear só na frente do radar e acelerar depois (regra: funciona, até aparecer o radar de velocidade média)
- Aplicativo que avisa onde tem radar e blitz (regra)
- Parar em cima da faixa de pedestre; avançar no amarelo "que ainda dava" (regra)
- "Conhecer alguém lá dentro" do Detran (regra)
- Atestado médico comprado para faltar ao trabalho e ir fazer a prova (F3)
- Comprar a peça barata, a gasolina barata, o pneu remoldado (regra)
- Reclamar da corrupção na fila enquanto tenta furar a fila (texto: a piada-síntese do jogo)

## 13. Textos soltos: placas, para-choques e telas

- Para-choque de caminhão: "Não tenho tudo que amo, mas devo tudo que tenho"; "Se dirigir mal fosse crime, eu ia preso por sua causa"; "Rastreado pelo ciúme da patroa"; "Mantenha distância: nem eu sei pra onde vou"
- "Como estou dirigindo? Ligue 0800-NÃO-ATENDE"
- "Desculpe o transtorno, estamos trabalhando para você." Ninguém à vista (placa)
- "Homens trabalhando": um trabalha, cinco olham (cenário)
- "Sorria, você está sendo multado" (placa)
- "Devagar: escola." Em greve (placa)
- Tela de derrota: "Você perdeu a carteira. O Brasil não." [S]
- Tela de vitória: "Parabéns! Sua carteira chega em até 90 dias úteis."
- Tela de carregamento: "Aguarde. O sistema está fora do ar."
- Conquistas: "Cidadão de bem" (furou três filas reclamando da corrupção), "Contribuinte" (pagou dez taxas sem saber de quê), "Vó pontuada" (transferiu 20 pontos)

## 14. Estacionamento de ideias para as Fases 2 e 3

- Baile com paredão às 3 da manhã ao lado da sua janela, véspera da prova (F2)
- GPS manda entrar na rua errada; todo mundo na esquina avisa "volta, volta" (F2, caricato)
- Primeiro encontro: ela pergunta "você tem carro?" (F2)
- Sogro que avalia você pelo carro; cunhado que pede carona todo dia (F2)
- Motel com fila no Dia dos Namorados e trânsito na saída (F2)
- Entrevista de emprego: "exigimos carro próprio, cinco anos de experiência e disposição". Salário: um tanque e meio (F3)
- Vale-transporte que não cobre a volta (F3)
- Chefe que marca reunião às 18h de sexta em véspera de feriado (F3)
- Salário cai dia 5; IPVA, seguro, parcela e multa vencem dia 4 (F3)
- Décimo terceiro que já nasce gasto em IPVA de janeiro (F3)
