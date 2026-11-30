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
  por isso que o conjunto vai num widget em vez de numa tabela de markdown.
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

## O que o desenho nunca faz

- **nenhuma linha de total, nenhuma contagem de "bons"**, nenhum "lidera em
  três das quatro". É a composição proibida, escrita em desenho;
- **nenhuma ordenação por parecer ou por percentil.** Ordenar por parecer é
  construir o ranking que a casa não tem. A ordem é a da camada: dimensão,
  faixa, distância, alfabeto;
- **cor nunca sozinha.** O rótulo do parecer vai escrito ao lado do chip —
  onze chips coloridos sem texto viram placar, e placar se conta;
- **nenhuma conta em JavaScript.** Percentual, diferença, média e razão
  calculados no widget são número do modelo com outra roupa, e nada na conversa
  os confere.
