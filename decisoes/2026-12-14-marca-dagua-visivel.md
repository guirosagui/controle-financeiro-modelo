# Marca d'água visível ao lado do Status

Data: 2026-12-14

Contexto: a rotina diária guardava a marca d'água — a data da transação
mais recente já processada — só num arquivo da IA, invisível para quem
opera. Ao fechar uma rodada, quem opera perguntou o que era a marca e
se valia deixá-la numa célula da planilha ao lado do Status.

Decisão: a marca d'água é parte do método. Ela só avança após rodada
bem-sucedida e lançada; a busca seguinte parte dela com folga de alguns
dias e deduplicação por identificador, para capturar itemização tardia
sem duplicar. O registro que a rotina lê continua sendo a fonte, e a
data é espelhada numa célula visível da aba Resumo, ao lado do Status,
no formato `Fonte até DD/MM/AAAA`.

Consequência: quem opera enxerga de relance, junto do Status, até onde
o controle está atualizado, sem depender da memória da IA; e editar a
célula por engano não quebra a rotina, porque ela é espelho, não fonte.
