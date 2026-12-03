## Visão geral

Este documento estabelece a visão inicial e o escopo do aplicativo de gerenciamento da casa. Ele serve como base para as próximas etapas de descoberta e especificação. Os detalhes de cada jornada estão descritos em seus documentos próprios, referenciados abaixo.

## Objetivo

Oferecer um lugar central para organizar a rotina e as responsabilidades de uma ou mais casas, facilitando o acompanhamento compartilhado por quem mora nelas.

## Escopo inicial

O aplicativo deverá permitir:

1. **Gerenciar a lista de compras** — organizar os itens que precisam ser comprados para uma casa ([detalhes da jornada](./jornadas/lista-de-compras/index.md)).
2. **Gerenciar atividades** — organizar atividades e responsabilidades relacionadas à rotina da casa ([detalhes da jornada](./jornadas/atividades/index.md)).
3. **Gerenciar moradores** — manter as pessoas que moram em cada casa ([detalhes da jornada](./jornadas/moradores/index.md)).
4. **Gerenciar várias casas** — permitir que uma pessoa organize mais de uma casa ([detalhes da jornada](./jornadas/casas/index.md)).
5. **Gerenciar manutenções** — organizar as necessidades e atividades de manutenção de cada casa ([detalhes da jornada](./jornadas/manutencoes/index.md)).

Essas capacidades representam o escopo funcional inicial. Regras, permissões, estados, notificações e fluxos específicos ainda serão detalhados para cada jornada.

## Conceitos principais

- **Casa:** unidade à qual estão associados moradores, compras, atividades e manutenções.
- **Morador:** usuário associado a uma ou mais casas, como criador ou por convite.
- **Lista de compras:** conjunto de itens a serem acompanhados para uma casa.
- **Atividade:** tarefa ou responsabilidade relacionada à rotina da casa.
- **Manutenção:** necessidade ou serviço relacionado à conservação e ao funcionamento da casa.

As definições acima são introdutórias e não substituem as especificações detalhadas de cada funcionalidade.

## Princípios para a evolução do produto

- As informações e ações devem estar contextualizadas pela casa correspondente.
- A organização das responsabilidades deve apoiar o uso compartilhado pelos moradores.
- Os dados e as alterações de uma casa devem ser sincronizados entre todos os usuários vinculados a ela.
- As jornadas devem ser detalhadas antes de se definir regras e comportamentos específicos.
- Decisões ainda não tomadas devem permanecer em aberto, em vez de serem tratadas como requisitos confirmados.

## Ordem de prioridade para desenvolvimento

A ordem inicial prioriza as capacidades que servem de base às demais e, em seguida, as jornadas de uso recorrente:

1. **Gerenciar várias casas** — estabelece o contexto ao qual as demais informações serão associadas ([detalhes da jornada](./jornadas/casas/index.md)).
2. **Gerenciar moradores** — prepara o uso compartilhado das casas ([detalhes da jornada](./jornadas/moradores/index.md)).
3. **Gerenciar lista de compras** — entrega uma funcionalidade cotidiana vinculada à casa ([detalhes da jornada](./jornadas/lista-de-compras/index.md)).
4. **Gerenciar atividades** — organiza tarefas e responsabilidades da rotina doméstica ([detalhes da jornada](./jornadas/atividades/index.md)).
5. **Gerenciar manutenções** — organiza necessidades de conservação e serviços da casa ([detalhes da jornada](./jornadas/manutencoes/index.md)).

Esta sequência é uma prioridade inicial de desenvolvimento; poderá ser revista conforme as jornadas forem detalhadas e as necessidades forem validadas.

## Revisão a partir do uso atual

A [revisão das features a partir da planilha do casal](./revisao-features-planilha.md) documenta como a organização funciona hoje, quais fluxos o escopo já cobre e quais ajustes e novas jornadas estão em avaliação.

### Primeiro cenário de entrega proposto

Uma casa com dois moradores que compartilham compras e tarefas da rotina. A primeira entrega deve contemplar o convite, o acompanhamento de itens a comprar e a conclusão de tarefas recorrentes. A [jornada financeira](./jornadas/financeiro/index.md) entra em descoberta em paralelo. A ordem inicial acima descreve as dependências das jornadas existentes. A [priorização no backlog](./backlog/README.md#próximos-refinamentos) orienta a sequência proposta após a revisão.

## Próximas etapas

Detalhar cada jornada, esclarecendo seus objetivos, participantes, fluxos principais, regras de negócio, dados necessários e situações excepcionais.

## Fora do escopo deste documento

Este documento não define arquitetura, tecnologias, integrações, modelo de dados, regras de acesso, notificações, estimativas ou cronograma. Esses assuntos poderão ser abordados quando houver requisitos suficientes.
