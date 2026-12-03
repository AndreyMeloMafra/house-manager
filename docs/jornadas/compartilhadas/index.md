# Regras compartilhadas entre jornadas

Este documento reúne comportamentos e regras comuns às jornadas principais. As jornadas específicas devem referenciá-lo em vez de repetir essas regras.

## Contexto da casa

- O usuário acessa uma lista com as casas que criou e as casas das quais participa por convite aceito.
- Antes de usar uma funcionalidade vinculada a uma casa, o usuário seleciona a casa.
- A casa selecionada define o contexto das operações subsequentes até que outra casa seja selecionada.
- Dados de casas diferentes não devem ser misturados.

## Acesso e participação

- Uma pessoa passa a ter acesso a uma casa por convite enviado pelo criador da casa e aceito pela pessoa convidada.
- O usuário convidado só passa a integrar a lista de participantes após aceitar o convite.
- Quando uma casa é excluída, todos os usuários vinculados a ela são desvinculados e deixam de ter acesso à casa.
- Os papéis disponíveis para um vínculo com a casa são:
  - **Morador**
  - **Morador infantil**
  - **Visitante**
  - **Morador criador**
- **Morador:** tem permissões administrativas para gerenciar a casa, equivalentes às de um administrador.
- **Morador** e **Morador criador:** podem convidar/admitir pessoas na casa e remover usuários vinculados.
- **Morador** e **Morador criador:** podem gerenciar as permissões de acesso dos outros usuários vinculados à casa.
- **Morador infantil:** pode usar as funcionalidades da casa, mas não pode editar a lista de compras nem concluir manutenções.
- **Visitante:** pode somente visualizar as informações da casa; não pode criar, editar, concluir ou remover informações.
- O papel **Morador infantil** pode ser alterado para **Morador** por um usuário autorizado a gerenciar permissões.
- O papel **Visitante** não pode ser alterado para outro papel. Para que um Visitante passe a ser Morador, um usuário autorizado deve remover seu vínculo atual e enviar um novo convite com o papel Morador.
- **Morador criador:** recebe as permissões de Morador e, adicionalmente, é o único papel autorizado a excluir a casa.
- Todos os papéis podem visualizar as informações replicadas da casa a que estão vinculados; as diferenças entre papéis se aplicam às ações permitidas, não à disponibilidade de leitura.
- As regras específicas de cada jornada devem aplicar essas permissões e impedir ações não autorizadas.
- O usuário que cria a casa recebe o papel **Morador criador**.
- O papel inicial de um convidado é definido por um usuário autorizado a gerenciar permissões. O papel **Morador criador** é reservado ao criador da casa.
- O identificador para envio de convites e o ciclo de vida dos convites ainda precisam ser definidos.

### Cenários de autorização

1. Dado um usuário com papel **Morador**, quando executa uma ação administrativa permitida na casa, então a ação é autorizada.
2. Dado um usuário com papel **Morador infantil**, quando tenta editar a lista de compras ou concluir uma manutenção, então a ação é recusada.
3. Dado qualquer usuário vinculado, independentemente do papel, quando consulta informações replicadas da casa, então a visualização é permitida.
4. Dado um usuário com papel **Visitante**, quando tenta criar, editar, concluir ou remover informações, então a ação é recusada.
5. Dado um usuário com papel **Morador**, **Morador infantil** ou **Visitante**, quando tenta excluir a casa, então a ação é recusada.
6. Dado o criador da casa com papel **Morador criador**, quando solicita excluir a casa, então a ação é autorizada.
7. Dada uma casa excluída, quando qualquer usuário anteriormente vinculado consulta sua lista de casas ou tenta acessar a casa, então ela não aparece como disponível e o acesso é recusado.
8. Dado um usuário com papel **Morador** ou **Morador criador**, quando envia um convite válido, remove um usuário vinculado ou altera as permissões de outro usuário, então a ação é autorizada, respeitando as restrições dos papéis.
9. Dado um usuário com papel **Morador infantil** ou **Visitante**, quando tenta convidar alguém, remover um usuário ou gerenciar permissões, então a ação é recusada.
10. Dado um usuário com papel **Morador infantil**, quando um Morador ou Morador criador altera seu papel para **Morador**, então a alteração é autorizada.
11. Dado um usuário com papel **Visitante**, quando um Morador ou Morador criador tenta alterar seu papel, então a alteração é recusada.
12. Dado um usuário com papel **Visitante** que deve passar a ser Morador, quando um usuário autorizado remove seu vínculo e envia um novo convite com papel **Morador**, então a nova associação só é criada após o aceite do convite.

## Exclusão da casa

- Somente o criador da casa, identificado pelo papel **Morador criador**, pode excluí-la.
- Ao excluir a casa, todos os usuários vinculados são desvinculados.
- Ao excluir a casa, todos os convites pendentes relacionados a ela são excluídos.
- A exclusão também remove todas as listas de compras, atividades e manutenções vinculadas à casa.
- Após a exclusão, nenhum usuário anteriormente vinculado mantém acesso à casa ou aos dados removidos.

## Compartilhamento e sincronização

- Informações e alterações associadas a uma casa são compartilhadas e sincronizadas em tempo real para todos os usuários vinculados a ela.
- O compartilhamento abrange o cadastro da casa, moradores, lista de compras, atividades e manutenções.
- Todos os usuários vinculados podem visualizar essas informações replicadas, independentemente do papel; ações de criação, alteração e conclusão continuam sujeitas às permissões do papel.
- Quando os dados da casa são atualizados, todos os usuários vinculados podem visualizar os dados atualizados em tempo real.
- Após aceitar um convite, o novo participante pode consultar as informações atuais da casa e recebe em tempo real as alterações subsequentes.
- Para usuários conectados, as alterações devem ficar disponíveis sem exigir atualização manual da tela.
- Se não for possível sincronizar uma alteração, o sistema deve informar que os dados podem estar desatualizados e não apresentar a sincronização como concluída.

## Tratamento comum de falhas

- Falhas de validação devem indicar quais informações precisam ser corrigidas.
- Falhas ao salvar ou sincronizar não devem ser apresentadas como operações concluídas.
- Uma casa indisponível ou sem acesso não deve expor dados de outra casa como substituição.
