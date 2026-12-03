# HU-CASA-004 — Listar casas do usuário

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Listar casas do usuário](../../jornadas/casas/listagem.md)

## História

Como usuário autenticado, quero visualizar as casas que criei e aquelas às quais fui vinculado após aceitar um convite, para escolher onde quero organizar informações.

## Critérios de aceite

1. A lista contém casas criadas pelo usuário e casas cujos convites foram aceitos.
2. Convites ainda não aceitos não concedem acesso e não apresentam a casa como disponível.
3. Casas excluídas não aparecem para nenhum usuário anteriormente vinculado.
4. Cada entrada apresenta informação suficiente para distinguir as casas; nome e endereço são a proposta documentada.
5. Em caso de falha ao carregar, o sistema informa a falha e não apresenta a lista como atualizada.
6. Se o usuário não possuir casas disponíveis, o sistema informa esse estado.

## Subtarefas

- [ ] **ST-CASA-004-01:** Reunir casas criadas e casas acessíveis por vínculo ativo.
- [ ] **ST-CASA-004-02:** Excluir da listagem convites pendentes e casas excluídas.
- [ ] **ST-CASA-004-03:** Apresentar identificação das casas para seleção.
- [ ] **ST-CASA-004-04:** Tratar estado vazio e falha ao carregar.
- [ ] **ST-CASA-004-05:** Testar casas criadas, convidadas, pendentes e excluídas.

## Dependências

- [HU-CASA-001 — Criar casa](./HU-CASA-001-criar-casa.md)
- [HU-CASA-003 — Convidar alguém para a casa](./HU-CASA-003-convidar-usuario.md)
- [HU-CASA-007 — Excluir casa](./HU-CASA-007-excluir-casa.md)

