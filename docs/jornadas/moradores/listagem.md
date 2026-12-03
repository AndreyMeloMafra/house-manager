# Micro jornada: visualizar pessoas vinculadas a uma casa

## Objetivo

Permitir que um usuário consulte as pessoas que têm acesso à casa selecionada.

## Ator

Usuário com acesso à casa.

## Informações necessárias

- **Casa:** casa selecionada pelo usuário.
- **Pessoas vinculadas:** usuários com vínculo ativo com a casa, incluindo quem a criou.
- **Identificação das pessoas:** informação exibida para reconhecer cada usuário; formato a definir.
- A lista é visualizável por todos os papéis. Usuários com papel **Morador** ou **Morador criador** podem iniciar a remoção de outro usuário, conforme a micro jornada [Remover usuário de uma casa](./remocao.md).

## Fluxo de sucesso

1. O usuário seleciona a casa.
2. Abre a visualização das pessoas vinculadas.
3. O sistema apresenta as pessoas com vínculo ativo somente com a casa selecionada.
4. Quando outra pessoa aceita um convite ou seu vínculo é encerrado, a lista é atualizada em tempo real para os usuários conectados.

## Fluxos de falha

- **Casa indisponível ou sem acesso:** a lista não é exibida e o sistema informa que a casa não está disponível.
- **Falha ao carregar:** o sistema informa a falha e não apresenta a lista como atualizada.
- **Falha de sincronização:** o sistema informa que as informações podem estar desatualizadas e não apresenta a atualização como concluída.

## Cenários de teste

1. Dada uma casa com mais de uma pessoa vinculada, quando o usuário abre a visualização, então são exibidas as pessoas com vínculo ativo àquela casa, incluindo o criador.
2. Dadas casas distintas, quando o usuário seleciona uma delas, então não são apresentadas pessoas vinculadas somente a outra casa.
3. Dado um convite ainda não aceito, quando o usuário consulta as pessoas vinculadas, então a pessoa convidada não aparece como vinculada.
4. Dado que uma pessoa aceita um convite enquanto outro usuário vinculado está conectado, então a pessoa aparece na lista em tempo real sem atualização manual.
5. Dada uma falha ao carregar ou sincronizar os dados, então o sistema informa a falha e não apresenta os dados como atualizados.

## Decisões pendentes

- Quais informações de identificação serão exibidas para cada pessoa.
- Se convites pendentes também devem ser visíveis nesta tela ou em uma visualização separada.
- Quais ações sobre os vínculos estarão disponíveis nesta jornada.
