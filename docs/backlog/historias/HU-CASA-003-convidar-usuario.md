# HU-CASA-003 — Convidar alguém para a casa

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Convidar alguém para a casa](../../jornadas/casas/convidar-alguem.md)

## História

Como Morador ou Morador criador, quero convidar uma pessoa e definir seu papel inicial, para que ela possa participar da casa após aceitar o convite.

## Critérios de aceite

1. Somente usuários com papel **Morador** ou **Morador criador** podem enviar convites.
2. O solicitante informa um identificador da pessoa e escolhe o papel inicial entre **Morador**, **Morador infantil** e **Visitante**; **Morador criador** não pode ser atribuído a convidados.
3. Após aceitar um convite válido, a pessoa fica vinculada à casa com o papel indicado e a casa aparece na lista dela.
4. O convidado não tem acesso à casa antes de aceitar o convite.
5. Se a pessoa já estiver vinculada à casa, não se cria um vínculo duplicado.
6. Um Visitante que passará a Morador deve primeiro ser removido da casa; depois disso, um novo convite como Morador pode ser enviado e só produz vínculo após o aceite.
7. Convites pendentes são removidos quando a casa é excluída.

## Subtarefas

- [ ] **ST-CASA-003-01:** Implementar autorização para envio de convites por Morador e Morador criador.
- [ ] **ST-CASA-003-02:** Capturar identificador do convidado e papel inicial permitido.
- [ ] **ST-CASA-003-03:** Criar convite pendente e impedir convites ou vínculos duplicados.
- [ ] **ST-CASA-003-04:** Integrar aceite do convite com criação do vínculo e inclusão na lista de casas.
- [ ] **ST-CASA-003-05:** Remover convites pendentes ao excluir a casa.
- [ ] **ST-CASA-003-06:** Testar permissões, duplicidade, aceite e fluxo de novo convite após remoção de Visitante.

## Dependências

- [HU-CASA-004 — Listar casas do usuário](./HU-CASA-004-listar-casas.md)
- Aceite detalhado em [micro jornada de aceitar convite](../../jornadas/moradores/aceitacao-convite.md).

## Pendências

- Identificador usado para localizar o convidado.
- Recusa, expiração e reenvio de convites.

