# Jornada principal: gerenciar lista de compras

## Objetivo

Organizar os itens que precisam ser comprados para uma casa.

## Entidades de negócio

- **Casa:** casa selecionada à qual a lista pertence.
- **Lista de compras:** agrupamento de itens da casa.
- **Item de compra:** produto ou necessidade registrada.

## Micro jornadas

- [Adicionar item à lista](./adicionar-item.md)
- [Consultar lista de compras](./consultar-lista.md)
- [Editar item e acompanhar seu status](./acompanhar-item.md) (proposta)

## Regras compartilhadas

O contexto da casa, a participação dos usuários e a sincronização dos dados seguem [jornadas compartilhadas](../compartilhadas/index.md).

## Decisões pendentes

- Confirmar campos obrigatórios e opcionais do item.
- Definir se as listas são permanentes ou organizadas por compras/período.
- Validar remoção, reposição e histórico, incluindo o registro de preços efetivamente pagos.
