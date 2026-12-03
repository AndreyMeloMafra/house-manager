# Micro jornada: remover usuário de uma casa

## Objetivo

Permitir a remoção do vínculo de um usuário com uma casa.

## Atores

- **Morador ou Morador criador:** usuário autorizado a remover outro usuário.
- **Usuário removido:** pessoa cujo vínculo com a casa será encerrado.

## Informações necessárias

- **Casa:** casa da qual o usuário será removido.
- **Usuário solicitante:** usuário autenticado com papel Morador ou Morador criador.
- **Usuário a remover:** pessoa com vínculo ativo com a casa.

## Fluxo de sucesso

1. O usuário solicitante seleciona a casa e identifica a pessoa a remover.
2. O sistema verifica que o solicitante tem papel **Morador** ou **Morador criador**.
3. O solicitante confirma a remoção.
4. O sistema encerra o vínculo da pessoa com a casa.
5. A pessoa removida perde acesso à casa e seus dados; a alteração é sincronizada em tempo real para os demais usuários vinculados.

## Fluxos de falha

- **Permissão insuficiente:** usuário com papel Morador infantil ou Visitante não pode remover usuários.
- **Usuário sem vínculo ativo:** a remoção não é realizada e o sistema informa que a pessoa não está vinculada à casa.
- **Casa indisponível ou sem acesso:** a remoção não é realizada.
- **Falha ao salvar ou sincronizar:** o sistema não confirma a remoção como concluída nem apresenta o acesso como encerrado antes da confirmação.

## Cenários de teste

1. Dado um usuário com papel **Morador** ou **Morador criador** e outra pessoa vinculada à mesma casa, quando confirma a remoção, então o vínculo é encerrado.
2. Dado um usuário removido, quando tenta acessar a casa após a confirmação, então o acesso é recusado.
3. Dado um usuário com papel **Morador infantil** ou **Visitante**, quando tenta remover uma pessoa, então o sistema recusa a ação e mantém o vínculo ativo.
4. Dada uma pessoa sem vínculo ativo com a casa, quando o solicitante tenta removê-la, então o sistema informa que não há vínculo para remover.
5. Dada uma falha ao salvar a remoção, então o sistema não apresenta a ação como concluída.

## Decisões pendentes

- Se o usuário pode remover o próprio vínculo por esta jornada.
- Se o criador da casa pode ser removido por outro Morador e como preservar a responsabilidade pela casa.
