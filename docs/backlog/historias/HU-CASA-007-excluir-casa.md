# HU-CASA-007 — Excluir casa

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Excluir casa](../../jornadas/casas/exclusao.md)

## História

Como Morador criador, quero excluir minha casa, para remover a casa e encerrar o acesso e os dados relacionados a ela.

## Critérios de aceite

1. Somente o usuário criador, com papel **Morador criador**, pode excluir a casa.
2. Moradores, Moradores infantis e Visitantes não podem excluir a casa.
3. A exclusão remove a casa e todos os vínculos de usuários com ela.
4. A exclusão remove todos os convites pendentes relacionados à casa.
5. A exclusão remove todas as listas de compras, atividades e manutenções vinculadas à casa.
6. Após a conclusão, a casa deixa de aparecer nas listas de todos os usuários anteriormente vinculados e nenhum deles mantém acesso.
7. Em caso de falha durante a exclusão, o sistema não informa que a remoção foi concluída.

## Subtarefas

- [ ] **ST-CASA-007-01:** Restringir a ação de exclusão ao papel Morador criador da casa solicitada.
- [ ] **ST-CASA-007-02:** Remover a casa e todos os vínculos de usuários.
- [ ] **ST-CASA-007-03:** Remover convites pendentes associados à casa.
- [ ] **ST-CASA-007-04:** Remover listas de compras, atividades e manutenções associadas.
- [ ] **ST-CASA-007-05:** Atualizar listas e revogar o acesso de todos os usuários vinculados.
- [ ] **ST-CASA-007-06:** Testar autorização, exclusão completa, acesso revogado e falhas.

## Dependências

- [HU-CASA-004 — Listar casas do usuário](./HU-CASA-004-listar-casas.md)
- Jornadas de lista de compras, atividades e manutenções, cujos dados são removidos com a casa.

