# HU-CASA-005 — Selecionar casa ativa

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Selecionar casa](../../jornadas/casas/selecao.md)

## História

Como usuário com acesso a uma ou mais casas, quero selecionar a casa ativa, para que as funcionalidades seguintes mostrem e alterem somente informações daquela casa.

## Critérios de aceite

1. O usuário pode selecionar uma casa disponível na sua lista.
2. A casa selecionada define o contexto das funcionalidades subsequentes até que outra casa seja selecionada.
3. A troca de casa atualiza o contexto das funcionalidades subsequentes.
4. Dados de casas diferentes não são misturados.
5. Uma casa sem vínculo ativo ou excluída não pode ser selecionada.
6. Se os dados da casa selecionada não puderem ser carregados, o sistema informa a falha e não substitui os dados por informações de outra casa.

## Subtarefas

- [ ] **ST-CASA-005-01:** Permitir seleção entre casas disponíveis na lista do usuário.
- [ ] **ST-CASA-005-02:** Definir e manter a casa ativa como contexto das funcionalidades subsequentes.
- [ ] **ST-CASA-005-03:** Validar o vínculo ativo ao selecionar e acessar a casa.
- [ ] **ST-CASA-005-04:** Testar troca de casa, isolamento de dados e indisponibilidade.

## Dependências

- [HU-CASA-004 — Listar casas do usuário](./HU-CASA-004-listar-casas.md)

