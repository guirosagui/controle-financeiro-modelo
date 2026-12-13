# O agente de controle financeiro

Este repositório guarda o método. Um agente nasce quando uma IA junta quatro
coisas: as instruções daqui, acesso às ferramentas de quem opera, a memória
privada daquela família e um nível de autonomia combinado.

## Os sete passos, e onde este modelo está

1. **Definir o trabalho** — classificar, lançar e conferir; não movimentar
   dinheiro. Feito: é o escopo descrito no README e no `processo.md`.
2. **Escrever as instruções** — processo, regras e decisões em texto que
   qualquer IA lê. Feito: `processo.md`, `regras-de-classificacao.md`,
   `pluggy.md`, `validacao.md`, `decisoes/` e `AGENTS.md`.
3. **Dar as mãos** — conectar a fonte de dados escolhida (Open Finance,
   e-mail, print, formulário ou outra ferramenta) e a planilha, com o mínimo
   de permissão: leitura onde basta ler. Funciona para quem criou o modelo;
   o caminho para outra pessoa conectar as próprias contas é o
   [`setup.md`](setup.md), o guia de instalação.
4. **Separar a memória privada** — mapeamentos, contas e saldos fora das
   instruções, acessíveis só ao agente daquela família. Feito por desenho;
   o setup define o que essa memória precisa conter.
5. **Calibrar a autonomia** — começar acompanhado, alteração a alteração, e
   subir de nível com a confiança; divergência de Status interrompe em
   qualquer nível. Feito: parâmetro registrado no `processo.md`.
6. **Criar o ciclo de aprendizado** — cada correção vira regra registrada.
   Feito: é o papel de `decisoes/`.
7. **Agendar a rotina** — o agente roda no horário combinado e reporta.
   Funciona para quem criou o modelo; a receita para outra pessoa agendar
   na IA dela entra no guia de instalação.

## O que falta para outra pessoa adotar

- ~~Uma planilha-modelo vazia~~ — feita: `planilha-modelo.xlsx`, com as
  abas Dados, Resumo (com Status) e Pivot, fórmulas do método e nenhum dado.
- O guia de instalação ([`setup.md`](setup.md)): inventário de contas e
  cartões, proposta de Contas/Centros/Descrições a partir do extrato do
  último mês, mapeamento privado, nível de autonomia e primeira rodada.
- Um teste com uma segunda família, para descobrir onde as instruções
  pressupõem o contexto de quem criou o modelo.
- Uma licença, se o repositório um dia voltar a ser público.

Enquanto isso não existe, o agente existe para uma família: a que o criou.
O repositório é a parte transferível — o cérebro documentado. Mãos, memória
privada e confiança calibrada cada família constrói as suas.
