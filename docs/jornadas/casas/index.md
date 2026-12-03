# Jornada principal: gerenciar casas

## Objetivo

Permitir que uma pessoa crie e organize uma ou mais casas e mantenha as informações de cada uma contextualizadas.

## Entidades de negócio

- **Casa:** unidade de organização das informações domésticas.
- **Usuário:** pessoa que cria uma casa ou participa dela por convite.
- **Endereço:** logradouro, número e complemento usados para identificar a localização da casa.
- **Vínculo com a casa:** associação de um usuário com uma casa, como criador/responsável ou participante convidado.

## Micro jornadas

- [Criar casa](./criacao.md)
- [Validar dados e endereço da casa](./validacao.md)
- [Convidar alguém para a casa](./convidar-alguem.md)
- [Listar casas do usuário](./listagem.md)
- [Selecionar casa](./selecao.md)
- [Atualizar dados da casa](./atualizacao.md)
- [Excluir casa](./exclusao.md)

## Regras compartilhadas

O contexto da casa, convites, compartilhamento, sincronização e tratamento de falhas estão definidos em [jornadas compartilhadas](../compartilhadas/index.md).

## Refinamento técnico

A proposta de arquitetura, dados, APIs, segurança, sincronização e testes está em [Refinamento técnico: jornada de casas](../../tecnica/refinamento-tecnico-casas.md).

## Backlog

O backlog desta jornada está organizado no [épico Gerenciar casas](../../backlog/epicos/EP-CASA-001-gerenciar-casas.md), com histórias e subtarefas rastreáveis às micro jornadas.

## Validação a partir do uso atual

O primeiro cenário proposto é uma casa compartilhada por dois moradores. A necessidade de exigir endereço completo e complemento nesse cenário ainda precisa ser validada. A ordem de entrega está no [backlog](../../backlog/README.md#próximos-refinamentos).

## Decisões pendentes

- Definir outras transições de papel permitidas além de Morador infantil para Morador.
