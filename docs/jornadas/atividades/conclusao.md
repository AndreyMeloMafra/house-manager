# Micro jornada proposta: concluir tarefa doméstica

1. Um morador autorizado consulta as tarefas em aberto na casa. Uma tarefa pode estar atribuída a uma pessoa ou a mais de um morador.
2. O morador registra a conclusão e a data de realização. O sistema atualiza a última realização.
3. Se a tarefa tiver frequência definida, a próxima data é calculada a partir da realização registrada. A tarefa eventual fica sem próxima repetição automática.

## Cenários propostos

- Uma tarefa semanal realizada na terça-feira tem a próxima data prevista para a terça-feira seguinte.
- Uma tarefa eventual concluída fica sem nova data de repetição.
- Se a gravação falhar, a última realização e a próxima data confirmadas são preservadas.

Ainda é preciso definir como reabrir uma conclusão, como representar a próxima ocorrência no status e quem pode concluir uma tarefa atribuída a outra pessoa.
