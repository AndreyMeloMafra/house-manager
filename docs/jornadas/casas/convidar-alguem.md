# Micro jornada: convidar alguém para a casa

## Objetivo

Permitir que um Morador ou Morador criador convide outra pessoa para participar da casa e compartilhar suas informações.

## Atores

- **Morador ou Morador criador:** usuário autorizado a enviar o convite.
- **Pessoa convidada:** usuário que recebe e pode aceitar o convite.

## Informações necessárias

- **Casa:** casa para a qual o convite será enviado.
- **Pessoa convidada:** identificador usado para localizar a conta; o tipo de identificador ainda será definido.
- **Papel na casa:** Morador, Morador infantil ou Visitante; definido pelo usuário que envia o convite. O papel Morador criador é reservado ao criador da casa.
- **Criador:** usuário que iniciou o convite; determinado pelo usuário autenticado.

## Fluxo de sucesso

1. Um usuário com papel **Morador** ou **Morador criador** seleciona a casa e inicia o convite.
2. Informa o identificador da pessoa convidada.
3. Seleciona o papel inicial da pessoa convidada: Morador, Morador infantil ou Visitante.
4. O sistema valida a solicitação e envia o convite com o papel selecionado.
5. A pessoa convidada aceita o convite.
6. Após o aceite, a pessoa passa a estar vinculada à casa com o papel informado, e a casa aparece em sua lista de casas.
7. Os dados e as alterações da casa são compartilhados com a pessoa convidada em tempo real, conforme as [regras compartilhadas](../compartilhadas/index.md).

## Fluxos de falha

- **Permissão insuficiente:** usuários com papel Morador infantil ou Visitante não podem convidar pessoas.
- **Casa excluída:** o convite não pode ser enviado; convites pendentes são removidos quando a casa é excluída.
- **Identificador ausente ou inválido:** o convite não é enviado e o sistema orienta o criador.
- **Pessoa já vinculada:** o sistema informa que a pessoa já tem acesso e não duplica o vínculo.
- **Visitante ainda vinculado:** não é enviado novo convite para a mesma casa; primeiro deve ser removido o vínculo atual, e então pode ser enviado um novo convite com papel **Morador**.
- **Papel reservado:** o sistema não permite atribuir o papel **Morador criador** a uma pessoa convidada.
- **Convite indisponível no aceite:** o vínculo não é criado e o sistema informa a situação.
- **Falha ao enviar ou aceitar:** o sistema não confirma a operação como concluída.
- **Falha de sincronização em tempo real:** o sistema informa que os dados podem estar desatualizados e não apresenta a sincronização como concluída.

## Cenários de teste

1. Dado um identificador válido, quando o criador envia o convite, então o sistema registra e confirma o envio.
2. Dado um convite válido, quando a pessoa convidada o aceita, então passa a estar vinculada à casa e a casa aparece em sua lista.
3. Dada uma pessoa já vinculada à casa, quando o criador tenta convidá-la novamente, então o sistema informa que ela já tem acesso.
4. Dado um identificador ausente ou inválido, quando o criador tenta enviar o convite, então o sistema recusa a solicitação e informa como corrigir.
5. Dada uma alteração feita por um usuário vinculado à casa, quando outro usuário vinculado está conectado, então ele recebe a informação atualizada em tempo real, sem precisar atualizar manualmente a tela.
6. Dada uma falha ao enviar ou sincronizar dados, então o sistema não informa sucesso indevidamente.
7. Dado um usuário com papel Morador infantil ou Visitante, quando tenta enviar um convite, então o sistema recusa a ação.
8. Dado um Visitante que passará a ser Morador, quando o vínculo atual é removido e um novo convite com papel Morador é aceito, então a pessoa passa a estar vinculada como Morador.

## Decisões pendentes

- Qual identificador será usado para enviar convites e localizar a conta da pessoa convidada.
- Como recusar, expirar e reenviar convites.
- Qual comportamento apresentar quando um usuário estiver desconectado durante uma alteração.
