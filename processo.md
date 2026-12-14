# Processo completo

Este arquivo descreve o método inteiro: como uma rodada funciona, do
saldo conferido ao mês fechado. As regras de classificação em si estão em
[`regras-de-classificacao.md`](regras-de-classificacao.md); de onde vêm os
extratos, em [`pluggy.md`](pluggy.md); como validar gastos com outra
pessoa da família, em [`validacao.md`](validacao.md).

Escopo: aqui mora só o método. Saldos, valores e movimentações de uma
rodada específica vivem na planilha de quem usa o modelo, nunca neste
repositório. Exemplos usam números fictícios.

## A planilha

O modelo pressupõe uma planilha com, no mínimo, três abas:

- **Dados** — os lançamentos, um por linha, com data, Conta, Centro de
  Custo, valor, Descrição opcional e mês. É onde mora a lista oficial de
  Contas e Centros de Custo existentes.
- **Resumo** — os saldos anotados de cada conta bancária, o resultado do
  mês por Conta, a zona de controle de pendências e a célula de Status.
- **Pivot** — o orçamento do mês resumido por Conta e Centro de Custo,
  com valor previsto e valor real.

Os nomes das abas e o desenho exato das células são de quem adota; o
método depende dos papéis, não dos endereços.

## Nível de autonomia

O quanto a IA pode alterar sozinha é um parâmetro de quem opera, não uma
regra fixa do modelo. Ele tende a crescer com a confiança: no começo,
acompanhamento passo a passo, porque os dois lados estão aprendendo;
depois, alterações pequenas e lançamentos rotineiros podem ser feitos pela
IA sem aprovação prévia, com o resultado reportado ao fim da rodada.

Níveis de referência, do menor para o maior:

1. **Acompanhado**: cada alteração é reportada e aprovada antes de seguir
   (o passo a passo da rotina abaixo).
2. **Por conta**: a IA altera uma conta inteira e reporta o resultado;
   quem opera aprova antes da próxima conta.
3. **Autônomo com relatório**: a IA faz a rodada completa e reporta o
   resumo; quem opera revisa depois.

Quem opera define o nível vigente e pode mudá-lo a qualquer momento, para
cima ou para baixo. Divergência de Status interrompe a rodada em qualquer
nível. Em qualquer nível, a IA tem liberdade para ler extratos,
classificar, sugerir e calcular sem tocar na planilha; o nível regula só
a escrita.

## Passo 1 — Conferir o saldo e achar a diferença a classificar

O primeiro passo de qualquer rodada, conta por conta, é a conferência de
saldo. Só depois dela se sabe o que precisa ser classificado no período.
Essa conferência vem antes de propor ou lançar qualquer classificação,
inclusive quando a fonte é automática: nunca lançar primeiro e conferir
depois.

1. **Saldo anotado**: o saldo registrado na aba Resumo na última
   atualização.
2. **Saldo e movimentações na fonte**: o saldo atual e as movimentações
   desde a última atualização, lidos da fonte escolhida (ver
   [`pluggy.md`](pluggy.md)).
3. **Diferença a classificar**: saldo atual menos saldo anotado. As
   movimentações do período, somadas, precisam explicar essa diferença.
   Se não baterem, parar e investigar antes de lançar. Se a diferença
   for zero, não há o que classificar naquela conta no período.

Exemplo fictício: saldo anotado de 1.000, saldo atual de 800; a diferença
de 200 é o que precisa ser classificado a partir das movimentações.

### Saldo anotado composto por fórmula

Alguns saldos anotados não são um número digitado: são o resultado de uma
fórmula com componentes — por exemplo, saldo em conta, menos rendimentos,
menos a fatura em aberto do cartão. Ao conferir uma conta assim, olhar
para cada componente da fórmula, e não só para o resultado final exibido.

### Ao editar uma célula de saldo — mexer só no termo atualizado

Antes de escrever, ler a fórmula atual da célula e identificar qual termo
corresponde ao que está sendo atualizado. Só esse termo é substituído;
todos os demais termos, sinais e parênteses são preservados exatamente
como estão. Reescrever a fórmula inteira corre o risco de perder um
ajuste que já estava em outro termo da mesma célula.

- Atualização do cartão: editar só o termo da fatura em aberto.
- Atualização do saldo em conta: editar só o termo do saldo.

### Fonte única por rodada

Manter uma fonte única de saldo por rodada, para não misturar períodos.
Se a fonte é um extrato exportado, o saldo que vale é o do extrato;
movimentações posteriores ao período dele entram na rodada seguinte. Se a
fonte é uma conexão automática, vale o saldo que ela mostra no momento da
leitura, com a data de atualização dela registrada na conversa da rodada.

## Passo 2 — Classificar a diferença

Classificar é atribuir Conta, Centro de Custo e, quando houver, Descrição
a cada movimentação do período, até o total classificado fechar com a
diferença calculada no Passo 1. As regras estão em
[`regras-de-classificacao.md`](regras-de-classificacao.md). Pontos do
processo:

- A IA propõe a classificação já preenchida — Conta, Centro de Custo e
  Descrição recomendados — e quem opera corrige o que estiver errado.
  Cada correção que muda uma regra vira registro em `decisoes/`.
- Entradas também são classificadas, não só saídas.
- Item sem classificação definida fica pendente: fora do total lançado,
  registrado na zona de controle de pendências da aba Resumo, até ser
  definido. Pendente não é lançado como se estivesse resolvido.
- Gasto de outra pessoa da família que quem opera não consegue
  identificar vai para validação com ela (ver
  [`validacao.md`](validacao.md)), em vez de ser chutado.

## A prova real — célula Status

Na aba Resumo há uma célula de controle, o Status, que compara os dois
lados da prova: onde o dinheiro deveria estar, segundo os lançamentos, e
onde ele realmente está, segundo os saldos anotados e as pendências. É
ela que diz se a conferência fechou. Três níveis, pela diferença entre os
dois lados (limiares de referência, na moeda de quem usa; ajuste os
valores à sua realidade):

- **TRUE** — diferença de até 2: tudo certo, seguir.
- **Ajuste pequeno** — diferença de até 10: perguntar a quem opera se pode
  lançar a diferença no centro de ajuste definido (um centro de gastos
  frequentes do mês corrente em aberto); só lançar com aprovação.
- **Divergência** — diferença acima de 10: parar, perguntar se é para
  recomeçar o lançamento ou investigar a causa, e não seguir sozinho.

O Status é verificado ao fim de cada lançamento e decide o próximo passo,
em qualquer nível de autonomia. Cotação de investimentos não deve afetar
o Status: uma linha de rendimentos pendentes na aba Dados balanceia esse
efeito, para a prova medir classificação, não mercado.

## Marca d'água — até onde a rotina já processou

A rotina guarda uma **marca d'água**: a data da transação mais recente
já processada e lançada. É o marcador de "já vi até aqui" que separa o
que é novo do que já entrou na planilha.

- A marca só avança depois de uma rodada bem-sucedida e lançada. Rodada
  que parou por divergência, classificação incerta ou fonte defasada não
  avança a marca: o que ficou pendente continua "novo" na próxima rodada.
- A busca da rodada seguinte parte da marca, com folga de alguns dias
  para trás e deduplicação por identificador da transação, para capturar
  lançamento que a fonte itemizou com atraso sem duplicar o que já foi
  lançado.
- A marca fica registrada onde a rotina lê (arquivo ou memória privada
  de quem opera) e **espelhada numa célula visível da aba Resumo, ao
  lado do Status** — por exemplo, `Fonte até DD/MM/AAAA`. O arquivo é a
  fonte que a rotina lê; a célula é o espelho para quem opera enxergar
  de relance, junto do Status, até onde o controle está atualizado, sem
  depender da memória da IA. Editar a célula não muda a marca; quem
  manda é o registro da rotina.

## Setup Mensal — preparar o mês

No começo de cada mês, criar na aba Dados as linhas preparadas daquele
mês: a estrutura conhecida sobre a qual os lançamentos serão preenchidos
ao longo do período, em vez de a estrutura nascer no fechamento.

### Linhas base

O setup contém, no mínimo, todas as **linhas base**: as linhas
recorrentes que se repetem de um mês para o outro e formam a estrutura
mínima de qualquer mês — entradas recorrentes, gastos fixos, provisões e
ajustes de carrego entre meses, conforme a realidade de cada família.

Como definir as linhas base: tomar um mês recente completo como
referência e remover o que foi pontual nele (um gasto único, uma entrada
extraordinária, uma linha de pendência que não se repete). O que sobrar é
a lista de linhas base, identificada por Conta, Centro de Custo e
Descrição, sem valores. Essa lista vive na planilha de quem usa, não
neste repositório. Meses com algo fora do padrão ganham linhas além das
base, sem que nenhuma base falte. Ao montar o setup, conferir linha a
linha se todas as base estão presentes.

### Regras de escrita do setup

- **Primeira linha em branco**: sempre começar a digitar a partir da
  primeira linha em branco da aba Dados, nunca por cima de linhas que já
  existem. A aba pode conter linhas de outros meses ou anos preparadas
  com antecedência; sobrescrevê-las apaga lançamentos e setups já feitos.
  Conferir antes onde a aba termina e, depois, que as linhas existentes
  continuam intactas.
- **Timestamp**: cada linha nova recebe a data e hora da criação. Linhas
  que já existiam mantêm o Timestamp delas.
- **Ordenação**: ao fim do setup, ordenar a aba Dados pela data do
  lançamento, para os lançamentos ficarem em ordem cronológica e as
  linhas de cada mês, juntas.

## Lançamento — um a um, validando

Lançar é incluir o que foi classificado nas respectivas linhas da aba
Dados. No nível acompanhado, o lançamento é um a um, conta por conta:

1. Colocar os lançamentos da conta na zona de controle de pendências da
   aba Resumo.
2. Atualizar a célula de saldo da conta na Resumo, reportando de X para
   Y, a diferença e a quais lançamentos ela se refere, com o Status.
3. Lançar na aba Dados um por um, apagando da zona de controle um por um
   e reportando o Status após cada lançamento.
4. Só então passar para a próxima conta.

Nos níveis mais altos de autonomia, os mesmos passos acontecem sem a
aprovação intermediária, e o relatório da rodada traz saldo de X para Y,
diferença e Status por conta.

### Antes de preencher — conferir a célula

Antes de preencher uma linha, conferir o conteúdo atual da célula de
valor. Se ela já tiver valor ou fórmula, somar o novo valor à fórmula
existente, acrescentando ao final no padrão dela — nunca digitar por
cima nem resumir a fórmula em um número só. Só célula em branco recebe
valor do zero.

### Descrições no formato X + Y + Z

Quando a Descrição de uma linha junta vários itens separados por "+",
o valor é lançado em fórmula, com uma parcela por item, na mesma ordem
da Descrição. Nas posições dos itens cujos lançamentos ainda não
chegaram, lança-se zero: o zero espera o lançamento. Quando ele chega,
substitui-se o zero da posição dele, mantendo as demais.

Exemplo fictício: Descrição "Item A + Item B + Item C + Item D", com só o
Item C lançado, a fórmula é `=0+0+10+0`.

Vale também o caminho inverso: quando vários itens classificados compõem
uma mesma linha, a Descrição passa a listar os itens separados por "+",
na mesma ordem das parcelas da fórmula, para dar para ler Descrição e
fórmula lado a lado e saber a que item cada valor se refere.

### Lançamento de outro mês e gasto futuro

- Lançamento que pertence a outro mês não entra nas linhas do mês atual:
  cria-se a linha dele no mês correto, a partir da primeira linha em
  branco, antecipando o setup daquele mês. Quando o setup for feito,
  essa linha já estará lá e entra na conferência das linhas base.
- Gasto pago agora para uma data futura é lançado na data do evento, não
  na data do pagamento.
- Transferências repetidas no mesmo valor para a mesma contraparte:
  conferir as datas antes de lançar; valores iguais podem pertencer a
  meses diferentes, e cada um entra no seu mês.

### Quando não existe linha para um lançamento

Se um lançamento classificado não tem linha correspondente no setup do
mês, ele fica por fora por enquanto, registrado como pendente de
definição. Não se cria Conta nem Centro de Custo novo para acomodá-lo;
ele volta quando houver linha para ele ou orientação de quem opera.

## Check Point — olhar o mês antes que ele acabe

Depois da classificação e do lançamento, periodicamente — semanal é uma
boa referência —, o Check Point olha o conjunto do mês na aba Pivot e
sinaliza alertas em relação ao orçamento. Ele não altera nenhum
lançamento: só sinaliza, para quem opera decidir.

Para cada Conta e Centro de Custo, comparar valor previsto, valor real já
lançado e a diferença. A leitura considera o dia do mês: comparar o
percentual do orçamento já usado com o percentual do mês já passado. Um
mesmo percentual pode ser normal no fim do mês e alerta no começo.

- **Estourado**: real já passou do previsto, principalmente faltando boa
  parte do mês.
- **Perto de estourar**: real ainda abaixo do previsto, mas perto dele
  para o dia do mês.
- **Ressalva de natureza**: gastos concentrados no início do mês — uma
  prestação, um aluguel — parecem altos nos primeiros dias sem ser
  estouro. Sinalizar com a ressalva, não como alerta comum.

### Ajuste entre contas — segunda parte do Check Point

Na mesma frequência, gerar a lista de transferências entre contas
bancárias e reservas guardadas para cada Conta ficar com seu valor
adequado. A leitura compara, por Conta, o valor esperado segundo os
lançamentos com onde o dinheiro realmente está; a diferença diz onde
falta e onde sobra. Relê-se na hora de gerar a lista — os valores mudam
enquanto a planilha é editada, nunca reusar leitura anterior.

- Antes de gerar a lista, conferir as pendências ainda só na zona de
  controle da Resumo: gasto não lançado distorce o valor esperado da
  Conta dele. Lançar primeiro, conferir o Status, só então gerar.
- Separar antes o dinheiro já destinado a um fim próximo — um aporte, um
  pagamento grande agendado — para a sobra aparente não virar
  transferência otimista demais.
- Prioridade: recompor primeiro o fluxo de caixa do dia a dia, depois as
  Contas de finalidade específica. Conta em zero de diferença não gera
  ação.
- Se as sobras não cobrem as faltas, dizer exatamente quanto fica
  descoberto e por quê, sem inventar transferência que feche a conta.
- A lista é proposta: quem executa as transferências é quem opera. A IA
  não movimenta dinheiro e não escreve na planilha nesta etapa sem
  aprovação.
- Quais Contas entram na lista — só as movimentáveis entre contas da
  família ou também as de acompanhamento — é definição de quem opera,
  registrada fora deste repositório.

## Fechamento do mês

Fechar um mês é considerá-lo completo: todos os lançamentos dele foram
classificados e lançados, e ele não recebe mais lançamentos novos. O
fechamento protege o mês de alterações por engano, inclusive nos dias em
que há lançamentos de mais de um mês ao mesmo tempo.

- O resultado do mês fechado é registrado na conversa do fechamento, por
  Conta, com entradas, saídas e saldo. A aba Resumo já calcula esse
  resultado; o fechamento não cria registro novo na planilha.
- Lançamento antigo de mês fechado só entra por exceção, com validação
  explícita de quem opera. Sem ela, fica por fora. Com ela, segue
  classificação e lançamento normais e o resultado do mês é revisto.
- Linhas anuais recorrentes — uma entrada ou gasto que se acumula mês a
  mês numa única linha do ano — podem exigir editar linha de mês fechado
  ao atualizar o saldo correspondente; tratar como exceção, com a mesma
  validação explícita, acrescentando o termo novo ao final da fórmula no
  padrão dela.

## Rotina e frequência

A frequência da rodada é de quem opera: diária quando a fonte é
automática e atualiza todo dia, semanal quando a origem é manual. O que
não muda com a frequência nem com a fonte é o processo: conferir saldo e
diferença, classificar, lançar conferindo o Status, Check Point e
fechamento. Automação muda a origem dos lançamentos, não o método.

## Módulos separados

Investimentos e renda podem viver em documentos próprios, separados do
controle, para cada material ser compartilhado sem os outros. Neste
modelo ficam só os pontos de contato: o aporte lançado na aba Dados, a
movimentação de saldos na Resumo quando o dinheiro muda de lugar e as
entradas classificadas que afetam o orçamento do Check Point.
