# EP-CASA-001 — Gerenciar casas

## Objetivo

Permitir que usuários criem e organizem casas, convidem pessoas, selecionem a casa de trabalho, mantenham seus dados atualizados e excluam uma casa quando necessário.

## Valor para o usuário

Ter um contexto confiável para organizar as informações domésticas, com acesso compartilhado entre usuários vinculados à casa e sem misturar dados de casas diferentes.

## Histórias

1. [HU-CASA-001 — Criar casa](../historias/HU-CASA-001-criar-casa.md)
2. [HU-CASA-002 — Validar dados e endereço](../historias/HU-CASA-002-validar-casa.md)
3. [HU-CASA-003 — Convidar alguém para a casa](../historias/HU-CASA-003-convidar-usuario.md)
4. [HU-CASA-004 — Listar casas do usuário](../historias/HU-CASA-004-listar-casas.md)
5. [HU-CASA-005 — Selecionar casa ativa](../historias/HU-CASA-005-selecionar-casa.md)
6. [HU-CASA-006 — Atualizar dados da casa](../historias/HU-CASA-006-atualizar-casa.md)
7. [HU-CASA-007 — Excluir casa](../historias/HU-CASA-007-excluir-casa.md)

## Regras de negócio abrangidas

- Nome, logradouro, número e complemento são obrigatórios na criação da casa.
- O endereço não pode estar duplicado entre as casas às quais o mesmo usuário está vinculado; endereços iguais podem existir para usuários diferentes.
- O criador recebe o papel **Morador criador**.
- Usuários com papel **Morador** e **Morador criador** podem convidar pessoas; o convite define o papel inicial, exceto **Morador criador**, reservado ao criador.
- A lista reúne casas criadas e casas cujo convite foi aceito.
- A casa selecionada define o contexto das funcionalidades subsequentes.
- Os dados atualizados da casa ficam visíveis em tempo real para todos os usuários vinculados.
- Somente **Morador criador** pode excluir a casa. A exclusão remove vínculos, convites pendentes, listas de compras, atividades e manutenções.

## Jornadas de origem

- [Jornada principal: gerenciar casas](../../jornadas/casas/index.md)
- Regras transversais: [jornadas compartilhadas](../../jornadas/compartilhadas/index.md)
- Refinamento: [Refinamento técnico da jornada de casas](../../tecnica/refinamento-tecnico-casas.md)

## Dependências

- Autenticação e identificação do usuário criador.
- Base de acesso por papéis e vínculo de usuário com casa.
- Convites e aceite de convite, detalhados também na [jornada de moradores](../../jornadas/moradores/index.md).
- Compartilhamento e sincronização em tempo real.

## Pendências conhecidas

- Definir normalização e comparação de endereços.
- Definir o valor a informar quando o imóvel não possui complemento, apesar de o campo ser obrigatório.
- Definir identificador de convite e ciclo de vida de convites (recusa, expiração e reenvio).
- Definir outras transições de papel, além de Morador infantil para Morador e do fluxo de novo convite para Visitante.
- Definir comportamento de atualização quando o endereço atualizado coincidir com o de outra casa vinculada ao usuário.
