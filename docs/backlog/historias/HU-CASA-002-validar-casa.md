# HU-CASA-002 — Validar dados e endereço

**Épico:** [EP-CASA-001 — Gerenciar casas](../epicos/EP-CASA-001-gerenciar-casas.md)  
**Jornada:** [Validar dados e endereço da casa](../../jornadas/casas/validacao.md)

## História

Como usuário que cadastra ou atualiza uma casa, quero que os dados obrigatórios e a duplicidade de endereço sejam validados, para evitar cadastros inválidos ou duplicados na minha lista de casas.

## Critérios de aceite

1. Nome, logradouro, número e complemento são obrigatórios para criar uma casa.
2. Dado que já estou vinculado a uma casa com determinado endereço, quando tento cadastrar outra casa com o mesmo endereço, então a criação é impedida e a duplicidade é informada.
3. Dado que o mesmo endereço está associado somente a outro usuário, quando cadastro minha casa, então a criação é permitida.
4. Dado que um campo obrigatório está ausente ou inválido, então a validação identifica o campo e impede a operação.
5. Endereços de casas às quais o usuário está vinculado por convite também participam da verificação de duplicidade.

## Subtarefas

- [ ] **ST-CASA-002-01:** Implementar validação dos campos obrigatórios da casa.
- [ ] **ST-CASA-002-02:** Verificar duplicidade de endereço no escopo das casas vinculadas ao usuário solicitante.
- [ ] **ST-CASA-002-03:** Garantir que a validação não impeça endereços iguais pertencentes a usuários diferentes.
- [ ] **ST-CASA-002-04:** Testar endereço duplicado, endereço de outro usuário e erros de campos obrigatórios.

## Dependências

Esta validação é utilizada por [HU-CASA-001 — Criar casa](./HU-CASA-001-criar-casa.md) e [HU-CASA-006 — Atualizar dados da casa](./HU-CASA-006-atualizar-casa.md).

## Pendências

- Normalização e comparação de endereços.
- Representação de complemento ausente, embora complemento seja campo obrigatório.
