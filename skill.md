# A skill de controle financeiro familiar

Este repositório guarda uma **skill**: o pacote transferível de método,
regras, processo, setup e planilha-modelo que ensina uma IA a operar o
controle financeiro de uma família.

A skill, sozinha, não é um agente. O **agente** é a IA que a executa
quando junta quatro coisas: as instruções daqui, acesso às ferramentas
de quem opera, a memória privada daquela família e um nível de autonomia
combinado. Sem memória, ferramentas e rotina, há uma IA seguindo a skill
manualmente; com elas, a skill passa a operar como parte de um agente.

## Os sete passos, e onde esta skill está

1. **Definir o trabalho** — classificar, lançar e conferir; não movimentar
   dinheiro. Feito: é o escopo descrito no README e no `processo.md`.
2. **Escrever as instruções** — processo, regras e decisões em texto que
   qualquer IA lê. Feito: `processo.md`, `regras-de-classificacao.md`,
   `pluggy.md`, `validacao.md`, `decisoes/` e `AGENTS.md`.
3. **Dar as mãos** — conectar a fonte de dados escolhida (Open Finance,
   e-mail, print, formulário ou outra ferramenta) e a planilha, com o mínimo
   de permissão: leitura onde basta ler. Funciona para quem criou a skill;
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
7. **Agendar a rotina** — o agente que executa a skill roda no horário
   combinado e reporta. Funciona para quem criou a skill; a receita para
   outra pessoa agendar na IA dela entra no guia de instalação.

## O que falta para outra pessoa adotar

- ~~Uma planilha-modelo vazia~~ — feita: `planilha-modelo.xlsx`, com as
  abas Dados, Resumo (com Status) e Pivot, fórmulas do método e nenhum dado.
- O guia de instalação ([`setup.md`](setup.md)): inventário de contas e
  cartões, proposta de Contas/Centros/Descrições a partir de um extrato
  recente, mapeamento privado, nível de autonomia e primeira rodada.
- Testes com outras IAs e com uma segunda família, para descobrir onde as
  instruções pressupõem o contexto de quem criou a skill.
- Uma licença para o repositório público.

Enquanto isso não existe, a skill já opera para uma família: a que a
criou. O repositório é a parte transferível. Mãos, memória privada e
confiança calibrada cada família constrói as suas, com a IA que escolher.
