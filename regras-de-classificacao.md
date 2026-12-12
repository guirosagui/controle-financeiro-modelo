# Regras de classificação

Todo lançamento tem Conta e Centro de Custo; Descrição é opcional.
Usar somente Contas e Centros que já existem na planilha — não criar novos.

- Gasto é positivo; entrada é negativa.
- Pagamento de fatura de cartão não é gasto: é pagamento, sem classificar.
- Lançamento de cartão entra no mês da compra, não no mês da fatura.
- O termo de saldo na aba de resumo usa somente a fatura em aberto,
  nunca o saldo total do cartão. Parcelas futuras só entram quando
  aqueles meses forem lançados.
- Gasto pago agora para data futura lança na data do evento.
- Mês fechado não recebe lançamento, salvo exceção explícita de quem opera.

## Status

- TRUE: diferença de até R$ 2 — seguir.
- Ajuste pequeno: até R$ 10 — ajustar pelo Mercado do mês corrente.
- Divergência: acima de R$ 10 — parar e investigar antes de seguir.

Cotação de investimentos não deve afetar o Status: a linha de rendimentos
pendentes balanceia esse efeito.
