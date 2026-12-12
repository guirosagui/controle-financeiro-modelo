# Regras de classificação

Classificar é atribuir a cada movimentação uma Conta, um Centro de Custo
e, quando houver, uma Descrição. Estas são as regras do método; a lista
de Contas e Centros de cada família, e os mapeamentos por contraparte
dela, vivem na planilha e na memória privada de quem usa — nunca neste
repositório.

## Estrutura de um lançamento

| Campo | Obrigatório? | Para que serve |
| --- | --- | --- |
| Conta | Sim | A que envelope do controle o lançamento se refere |
| Centro de Custo | Sim | A que categoria o lançamento pertence |
| Descrição | Não | Detalha o lançamento, quando há algo a detalhar |

Sem Descrição, o lançamento continua completo. Qualificadores que quem
opera passa entre parênteses numa classificação são Descrição, não parte
do Centro de Custo: o Centro é sempre só o valor existente na aba Dados.

## Só opções existentes

Usar somente Contas e Centros de Custo que já existem na aba Dados. Não
criar opção nova para acomodar um lançamento. Se nada existente encaixa,
o lançamento fica "a classificar", registrado como pendente, e a dúvida
vai para quem opera.

## Convenção de sinais

- **Gasto é positivo.**
- **Entrada é negativa.**

Vale para valores individuais e agrupados. O meio de pagamento não muda
o sinal; quem define é a natureza do lançamento.

## Cartão de crédito é meio de pagamento

Cartão indica como um gasto foi pago, não a que Conta ou Centro ele
pertence.

- **Pagamento de fatura não é gasto**: é pagamento, sem classificar.
  Classificam-se os itens da fatura, um a um. Classificar também o
  pagamento contaria o mesmo valor duas vezes.
- **Item de cartão entra no mês da compra**, não no mês da fatura.
  Compra do fim de um mês que cai na fatura do mês seguinte lança no mês
  da compra.
- **O termo de saldo na aba Resumo usa somente a fatura em aberto**,
  nunca o saldo total do cartão. Parcelas futuras só entram quando
  aqueles meses forem lançados — nunca antecipadas.
- Ao ler a fonte, separar os itens do cartão por mês de fatura para
  saber o que compõe a fatura em aberto e o que é parcela futura.

## Entradas, resgates e transferências internas

- **Entradas também são classificadas**, com Conta, Centro de Custo e
  sinal negativo. Entrada não classificada deixa a diferença do período
  sem fechar.
- **Resgate de valor guardado não é gasto**: ele só libera o valor para a
  conta. O gasto é a transferência de destino feita com esse valor, em
  geral no mesmo dia e no mesmo valor. Classificar o destino, não o
  resgate, para não contar duas vezes.
- **Lançamento vindo de uma reserva separada** não entra na conta do
  saldo guardado de outra conta: conferir de onde ele saiu antes de
  atribuir.
- **Transferência entre contas da própria família** não é gasto nem
  entrada: é movimentação interna, tratada no ajuste entre contas (ver
  [`processo.md`](processo.md)), salvo quando ela representa de fato uma
  entrada ou saída de uma Conta do controle, conforme a definição de
  quem opera.

## Saldo comum e saldo guardado

Algumas contas têm dois componentes: o saldo comum, visível no extrato, e
o saldo guardado, em reservas ou aplicações vinculadas à conta. A fórmula
da célula da conta na aba Resumo traz os dois, e a soma é o saldo da
conta. O guardado não aparece detalhado no extrato: ao conferir, esperar
os dois componentes da fórmula, não só o saldo que o extrato mostra.

Quando a fonte mostra o mesmo valor guardado em duas bases — por
exemplo, bruto num lugar e líquido de imposto em outro —, comparar bruto
com bruto e líquido com líquido, e registrar qual base alimenta a
planilha.

## Datas: mês da compra, data do evento, meses vizinhos

- Item de cartão: mês da compra (acima).
- Gasto pago agora para data futura: lança na data do evento.
- Transferências repetidas no mesmo valor para a mesma contraparte:
  conferir as datas e separar o que é de cada mês antes de lançar.
- Mês fechado não recebe lançamento, salvo exceção explícita de quem
  opera (ver fechamento em [`processo.md`](processo.md)).

## Resíduo pequeno

Depois de classificadas as movimentações do período, pode sobrar um
resíduo pequeno que não corresponde a nenhuma movimentação identificada.
Com aprovação de quem opera, ele pode ser lançado no centro de ajuste
definido, com o sinal que fechar a diferença, para o total classificado
bater com a diferença calculada. Resíduo grande não é resíduo: é
divergência, e se investiga.

## Editar fórmulas: só o termo, ao final, no padrão

- Célula de saldo: mexer só no termo que está sendo atualizado,
  preservando os demais exatamente como estão.
- Célula de valor com fórmula: acrescentar o termo novo ao final, no
  padrão existente. Nunca substituir a fórmula nem resumir o histórico
  dela em um número só — a fórmula é o registro de como o total se
  compôs.
- Descrição no formato X + Y + Z: uma parcela por item, na mesma ordem,
  zeros nas posições que ainda não chegaram. Exemplo fictício:
  `=0+0+10+0`.
- Linha anual que acumula um parêntese por período segue o mesmo
  princípio: o período novo entra como parêntese novo ao final,
  preservando todos os anteriores. Exemplo fictício:
  `=(10+1)+(10+1)+(10+1)`.

## Mapeamentos por contraparte

Quem opera pode definir classificações fixas por contraparte ou
identificador: "tudo que vier de X classifica assim". Esses mapeamentos
são dados da família e ficam fora deste repositório. O método só pede:

- Registrar cada mapeamento com Conta, Centro de Custo, Descrição e a
  data em que foi definido, e se ele substitui um anterior.
- Aplicar o mapeamento sem presumir outra categoria.
- Lançamento fora do padrão esperado da conta é sinalizado, não
  classificado em silêncio.
- Sem regra registrada para um gasto, ele fica "a classificar" e a
  dúvida vai para quem opera — nenhuma categoria é presumida.

## Status (resumo)

A prova real da classificação é a célula Status da aba Resumo, em três
níveis pela diferença entre os dois lados da prova (limiares de
referência, na moeda de quem usa):

- **TRUE** — até 2: seguir.
- **Ajuste pequeno** — até 10: ajustar pelo centro de ajuste do mês
  corrente, só com aprovação.
- **Divergência** — acima de 10: parar e investigar antes de seguir.

Detalhe do comportamento por nível em [`processo.md`](processo.md).
Cotação de investimentos não deve afetar o Status: a linha de
rendimentos pendentes balanceia esse efeito.
