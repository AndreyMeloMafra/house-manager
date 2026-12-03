# HU-CASA-001 — Criar casa

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Criar casa](../../jornadas/casas/criacao.md)

## História

Como usuário autenticado, quero cadastrar uma casa com seus dados de identificação e endereço, para organizá-la no aplicativo.

## Critérios de aceite

1. Dado que informo nome, logradouro, número e complemento válidos, quando confirmo o cadastro, então a casa é criada.
2. Dado que a casa foi criada, então o usuário autenticado fica associado como responsável com o papel **Morador criador**.
3. Dado que o cadastro foi concluído, então a casa fica disponível na lista do usuário.
4. Dado que a validação dos campos ou endereço falha, então a casa não é criada e os erros são informados.
5. Dada uma falha ao salvar, então o sistema não apresenta o cadastro como concluído.

## Subtarefas

- [ ] **ST-CASA-001-01:** Definir e implementar o formulário de criação com nome, logradouro, número e complemento.
- [ ] **ST-CASA-001-02:** Validar campos obrigatórios e apresentar mensagens específicas para dados ausentes ou inválidos.
- [ ] **ST-CASA-001-03:** Criar a casa associada ao usuário autenticado com papel Morador criador.
- [ ] **ST-CASA-001-04:** Cobrir os critérios de aceite com testes de criação e falha de persistência.

## Dependências

- [HU-CASA-002 — Validar dados e endereço](./HU-CASA-002-validar-casa.md)

