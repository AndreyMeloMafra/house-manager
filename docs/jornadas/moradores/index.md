# Jornada principal: gerenciar moradores

## Objetivo

Manter os usuários associados a uma casa e permitir que o criador conceda acesso por convite.

## Entidades de negócio

- **Usuário:** pessoa que criou a casa ou foi convidada a participar.
- **Convite:** solicitação para participar de uma casa.
- **Vínculo com a casa:** associação estabelecida quando o convite é aceito.
- **Papel do vínculo:** morador, morador infantil, visitante ou morador criador, conforme as [regras compartilhadas](../compartilhadas/index.md). O papel Morador criador é reservado à pessoa que criou a casa.

## Micro jornadas

- [Convidar alguém para uma casa](../casas/convidar-alguem.md)
- [Aceitar convite para uma casa](./aceitacao-convite.md)
- [Visualizar pessoas vinculadas a uma casa](./listagem.md)
- [Gerenciar permissões de acesso](./permissoes.md)
- [Remover usuário de uma casa](./remocao.md)

## Regras compartilhadas

As regras de acesso, contexto da casa, sincronização e falhas comuns estão em [jornadas compartilhadas](../compartilhadas/index.md).

## Validação a partir do uso atual

Para o primeiro cenário, priorizar o convite e aceite do segundo morador e a atribuição de responsabilidades a uma ou mais pessoas. A visibilidade de rendas e despesas individuais será definida na [jornada financeira](../financeiro/index.md#decisões-pendentes).

## Decisões pendentes

- Identificador usado para convidar e localizar a conta da pessoa.
- Como recusar, expirar ou reenviar convites.
- Como um usuário pode sair da casa por iniciativa própria.
- Quais regras adicionais se aplicam à alteração do papel Morador criador.
