# Desenho na conversa — a forma, e quando o parecer entra

Vale para **todo** desenho da conversa: barra, linha, tabela, painel. A forma é
uma só, para o analista não ter de reaprender a ler a cada camada. Pedido do
analista em 2026-11-30, depois de ele atravessar um turno em que o valor com o
parecer estava numa tabela de markdown e a posição no percentil num gráfico
separado — e ele teve de ir e voltar na conversa para montar uma linha na
cabeça.

Esta referência não cria regra de número. Todas as travas de
`## Como mostrar número na conversa` continuam valendo: só entra valor que saiu
de script **nesta sessão**, nenhuma conta dentro do widget, nenhuma ordenação
que vire ranking de qualidade, e a fonte vai no texto que acompanha.

## A forma

Toda linha de desenho tem as mesmas quatro partes, nesta ordem:

```
<rótulo do que é>   <valor com unidade>   <o referente, quando existe>
[────── a posição, desenhada ──────┊──]          <chip do parecer>
<a meia linha que diz o que aquilo significa>
```

- **rótulo** — o nome do indicador, da faixa, da categoria. Nunca uma sigla
  solta.
- **valor** — formatado, com unidade. Arredondar e formatar é o único cálculo
  permitido dentro do widget.
- **referente** — a mediana nacional, o benchmark do canal, o anel maior, o
  teto. Quando não há referente, o campo não aparece: inventar um é pior que
  não ter.
- **a posição desenhada** — a barra. É ela que markdown não consegue fazer, e é
  por isso que o painel existe. Onde não há posição a desenhar, a forma é a
  **tabela desenhada** da seção `## A tabela desenhada`, não a barra.
- **chip do parecer** — só quando cabe. A próxima seção é inteira sobre isso.
- **a meia linha** — o porquê da direção, ou o que a camada quer dizer. O
  desenho substitui o despejo de números, nunca a leitura.

**As dimensões ficam separadas, com o nome de cada uma.** Lista corrida de doze
linhas convida à varredura, e varredura vira contagem.

## Quando o chip entra, e quando não entra

O parecer **não é enfeite que cabe em qualquer número**. Ele exige as duas
coisas ao mesmo tempo:

1. **direção declarada** na tabela da casa
   (`.claude/skills/analise-regiao-farmarcas/scripts/_parecer.py`, dict
   `DIRECAO` — 22 indicadores em 2026-11-30); e
2. **um referente coerente** — percentil nacional, município, UF, anel maior.

| Caso | Chip |
|---|---|
| indicador com direção e referente | **Bom · Na média · Ruim · Ambíguo**, pelo que o script devolver |
| indicador sem direção na tabela | **Sem referência**, e a meia linha diz por que não tem |
| número sem referente nenhum (uma série no tempo, uma contagem) | **sem chip** |
| a linha do desenho **é um lugar** — praça, cidade, município, concorrente | **sem chip, sem exceção** |

**A última linha é a que mais importa.** Pôr chip numa barra cujo rótulo é uma
praça não é dar parecer sobre um indicador: é dar parecer sobre o lugar. É a
régua de viabilidade com outro nome, e ela pertence ao produto e tem dono. A
conferência reprova as formas escritas disso no documento; **na conversa não há
verificador nenhum**, e por isso esta regra é a única desta referência que não
tem caso de borda.

**O rótulo é do script, nunca seu.** Indicador fora da tabela sai "Sem
referência" mesmo quando a direção parece óbvia. Direção nova entra na tabela
por decisão do PM, não no meio de um desenho.

## O que desenhar em cada camada

Levantado sobre os dossiês do repositório em 2026-11-30. A coluna do chip já
está cruzada com `DIRECAO` — não a reinterprete no meio da conversa.

| Camada (script) | Desenho | Chip |
|---|---|---|
| percentis do município + saturação (`contexto_municipio.py`) | painel | **sim** — renda, IPC, PIB per capita, IFDM e habitantes por farmácia estão na tabela |
| perfil por cidade (`alternativas.py --perfil-municipios`) | painel, por dimensão | **sim** |
| faixas de faturamento dos concorrentes (`raio_concorrencia.py`) | barras: lojas por faixa | não — é distribuição do parque, não indicador |
| mercado por canal (`raio_concorrencia.py`) | barras: lojas e R$ por loja | não — canal não tem direção; a comparação com o benchmark vira frase |
| concorrentes por rede (`raio_concorrencia.py`) | tabela das maiores | não |
| geradores de fluxo (`pois_no_raio.py`) | barras de distância por categoria | não — distância a um gerador depende do formato |
| preço médio do brick (`mercado_brick.py`) | frase com a comparação | **sim** — `preco_medio_brick`, e a direção depende do modelo |
| crescimento do mercado da UTC (`mercado_utc.py`) | frase, ou linha se houver série | **sim** — `crescimento_mercado_utc` |
| praças alternativas (`alternativas.py`) | tabela, por distância | **nunca** — a linha é um lugar |
| split do potencial (`raio_setores.py`) | frase | — dois números não são gráfico |
| lojas da rede na cidade (`zoneamento.py`) | frase | — contagem |

Camada que não está nesta tabela: decida pela regra da seção anterior, e na
dúvida **não** ponha chip. Chip a menos é uma pergunta do analista; chip a mais
é um juízo que ninguém autorizou.

## A tabela desenhada

Decisão do analista de Expansão em 2026-12-02. **Toda** tabela da conversa é
desenhada no widget; markdown solto na resposta saiu. O motivo não é estética:
num turno que mistura painel desenhado e tabela crua, a crua é lida como
rascunho, e a Fase C mistura os dois por construção.

**E não é a tabela vestindo a pele do painel: é o painel.** Pedido do analista
em 2026-12-02, depois de ver a primeira versão — grade com bordas, linhas
apertadas, números soltos à direita. A forma da conversa é **uma só**, a da
linha do painel, e a tabela é essa linha repetida. Toda linha que tem
**magnitude** — distância, contagem, receita, participação — ganha a **barra**,
proporcional à maior linha daquele bloco. Não é enfeite: é o que faz "37,4 km"
e "54,3 km" serem comparáveis de relance, que é exatamente o que uma coluna de
números alinhados não entrega.

| Onde | Forma |
|---|---|
| linha com magnitude (distância, contagem, R$, %) | rótulo + valor + **barra** + meia linha — a linha do painel |
| linha sem magnitude (situação, canal, categoria) | rótulo + valor, sem barra, na mesma hierarquia |
| bloco | título do bloco em 13 px `--text-secondary`, hairline embaixo, e meia linha de leitura no fim do bloco — nunca por linha |

A barra de uma tabela **não é a barra de percentil**: ali a escala é 0–100 e o
traço marca a mediana; aqui a escala é a maior linha do próprio bloco, e **não
há traço de referente**, porque não há referente — é composição, não posição.
Dizer "a maior do bloco" não cria ranking de qualidade: a ordem continua sendo
a da camada.

Os detalhes de pele, que valem onde a grade ainda existir:

| Parte | Como |
|---|---|
| cabeçalho | 13 px, `var(--text-secondary)`, sentence case, sem fundo |
| linha | separada por `0.5px solid var(--border)`, sem zebra, sem fundo por linha |
| rótulo | à esquerda, `var(--text-primary)`, 14 px |
| número | à direita, 14 px, tabular — unidade junto do valor, nunca no cabeçalho só |
| chip | só onde a seção anterior permite; **linha cujo rótulo é um lugar nunca tem chip** |
| meia linha | abaixo da tabela, `var(--text-secondary)` 13 px — a leitura continua ao lado do desenho |

**As três travas que markdown dava de graça e agora são suas:**

1. **largura de coluna explícita** (`table-layout: fixed` com `width` em cada
   coluna). Sem isso a tabela estoura os 680 px do quadro na horizontal, e não
   há rolagem que salve;
2. **no máximo cinco colunas.** Mais que isso, parta em duas tabelas ou corte
   coluna — nenhuma tabela da casa precisa de oito;
3. **nenhum identificador de base no corpo** — CNPJ, código IBGE, código de
   brick, id de UTC. É o que o analista mais gostaria de copiar e o que o
   widget mais dificulta copiar; ele vive na saída do script, onde sempre
   viveu, e a regra da casa já o mantinha fora do relatório.

## O que o desenho nunca faz

- **nenhuma linha de total, nenhuma contagem de "bons"**, nenhum "lidera em
  três das quatro". É a composição proibida, escrita em desenho;
- **nenhuma ordenação por parecer ou por percentil.** Ordenar por parecer é
  construir o ranking que a casa não tem. A ordem é a da camada: dimensão,
  faixa, distância, alfabeto;
- **cor nunca sozinha.** O rótulo do parecer vai escrito ao lado do chip —
  onze chips coloridos sem texto viram placar, e placar se conta;
- **cor sem legenda dentro do desenho não entra.** Pedido do analista em
  2026-12-02, depois de atravessar um bloco em que havia barra laranja, barra
  cinza e barra azul sem nada dizendo o que cada uma queria dizer. Se o desenho
  tem **mais de uma cor de barra**, ele traz uma **legenda no próprio widget** —
  um quadradinho da cor mais a palavra, acima do bloco —, e não a explicação
  escondida na meia linha embaixo. A meia linha diz o que a camada significa; a
  legenda diz o que a cor é. São coisas diferentes e as duas são obrigatórias.
  Desenho de uma cor só não precisa de legenda, e é o caso mais comum;
- **uma cor codifica UMA dimensão, nunca duas.** No mesmo bloco não se usa
  laranja para "está no raio" e azul para "é do grupo": são duas perguntas, e o
  leitor não tem como saber qual delas a cor está respondendo. Escolha a
  dimensão que o bloco existe para mostrar, pinte só ela — uma cor de destaque
  contra cinza — e deixe a outra no texto da linha. Foi o defeito medido em
  2026-12-02, na régua de canal;
- **nenhuma conta em JavaScript.** Percentual, diferença, média e razão
  calculados no widget são número do modelo com outra roupa, e nada na conversa
  os confere.
