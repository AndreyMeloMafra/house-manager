# HU-CASA-006 — Atualizar dados da casa

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Atualizar dados da casa](../../jornadas/casas/atualizacao.md)

## História

Como usuário autorizado vinculado à casa, quero atualizar o nome e o endereço da casa, para manter as informações corretas para todos os participantes.

## Critérios de aceite

1. O usuário autorizado pode atualizar nome, logradouro, número e complemento da casa selecionada.
2. A atualização valida os campos obrigatórios e as regras aplicáveis ao endereço.
3. Após salvar, todos os usuários vinculados podem visualizar os dados atualizados em tempo real, sem atualização manual quando conectados.
4. Um usuário sem permissão de edição não consegue alterar os dados.
5. Se salvar ou sincronizar falhar, o sistema não informa que a alteração foi concluída.

## Subtarefas

- [ ] **ST-CASA-006-01:** Disponibilizar edição dos campos cadastrais da casa.
- [ ] **ST-CASA-006-02:** Reutilizar validações dos dados e endereço da casa.
- [ ] **ST-CASA-006-03:** Aplicar autorização por papel antes de aceitar alterações.
- [ ] **ST-CASA-006-04:** Publicar os dados salvos aos usuários vinculados em tempo real.
- [ ] **ST-CASA-006-05:** Tratar falha de gravação ou sincronização sem confirmar sucesso.
- [ ] **ST-CASA-006-06:** Testar edição autorizada, negada, inválida e sincronizada.

## Dependências

- [HU-CASA-002 — Validar dados e endereço](./HU-CASA-002-validar-casa.md)
- [HU-CASA-005 — Selecionar casa ativa](./HU-CASA-005-selecionar-casa.md)

## Pendência

- Definir como tratar atualização de endereço que passe a coincidir com outra casa vinculada ao usuário.

