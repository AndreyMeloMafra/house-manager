# Micro jornada: consultar manutenções

## Objetivo

Consultar as manutenções associadas à casa selecionada.

## Ator

Usuário vinculado à casa.

## Fluxo de sucesso

1. O usuário seleciona a casa.
2. Consulta as manutenções.
3. O sistema apresenta as manutenções daquela casa, incluindo alterações sincronizadas dos demais usuários vinculados.

## Fluxos de falha

- **Casa indisponível ou sem acesso:** as manutenções não são exibidas.
- **Falha ao carregar ou sincronizar:** o sistema informa que a lista pode não estar atualizada.

## Cenários de teste

1. Dada uma casa com manutenções registradas, quando o usuário consulta, então são exibidas as manutenções daquela casa.
2. Dadas casas distintas com manutenções diferentes, quando o usuário consulta uma casa, então não são exibidas manutenções associadas somente a outra casa.
3. Dada uma manutenção registrada por outro usuário vinculado à mesma casa, quando a lista é consultada, então a manutenção aparece após a sincronização.
