# Fontes de dados: de onde vêm os extratos

A fonte é escolha de quem opera. Open Finance — via um agregador como o
Pluggy, no Brasil — é uma opção; extrato exportado e enviado por e-mail,
print enviado à IA, arquivo CSV, formulário preenchido manualmente ou
outra ferramenta de leitura servem igual, inclusive para quem não tem
Open Finance, por não morar no país onde ele existe. O processo é o
mesmo; só muda como a IA acessa os dados.

## Princípios para qualquer fonte

- **Só leitura.** A fonte lê saldos e movimentações; nunca movimenta
  dinheiro. Nenhuma credencial bancária faz parte do método nem deste
  repositório. Scripts ou serviços que pedem a senha do banco estão fora
  do modelo.
- **Consentimento de quem é dono da conta.** Conta de outra pessoa da
  família segue regra própria: ela autoriza, nos canais dela. Testar
  primeiro com quem opera e só depois escalar, com o consentimento de
  cada titular.
- **Revogável.** Conexão automática precisa poder ser revogada a
  qualquer momento por quem autorizou.
- **Fonte única por rodada.** Não misturar períodos de fontes
  diferentes na mesma conferência (ver [`processo.md`](processo.md)).

## Travas de leitura

Nasceram da leitura automática, mas valem para qualquer fonte:

- **Conferir titular e conta antes de ler.** Contas do mesmo banco de
  pessoas diferentes são a armadilha clássica: dois itens com a mesma
  cara, titulares diferentes. Antes de ler qualquer item, confirmar
  titular e número da conta ou do cartão.
- **Registrar a conta exata de cada lançamento.** Nunca atribuir só pelo
  nome do banco. Lançamento fora do padrão esperado daquela conta é
  sinalizado, não classificado em silêncio. Âncoras conhecidas de cada
  conta — um débito recorrente característico, por exemplo — ajudam a
  confirmar que é a conta certa.
- **Conferência de diferença antes de classificar.** Saldo atual contra
  saldo anotado; a diferença precisa bater com as movimentações novas.
  Se não bater, parar e investigar antes de propor ou lançar.
- **Cartão separado por mês de fatura.** Para o termo de saldo vale só a
  fatura em aberto, nunca o saldo total do cartão; os itens lançam no
  mês da compra e as parcelas futuras esperam o mês delas.
- **Marca d'água da rodada.** Guardar a data da transação mais recente
  já processada, avançar só após rodada lançada, buscar com folga e
  deduplicar por identificador, e espelhar a data numa célula visível ao
  lado do Status (ver [`processo.md`](processo.md)).
- **Limites da fonte são declarados.** Se a fonte só traz data, nome e
  valor, é só isso que a classificação — e a validação com outra pessoa
  — pode usar. Hora e tipo de cartão só entram quando a fonte traz.
- **A IA propõe; escrever segue o nível de autonomia.** A fonte não
  escreve na planilha por conta própria em nenhum nível.

## Fonte automática (Open Finance e agregadores)

- A autorização é dada pelo titular dentro do aplicativo do próprio
  banco, com escopo só de leitura.
- A frequência da rodada acompanha a atualização da fonte: se ela
  atualiza uma vez por dia, consultar mais vezes não traz lançamento
  novo.
- Credenciais de acesso à fonte ficam no cofre de segredos da
  ferramenta, nunca em arquivo do repositório, na planilha ou na
  conversa. Chave temporária gerada por consulta não é senha permanente
  e não se guarda.
- Identificadores estáveis de contas e investimentos, quando a fonte os
  oferece, ajudam a reconhecer o mesmo item entre leituras — mas a
  estabilidade deve ser conferida antes de confiar: se o identificador
  mudar, refazer o cruzamento por valor, data e características, em
  privado, fora deste repositório.

## Fonte manual (extrato, print, formulário)

- Formato preferido: o mais fácil de ler e conferir — CSV quando
  houver; outros formatos quando não houver.
- Quem opera exporta e envia; a IA classifica a partir do arquivo e
  devolve a proposta.
- Print serve para saldo e movimentações curtas; para período longo,
  arquivo estruturado evita erro de leitura.
- Formulário preenchido à mão é a fonte de quem prefere registrar gasto
  a gasto: cada resposta vira uma linha candidata a lançamento, e a
  conferência de diferença de saldo continua sendo a prova de que nada
  ficou de fora.
