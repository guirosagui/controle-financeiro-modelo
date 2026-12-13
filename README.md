# Skill de Controle Financeiro Familiar

Skill para uma IA operar a gestão financeira de uma família: método,
regras, processo, guia de instalação e planilha-modelo. Este repositório
guarda apenas instruções e regras — nenhum dado pessoal, saldo ou conta
bancária. Os dados vivem fora daqui, na planilha de quem usa a skill.

A skill é o pacote transferível. O agente é a IA que a executa com
memória da família, acesso aos dados, ferramentas, rotina e um nível de
autonomia combinado.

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

## Como começar

Entregue este repositório à sua IA de preferência e cole este prompt:

> Quero adotar a skill de controle financeiro familiar deste repositório:
> https://github.com/guirosagui/controle-financeiro-modelo
>
> Leia estes documentos antes de começar (versão web, legível online):
> - Visão geral: https://guirosagui.github.io/controle-financeiro-modelo/
> - README: https://guirosagui.github.io/controle-financeiro-modelo/README.html
> - AGENTS.md: https://guirosagui.github.io/controle-financeiro-modelo/AGENTS.html
> - skill.md: https://guirosagui.github.io/controle-financeiro-modelo/skill.html
> - setup.md: https://guirosagui.github.io/controle-financeiro-modelo/setup.html
> - processo.md: https://guirosagui.github.io/controle-financeiro-modelo/processo.html
> - regras-de-classificacao.md: https://guirosagui.github.io/controle-financeiro-modelo/regras-de-classificacao.html
> - validacao.md: https://guirosagui.github.io/controle-financeiro-modelo/validacao.html
>
> Depois conduza o setup comigo, passo a passo: inventário das minhas
> contas e cartões, escolha da fonte de dados e proposta de Contas,
> Centros de Custo e Descrições a partir do extrato do meu último mês.
> Não presuma nada sobre a minha família — pergunte. Começamos no nível
> de autonomia acompanhado: você propõe, eu aprovo, alteração a alteração.

## Arquivos

- [`processo.md`](processo.md) — o processo completo: conferência de
  saldo e diferença, classificação, Status em três níveis, Setup Mensal,
  lançamento um a um, Check Point com ajuste entre contas e fechamento
  do mês
- [`regras-de-classificacao.md`](regras-de-classificacao.md) — Conta,
  Centro de Custo, Descrição, sinais, cartão no mês da compra, entradas,
  resgates, resíduo e edição de fórmulas
- [`pluggy.md`](pluggy.md) — fontes de dados: Open Finance ou fonte
  manual, e as travas de leitura que valem para qualquer fonte
- [`validacao.md`](validacao.md) — como validar gastos pendentes com
  outra pessoa da família, sem jargão do controle
- [`skill.md`](skill.md) — o que é a skill, como ela se diferencia do
  agente que a executa, os sete passos e o que falta para outra família
  adotar
- [`setup.md`](setup.md) — guia de instalação: inventário de contas e
  cartões, proposta de estrutura a partir do extrato do último mês,
  mapeamento privado e primeira rodada acompanhada
- `planilha-modelo.xlsx` — planilha vazia de partida, com as abas Dados,
  Resumo (com Status) e Pivot e as fórmulas do método
- [`decisoes/`](decisoes/) — registro de decisões do método, com contexto e justificativa
- [`AGENTS.md`](AGENTS.md) — instruções para a IA que for executar a skill
