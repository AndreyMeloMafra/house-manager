# Micro jornada: gerenciar permissões de acesso

## Objetivo

Permitir que usuários autorizados gerenciem o papel de acesso de outras pessoas vinculadas à casa.

## Atores

- **Morador ou Morador criador:** usuário autorizado a gerenciar permissões de outras pessoas.
- **Usuário alvo:** pessoa vinculada à casa cuja permissão será consultada ou alterada.

## Informações necessárias

- **Casa:** casa selecionada.
- **Usuário alvo:** pessoa vinculada à casa.
- **Papel atual e novo papel:** papel atual e papel pretendido entre Morador, Morador infantil ou Visitante; Morador criador é reservado ao criador.

## Regras de negócio

- Somente usuários com papel **Morador** ou **Morador criador** podem gerenciar as permissões de outros usuários.
- Usuários com papel **Morador infantil** ou **Visitante** não podem alterar permissões.
- O papel **Morador infantil** pode ser alterado para **Morador** por um usuário autorizado.
- O papel **Visitante** não pode ser alterado. Para que a pessoa passe a ser Morador, seu vínculo atual deve ser removido e um novo convite deve ser enviado com o papel **Morador**.
- O papel inicial atribuído a um convidado é escolhido por um Morador ou Morador criador durante o convite.
- A alteração de permissão é compartilhada com os usuários vinculados conforme as regras de sincronização em tempo real.

## Fluxo de sucesso

1. Um Morador ou Morador criador seleciona a casa e consulta as pessoas vinculadas.
2. Seleciona outra pessoa e escolhe um papel permitido, respeitando as transições autorizadas.
3. O sistema valida a autorização e as restrições do papel alvo.
4. O sistema salva a alteração e atualiza o papel da pessoa.
5. A permissão atualizada fica visível em tempo real para os usuários vinculados.

## Fluxos de falha

- **Permissão insuficiente:** a solicitação é recusada se o solicitante não for Morador ou Morador criador.
- **Tentativa de alterar Visitante:** a alteração é recusada; para que se torne Morador, o vínculo deve ser removido e deve ser enviado um novo convite com esse papel.
- **Papel inicial inválido:** não é possível atribuir o papel reservado **Morador criador** a um convidado.
- **Transição não permitida:** uma alteração que não esteja entre as transições autorizadas é recusada.
- **Usuário alvo não vinculado:** a alteração não é aplicada e o sistema informa que não há vínculo ativo.
- **Tentativa de alterar o próprio papel:** a solicitação não é aceita como gerenciamento de permissões de outro usuário.
- **Falha ao salvar ou sincronizar:** o sistema não confirma a alteração como concluída.

## Cenários de teste

1. Dado um Morador ou Morador criador, quando altera o papel de um Morador infantil para Morador, então a alteração é salva e sincronizada.
2. Dado um usuário com papel Visitante, quando um Morador ou Morador criador tenta alterar seu papel, então a alteração é recusada.
3. Dado um Visitante que passará a ser Morador, quando um usuário autorizado remove seu vínculo e envia um novo convite com papel Morador, então o papel Morador só é atribuído após a aceitação do convite.
4. Dado um usuário com papel Morador infantil ou Visitante como solicitante, quando tenta alterar o papel de outra pessoa, então a ação é recusada.
5. Dado um usuário alvo sem vínculo ativo com a casa, quando se tenta alterar seu papel, então nenhuma alteração é realizada.
6. Dada uma falha ao salvar ou sincronizar, então o sistema não informa que o papel foi atualizado.

## Decisões pendentes

- Se o papel Morador criador pode ser atribuído ou transferido para outra pessoa.
- Se um usuário pode alterar o próprio papel por algum fluxo administrativo.
- Quais outras transições de papel são permitidas além de Morador infantil para Morador.
