# Setup da skill — guia de instalação

O setup é a etapa em que a skill genérica é instalada para uma família
específica, na IA que ela escolher. Ele é conduzido pela IA, em conversa
com quem vai operar, e termina com a primeira rodada acompanhada. Nada do
que é definido aqui vai para este repositório: contas, mapeamentos e
valores vivem na memória privada daquela família e na planilha dela.

## 1. Inventário — contas, cartões e fonte de dados

Quem opera diz quais contas bancárias e cartões a família tem, de quem é
cada um, e por qual fonte os dados vão chegar: Open Finance, extrato por
e-mail, print enviado à IA, formulário manual ou outra ferramenta de
leitura. A fonte é escolha de quem opera; o processo é o mesmo.

- Conta de outro titular segue regra própria de consentimento: entra só
  com a autorização daquela pessoa, nos canais dela.
- Acesso somente de leitura onde basta ler; credenciais nunca ficam em
  arquivo nem em conversa.

## 2. Proposta a partir de um extrato recente

Nesta fase, o extrato é amostra, não prova. Qualquer extrato recente
serve — dias a mais ou a menos, período não fechado, sem saldo inicial
nem final: nada disso impede a proposta. A IA só precisa enxergar o
padrão de gastos e entradas da família para propor a estrutura; não se
pede conciliação, saldo de abertura ou período exato nesta etapa. O
rigor de conferência por diferença de saldos pertence à rotina e à
primeira rodada acompanhada (passo 5), quando já existe planilha e
Status para provar.

Com o extrato em mãos, a IA propõe a estrutura do controle:

- **Contas** — os grandes destinos do dinheiro da família. Banco e
  cartão são instituições e meios de pagamento, não Contas do modelo.
- **Centros de Custo** — as naturezas de gasto e entrada dentro de cada
  Conta, propostas a partir do padrão real do extrato, com a evidência
  que as sustenta (contrapartes, recorrência, peso no mês) — não de uma
  taxonomia genérica de orçamento doméstico. Gavetas vagas que misturam
  naturezas diferentes são sinal de proposta fraca.
- **Centro de entrada** — a proposta inclui sempre como as receitas
  entram na estrutura (salário e outras entradas são Centros, com
  Descrições próprias), não só os gastos.
- **Descrições recorrentes** — os itens que se repetem todo mês, agrupados
  a partir das contrapartes do extrato.

Quem opera aprova a proposta ajustando: renomeia, junta o que é a mesma
coisa, separa o que mistura naturezas diferentes, descarta o que foi
pontual. A aprovação é em blocos — Contas, depois Centros, depois
Descrições e linhas base — para não virar dezenas de perguntas, mantido
o direito de corrigir item a item dentro de cada bloco. A estrutura
aprovada é registrada na planilha da família — a partir daí, só se usam
Contas e Centros que existem nela.

Do mesmo extrato saem as **linhas base do Setup Mensal**: as linhas
recorrentes que formam a estrutura mínima de qualquer mês, identificadas
por Conta, Centro de Custo e Descrição. Itens pontuais daquele mês ficam
fora das linhas base.

## 3. Mapeamento privado

Definir, em privado, como o dinheiro real se liga ao modelo:

- Qual conta bancária ou cartão alimenta qual Conta do controle.
- Onde fica cada reserva (caixinhas, aplicações, saldos separados) e para
  qual Conta ela conta.
- Qual Centro absorve o resíduo pequeno de fechamento, se houver.
- Os limiares de Status e o nível de autonomia inicial — o padrão é
  começar acompanhado, alteração a alteração.

## 4. Planilha da família

Criar a planilha com as abas do método — dados, resumo com Status e
pivot de previsto versus real — e registrar nela as Contas, os Centros
e as linhas base aprovados. Saldos iniciais são anotados na aba de
resumo: são o ponto de partida da primeira conferência de diferença.

## 5. Primeira rodada acompanhada

O setup termina rodando, não configurando: a primeira rodada segue o
`processo.md` no nível acompanhado — conferência de saldo conta por
conta, classificação proposta, lançamento um a um com Status conferido
a cada passo. É nessa rodada que a estrutura proposta encontra a
realidade: o que faltar vira ajuste de Conta, Centro ou Descrição, e
cada correção que mudar uma regra vira registro em `decisoes/`.

## 6. Rotina

Combinar a frequência e o horário da rodada recorrente, conforme a fonte
de dados: fonte que atualiza uma vez por dia pede rodada diária; extrato
manual pede a frequência com que quem opera consegue enviar. A rotina
só propõe; escrever na planilha segue o nível de autonomia vigente.
