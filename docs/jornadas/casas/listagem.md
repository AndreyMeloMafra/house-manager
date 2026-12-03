# Micro jornada: listar casas do usuário

## Objetivo

Apresentar ao usuário as casas que criou e aquelas das quais participa por convite aceito.

## Ator

Usuário autenticado.

## Informações apresentadas

- Casas criadas pelo usuário.
- Casas às quais o usuário foi vinculado após aceitar um convite.
- Nome e endereço para distinguir as casas; formato e demais informações de exibição a definir.

## Fluxo de sucesso

1. O usuário consulta sua lista de casas.
2. O sistema reúne as casas criadas pelo usuário e as casas às quais está vinculado por convite aceito.
3. O sistema apresenta as casas disponíveis para seleção.

## Fluxos de falha

- **Falha ao carregar:** a lista não é apresentada como atualizada; o sistema informa que houve uma falha e permite tentar novamente.
- **Nenhuma casa disponível:** o sistema informa que o usuário ainda não possui casas criadas ou recebidas por convite.

## Cenários de teste

1. Dado um usuário com casas criadas e casas recebidas por convites aceitos, quando consulta a lista, então ambas são apresentadas.
2. Dado um convite ainda não aceito, quando o usuário consulta a lista, então a casa convidante não aparece como casa acessível.
3. Dado que ocorreu uma falha ao carregar, quando o usuário consulta suas casas, então o sistema não apresenta o resultado como lista atualizada com sucesso.
