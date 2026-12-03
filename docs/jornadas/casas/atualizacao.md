# Micro jornada: atualizar dados da casa

## Objetivo

Permitir que os dados de uma casa sejam atualizados e que todos os usuários vinculados visualizem os dados atualizados em tempo real.

## Atores

- Usuário vinculado que realiza a atualização, sujeito às permissões do seu papel.
- Demais usuários vinculados que recebem e visualizam as alterações.

## Informações necessárias

- **Casa:** casa selecionada cujos dados serão alterados.
- **Dados atualizados:** nome e endereço da casa (logradouro, número e complemento).
- **Usuário solicitante:** usuário autenticado; a autorização segue as [regras compartilhadas](../compartilhadas/index.md).

## Fluxo de sucesso

1. Um usuário autorizado seleciona a casa e inicia a atualização dos dados.
2. Altera um ou mais campos da casa.
3. O sistema valida os dados e salva as alterações.
4. O sistema confirma a atualização.
5. Os dados atualizados ficam visíveis em tempo real para todos os usuários vinculados à casa, sem necessidade de atualização manual da tela para usuários conectados.

## Fluxos de falha

- **Permissão insuficiente:** a atualização é recusada e os dados existentes não são alterados.
- **Dados inválidos ou incompletos:** a atualização não é salva e o sistema informa quais campos precisam ser corrigidos.
- **Casa indisponível ou sem acesso:** a atualização não é aplicada a outra casa.
- **Falha ao salvar:** o sistema não informa que a atualização foi concluída.
- **Falha ao sincronizar:** o sistema informa aos usuários afetados que os dados podem estar desatualizados e não apresenta a sincronização como concluída.

## Cenários de teste

1. Dado um usuário autorizado e dados válidos, quando atualiza os dados da casa, então a atualização é salva.
2. Dado que uma atualização foi salva, quando outros usuários vinculados estão conectados, então todos visualizam os dados atualizados em tempo real, sem atualização manual.
3. Dado um usuário sem permissão de edição, quando tenta atualizar os dados, então a ação é recusada e os dados permanecem inalterados.
4. Dado um campo obrigatório inválido, quando o usuário tenta salvar, então a atualização é recusada e o sistema indica o que deve ser corrigido.
5. Dada uma falha ao salvar ou sincronizar, então o sistema não apresenta a atualização como concluída.
