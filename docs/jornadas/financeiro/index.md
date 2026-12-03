# Jornada proposta: acompanhar o financeiro doméstico

## Objetivo

Acompanhar as contas da casa, os pagamentos e a divisão das despesas entre os moradores. A proposta parte do [fluxo observado na planilha](../../revisao-features-planilha.md).

## Registrar despesas e pagamentos

1. Na casa ativa, um morador autorizado informa descrição, tipo, categoria, valor, vencimento, se a despesa é compartilhada e quem responde pelo pagamento.
2. A despesa fica pendente até o registro do pagamento. O registro pode incluir a data do pagamento.
3. Uma despesa pendente com vencimento anterior à data atual aparece como vencida. Uma despesa sem vencimento aparece separadamente e fica fora dos totais por mês de vencimento.

## Consultar o mês e o rateio

1. O morador seleciona o mês de referência e consulta receitas, despesas, valores pagos e pendentes e saldo.
2. O sistema calcula a participação proporcional à renda de cada morador nas despesas compartilhadas. Nas despesas individuais, atribui o valor integral à pessoa responsável.
3. O resumo distingue quanto cada morador deve pelo rateio e quanto está sob sua responsabilidade de pagamento.

## Decisões pendentes

- Definir quem pode visualizar e editar rendas, despesas individuais e pagamentos. Aprovar essas regras antes de incluir registros financeiros na sincronização da casa.
- Definir como o rateio trata renda total zero, arredondamento e mudanças de renda ao longo do tempo.
- Confirmar se a data do pagamento é obrigatória, se o pagamento pode ser desfeito e como fica o histórico quando um lançamento muda.
