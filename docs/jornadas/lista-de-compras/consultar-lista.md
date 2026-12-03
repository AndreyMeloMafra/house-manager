# Micro jornada: consultar lista de compras

## Objetivo

Consultar os itens registrados para a casa selecionada.

## Ator

Usuário vinculado à casa.

## Fluxo de sucesso

1. O usuário seleciona a casa.
2. Consulta a lista de compras.
3. O sistema apresenta os itens associados àquela casa e as alterações compartilhadas pelos demais usuários.

## Fluxos de falha

- **Casa indisponível ou sem acesso:** a lista não é exibida.
- **Falha ao carregar ou sincronizar:** o sistema informa que a lista pode não estar atualizada.

## Cenários de teste

1. Dada uma casa com itens registrados, quando o usuário consulta a lista, então são exibidos os itens dessa casa.
2. Dadas casas distintas com itens diferentes, quando o usuário consulta a lista de uma delas, então não vê itens associados somente à outra.
3. Dado um item registrado por outro usuário vinculado à mesma casa, quando a lista é consultada, então o item aparece após a sincronização.
