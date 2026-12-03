# Micro jornada: excluir casa

## Objetivo

Permitir que o criador exclua a casa e remova os dados e vínculos associados a ela.

## Ator

Criador da casa, identificado pelo papel **Morador criador**.

## Informações necessárias

- **Casa:** casa que será excluída.
- **Usuário solicitante:** usuário autenticado que solicita a exclusão.
- **Dados associados:** usuários vinculados, convites pendentes, listas de compras, atividades e manutenções pertencentes à casa.

## Regras de negócio

- Somente o criador da casa pode excluí-la.
- O criador recebe o papel **Morador criador**, que tem as permissões de Morador e é o único papel autorizado a excluir a casa.
- A exclusão remove todos os vínculos dos usuários com a casa.
- A exclusão remove todos os convites pendentes relacionados à casa.
- A exclusão remove todas as listas de compras, atividades e manutenções vinculadas à casa.
- Após a exclusão, a casa e seus dados deixam de estar disponíveis para todos os usuários anteriormente vinculados.

## Fluxo de sucesso

1. O criador seleciona a casa que deseja excluir.
2. Solicita a exclusão.
3. O sistema verifica que o solicitante é o criador com papel **Morador criador**.
4. O sistema exclui a casa, desvincula todos os usuários e remove os convites pendentes, listas de compras, atividades e manutenções associadas.
5. O sistema confirma a exclusão; a casa deixa de aparecer nas listas de todos os usuários anteriormente vinculados, inclusive o criador, e o acesso é encerrado.

## Fluxos de falha

- **Solicitante não é o criador:** a exclusão é recusada, mesmo que o solicitante tenha papel Morador com permissões administrativas.
- **Casa indisponível ou já excluída:** o sistema informa que a casa não pode ser excluída e não apresenta a operação como concluída.
- **Falha durante a exclusão:** o sistema informa a falha e não confirma a exclusão como concluída.

## Cenários de teste

1. Dada uma casa existente, quando o criador com papel **Morador criador** solicita sua exclusão, então a casa é removida.
2. Dada uma casa vinculada a vários usuários, quando o criador a exclui, então todos os vínculos são removidos, a casa deixa de aparecer nas listas desses usuários e o acesso é encerrado para todos.
3. Dada uma casa com convites pendentes, listas de compras, atividades e manutenções, quando o criador a exclui, então todos esses registros associados também são removidos.
4. Dado um usuário com papel **Morador**, **Morador infantil** ou **Visitante**, quando solicita a exclusão, então o sistema recusa a ação e preserva a casa e seus dados.
5. Dada uma falha durante a exclusão, então o sistema não informa que a casa e os dados associados foram removidos com sucesso.
