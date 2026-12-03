# Refinamento técnico: jornada de casas

## Propósito e escopo

Este documento traduz a jornada de casas em uma proposta de arquitetura e contratos técnicos para o épico [EP-CASA-001 — Gerenciar casas](../backlog/epicos/EP-CASA-001-gerenciar-casas.md). Abrange criação, validação, convites, listagem, seleção, atualização, autorização e exclusão de casas.

O documento complementa, mas não substitui, as [regras negociais da jornada de casas](../jornadas/casas/index.md), as [regras compartilhadas](../jornadas/compartilhadas/index.md) e as histórias do [backlog](../backlog/epicos/EP-CASA-001-gerenciar-casas.md).

## Decisões técnicas confirmadas

- Backend: monólito desenvolvido em **Java 25**.
- Aplicativo cliente: **Flutter**.
- Banco de dados: **PostgreSQL**.
- Autenticação: **OpenID Connect (OIDC)**.
- Atualizações em tempo real: **WebSocket**.

Framework do backend confirmado: **Spring Boot**.

## Arquitetura proposta

### Monólito modular

O backend será uma única aplicação implantável, organizada por módulos de negócio em vez de microserviços:

- **Identidade e acesso:** integração OIDC, resolução do usuário interno e autorização por vínculo e papel.
- **Casas:** cadastro, endereço, seleção, atualização e exclusão.
- **Participação:** convites, vínculos de usuários com casas, papéis e remoção de participantes.
- **Lista de compras, atividades e manutenções:** módulos consumidores do contexto e das regras de acesso da casa, desenvolvidos conforme o refinamento de suas próprias jornadas.

Cada módulo expõe operações de aplicação explícitas. Um módulo não deve modificar diretamente as tabelas de outro; operações entre módulos devem passar por interfaces de aplicação ou serviços de domínio definidos. Os módulos podem compartilhar o mesmo processo e banco PostgreSQL.

### Organização interna sugerida

Organizar por funcionalidade, mantendo as camadas dentro de cada módulo:

```text
backend/
  identity/
    api/
    application/
    domain/
    infrastructure/
  houses/
    api/
    application/
    domain/
    infrastructure/
  membership/
    api/
    application/
    domain/
    infrastructure/
  shopping/
  activities/
  maintenance/
```

- `api`: controladores HTTP/WebSocket, DTOs e mapeamento de erros.
- `application`: casos de uso, coordenação e limites transacionais.
- `domain`: regras de negócio, entidades, políticas e validações de domínio.
- `infrastructure`: persistência, integrações OIDC, publicação de eventos e adaptadores.

A estrutura é uma convenção inicial, a validar quando o repositório do backend for criado.

### Aplicativo Flutter

O cliente deve separar apresentação, estado/aplicação e acesso a dados. Os fluxos de casas devem depender de repositórios para API e eventos, e não acessar diretamente detalhes de HTTP ou WebSocket a partir das telas.

- Um serviço de sessão expõe identidade autenticada, casas disponíveis e casa ativa.
- A casa ativa é estado de navegação/contexto do cliente, não uma concessão de acesso. O backend valida o vínculo em toda operação.
- O repositório HTTP busca e altera dados persistidos.
- O cliente WebSocket recebe eventos de invalidação e atualiza os dados pela API autenticada.
- Tokens OIDC são mantidos pelo mecanismo seguro de armazenamento da plataforma; não são persistidos em armazenamento aberto do aplicativo.

## Identidade e autorização

### Autenticação OIDC

- Flutter autentica o usuário por OIDC usando Authorization Code com PKCE.
- O backend valida o token de acesso recebido: emissor, assinatura, validade temporal e audiência, conforme configuração do provedor.
- A identidade externa é identificada pelo par estável `(issuer, subject)`, não por e-mail.
- O backend resolve essa identidade para um `user_id` interno (UUID). Dados de perfil, como nome e e-mail, não devem ser usados como chaves de autorização.
- O provedor OIDC, audiência, escopos e estratégia de provisionamento da conta permanecem decisões de integração.

### Autorização por casa

Cada endpoint que recebe `houseId` deve validar, no backend, que o usuário autenticado possui vínculo ativo com aquela casa. A autorização não pode confiar apenas na casa ativa armazenada pelo Flutter.

Política mínima por papel:

| Ação | Morador criador | Morador | Morador infantil | Visitante |
|---|---:|---:|---:|---:|
| Visualizar dados da casa | Sim | Sim | Sim | Sim |
| Atualizar dados da casa | Sim | Sim | Conforme regra de uso; validar política antes de permitir | Não |
| Convidar e remover usuários | Sim | Sim | Não | Não |
| Gerenciar papéis de outros usuários | Sim | Sim | Não | Não |
| Editar lista de compras | Sim | Sim | Não | Não |
| Concluir manutenção | Sim | Sim | Não | Não |
| Excluir a casa | Sim | Não | Não | Não |

O papel do criador é `CREATOR_RESIDENT` (Morador criador). Papéis sugeridos para persistência:

- `RESIDENT` — Morador.
- `CHILD_RESIDENT` — Morador infantil.
- `VISITOR` — Visitante.
- `CREATOR_RESIDENT` — Morador criador.

O servidor deve aplicar autorização por caso de uso, com negação por padrão. A política para editar outros dados pelo Morador infantil deve ser definida por cada jornada; a exceção conhecida é que não pode editar lista de compras nem concluir manutenções.

> A tabela é uma tradução técnica das regras aprovadas até aqui. O alcance exato de “permissões administrativas” do papel Morador e a edição do cadastro da casa por Morador infantil devem ser confirmados antes de fechar a matriz.

## Modelo de dados proposto

Os nomes abaixo são conceituais; não constituem ainda uma migração SQL aprovada.

### `app_user`

- `id UUID PRIMARY KEY`
- `oidc_issuer TEXT NOT NULL`
- `oidc_subject TEXT NOT NULL`
- `created_at TIMESTAMPTZ NOT NULL`
- Restrição única em `(oidc_issuer, oidc_subject)`.
- Dados de perfil opcionais podem ser armazenados separadamente ou sincronizados do provedor; não são identificadores de autorização.

### `house`

- `id UUID PRIMARY KEY`
- `name TEXT NOT NULL`
- `street TEXT NOT NULL`
- `number TEXT NOT NULL` — texto para suportar formatos como `12A`.
- `complement TEXT NOT NULL` — requisito atual de negócio, embora o tratamento para imóvel sem complemento esteja pendente.
- `created_by_user_id UUID NOT NULL`
- `version BIGINT NOT NULL` — controle de concorrência otimista proposto.
- `created_at TIMESTAMPTZ NOT NULL`
- `updated_at TIMESTAMPTZ NOT NULL`

### `house_membership`

- `house_id UUID NOT NULL REFERENCES house(id) ON DELETE CASCADE`
- `user_id UUID NOT NULL REFERENCES app_user(id)`
- `role TEXT NOT NULL` — um dos papéis suportados.
- `created_at TIMESTAMPTZ NOT NULL`
- `created_by_user_id UUID NOT NULL`
- Chave primária ou restrição única em `(house_id, user_id)`.
- Apagar a casa apaga seus vínculos; apagar um vínculo não apaga a conta global do usuário.

### `house_invitation`

Estrutura inicial, sujeita ao refinamento do fluxo de convite:

- `id UUID PRIMARY KEY`
- `house_id UUID NOT NULL REFERENCES house(id) ON DELETE CASCADE`
- `target_identifier TEXT NOT NULL` — formato/normalização pendentes.
- `role TEXT NOT NULL` — papel concedido após o aceite; não pode ser `CREATOR_RESIDENT`.
- `status TEXT NOT NULL`
- `created_by_user_id UUID NOT NULL`
- `created_at TIMESTAMPTZ NOT NULL`
- Datas de expiração/aceite e representação segura do token dependem das decisões do ciclo de vida do convite.

O vínculo para a pessoa convidada só é criado ao aceitar um convite válido. A exclusão da casa elimina os convites pendentes por cascata, conforme regra de negócio.

### Dados dos módulos dependentes

Listas de compras, atividades e manutenções devem referenciar a casa proprietária por chave estrangeira. A exclusão da casa deve remover os dados de cada módulo dependente. O mecanismo definitivo (cascata relacional ou coordenação explícita no caso de uso) deve ser aplicado uniformemente e coberto por testes de integração.

## Endereço e unicidade

A regra vigente impede que um usuário esteja vinculado a duas casas com o mesmo endereço, mas permite que usuários diferentes tenham casas no mesmo endereço.

Essa regra é mais ampla que uma restrição `UNIQUE` simples na tabela `house`, pois sua unicidade é relativa aos usuários e seus vínculos. Proposta:

1. Definir uma representação canônica do endereço para comparação.
2. Ao criar ou alterar casa, obter bloqueio transacional do usuário solicitante, consultar seus vínculos ativos e verificar a representação canônica nas casas correspondentes.
3. Ao aceitar convite, verificar se a nova associação produziria duplicidade para a pessoa convidada.
4. Ao aceitar convite ou atualizar endereço, serializar as operações concorrentes que possam quebrar a regra.

Não é possível fechar a implementação nem sua resposta de negócio até que sejam definidas normalização de endereço e a regra para convite que introduza endereço duplicado na lista do convidado.

## API HTTP proposta

Base inicial: `/api/v1`. Os contratos finais devem usar DTOs explícitos e não expor entidades JPA.

| Método e rota | Caso de uso | Autorização |
|---|---|---|
| `GET /houses` | Listar casas acessíveis pelo usuário | Usuário autenticado; somente vínculos ativos |
| `POST /houses` | Criar casa | Usuário autenticado |
| `GET /houses/{houseId}` | Consultar dados da casa | Vínculo ativo; qualquer papel |
| `PATCH /houses/{houseId}` | Atualizar nome/endereço | Vínculo ativo e papel autorizado |
| `DELETE /houses/{houseId}` | Excluir casa e dependências | Somente `CREATOR_RESIDENT` |
| `POST /houses/{houseId}/invitations` | Criar convite com papel inicial | `RESIDENT` ou `CREATOR_RESIDENT` |
| `POST /invitations/{invitationId}/accept` | Aceitar convite e criar vínculo | Destinatário autorizado |
| `GET /houses/{houseId}/members` | Listar pessoas vinculadas | Vínculo ativo; qualquer papel |
| `DELETE /houses/{houseId}/members/{userId}` | Encerrar vínculo de outra pessoa | `RESIDENT` ou `CREATOR_RESIDENT` |
| `PATCH /houses/{houseId}/members/{userId}/role` | Alterar papel permitido | `RESIDENT` ou `CREATOR_RESIDENT`, sujeito a transições permitidas |

### Convenções HTTP

- `POST /houses` retorna `201 Created`, identificador e representação criada.
- Leituras autorizadas retornam `200 OK`.
- Atualizações retornam `200 OK` com versão atual, ou `204 No Content` se o contrato não devolver corpo.
- Exclusão concluída retorna `204 No Content`.
- Corpo inválido retorna `400`; usuário não autenticado `401`; autenticado sem vínculo/permissão `403` (ou `404` conforme decisão para não revelar existência de casas); conflito de endereço/vínculo `409`; falha inesperada `500`.
- Erros devem seguir `application/problem+json` (Problem Details), com código de domínio estável, sem vazar detalhes internos.
- O `houseId` de rotas não substitui checagem de vínculo e papel.

## WebSocket e atualizações em tempo real

### Fluxo proposto

1. Cliente autenticado estabelece WebSocket com o backend.
2. Ao assinar eventos de uma casa, backend valida o vínculo ativo do usuário àquela casa.
3. Após uma alteração persistida e commitada, backend publica um evento para os usuários atualmente vinculados.
4. O payload contém metadados de invalidação — por exemplo, `eventId`, `houseId`, `eventType` e `version` — sem substituir a API de leitura.
5. Flutter busca a representação autorizada pela API ou atualiza o estado da tela com dados verificados.
6. Ao reconectar, o cliente revalida a casa e busca o estado atual pela API; WebSocket não é fonte de persistência.

Eventos iniciais:

- `house.created`
- `house.updated`
- `house.deleted`
- `house.member.added`
- `house.member.removed`
- `house.member.role_changed`

Dados de compras, atividades e manutenções devem usar o mesmo envelope de evento quando os respectivos módulos forem refinados. O evento só indica mudança de estado; a autorização de leitura continua no endpoint HTTP.

### Confiabilidade e escala

- A publicação deve ocorrer somente depois do commit do dado.
- Recomenda-se um **transactional outbox** gravado na mesma transação do caso de uso, evitando confirmar a alteração no banco sem registrar a notificação a publicar.
- Estrutura conceitual do outbox: `id`, `aggregate_type`, `aggregate_id`, `event_type`, `version`, `payload`, `created_at` e `published_at`.
- Clientes deduplicam eventos por `eventId` ou ignoram versões já processadas.
- Para entrega em tempo real, usuários precisam estar conectados. Falhas e reconexões são recuperadas com nova leitura HTTP.
- Um único processo pode distribuir eventos em memória no primeiro ambiente. Para múltiplas réplicas, será necessário mecanismo compartilhado de fan-out/broker; a tecnologia e operação permanecem pendentes.
- O endpoint WebSocket e os destinos de assinatura devem autenticar a conexão e autorizar cada assinatura. Não aceitar `houseId` fornecido pelo cliente sem validar vínculo.
- Para `house.deleted`, capturar no registro do outbox os identificadores dos usuários vinculados antes de remover os vínculos. Após o commit, usar essa audiência para notificar conexões existentes; depois da exclusão, esses usuários não podem assinar novamente nem consultar os dados.

## Transações e consistência

- Criação da casa e do vínculo `CREATOR_RESIDENT` ocorre em uma única transação.
- Aceitação de convite e criação do vínculo ocorrem em uma única transação; a assinatura de evento ou outbox é produzida apenas depois do commit.
- Atualização persiste os novos dados e incrementa `version` em uma transação.
- Exclusão da casa, vínculos, convites, listas, atividades e manutenções deve ser atômica no PostgreSQL. Se a operação falhar, não se deve confirmar exclusão parcial.
- A exclusão deve gravar a notificação `house.deleted` e sua audiência no mesmo limite transacional da exclusão para que uma falha de publicação possa ser recuperada pelo dispatcher.
- Recomenda-se concorrência otimista para atualização de casa. O cliente envia a versão/ETag lida; se houver alteração concorrente, o backend retorna conflito e o cliente recarrega antes de tentar novamente.

## Validação e tratamento de erros

- Regras de formato e presença podem ser verificadas na borda HTTP, mas regras de domínio — duplicidade, estado de convite e autorização — devem ser verificadas na aplicação/domínio.
- Os campos obrigatórios de criação são nome, logradouro, número e complemento.
- O número do imóvel permanece string para suportar números alfanuméricos.
- `trim`, limite de tamanho, normalização de acentos/abreviações e canonicalização de endereço precisam ser definidos antes de fixar restrições e testes.
- A atualização de endereço reexecuta a regra de duplicidade para todos os usuários cujo conjunto de casas vinculadas é afetado, se essa regra for mantida para alteração.
- Requisições negadas ou inválidas não alteram parcialmente o estado.

## Migrações e persistência

- Usar migrações versionadas de esquema com ferramenta de migração relacional (Flyway é a proposta).
- Mudanças de esquema devem ser revisadas e executadas em pipeline de implantação, não aplicadas automaticamente por criação de entidades ORM.
- JPA/Hibernate pode ser usado como adaptador de persistência; SQL explícito pode ser empregado em consultas de listagem e validação de unicidade quando necessário.
- Índices iniciais: vínculo por `(user_id, house_id)`, casa por `id`, convite pendente por `house_id` e identidade OIDC por `(issuer, subject)`. Índices de endereço dependem da estratégia canônica.
- Não definir exclusão lógica para substituir a exclusão física: a regra de negócio determina remoção da casa e dados associados. Retenção/auditoria externa é uma decisão de compliance separada, não especificada pelo domínio.

## Segurança e privacidade

- Aplicar autorização no servidor a cada operação REST e assinatura WebSocket.
- Não confiar em identificadores de usuário ou papéis enviados pelo Flutter; derivar usuário do principal OIDC e papel do vínculo persistido.
- Retornar somente dados da casa autorizada; não misturar casas como fallback.
- Não enviar conteúdo completo de listas ou registros pelo WebSocket se evento de invalidação for suficiente.
- Proteger tokens de convite com entropia adequada e armazenamento seguro (por exemplo, hash); detalhes dependem da definição do fluxo.
- Usar TLS em tráfego de produção e restringir CORS a origens necessárias.
- Evitar registrar tokens, dados de autenticação ou conteúdo pessoal desnecessário em logs.

## Estratégia de testes

### Backend

- Testes unitários de validação, papéis, transições e regras de endereço.
- Testes de integração com PostgreSQL para transações, unicidade por usuário, aceitação de convite, exclusão em cascata e migrações.
- Testes HTTP de contratos e autorização para cada papel.
- Testes WebSocket para autenticação, autorização de assinatura, propagação de atualização, remoção de vínculo e exclusão.
- Teste concorrente de duas criações/atualizações com mesmo endereço para o mesmo usuário.
- Teste de falha antes/depois de commit para verificar que não há sucesso falso nem evento publicado antes do commit.

### Flutter

- Testes unitários para repositório, seleção da casa ativa e tratamento de eventos/reconexão.
- Testes de widget para lista, seleção, formulário e erros.
- Testes de integração para login OIDC, acesso HTTP autenticado e fluxo de atualização em tempo real.

## Decisões e refinamentos ainda necessários

1. Provedor OIDC, registro de clientes, audiência/escopos e comportamento de provisionamento do usuário.
2. Versões compatíveis e suportadas de Spring Boot, Flutter, Java 25 e bibliotecas a fixar ao iniciar os projetos.
3. Normalização de endereço, regras de comparação e comportamento em colisão durante aceite de convite ou atualização.
4. Se complemento vazio pode ser representado por valor explícito, apesar de o campo ser obrigatório.
5. Identificador, validade, recusa, reenvio e expiração de convites.
6. Política sobre remover o próprio vínculo ou o vínculo do Morador criador.
7. Transições de papel adicionais e se Morador criador pode ser transferido.
8. Se updates de casa são permitidos a todos Moradores e como se limita edição pelo Morador infantil.
9. Broker/fan-out WebSocket em implantação com múltiplas réplicas, retenção de outbox e monitoramento.
10. Tamanho/paginação da lista de casas e padrão definitivo de erros HTTP.
11. Retenção, auditoria ou restauração após exclusão, se exigido por regras legais/operacionais.

## Backlog técnico inicial

- **TR-CASA-001:** Criar esqueleto Spring Boot no Java 25 e configurar compilação reproduzível.
- **TR-CASA-002:** Integrar validação de tokens OIDC e resolução de `issuer + subject` para usuário interno.
- **TR-CASA-003:** Criar PostgreSQL local/de teste e migrações versionadas.
- **TR-CASA-004:** Implementar módulos de casas e participação no monólito modular.
- **TR-CASA-005:** Implementar endpoints de casas com contratos e autorização.
- **TR-CASA-006:** Implementar WebSocket autenticado, autorização por casa e notificação pós-commit.
- **TR-CASA-007:** Implementar eventos duráveis/outbox e recuperação após reconexão.
- **TR-CASA-008:** Implementar cliente Flutter para autenticação, API, lista e seleção de casa.
- **TR-CASA-009:** Criar testes de integração PostgreSQL, autorização e propagação em tempo real.
- **TR-CASA-010:** Validar exclusão transacional de dados das jornadas dependentes.

## Fontes negociais

- [Jornada principal: gerenciar casas](../jornadas/casas/index.md)
- [Criar casa](../jornadas/casas/criacao.md)
- [Validar dados e endereço](../jornadas/casas/validacao.md)
- [Convidar alguém para a casa](../jornadas/casas/convidar-alguem.md)
- [Listar casas do usuário](../jornadas/casas/listagem.md)
- [Selecionar casa](../jornadas/casas/selecao.md)
- [Atualizar dados da casa](../jornadas/casas/atualizacao.md)
- [Excluir casa](../jornadas/casas/exclusao.md)
- [Permissões de acesso compartilhadas](../jornadas/compartilhadas/index.md)
