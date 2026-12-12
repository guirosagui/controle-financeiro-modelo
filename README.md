# Modelo de Controle Financeiro Familiar

Sistema de gestão financeira familiar operado com IA. Este repositório guarda
apenas instruções e regras do método — nenhum dado pessoal, saldo ou conta
bancária. Os dados vivem fora daqui, na planilha de quem usa o modelo.

## Como funciona

1. A planilha é a fonte dos números: saldos por conta, lançamentos e status.
2. A IA recebe os extratos pela fonte que quem opera escolher — Open
   Finance, e-mail, print, formulário ou outra ferramenta de leitura —,
   propõe classificações e calcula. A fonte muda o acesso aos dados, não
   o processo.
3. Ao alterar a planilha, o nível de autonomia da IA é um parâmetro de
   quem opera: começa acompanhado, alteração a alteração, e pode crescer
   com a confiança até a rodada autônoma com relatório.
4. Cada decisão que muda o método vira um registro em `decisoes/`.

## Arquivos

- [`processo.md`](processo.md) — a rotina diária, passo a passo
- [`regras-de-classificacao.md`](regras-de-classificacao.md) — Conta, Centro de Custo, Descrição e Status
- [`pluggy.md`](pluggy.md) — leitura via Open Finance e suas travas
- [`decisoes/`](decisoes/) — registro de decisões do método, com contexto e justificativa
- [`AGENTS.md`](AGENTS.md) — instruções para a IA de quem adotar o modelo
