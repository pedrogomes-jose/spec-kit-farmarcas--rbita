---
name: analise-regiao-farmarcas
description: Monta o dossiê de uma região para análise de ponto de farmácia da Farmarcas e entrega um relatório HTML no layout do relatório de viabilidade do Órbita — população na área, renda média, densidade, potencial de consumo com split entre Medicamentos e Higiene/Beleza/Nutrição, preço médio no brick, microterritório e concorrência, geradores de fluxo no entorno e praças alternativas — aplicando antes o gate de zoneamento (regras oficiais de expansão), sem pontuar o ponto mas com o parecer de cada número (bom ou ruim contra o seu referente), e com uma seção de perguntas para o analista levar ao empresário. Pergunta sempre se o solicitante é empresário novo ou já associado, porque isso muda a leitura de canibalização. Use quando o usuário pedir o roteiro direto, já sabendo o que quer — 'gera o dossiê completo de X', 'roda a análise desse endereço', 'quero o relatório de viabilidade desse ponto', 'faz o dossiê desse ponto', 'monta o relatório dessa região', ou fornecer um endereço/coordenada pedindo o relatório pronto, sem conversa. Do NOT use para calcular ou reproduzir o score de viabilidade 0–20 do produto → o dossiê não pontua, por decisão de produto; do NOT use para escrever cards do board SQO → use /orbita-user-stories; do NOT use para discovery de produto → use /product-discovery; do NOT use para escolher fornecedor de dado de mercado → use o subagente estrategista-fontes-dados; do NOT use quando o pedido for pelo dossiê 'enxuto', 'curto' ou 'sem as fontes' → use /analise-regiao-farmarcas-enxuto; do NOT use quando o pedido for exploratório ou conversacional ('vamos olhar essa região', 'vale abrir aqui?', 'me ajuda a analisar esse ponto', 'onde eu deveria olhar?') → use /orbita.
---

# Dossiê de região — Farmarcas

Entrega o que a região **é**, para que o analista de Expansão gaste o tempo dele
decidindo, não coletando. Substitui a coleta manual de camadas descrita em
`docs/confluence/2025/orbita-descoberta-analise-pontos.md:161`.

Referências (ler quando indicado):
- `references/zoneamento-e-perfil.md` — regras oficiais de zoneamento e o que o perfil do solicitante muda. **Steps 1 e 2.**
- `references/indicadores-do-relatorio.md` — fonte, fórmula e unidade de cada indicador do relatório. **Steps 3 e 6.**
- `references/bases-orbita.md` — o que existe mesmo no dump e o que não existe. **Step 0/3.**
- `references/lentes-do-dossie.md` — as 4 lentes no quadrante SWOT, a anatomia do item, a confiança como critério de entrada, o tier. **Step 4.**
- `references/benchmarks.md` — contra o que comparar. **Step 4.**
- `references/limites-e-vieses.md` — o que o dado não diz. **Step 5, obrigatório.**
- `references/modelo-de-dossie.md` — estrutura do entregável. **Step 6.**
- `references/bloco-apurado-e-nao-impresso.md` — bloco que o script devolve e o
  gerador não imprime: a família de defeito que a conferência mecânica não pega.
  **Ler antes de mexer em `montar_relatorio.py` ou nos scripts de apuração.**
- `references/benchmarks.md` — e o que NUNCA serve de referência.

## Critical

- **Perguntar SEMPRE se o solicitante é empresário novo ou já associado, E QUEM
  É O EMPRESÁRIO**, além de qual bandeira e modelo (popular/convencional) ele
  pretende. Sem o perfil o dossiê não sabe se a loja Farmarcas vizinha é
  problema ou estratégia, e não consegue aplicar o zoneamento. Sem o nome do
  empresário não dá para checar se quem se declara novo já está no cadastro com
  outra grafia — e o teto deduplica grupo por nome, não por CNPJ. O nome serve à
  apuração e nunca entra no entregável. É a primeira pergunta, não um detalhe de
  preenchimento.
- **O teto de zoneamento conta GRUPOS ECONÔMICOS, não lojas** (refinado com o PM
  em 2026-10-29). Barra a entrada de um **novo grupo** na praça — porque o que a
  regra protege é a convivência entre associados, e não há conflito onde só há um.
  Cidade com mais lojas que o número da faixa, todas do mesmo grupo, recebe
  **alerta de densidade**, nunca impedimento. Grupo sai do responsável pelo GE no
  cadastro, por nome e não por CNPJ — declare isso onde a contagem aparecer.
- **A exigência de bandeira popular na faixa de 60–120 mil também conta grupos.**
  Ela vale para o **2º grupo que entra** na praça, não para a 2ª loja contada. Loja
  adicional de grupo já presente recebe **alerta**, porque a página escreve "a 2ª
  loja" e não define esse caso.
- **O painel de perfil por cidade dá parecer por número, e não é nota.** Na
  lista de praças, cada cidade ganha indicadores com valor, **posição na
  distribuição nacional da própria camada** — o único referente que
  `references/benchmarks.md` permite — e o **parecer** de cada um (Bom / Na
  média / Ruim, Ambíguo, Sem referência), pela direção do indicador em
  `scripts/_parecer.py` — decisão do PM em 2026-11-27, que reverte a matiz única.
  O rótulo é do indicador, nunca da cidade. Não há composto, não há ordenação por
  qualidade, não há recomendação de abertura, e
  nenhum agregado é emitido: dentro de uma dimensão os indicadores podem apontar
  em direções opostas, e a média apagaria o achado. **Só entra indicador per
  capita, percentual ou razão** — total absoluto (IPC, PIB total, potencial
  anual, população, receita) transformaria as quatro dimensões num ranking de
  porte de cidade, onde a capital vence em tudo por construção. Teto: três
  indicadores por dimensão; o quarto entra substituindo, não somando.
- **A unidade do painel é o MUNICÍPIO; a da tabela de praças, a unidade
  territorial.** Nenhuma camada socioeconômica existe por UTC, então uma linha
  por praça repetiria valores idênticos em todas as regiões da mesma cidade e
  sugeriria que foram avaliadas separadamente — é o defeito já corrigido para a
  taxa de captura, quando Natal aparecia capturando 19%, 12%, 8% e 5% em
  bairros diferentes. A mesma cidade aparece uma vez num bloco e várias no
  outro, e o documento diz por quê.
- **O grupo econômico é contado pelo IDENTIFICADOR do cadastro, não pelo nome
  do responsável.** O nome é dado pessoal e quebra com grafia divergente: duas
  lojas do mesmo dono escritas de dois jeitos viravam dois grupos, e um grupo a
  mais barra um pedido que caberia. Loja ativa sem identificador conta como
  loja e não conta como grupo — a lista declara isso por praça, para que "3
  lojas, 0 grupos" não pareça erro de leitura.
- **A loja é atribuída à praça pelo endereço FISCAL, e a divergência é
  declarada.** O cadastro tem dois endereços por loja, e eles discordam: medido
  em 2026-11-25, 60 das 1.934 lojas ativas tinham cidade de Receita diferente
  da cidade do endereço popular. A contagem segue pelo fiscal, e cada cidade
  declara quantas lojas podem estar contadas na praça errada — nos dois
  sentidos, porque uma praça ganha loja que não está lá e outra perde loja que
  está.
- **Zoneamento é gate, não indicador.** Roda ANTES da análise de mercado. Se o
  veredito for `impedimento`, o dossiê **para** e devolve o impedimento com a
  regra citada. Não existe dossiê de mercado bonito que destrave um ponto que a
  regra de expansão barra.
- **Ponto barrado sai com praças alternativas — e isso NÃO é análise de mercado
  do ponto barrado.** São coisas diferentes, e confundi-las custou caro: levantar
  renda, concorrência e potencial do endereço reprovado sugere que há número a
  negociar ali, e não há — o que existe é decisão de quem é dono da regra. Listar
  praças onde a regra **não** barra não afirma nada sobre o endereço pedido: é o
  próximo passo, e sem ele o analista recebe um "não" sem caminho. O relatório de
  impedimento roda **um único** script além do gate, o de praças alternativas, com
  o filtro de disponibilidade ligado. Nenhum script de mercado do ponto.
- **Praça disponível conta GRUPOS ECONÔMICOS, nunca lojas.** Cidade com cinco
  lojas de um único dono e teto 2 **continua disponível** para um grupo novo —
  filtrar por contagem de lojas esconde justamente as praças que a lista existe
  para mostrar. E a disponibilidade depende da **bandeira pretendida**: na faixa
  de 60 a 120 mil o 2º grupo só entra com bandeira popular, então praça com um
  grupo instalado está aberta para quem pretende popular e fechada para quem
  pretende convencional. A mesma linha, duas respostas.
- **O entregável é SEMPRE HTML gerado por `montar_relatorio.py`** — dossiê
  completo e dossiê de impedimento, sem exceção. O gate decide QUAL relatório o
  script monta, não se há relatório: `veredito: impedimento` monta o relatório
  curto, sem rodar nenhum script de mercado. Markdown escrito à mão não é
  entregável — ele reabre a porta para número que o modelo formatou sozinho, que
  é exatamente o que a divisão número→script existe para fechar.
- **"Loja nossa" sai do cadastro de lojas (CNPJ + coordenada)**, nunca do nome
  de bandeira dentro da camada Concorrentes — esse dá falso positivo
  comprovado. Match por nome é suspeita a confirmar, e vai rotulada como tal.
- **Venda por loja tem TRÊS fontes, e elas não medem a mesma coisa.**
  1. **Faixa de faturamento da camada de concorrentes** — *não é medida nem
     estimativa por loja*: o campo assume **8 valores em toda a base** (verificado
     em 2026-11-06 sobre os 100.612 registros), um por faixa da régua, e o que ele
     diz é **em que faixa aquela loja caiu** — sete dos valores são o ponto médio
     da faixa e o mais baixo é o teto da faixa aberta embaixo. Está preenchido em
     menos da metade dos cadastros. A distância entre dois desses números é a
     distância entre faixas, nunca entre duas lojas, e nenhum deles é o
     faturamento de nenhum estabelecimento — escrever "mediana do faturamento dos
     vizinhos" é ler como medida o que é rótulo. Diga **faixa**: "a faixa mediana
     ocupada", "a faixa mais alta ocupada".
  2. **Régua de canal** — *medida*: receita e quantidade de PDVs por canal
     (ABRAFARMA, FEBRAFAR, associações e franquias, independentes, outras redes
     corporativas) **e por UF**, da base do instituto. A camada de concorrentes
     já classifica cada loja num rótulo que mapeia para esses canais, então toda
     loja do raio ganha um faturamento de referência, mesmo as que estão sem
     faixa preenchida. É o que **dimensiona o mercado do raio**.
  3. **Receita das lojas do grupo** — *medida*, casa por CNPJ com o cadastro e
     permite filtrar pela bandeira pretendida. É o que a **nossa** operação
     fatura numa praça assim.

  As três entram no relatório, rotuladas, e a divergência entre elas é achado,
  não erro a resolver escolhendo uma.
- **A régua de canal diz quanto uma loja MÉDIA do canal fatura naquele estado**
  — nunca quanto a farmácia da esquina vende. A base não traz dispersão dentro
  do canal: não há mínimo, máximo nem quartil por loja. Serve para dimensionar
  mercado e para situar um concorrente; não serve para afirmar o faturamento de
  um endereço. **Isso o relatório já declara por extenso** no bloco embaixo da
  tabela de canais — na lente, o que se faz é chamar o número pelo nome certo
  ("a loja média do canal independente em Minas"), nunca anexar a explicação.
- **A régua de canal mistura duas janelas.** A receita é acumulado de 12 meses
  e a contagem de PDVs é do ano corrente. Canal que abriu ou fechou muita loja
  no período sai enviesado. O viés é de segunda ordem para canal estável, e vai
  declarado no bloco que o gerador escreve embaixo da tabela de canais — não na
  lente, que já o herda ao dizer "loja média do canal".
- **Loja sem canal reconhecido vira faixa, não zero nem média.** Rede local que
  o mapeamento não conhece entra como intervalo entre o canal mais barato e o
  mais caro da UF, com a contagem declarada. Preencher com a média do raio
  inventa precisão que a base não tem.
- **MAT é acumulado de 12 meses, não de um mês.** Dividir por 12 só vale para
  loja que operou o período inteiro; loja aberta no meio aparece baixa sem ser
  pequena. Por isso o corte descarta receita anual implausível e a leitura usa
  quartis, não média.
- **Card cita a fonte na própria nota; texto não.** A consolidação no fim vale
  para a **prosa**, que se lê em ordem. O card se lê isolado, fora de ordem e
  muitas vezes é o único pedaço que alguém olha — então, quando a origem do
  número não é óbvia pelo rótulo, ela vai na nota do card. Vale para venda por
  loja, aluguel, preço por unidade e qualquer indicador vindo de base externa.
- **A nota do card leva a comparação e a fonte — nunca a chave de casamento nem
  o código do registro.** "UF: R$ 29,89 · UF + nome do município (Irati) →
  1806-PR_IRATI" é identificador de base dentro do corpo do relatório: não diz
  nada a analista nem a executivo, e anuncia "saída de robô" bem onde o problema
  a resolver é confiança no número. O que o leitor precisa saber sobre o brick —
  que **não se sabe em qual deles o ponto cai** — é lacuna obrigatória, em
  linguagem de negócio. Por qual chave duas tabelas casaram é detalhe de
  implementação e vive na saída do script. O gerador avisa quando uma nota de
  card carrega identificador de base, nome de campo, nome de script ou flag.
- **Fonte vai consolidada no fim, nunca no meio do texto.** Cada item da
  narrativa declara a sua no campo `fonte`; o relatório numera a referência no
  fim da frase e resolve todas na seção **Fontes**. Nenhum parágrafo, nota de
  card ou tabela cita fonte no corpo.
- **Fontes e parágrafos explicativos têm três modos**, no botão `--detalhes`:

  | Modo | O que o leitor vê | Quando usar |
  |---|---|---|
  | `abertos` | tudo à vista | a cópia que vai ser auditada |
  | `recolhidos` *(padrão)* | rótulo e contagem à vista, texto a um clique, tudo aberto na impressão | leitura normal |
  | `ocultos` | fora do documento, e os marcadores de referência saem junto | **não nesta skill** — é o padrão de `/analise-regiao-farmarcas-enxuto` |

  Recolher é decisão de **hierarquia visual** e não licença para escrever
  menos: a tabela de referências continua inteira e o parágrafo explicativo
  continua obrigatório em renda, potencial de consumo e geradores de fluxo. O
  rótulo visível de cada explicação é a primeira frase dela, que é onde a
  ressalva mora. **`ocultos` é diferente em natureza**: o arquivo que circula
  deixa de permitir conferir de onde veio qualquer número, então a cópia que
  for para o auditor de evidência tem de ser gerada com `abertos`. A
  procedência não se perde — ela está no JSON da narrativa e volta inteira a
  cada geração.
- **O relatório de impedimento nunca recolhe explicação.** Lá os parágrafos
  são o conteúdo, não o acompanhamento de um número: "por que o relatório
  termina aqui" e "isto não é análise de mercado deste ponto" são a mensagem
  que o entregável existe para dar.
- **O corpo do relatório não fala de ferramenta.** Nada de nome de script,
  flag de linha de comando, nome de arquivo de base ou nome de bloco de JSON no
  texto que o analista lê. A rastreabilidade não cai, muda de endereço: o corpo
  cita a **fonte de dado** ("camada Concorrentes 2025", "Censo 2022 do IBGE",
  "base de faturamento por brick da IQVIA"), e a ferramenta fica no rodapé e nos
  arquivos de origem. `montar_relatorio.py` traduz o que escapar, mas a
  narrativa já deve nascer assim.
- **Praça alternativa é ancorada no ponto pedido, nunca só na UF.** Ordenar por
  mercado absoluto devolve sempre a capital: medido em 2026-11-05, Pouso Alegre
  e Ipatinga — 390 km entre si, mesma UF — recebiam listas **idênticas**, 15 de
  15 praças, nenhuma a menos de 150 km de qualquer uma das duas. A lista era
  função do estado, não do pedido, e quem recebeu um "não" precisa de praça que
  consiga operar. Por isso toda busca de praças passa a coordenada do ponto e um
  **raio declarado**, e a tabela mostra a distância de cada linha. O raio é
  **premissa, não medida** — nenhuma fonte diz a que distância um empresário
  aceita operar —, e vai escrito no relatório com essa palavra.
- **A ordenação é por DISTÂNCIA até a âncora** (decisão do analista de Expansão
  em 2026-11-30). Antes era por mercado não atendido. Mercado não atendido é
  quantidade medida e **continua na tabela**, mas como ordem ele decidia *quem
  aparece*: o `--limite` corta 6 de 173 linhas, e mercado absoluto põe a cidade
  maior sempre no topo. Distância é a geometria do próprio pedido e não afirma
  nada sobre a praça ser boa ou ruim. O empate também não se desfaz por mercado
  — desfaz-se pelo nome, senão a ordenação por porte voltaria pela porta dos
  fundos em toda cidade com mais de uma UTC.
- **O raio é respeitado SEMPRE, e o corte do limite vai declarado.** Até
  2026-11-30 o raio se desligava sozinho abaixo de três praças disponíveis e a
  lista voltava a cobrir a UF: quem perguntou da vizinhança de uma cidade
  pequena recebia a capital, e o relatório chamava isso de "não há praça com
  mercado relevante" — frase que afirma sobre a região o que era efeito de um
  parâmetro. Agora raio curto ou vazio **é a resposta**, trocar de recorte é
  decisão de quem pergunta, e o relatório diz quantas praças do recorte ficaram
  de fora por limite de página.
- **Praça barrada APARECE na lista, marcada.** Nenhum dos três formatos passa
  mais `--so-disponiveis`. Suprimir a linha escondia o que ela tem de mais
  acionável — que a vaga está ocupada, e por quantos grupos. A linha sai com
  `disponivel_para_grupo_novo: false`, o motivo em `zoneamento` e a marca "Vaga
  ocupada" no relatório.
- **Não há piso de receita por padrão** (mesma decisão). O default era
  R$ 5.000.000 de receita de mercado da UTC, e não filtrava ruído: filtrava
  porte. Medido sobre os 5.249 municípios com UTC medida no dump, a passagem
  ia de **2,4%** dos municípios de até 5 mil habitantes a **100%** dos acima de
  200 mil. Baldim/MG, 7.574 habitantes, tinha UTC com R$ 1.844.407 e saía da
  apuração como "0 unidades territoriais no acervo". O motivo de um empresário
  querer uma praça pequena não está em base nenhuma, e a ferramenta não decide
  isso por ele. `--min-receita` continua existindo para quem quiser um piso.
- **A distância entre praças é aproximada e declarada como tal.** O acervo não
  traz coordenada de município: o polígono da UTC ficou no asset e a coluna de
  geometria do CSV guarda só a palavra "Polygon". A distância usa a **mediana**
  das coordenadas de farmácia da cidade na camada de concorrentes — mediana e
  não média, porque a camada tem registro cadastrado numa cidade com coordenada
  em outra. Serve para ordenar praças e dar ordem de grandeza, **nunca** para
  medir distância entre dois endereços.
- **Em "Onde mais olhar", cada linha é uma UTC e diz QUAL localidade é.** A
  mesma cidade pode aparecer mais de uma vez — Natal tem onze UTCs —, mas nunca
  genérica: a linha nomeia o bairro ou distrito, "Natal/RN — Cidade Nova", para
  que se saiba qual praça está sendo indicada. Cidade repetida sem localidade
  nomeada vira a mesma oportunidade listada várias vezes com números diferentes.
- **Potencial e captura são do MUNICÍPIO, e repetem nas UTCs da mesma cidade.**
  Não existe potencial por UTC nas bases, então dividir a receita de uma UTC
  pelo potencial do município inteiro dá razão sem sentido — fazia Natal
  parecer capturar 19%, 12%, 8% e 5% em bairros diferentes. A captura é
  calculada sobre a receita somada de todas as UTCs da cidade, e a coluna diz
  que é municipal.
- **"Vendas totais na região" é sempre a venda total da CIDADE do ponto** —
  nunca o raio, nunca a macrorregião. O produto soma as cidades tocadas pelo
  raio; divergimos de propósito, porque perto de divisa isso vira o mercado da
  metrópole vizinha: em São Gonçalo do Amarante/RN o raio de 5 km alcançava seis
  municípios e inflava o número em 13 vezes. A divergência vai declarada.
- **A referência de cadastro é o município do ponto**, não a cidade mais comum
  do raio. Usar a modal erra feio em divisa: 36 lojas do próprio município
  foram marcadas como "cidade divergente" porque a modal do raio era a cidade
  vizinha. Cidade diferente perto de divisa é esperado; só é suspeita quando o
  raio não alcança a cidade cadastrada.
- **Setor censitário entra rateado pela fração dentro do raio**, nunca inteiro.
  Somar o setor inteiro produz número que contradiz a densidade da própria base
  (verificado: erro de +353% contra −0,4% do rateio). Taxa não se rateia: entra
  como média ponderada pelo que ela descreve.
- **Krigagem só com as quatro portas abertas** — amostra, estrutura espacial,
  ajuste e ganho na validação cruzada — e **nunca para totais**. Recusada,
  declara o motivo e volta para o rateio por área.
- **A unidade do campo nunca se adivinha.** As colunas `%` das bases setoriais
  guardam **fração de 0 a 1**: verticalização 0,56 é 56%. `fatMedio` é **mensal**
  — está no código do produto, não no dump — e é **rótulo de faixa**, não valor
  da loja: oito valores em toda a base.
  Na dúvida, conferir em `references/indicadores-do-relatorio.md`, nunca inferir
  pelo tamanho do número.
- **Um dossiê nunca se apoia em outro.** Nada de "mais que o ponto analisado
  antes", "ao contrário daquela praça", "o dobro do que vimos em X". Cada
  dossiê é lido isolado, por quem pode nunca ter visto o outro — e comparar
  dois pontos específicos não é referência, é anedota: dois casos não formam
  distribuição. Referente válido é a **distribuição**: percentil nacional,
  mediana da base, distribuição nacional da própria camada, ou o próprio
  município — nunca o histórico de análises, que não entra no dossiê.
  Isso inclui o Centro de Franca/SP, que não serve de comparação em situação
  nenhuma — ele aparece nas referências apenas como caso de erro de dado.
- **População flutuante não existe** em fonte alguma — nem nas 57 bases, nem no
  código, nem em API pública. Entra como lacuna, nunca como estimativa.
- **Área de venda, aluguel e custo de ocupação só com régua informada** — e, sem
  ela, o card **não aparece**. Nenhum dos três tem fonte: área de venda depende
  de um R$/m² de faturamento que o analista forneça, e aluguel comercial por
  município não existe em fonte pública. Vazios, eles saíam como três cards de
  destaque em sequência dizendo "—", gastando a faixa de maior atenção do
  relatório para informar que não há informação. Cada um volta inteiro no
  momento em que o valor é informado.
- **O dossiê NÃO pontua.** Nada de score, nota, percentual de viabilidade,
  "recomendado" ou "aprovado". A régua 0–20 tem dono (os executivos da
  Farmarcas) e vive no produto; duplicá-la cria dois números divergentes para a
  mesma pergunta e piora a desconfiança que originou o Órbita.
- **Mas todo número com referente tem PARECER** (decisão do PM em 2026-11-27).
  "Percentil 28" não diz ao analista se é bom ou ruim — e a resposta depende do
  indicador. Cada número comparado a um referente (percentil nacional,
  município, UF, anel maior) sai com **Bom**, **Na média**, **Ruim** (possível
  dificuldade), **Ambíguo** ou **Sem referência**, pela tabela de direção de
  `scripts/_parecer.py`, com corte por tercil da distribuição — posição, nunca
  faixa absoluta. No item da lente, o campo `parecer` informa indicador e
  posição; o rótulo sai do script. **O parecer é só do indicador**: não se soma,
  não se conta, não se salda, não ordena praça, não recomenda e **nunca julga o
  ponto, a cidade, a praça, o município ou a região** — "cidade boa" ou "ponto
  ruim" são veredito, e a conferência mecânica reprova as formas escritas disso.
- **O que só o empresário sabe vai para o dossiê, não para o analista.**
  História da praça, por que uma loja fechou ou a receita caiu, concorrência
  vista de dentro, intenção e apetite: o analista provavelmente não sabe, e
  perguntar a ele trava o trabalho e perde o fato. Isso vira
  `provocacoes_empresario` — de 10 a 15 itens, teto de 15, cada um com o achado
  apurado, a pergunta e o que a resposta muda — e sai na seção **"Para conversar
  com o empresário"**, nos três formatos (no de prospecção, só quando há
  empresário conhecido).
- **Nenhum número sai do modelo.** Todo valor do dossiê vem de um script em
  `scripts/` ou de API pública consultada nesta sessão. Se um número não tem
  script de origem, ele não entra — nem "aproximadamente", nem "cerca de".
- **A leitura da região só aceita confiança alta ou média, e nunca escreve a
  nota.** A confiança continua sendo avaliada em cada afirmação — ela só mudou
  de função: decide se a afirmação **entra** na lente, em vez de virar frase.
  Confiança **baixa ou nenhuma não entra na lente**; vai para "O que este dossiê
  NÃO sabe", com as três perguntas respondidas. E o **motivo da nota não aparece
  em lugar nenhum da lente** — nem rotulado ("Confiança média, porque…"), nem
  disfarçado ("o dado é robusto", "com alguma ressalva"). O corte é por
  **afirmação**, não por item: no mesmo parágrafo, a parte cadastral fica e o
  palpite sai. Nada é silenciado — muda de endereço, e o endereço já existe.
- **O que o número É fica na lente; o quanto confiar nele sai.** O que descreve
  a **qualidade** do indicador ("a base não traz a dispersão", "o casamento foi
  por nome") vai para a lacuna, onde se diz o que destravaria. O que descreve **o
  indicador** fica — e fica na forma da regra seguinte.
  Ver a tabela em `references/lentes-do-dossie.md`.
- **A ressalva obrigatória entra no SUBSTANTIVO, nunca em frase ao fim do
  parágrafo.** "A **faixa mediana ocupada** é de R$ 330.312", "a **loja média**
  do canal independente em Minas fatura R$ 69.439", "o **potencial de consumo**
  no raio é de R$ 3,06 milhões" — nomeado assim, o número já não é lido como
  outro número, que era o motivo inteiro de a ressalva existir. O que **não**
  entra é a oração que explica a base depois do número: "são médias do canal no
  estado, nunca o faturamento de nenhuma dessas lojas", "o campo registra em que
  faixa a loja caiu, não quanto cada uma vende, e a distância entre dois desses
  valores é distância entre faixas", "é demanda potencial, não venda realizada",
  "é receita medida de loja da rede, não do concorrente". **O relatório já
  escreve cada uma dessas frases**, por extenso, no bloco onde o número aparece —
  repeti-las na lente não declara nada: dobra o parágrafo e empurra o achado para
  o fim. O gerador avisa quando uma delas escapa para dentro da lente.
- **A lente não explica o método: o relatório já explica.** O gerador escreve
  sozinho o card "Método de rateio" — com a cobertura do círculo e a contagem de
  setores — e os parágrafos explicativos da renda, do potencial e dos geradores
  de fluxo, que já dizem que cada setor entra pela fração que cai dentro do
  círculo e que as taxas são média ponderada. Escrever isso de novo na lente
  **não declara nada, duplica**: o parágrafo dobra de tamanho e o número, que é o
  que o analista procura, é empurrado para o fim. Nada de "cada setor entra pela
  fração de área", "as taxas entram como média ponderada", "100% do círculo é
  coberto por setor com geometria" ou "o casamento do brick foi por nome" dentro
  das lentes. A ressalva que muda **qual número se está lendo** fica; a que
  descreve **como a conta foi feita** já tem bloco próprio, e ele vem preenchido.
- **A lente fala da REGIÃO, nunca da própria medição.** É a regra que engloba as
  outras, e o teste é o sujeito da frase. Sujeito é a região, o ponto, a
  concorrência, a cidade ou o grupo → lente. Sujeito é *a base*, *o campo*, *a
  medida*, *as duas leituras*, *a divergência* ou *este relatório* → não é lente:
  é bloco do gerador, ou é lacuna. Nada de "nenhuma das duas mede loja nenhuma, e
  a divergência entre elas é o próprio achado", "o grupo é apurado pelo nome do
  responsável e não pelo CNPJ", "o encerramento do ponto de origem é premissa
  deste relatório", "quantas pessoas eles movem, nenhuma base responde". Todas
  essas frases já estão escritas, por extenso, nas lacunas ou nos blocos — e
  dentro da lente ocupam o lugar do número.
- **Divergência entre fontes se mostra com os DOIS NÚMEROS, não com uma frase
  sobre a divergência.** A regra da casa sempre pediu os dois valores à vista,
  cada um com o nome certo; nunca pediu o comentário. Quem lê é analista: vendo
  "a loja média do canal independente fatura R$ 69.439" e, no item seguinte, "a
  faixa mais alta ocupada da cidade está dentro do raio de 300 m", ele enxerga a
  tensão sem que o dossiê a anuncie. O anúncio não traz número nem comparação —
  traz só a constatação de que o dossiê percebeu algo.
- **Oportunidade é vantagem competitiva em aberto, não panorama favorável.** A
  lente responde o que este ponto — ou este grupo — passa a ter aqui que hoje não
  tem e que a concorrência da região não tem. Duas famílias e nenhuma terceira:
  **vantagem do ponto** (o que este endereço permite fazer que as farmácias do
  raio não fazem) e **jogada de praça do grupo** (o que a abertura trava para o
  outro lado). Cada item responde três coisas: **qual é a alavanca**, escrita
  como ação disponível; **quem está deixando o espaço aberto**, nomeado e
  contado; e **qual é o tamanho do espaço**, com número e comparação.
- **Dificuldade é o que o negócio vai ter de atravessar**, não registro de gate.
  A lente responde o que, daqui para a frente, vai dificultar a operação dar
  certo neste ponto: obstáculo, custo, atrito, conflito ou risco de execução —
  coisa que alguém terá de resolver. Cada item responde **o que vai dar
  trabalho**, **quem ou o que impõe** e **o que custa se não for tratado**.
- **Teste do "e daí?": se a resposta a "o que isso dificulta?" for "nada", o item
  não é dificuldade.** É resultado do gate, é premissa ou é lacuna, e os três já
  têm lugar próprio. O item costuma se denunciar na última oração: quem termina
  em "não restringe este pedido", "não barra", "não há o que barrar", "sem
  veredito para este endereço", "não se aplica" ou "é premissa deste relatório"
  está dizendo que nada ali dificulta nada — e gasta uma caixa do quadrante para
  informar que não há o que informar. Loja desativada perto e distância mínima
  não avaliada são os dois casos que mais reincidem: viram **lacuna**, com a
  pergunta de campo junto.
- **Fragilidade é hoje; dificuldade é o caminho.** A divisa entre as duas lentes
  da direita é de tempo, não de intensidade. Três concorrentes a 23 m **são** o
  que o ponto é: Fragilidade. Reescrever isso como "vai ser difícil disputar com
  eles" é a mesma frase duas vezes, a segunda sem número. Só vira Dificuldade o
  que acrescenta o obstáculo adiante — o contrato, o custo de reforma, o período
  com duas lojas abertas, a regra que vai pesar na aprovação.
- **Teste do status quo: se a frase continua verdadeira sem ninguém fazer nada,
  não é oportunidade.** É Força, ou é contexto que já está num card. "O grupo já
  movimenta R$ 16,90 milhões no brick", "a mediana medida da bandeira no estado é
  R$ 370 mil", "o entorno é verticalizado" descrevem o estado atual favorável —
  servem a qualquer dossiê de qualquer praça onde a rede já opera, e é exatamente
  daí que vem a **sensação de genérico**. Oportunidade é específica por
  construção: noutro endereço a frase seria falsa.
- **Oportunidade não se escreve como falta nossa.** "Apenas uma loja da rede
  credenciada ao Farmácia Popular" é o mesmo fato que "o credenciamento é alavanca
  disponível: 16 das 24 farmácias da cidade já operam por ele, num município que
  gasta R$ 75,41 milhões em medicamentos" — e só a segunda redação pertence à
  lente **a favor**. A primeira põe a rede no banco dos réus dentro do quadrante
  positivo, e é de onde vem a impressão de que as lentes se contradizem. Se,
  reescrito, o item só souber falar do buraco, ele era Fragilidade.
- **O mesmo número não aparece em duas lentes.** Fato que corta para os dois
  lados fica onde ele muda mais a decisão, e a segunda leitura entra como oração
  do mesmo parágrafo. Repetido em duas caixas, o leitor não lê nuance: lê
  contradição, e passa a desconfiar das quatro.
- **A leitura da região é um QUADRANTE SWOT**, em ordem fixa: Forças e
  Fragilidades em cima, Oportunidades e Dificuldades embaixo; a favor à
  esquerda, contra à direita. Numa matriz quem informa é a posição, não o
  rótulo — e empilhadas em coluna as quatro lentes viravam quatro blocos de
  texto em sequência, com o par de cada linha separado por uma tela de rolagem.
  Quadrante sem item continua desenhado, com a linha de ausência no lugar do
  texto: buraco na matriz é informação.
- **Toda lacuna é declarada.** Base ausente, campo com erro de planilha,
  município fora de uma base: vira item da seção "O que este dossiê NÃO sabe",
  com o que destravaria. Lacuna silenciada vira conclusão errada.
- **A seção de lacunas sai RECOLHIDA, nunca encurtada.** O gerador a monta como
  bloco expansível, fechado por padrão, com a contagem no título e aberta num
  clique — e aberta por completo na impressão, porque em PDF não há clique.
  Recolher é decisão de **hierarquia visual**: aberta, a lista ocupa uma tela
  inteira perto do fim e empurra as Fontes para fora da vista. Não é licença
  para escrever menos: a seção continua com todas as lacunas, cada uma com as
  três perguntas respondidas. O que o leitor vê fechado é a contagem — que
  existe justamente para ele não concluir que não há lacuna nenhuma.
- **"Para confirmar em campo" é seção própria e visível.** Mora fora do bloco
  recolhido, porque não é lacuna: é o que o analista vai fazer. Ficava dentro
  da seção de lacunas por acidente de marcação, e recolher uma teria levado a
  outra junto.
- **"Fluxo de passantes" entra SEMPRE como lacuna**, em todo dossiê, mesmo em
  ponto residencial. Não existe no dump nem no produto, e é a variável que mais
  distorce ponto de rua comercial.
- **Rodar pelo menos dois raios: 300 m e ~5 km.** O padrão de 300 m do produto
  responde uma pergunta mais estreita que a do analista, cuja prática real gira
  em torno de 5 km. Os dois saem no relatório, comparados. O relatório mostra os
  raios e o que muda entre eles — nunca de onde veio essa calibração.
- **Nome de pessoa nunca entra** — nem empresário, nem consultor, nem analista,
  nem citado de parecer histórico. As bases têm esses campos; os scripts os
  descartam; o texto também descarta.
- **O dossiê NUNCA fala de outras análises.** Nem quantas existem na base, nem
  que já houve análise neste ponto ou nesta região, nem o resultado delas, nem
  o parecer de ninguém — em nenhuma lente, lacuna, nota de card ou seção de
  fontes. Dois motivos somados: o parecer **não prediz desfecho** (medido em
  `analise-ponto-orbita`: log-rank p = 0,8275 sobre 101 fechamentos), de modo
  que citá-lo sugere um sinal que não existe; e o dossiê descreve **a região**,
  não o que a casa já decidiu sobre ela. Por isso `benchmark_historico.py` saiu
  do fluxo: o que ele responde é calibração interna da skill, não conteúdo.
- **Divergência entre fontes é achado**, com os dois números — nunca escolher
  um em silêncio.
- **Carimbar a data do dump** no topo. O dado é estático e envelhece em silêncio.
- O dossiê é insumo para o comentário da análise no Órbita **e é levado pelo
  analista ao empresário** (decisão do PM em 2026-11-27): a seção "Para
  conversar com o empresário" é o roteiro dessa conversa. **Não** substitui o
  parecer do analista, e nome de pessoa continua fora.

## Step 0: Read Before You Write

| Fonte | Caminho | O que extrair |
|---|---|---|
| Regras de zoneamento | `references/zoneamento-e-perfil.md` | o gate, as faixas, as distâncias e o que a regra não diz |
| Indicadores do relatório | `references/indicadores-do-relatorio.md` | fórmula, unidade e o que o relatório não traz |
| Inventário das bases | `references/bases-orbita.md` | o que dá e o que não dá para responder |
| Dump das bases | `C:\Users\zequi\Downloads\bases órbita` (ou `ORBITA_BASES`) | os dados |
| Como o score funciona hoje | `docs/confluence/ia/analises/estudo-peso-populacao-score-viabilidade.md` | para **não** duplicar a régua |
| Jornada real do analista | `docs/confluence/2025/orbita-descoberta-analise-pontos.md` | etapas 5–9 e as dores |
| Poder preditivo do parecer | `C:\Users\zequi\projetos\analise-ponto-orbita\README.md` | por que análise anterior não entra no dossiê |
| Bases conflitantes | `docs/confluence/2025/evolucao-camadas/orbita-evolucao-camadas.md` | loja nossa listada como concorrente |

## Step 1 — Fixar o ponto

Obter **endereço ou coordenada** e o **município**. Se vier só o endereço, pedir
a coordenada ao usuário ou geocodificar por fonte pública e **registrar a
precisão obtida**. Sem coordenada não há raio — e sem raio o dossiê vira perfil
de cidade, o que deve ser dito em vez de disfarçado.

Perguntar, porque cada uma muda o resultado e nenhuma é adivinhável:

1. **O solicitante é empresário novo ou já tem loja Farmarcas?** Se já tem,
   qual o responsável pelo GE — para separar loja dele de loja de outro associado.
2. **Quem é o empresário?** Pergunta sempre, inclusive para quem se declara
   novo: o grupo econômico é o empresário, a contagem do teto deduplica por nome
   normalizado, e sem o nome não há como conferir a declaração contra o
   cadastro. Ver `references/zoneamento-e-perfil.md`, seção 1.
3. **Qual bandeira pretendida** — decide a distância mínima (300 m mesma
   bandeira, 500 m outra).
4. **Popular ou convencional** — a faixa de 60–120 mil exige que a 2ª loja da
   cidade seja popular.
5. **É ponto novo, mudança de ponto ou conversão?**

Se o usuário não souber alguma, registrar como premissa explícita e seguir —
menos as duas primeiras, que mudam o gate e devem ser perguntadas.

**Só se pergunta ao analista o que ele sabe** — os atributos do pedido acima, o
recorte da análise e o que ele confere no sistema. O que provavelmente só o
empresário sabe (história da praça, concorrência vista de dentro, intenção,
apetite) não é pergunta desta etapa: vira `provocacoes_empresario` na narrativa.
É o **teste do respondente**: se o "não sei" do analista é assunto da conversa
com o empresário, a pergunta é do dossiê.

Pegar o **código IBGE** do município na saída de `contexto_municipio.py`.
Nunca digitar de memória: código errado traz a população de outra cidade e
muda a faixa de zoneamento inteira.

## Step 2 — Gate de zoneamento (antes de qualquer análise de mercado)

Ler `references/zoneamento-e-perfil.md` e rodar:

```
python scripts/zoneamento.py --lat <LAT> --lng <LNG>     --municipio "<NOME>" --uf <UF> --codigo-ibge <CODIGO>     --bandeira "<BANDEIRA>" --modelo <popular|convencional>     --perfil <novo|existente> [--ge "<responsável pelo GE>"]
```

Na primeira vez, preparar o cadastro de lojas (uma vez só, a partir da raiz do
projeto, sem `-I` porque precisa de `openpyxl`):

```
python .claude/skills/analise-regiao-farmarcas/scripts/preparar_cadastro_lojas.py
```

Conforme o `veredito`:
- **impedimento** → escrever a narrativa curta de impedimento (ver
  `references/modelo-de-dossie.md`), gerar o HTML e **parar**. Não rodar os
  scripts de mercado: `montar_relatorio.py` reconhece o veredito e não os roda.
  O relatório curto **inclui a seção de praças alternativas**, montada pelo único
  script que roda além do gate — ver a regra no `## Critical` sobre por que isso
  não contradiz "não levantar mercado do ponto barrado".
- **alerta** → seguir, com o alerta em destaque antes das lentes.
- **liberado** → seguir.
- **indeterminado** → resolver a população do Censo antes de continuar.

## Step 3 — Rodar os scripts de dado

**Pedir autorização antes de rodar.** Todos leem arquivos locais e APIs
públicas; nenhum escreve fora de `scripts/cache/` e `outputs/`.

Preparos de uma vez só (da raiz do projeto, **sem** `-I`, porque usam openpyxl):

```
python .claude/skills/analise-regiao-farmarcas/scripts/preparar_cadastro_lojas.py
python .claude/skills/analise-regiao-farmarcas/scripts/preparar_iqvia_brick.py
python .claude/skills/analise-regiao-farmarcas/scripts/preparar_iqvia_canal.py
```

Depois, por análise:

```
python scripts/contexto_municipio.py  --municipio "<NOME>" --uf <UF>
python scripts/malha_setores.py       --codigo-ibge <CODIGO>          # 1ª vez do município
python scripts/raio_setores.py        --lat <LAT> --lng <LNG> --raio 300  --codigo-ibge <CODIGO>
#   --metodo area|inteiro|krigagem   (padrão: area)   --comparar  mostra os três
python scripts/raio_concorrencia.py   --lat <LAT> --lng <LNG> --raio 300  --municipio "<NOME>" --uf <UF>
python scripts/raio_concorrencia.py   --lat <LAT> --lng <LNG> --raio 5000 --municipio "<NOME>" --uf <UF>
#   --municipio é obrigatório na prática: define a cidade de referência e a "região"
python scripts/mercado_utc.py         --codigo-ibge <CODIGO>
python scripts/mercado_brick.py       --uf <UF> --codigo-ibge <CODIGO> --lat <LAT> --lng <LNG>
python scripts/pois_no_raio.py        --lat <LAT> --lng <LNG> --raio 500
python scripts/implantacao.py         --lat <LAT> --lng <LNG>
#   esquina ou meio de quadra — só afirma com confiança alta; sem ela, OMITA o assunto
python scripts/alternativas.py        --uf <UF> --excluir-municipio <CODIGO> \
                                      --modelo <popular|convencional>
#   NÃO passe --so-disponiveis: praça barrada aparece na lista, marcada
#   sem --min-receita não há piso: praça pequena entra como qualquer outra
#   a ordem é por distância até a âncora, nunca por mercado
#   --modelo é obrigatório na prática: sem ele a exigência de bandeira popular do
#   2º grupo na faixa 60–120 mil não é aplicada, e a lista indica praça barrada
python scripts/venda_por_loja.py      --uf <UF> --bandeira "<BANDEIRA>" --modelo <popular|convencional>
python scripts/faturamento_canal.py   --uf <UF> --lat <LAT> --lng <LNG> --raio 300
```

`malha_setores.py` baixa a geometria dos setores do município do asset público
do Órbita (~4,5 MB, cacheado) — é ela que destrava população, renda, densidade e
potencial de consumo no raio. Sem ela esses quatro indicadores não existem.

Cada script devolve JSON com um bloco `lacunas`. **Ler o bloco `lacunas` com a
mesma atenção dos dados** — ele é metade da entrega. `montar_relatorio.py`
roda tudo de novo por conta própria, mas o modelo precisa ter lido a saída para
escrever as lentes.

## Step 4 — Montar as lentes

Ler `references/lentes-do-dossie.md` e `references/benchmarks.md`.

Para cada item candidato, exigir os três campos escritos: número, **fonte de
dado** (em campo próprio) e comparação. **Não existe campo "muda a leitura se"**
e **a nota de confiança não é escrita**.

A confiança é avaliada em cada afirmação e usada como **critério de corte**:

| Confiança da afirmação | Para onde ela vai |
|---|---|
| alta | lente, sem rótulo e sem o motivo da nota |
| média | lente, sem rótulo — e o limite do método vira lacuna |
| baixa | **lacuna**, nunca lente |
| nenhuma (o dado não existe) | **lacuna**, nunca lente |

Cortar por afirmação, não por item: "a loja fechou a 335 m" é cadastral e fica;
"por que ela fechou" não está em base nenhuma e sai. Item sem comparação não
entra. Item que não muda nenhuma decisão não entra. Cortar pelo Tier até caber
em ~15 itens.

A saída é um **quadrante SWOT**, com as quatro lentes em ordem fixa. Escrever
cada lente pensando no par dela: Forças se lê ao lado de Fragilidades, e
Oportunidades ao lado de Dificuldades.

## Step 5 — Limites

Ler `references/limites-e-vieses.md` e montar "O que este dossiê NÃO sabe".
Fluxo de passantes é obrigatório. Somar as lacunas devolvidas pelos scripts —
**e tudo que o Step 4 cortou das lentes**: cada afirmação de confiança baixa ou
nenhuma, e o limite de método de cada item de confiança média que entrou. É
esta seção que impede o corte das lentes de virar silêncio; ela é o outro lado
da mesma regra, não um depósito.

**Cada lacuna é explicada, não listada.** Três perguntas respondidas em cada
uma: *o que falta*, *por que isso importa neste ponto* e *o que destravaria*.
Uma linha solta como "a base X não tem o município" não é acionável — diga o
que deixa de ser possível saber por causa disso, e o que resolveria.

O mesmo vale para "Para confirmar em campo": cada item diz **o que checar e o
que muda conforme a resposta**.

E para "Para conversar com o empresário": cada item de `provocacoes_empresario`
traz `tema`, `achado` (o número apurado que motiva a pergunta), `pergunta`
(curta, para ser dita em voz alta) e `o_que_muda`. De 10 a 15, teto de 15.

## Step 6 — Escrever a narrativa e gerar o relatório

Ler `references/modelo-de-dossie.md` e `references/indicadores-do-relatorio.md`.

O entregável é **HTML**, montado por script. A divisão é a regra da casa:

    número -> script     (o modelo não formata nem recalcula)
    texto  -> modelo     (o modelo não inventa número)

1. Escrever a narrativa em JSON. **Com o gate liberado ou em alerta:** resumo em
   uma linha, as quatro lentes com os campos de cada item (e `parecer` onde o
   número tem referente), `nao_sabe`, `campo` e `provocacoes_empresario`.
   **Com o gate em impedimento:** resumo, `leitura` (parágrafos), `o_que_mudaria`,
   `alertas_cadastro`, `nao_sabe`, `campo` e `provocacoes_empresario` — sem
   lentes, que seriam ignoradas.
   Os dois formatos estão no topo de `scripts/montar_relatorio.py`. Salvar em
   `outputs/dossies/<AAAA-MM-DD>_<municipio>_<referencia>.json`.
2. Gerar o relatório:

```
python scripts/montar_relatorio.py     --config outputs/dossies/<arquivo>.json     --saida  outputs/dossies/<arquivo>.html
```

O padrão desta skill é `--detalhes recolhidos`: Fontes e parágrafos
explicativos saem com o rótulo à vista e o texto a um clique, abertos na
impressão. Não passe `--detalhes` aqui — quem precisa do relatório sem o
aparato de conferência usa a skill `/analise-regiao-farmarcas-enxuto`, que
existe para isso e declara o que se perde.

3. Conferir o HTML: cada card tem número ou "—" com o motivo; nenhum campo
   inventado; o bloco de zoneamento aparece no topo no lugar do score.
4. **Rodar a conferência mecânica, sempre, antes do auditor:**

```
python scripts/verificar_dossie.py     --config    outputs/dossies/<arquivo>.json     --relatorio outputs/dossies/<arquivo>.html     --ge "<responsável usado na geração>"
```

Ela confere o que é comparação exata e não precisa de leitura: todo número da
narrativa existe numa saída de script, nenhum nome do cadastro de lojas vazou
para o corpo, o dossiê não pontuou, nenhum nome de ferramenta escapou. Sai sem
reprovação ou lista cada achado com o caminho até o valor apurado. Corrigir
**no JSON** e gerar de novo até fechar limpo.

Ela lê a apuração que `montar_relatorio.py` grava ao lado do HTML
(`<arquivo>.apuracao.json`) — o registro de tudo que cada script devolveu
naquela geração. Por isso a conferência não roda nada e não pode discordar do
relatório: ela compara o dossiê com a apuração que o produziu.

Três categorias **não** são reprovação e pedem olho:

- **Sinal** — o valor apurado é negativo e o texto escreveu o módulo. Quase
  sempre certo ("perde população a 0,25% ao ano"); é também a forma de uma
  queda virar crescimento sem ninguém notar.
- **Casamento fraco** — inteiro pequeno sem unidade. Casou, mas a apuração tem
  centenas deles: confira se o caminho indicado é mesmo o que a frase afirma.
- **Nada reprovado** não quer dizer dossiê correto. Quer dizer que a metade
  mecânica está limpa.

Depois disso, passar pelo subagente `(⌕) auditor-de-evidencia`, que agora recebe
um dossiê com a procedência já conferida e gasta o tempo dele no que exige
julgamento: a lente fala da região ou da medição, o item passa no teste do "e
daí?", duas medidas foram pareadas como se fossem a mesma. Se ele reprovar algum
item, corrigir **no JSON** e gerar o relatório de novo — nunca editar o HTML à
mão, que é saída de script.

Acionar `(◔◡◔) analista-expansao` quando houver dúvida se o dossiê fala a
língua de quem decide, e `(⚑_⚑) estrategista-fontes-dados` **só** quando uma
lente ficar vazia por falta de fonte.

## Racionalizações que não valem

| Tentação | Por que não |
|---|---|
| "Faço uma nota de 0 a 10 só para resumir" | é a régua de novo, com outro nome |
| "Três indicadores bons e um ruim: resumo como praça boa" | parecer é só do indicador; contar ou saldar pareceres — ou julgar a praça — é a nota escrita por extenso, e a conferência reprova |
| "A cidade é boa" / "o ponto é ruim" / "a praça é favorável" | o parecer nunca é do lugar; é do indicador contra o referente dele |
| "Deixo só o percentil, quem lê sabe se é bom" | não sabe: percentil 28 é bom num indicador e ruim noutro. Diga o parecer |
| "Pergunto ao usuário por que a receita da rede caiu" | quem sabe é o empresário; vira `provocacoes_empresario` e sai no dossiê |
| "O usuário não disse o perfil, assumo empresário novo" | é a pergunta que muda a leitura de canibalização — pergunte |
| "Ele disse que é empresário novo, não preciso do nome dele" | novo é a declaração; o cadastro é a confirmação. O teto deduplica grupo por nome normalizado, e grafia divergente barra pedido que caberia ou funde dois donos num grupo só |
| "O ponto é barrado, mas rodo o mercado para enriquecer" | dossiê completo de ponto barrado sugere que há o que negociar |
| "O ponto é barrado, então não indico nada — seria sugerir que há saída" | a saída existe, só não é neste endereço; praça onde a regra não barra é o próximo passo, não negociação do ponto |
| "Filtro praça disponível por lojas < teto" | o teto conta grupos; cinco lojas de um dono só deixam a praça disponível, e o filtro por lojas a esconderia |
| "Listo as praças sem saber a bandeira do pedido" | na faixa 60–120 mil o 2º grupo tem de ser popular; sem o modelo você indica praça onde ele seria barrado de novo |
| "Casou com bandeira Farmarcas, então é loja nossa" | falso positivo comprovado; confirme no cadastro |
| "Uso a população do dump, que é a da tela" | perto de 60/120/200 mil ela troca a faixa de zoneamento |
| "A cidade tem mais lojas que o teto, então está barrada" | o teto conta GRUPOS ECONÔMICOS; se todas respondem ao mesmo grupo, é alerta de densidade, não impedimento |
| "O solicitante já é associado, então não é grupo novo na praça" | ser da casa não dá vaga; o que conta é já responder por loja NESTA cidade |
| "O número deve girar em torno de X" | número sem script não entra |
| "Essa subtração é óbvia, 425 menos 5 dá 420" | continua sendo número que nenhum script devolveu — e foi assim que passou um defeito por uma auditoria inteira |
| "A conferência mecânica fechou limpa, dispenso o auditor" | ela confere origem, não julgamento; não lê a frase, não testa o "e daí?" e não percebe duas medidas pareadas como se fossem uma |
| "A lacuna é técnica demais, resumo como dados limitados" | lacuna genérica não permite o analista agir |
| "Ponto residencial, pulo o aviso de fluxo" | o aviso é incondicional |
| "300 m basta, é o padrão do produto" | a prática real do time é 5.500 m de mediana |
| "Reprovaram aqui, então sinalizo risco" | o parecer não prediz desfecho — e análise anterior não entra no dossiê, em forma nenhuma |
| "Digo só que já analisaram esta região, sem o resultado" | continua sendo informação de outra análise; o dossiê descreve a região, não o histórico de decisões sobre ela |
| "Cito quantas análises a base tem, para dar lastro ao método" | número de análises é dado interno; no relatório ele só serve para o leitor perguntar o que mais há ali |
| "Não achei se é esquina, então escrevo que não foi possível determinar" | saber que não se sabe a posição na quadra não muda decisão; omita o assunto inteiro |
| "Não casou brick, mas deixo o card com o preço da UF na nota" | card de destaque dizendo "—" convida a ler o agregado estadual como se fosse o do ponto |
| "A cidade influencia 3 municípios" | nomeie os três e some a população: três cidades de 2 mil e três de 40 mil são praças diferentes |
| "As duas bases divergem, uso a mais confiável" | a divergência é o achado |
| "0,56 deve ser 0,56%" | as colunas `%` setoriais são fração: 0,56 é 56% |
| "Somo o setor inteiro, é o que o produto faz" | produz número que contradiz a densidade da própria base |
| "Multiplico a renda média pela fração do setor" | taxa não se rateia; entra como média ponderada |
| "Krigo a população, fica mais preciso" | não se interpola um total; krigue a densidade e integre |
| "Estimo a área de venda por comparação" | sem régua de R$/m² informada, não há estimativa honesta |
| "Comparo com o Centro de Franca, que já analisei" | proibido como referência, em qualquer situação |
| "Comparo com o ponto que analisei semana passada" | dois casos não são distribuição; use percentil ou mediana |
| "Só cito de leve o outro dossiê, sem nome" | eco também é referência cruzada; o leitor não tem o outro em mãos |
| "Edito o HTML para ajustar um número" | o HTML é saída de script; corrija a origem |
| "O ponto é barrado, escrevo o impedimento em markdown mesmo" | o entregável é HTML nos dois casos; o gerador tem relatório de impedimento |
| "Gero sem o responsável, o vínculo o script resolve" | sem ele toda loja vira de outro associado e a contagem por empresários inverte — o relatório sai afirmando o contrário, sem avisar no corpo |
| "As duas contagens do teto empatam hoje, então não divergem" | a pergunta é sobre o PEDIDO: a loja nova sempre entra na contagem por lojas, e só entra na por empresários se o solicitante ainda não tiver loja na cidade |
| "Cito o script na fonte, assim fica rastreável" | rastreável é a fonte de DADO; o script vai no rodapé |
| "Escrevo na lente que o setor entrou pela fração de área — é ressalva obrigatória" | era, e deixou de ser: o card de método e o parágrafo da renda já dizem isso. Na lente vira duplicação que empurra o número para o fim do parágrafo |
| "Declaro a cobertura do círculo na lente, senão ela some do relatório" | ela não some: sai no card **Método de rateio**, com a contagem de setores ao lado |
| "Explico a ponderação das taxas para o leitor não somar errado" | o parágrafo explicativo da renda já explica, e com mais espaço do que a lente tem |
| "Tirei a mecânica do rateio e tirei junto que o potencial não tem periodicidade" | são coisas diferentes: a periodicidade muda QUAL número se lê (12×), a fração de área descreve como a conta foi feita |
| "As duas fontes divergem, então escrevo que a divergência é o achado" | a regra pede os dois NÚMEROS à vista, não a frase sobre eles; o analista enxerga a tensão sozinho |
| "Digo que nenhuma das duas mede loja nenhuma, senão o leitor confunde" | o nome certo do número já diz isso — faixa ocupada, loja média do canal — e o bloco do relatório diz por extenso |
| "Declaro na lente que o grupo é apurado por nome e não por CNPJ" | é critério de apuração e já está na lacuna sobre grupos do cadastro; na lente é duplicação |
| "Escrevo na lente que o encerramento do ponto de origem é premissa" | premissa é lacuna, e essa lacuna já existe |
| "Fecho o parágrafo lembrando que nenhuma base mede fluxo" | fluxo é lacuna obrigatória e está nela; repetido na lente, come o lugar do número |
| "Escrevo depois do número que são médias do canal, não o faturamento das lojas" | a frase já está no relatório, embaixo da tabela de canais; na lente diga "a loja média do canal", que é a mesma ressalva em uma palavra |
| "Explico que o campo de faturamento é faixa, senão leem como venda medida" | o bloco de faixas já explica em três frases; na lente, "a faixa mediana ocupada" resolve |
| "Tiro a ressalva do fim mas apago também a palavra 'faixa'" | aí sim o leitor lê outro número: a ressalva saiu do parágrafo para entrar no substantivo, não para sumir |
| "Loja desativada perto é dificuldade, é fato cadastral e é negativo" | ela não ocupa vaga no teto e não restringe nada; o que decidiria algo é POR QUE fechou, e isso é lacuna |
| "A distância mínima não foi avaliada, registro isso em Dificuldades" | não avaliar uma regra não dificulta nada; é lacuna — o dossiê declara o que não avaliou |
| "A premissa do encerramento do ponto de origem é um risco, então é Dificuldade" | premissa declarada é lacuna, sempre; na lente ela ocupa o lugar de um obstáculo real |
| "O gate não barrou, mas registro o teto em Dificuldades para dar contexto" | o resultado do gate tem bloco próprio no topo; e para associado já presente ele costuma ser Oportunidade |
| "Ponto em meio de quadra vai dificultar a operação, então é Dificuldade" | é o que o ponto JÁ É: Fragilidade. Dificuldade é o obstáculo adiante |
| "A oportunidade é o grupo já faturar bem na praça" | isso é verdade sem ninguém fazer nada; é Força. Oportunidade é o que ainda não foi tomado |
| "Ponho a mediana da bandeira no estado como oportunidade" | é régua de referência, e os cards de receita medida já a imprimem |
| "Escrevo que só uma loja nossa está credenciada ao Farmácia Popular" | é o mesmo fato escrito como falta nossa, dentro da lente a favor — escreva a alavanca: o credenciamento está disponível e 16 das 24 da cidade já o usam |
| "O entorno ser de loja pequena é fragilidade e oportunidade, ponho nas duas" | o mesmo número em duas caixas o leitor lê como contradição; escolha a caixa e diga as duas leituras lá |
| "O solicitante já ocupa o teto, então é oportunidade de fechar a praça" | só se disser o que de fato trava: a entrada de outro GRUPO pela rede, nunca a de concorrente de fora dela |
| "Fecho o item com 'muda a leitura se'" | o rótulo foi removido; se é preciso ressalvar, a ressalva é lacuna |
| "Escrevo 'Confiança alta' para o leitor saber que o número é firme" | ela é critério de ENTRADA: o item estar na lente já diz isso. Escrita, repetia-se em todo parágrafo e ensinava a pular a frase |
| "O item é de confiança baixa, mas é importante demais para ficar de fora" | é por ser importante que ele vai para as lacunas, onde se diz o que destravaria — na lente ele seria lido como coisa sabida |
| "Não escrevo 'confiança', escrevo 'o dado é robusto'" | é a mesma nota com outra roupa; o quadrante não comenta a própria qualidade |
| "Tirei a nota e tirei junto que a régua de canal é a média da UF" | essa frase descreve o INDICADOR, não a qualidade dele: sem ela o leitor lê o número como venda daquela loja. Ressalva obrigatória por regra da casa fica |
| "A afirmação é meio cadastral e meio palpite, então corto o item todo" | o corte é por afirmação: a parte medida fica na lente, o palpite vira lacuna |
| "Uma lente ficou sem item, tiro a caixa dela" | buraco na matriz é informação, e tirar a caixa desalinha as outras três |
| "A lacuna é uma linha, o leitor deduz o resto" | lacuna sem o porquê e sem o destravamento não é acionável |
| "A seção vem recolhida, então posso ser breve nas lacunas" | recolher é hierarquia visual, não permissão para escrever menos; quem abre o bloco precisa das três perguntas respondidas |
| "Recolhida é quase omitida, então corto as lacunas fracas" | o critério de entrada não mudou: entra toda lacuna que muda decisão, e a contagem no título denuncia o corte |
| "Deixo o bloco aberto, a lacuna é importante" | a importância está no conteúdo e na contagem do título; aberto, ele engole a tela e esconde as Fontes |
| "Cito a fonte na frase, fica mais rastreável" | espalhada em 16 parágrafos ninguém usa; consolidada, sim |
| "O card também manda a fonte para o fim" | card se lê isolado; a nota dele carrega a origem |
| "Ponho o critério de casamento na nota do card, assim fica rastreável" | rastreável é a fonte de DADO; a chave de casamento e o código do brick são nome de registro de base, e o que o leitor precisa — não saber em qual brick o ponto cai — é lacuna |
| "Pego aluguel médio de portal de anúncio" | não é fonte verificável; sem o valor informado, o campo fica vazio |
| "A média de faturamento basta para dizer quanto se vende" | a distribuição tem cauda longa; mostre mínimo, mediana e máximo |
| "Uso só o faturamento dos concorrentes" | é rótulo de faixa, cobre metade dos cadastros e não mede loja nenhuma; a receita medida do grupo existe e filtra por bandeira |
| "A mediana do faturamento dos vizinhos é R$ X" | esse campo tem 8 valores fixos: o que existe é a FAIXA mediana ocupada, e a distância entre dois valores é distância entre faixas |
| "Receita MAT é do mês" | MAT é acumulado de 12 meses; dividir por 12 só vale para loja do período inteiro |
| "As duas fontes divergem, escolho a melhor" | a divergência é achado: uma mede concorrente, a outra mede a nossa bandeira |
| "Só uma loja do raio tem faturamento, então não dá para dimensionar o mercado" | a régua de canal cobre toda loja classificada, inclusive as de campo vazio |
| "A régua de canal diz que aquela loja fatura R$ X" | diz o que a loja MÉDIA do canal fatura na UF; a dispersão dentro do canal não está na base |
| "A loja não casou com nenhum canal, uso a média das outras" | vira faixa entre o canal mais barato e o mais caro, com a contagem declarada |
| "Somo o raio pela régua de canal e chamo de mercado do município" | o raio cruza divisa; mercado do município é o total medido da cidade |
| "Conto equipamentos no OSM e chamo de fluxo" | é proxy fraco; fluxo continua sendo lacuna |
| "Região é o que o raio alcança" | região é a CIDADE do ponto; o raio em divisa vira macrorregião |
| "Listo a cidade sem dizer qual UTC é" | sem a localidade, a mesma cidade repetida parece oportunidade duplicada |
| "Listo as maiores praças da UF, que são as melhores oportunidades" | sem âncora no ponto a lista vira função do estado: dois pedidos a 390 km um do outro recebiam listas idênticas, e nenhuma praça a menos de 150 km de nenhum dos dois |
| "Ordeno por distância, assim fica perto do empresário" | testado e pior: devolve o vilarejo mais próximo e esconde a praça que cabe a 80 km. Filtre por alcance, depois ordene por mercado |
| "Nenhuma praça cabe no raio, então deixo a tabela vazia" | tabela vazia não é resposta; desligue o filtro, mostre a UF e DECLARE que não há praça perto — é esse o achado |
| "A distância até a praça é precisa, saiu de cálculo" | é mediana das farmácias da cidade, porque o acervo não tem coordenada de município; serve para ordenar, não para medir endereço |
| "Captura da UTC = receita dela ÷ potencial da cidade" | numerador e denominador em recortes diferentes; captura é municipal |

| "Cidade diferente da modal do raio é erro de cadastro" | perto de divisa é o esperado; erro é a cidade que o raio não alcança |

## Checklist de saída

- [ ] Perfil do solicitante declarado no cabeçalho
- [ ] Gate de zoneamento rodado, com a faixa e a população do Censo citadas
- [ ] Canibalização afirmada só com base no cadastro de lojas
- [ ] Canibalização própria separada da de outro associado
- [ ] Data do dump no topo
- [ ] Dois raios rodados e comparados
- [ ] Geometria dos setores baixada, e os 4 indicadores de cabeçalho preenchidos
- [ ] Rateio proporcional aplicado, com a cobertura do círculo declarada **no card
      de método** — e não repetida na prosa das lentes
- [ ] "Vendas totais na região" calculada sobre a cidade do ponto, não sobre o raio
- [ ] Registros de cadastro implausível separados dos de cidade vizinha
- [ ] Se usou krigagem, o diagnóstico e os campos recusados estão no dossiê
- [ ] Split de consumo entre Medicamentos e Higiene/Beleza/Nutrição presente
- [ ] Preço médio do brick com o critério de casamento declarado
- [ ] Geradores de fluxo no entorno, ou a lacuna do Overpass declarada
- [ ] Implantação do ponto (esquina, meio de quadra) presente **se** houve
      confiança alta — e totalmente ausente, sem menção, se não houve
- [ ] Zona de influência com os municípios **nomeados** e a população somada
- [ ] Card de preço no brick presente só quando houve casamento de brick
- [ ] Nenhuma menção a outras análises: nem contagem, nem existência, nem resultado
- [ ] **Impedimento: seção de praças alternativas presente**, filtrada por grupos
      econômicos abaixo do teto e pela bandeira pretendida, com a ressalva de que
      grupo é apurado por nome e não por CNPJ
- [ ] Dito, na seção de praças, que indicar praça NÃO é análise de mercado do ponto
      barrado — e que cada praça ainda precisa do seu próprio dossiê
- [ ] Em "Onde mais olhar", cada linha nomeia a localidade da UTC — nenhuma cidade genérica repetida
- [ ] Praças alternativas ancoradas na coordenada do ponto, com a distância de cada
      linha visível e o raio declarado como premissa — e, se não houver praça
      disponível dentro dele, isso dito no texto em vez de tabela vazia
- [ ] Potencial e captura rotulados como municipais
- [ ] Leitura da região em **texto corrido**, com abertura por lente — sem bullets
- [ ] Leitura da região em **quadrante SWOT**, nas quatro posições fixas, com a
      lente vazia desenhada em vez de omitida
- [ ] Explicação presente antes da renda, do potencial de consumo e dos geradores de fluxo
- [ ] "Onde mais olhar" com escala por extenso, preço médio, captura e o porquê de cada praça
- [ ] Nenhuma citação de fonte na prosa — todas na seção Fontes, numeradas
- [ ] Cards de origem não óbvia citam a fonte na própria nota — e nenhuma nota
      carrega código de brick, nome de campo, de script ou de arquivo de base
- [ ] Venda por loja nas TRÊS fontes: **faixa** ocupada pelos concorrentes (rótulo, nunca medida), régua medida por canal e receita medida do grupo
- [ ] Mercado do raio dimensionado pela régua de canal, com a contagem de lojas sem canal declarada
- [ ] Dito, no bloco que o gerador escreve sob a tabela de canais, que a régua é a
      média do canal na UF e não o faturamento daquela loja — e **não repetido** na lente
- [ ] Receita medida filtrada pela bandeira pretendida, com o recorte nacional ao lado
- [ ] Seção Fontes com a tabela numerada e a procedência geral
- [ ] Nenhum nome de script, flag ou arquivo de base no corpo do relatório
- [ ] `verificar_dossie.py` rodado e **sem reprovação** — e os avisos de sinal e
      de casamento fraco olhados um a um
- [ ] Relatório HTML gerado por `montar_relatorio.py`, não escrito à mão — vale
      também para o dossiê de impedimento, que tem relatório próprio
- [ ] As contagens do teto mostradas **aplicadas ao pedido**, não ao estado atual
      da cidade, e com grupos econômicos separados de lojas
- [ ] Origem da coordenada do ponto declarada — geocodificada ou informada
- [ ] Abaixo de 60 mil habitantes sem impedimento: a distância mínima declarada
      como regra SEM VEREDITO, não como pergunta de canibalização
- [ ] Nome do empresário perguntado, e "empresário novo" conferido contra o
      cadastro em vez de aceito pela declaração
- [ ] Solicitante já associado: relatório gerado **com o responsável pelo GE**, senão
      o vínculo das lojas e a contagem por empresários saem como não apurados
- [ ] Nenhuma referência a outro dossiê, nem explícita nem por eco
- [ ] Toda comparação é contra distribuição, município ou histórico agregado
- [ ] Nenhuma comparação com o Centro de Franca/SP
- [ ] Todo item das lentes com os três campos: número, fonte em campo próprio e comparação
- [ ] **A palavra "confiança" não aparece em nenhuma lente** — nem rotulada, nem
      disfarçada ("o dado é robusto", "com alguma ressalva")
- [ ] Nenhuma afirmação de confiança baixa ou nenhuma dentro das lentes — cada
      uma delas presente em "O que este dossiê NÃO sabe", com as três perguntas
- [ ] Limite de método dos itens de confiança média presente nas lacunas
- [ ] Nenhuma lente explicando o método de cálculo — fração de área, ponderação
      das taxas, cobertura do círculo e critério de casamento do brick vivem nos
      blocos que o gerador escreve, não no texto das lentes
- [ ] Nenhuma frase de lente cujo sujeito seja a base, o campo, a medida, as duas
      leituras, a divergência ou o próprio relatório — o sujeito é a região
- [ ] Divergência entre fontes mostrada pelos dois números, não anunciada em frase
- [ ] Nenhuma lente explicando a BASE depois do número — "são médias do canal",
      "o campo registra em que faixa a loja caiu", "é demanda potencial, não venda
      realizada", "é receita medida da rede, não do concorrente". A ressalva está
      no substantivo (faixa ocupada, loja média do canal, potencial de consumo) e
      por extenso no bloco do relatório
- [ ] Cada item de Dificuldades com o que vai dar trabalho, quem impõe e o que custa
      — e nenhum que termine em "não restringe", "não barra", "sem veredito" ou
      "é premissa"
- [ ] Loja desativada perto e distância mínima não avaliada tratadas como lacuna,
      não como item de Dificuldades
- [ ] Cada item de Oportunidades com alavanca, quem deixa o espaço aberto e tamanho
      — e nenhum que continue verdadeiro sem ninguém fazer nada
- [ ] Nenhuma oportunidade escrita como falta da rede
- [ ] Nenhum número repetido em duas lentes do quadrante
- [ ] Nenhum "muda a leitura se" no relatório
- [ ] Cada lacuna e cada item de campo explicado: o que falta, por que importa aqui, o que destrava
- [ ] Nenhum score, nota ou "recomendado"
- [ ] Todo número com referente com `parecer` no item — e nenhum parecer somado,
      contado, saldado ou usado para ordenar
- [ ] `provocacoes_empresario` com 10 a 15 itens (teto 15), cada um com achado
      apurado, pergunta e o que muda, sem nome de pessoa
- [ ] Seção "O que este dossiê NÃO sabe" presente, com fluxo de passantes —
      recolhida por padrão, com a contagem no título, e com o conteúdo íntegro
      dentro dela
- [ ] "Para confirmar em campo" em seção própria, fora do bloco recolhido
- [ ] Tabela de procedência fechando o documento
- [ ] Nenhum nome de pessoa
- [ ] Aprovado pelo `(⌕) auditor-de-evidencia`
