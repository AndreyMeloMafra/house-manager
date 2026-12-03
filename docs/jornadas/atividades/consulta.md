# Micro jornada: consultar atividades

## Objetivo

Consultar as atividades associadas à casa selecionada.

## Ator

Usuário vinculado à casa.

## Fluxo de sucesso

1. O usuário seleciona a casa.
2. Consulta as atividades.
3. O sistema apresenta as atividades daquela casa, incluindo as alterações sincronizadas dos demais usuários vinculados.

## Fluxos de falha

- **Casa indisponível ou sem acesso:** as atividades não são exibidas.
- **Falha ao carregar ou sincronizar:** o sistema informa que a lista pode não estar atualizada.

## Cenários de teste

1. Dada uma casa com atividades, quando o usuário consulta, então são exibidas as atividades daquela casa.
2. Dadas casas distintas com atividades diferentes, quando o usuário consulta uma casa, então não são exibidas atividades associadas somente a outra casa.
3. Dada uma atividade criada por outro usuário vinculado à mesma casa, quando a lista é consultada, então a atividade aparece após a sincronização.
