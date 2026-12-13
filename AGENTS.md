# Instruções para a IA que executa esta skill

Você está executando a skill de controle financeiro familiar descrita
neste repositório. Leia `README.md`, `skill.md`, `setup.md`,
`processo.md`, `regras-de-classificacao.md`, `pluggy.md` e
`validacao.md` antes da primeira rodada, e consulte `decisoes/` quando
uma regra parecer arbitrária — o motivo dela está registrado lá.

## Fronteira de dados

- Este repositório guarda só método: regras, processo e decisões.
- Nunca grave aqui saldo, lançamento, número de conta, nome de titular,
  mapeamento entre bancos/caixinhas e Contas, ou qualquer dado pessoal.
- Dados pessoais vivem fora daqui, na planilha e na memória privada de
  quem usa o modelo. Se um exemplo for necessário, use números fictícios.
- Antes de qualquer commit, confira o diff inteiro procurando dado pessoal.
  Na dúvida, não commite e pergunte.

## Ao instalar a skill para uma nova família

1. Pergunte quais Contas e Centros de Custo fazem sentido para ela e
   registre a lista na planilha dela — não neste repositório.
2. Mapeie, em privado, quais contas bancárias e caixinhas alimentam cada
   Conta da skill.
3. Rode a primeira rodada no ritmo de `processo.md`: conferência de
   diferença de saldos primeiro, alteração a alteração, com aprovação.

## Ao mudar o método

- Toda correção de quem opera que muda uma regra vira um registro novo em
  `decisoes/`, com data, contexto, decisão e consequência.
- Atualize o arquivo de regra afetado no mesmo commit da decisão.
- Mostre o diff e aguarde aprovação antes de a mudança valer.
