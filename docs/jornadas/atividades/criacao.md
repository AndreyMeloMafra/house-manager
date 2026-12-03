# Micro jornada: criar atividade

## Objetivo

Registrar uma atividade para a casa selecionada.

## Ator

Usuário vinculado à casa.

## Informações propostas

Campos sujeitos a validação; ainda não foram aprovados como obrigatórios ou opcionais:

- **Casa:** casa ativa à qual a atividade será associada.
- **Título:** resumo da atividade; proposta de campo obrigatório.
- **Descrição:** instruções ou contexto adicional; opcional.
- **Responsável:** usuário vinculado a quem a atividade poderá ser atribuída; regra de atribuição a definir.
- **Prazo ou data:** quando a atividade deve ser realizada; regra de agendamento a definir.
- **Recorrência:** indicação de repetição; depende da decisão de suportar atividades recorrentes.

## Fluxo de sucesso

1. O usuário seleciona a casa e inicia o cadastro.
2. Informa o título e, se necessário, descrição, responsável e prazo.
3. O sistema valida os dados, associa a atividade à casa ativa e confirma o registro.
4. A atividade fica disponível aos demais usuários vinculados à casa.

## Fluxos de falha

- **Dados inválidos ou incompletos:** a atividade não é registrada e o sistema indica o que corrigir.
- **Responsável não vinculado à casa:** se a regra exigir que o responsável participe da casa, a atribuição é recusada.
- **Casa indisponível ou sem acesso:** a atividade não é associada a outra casa.
- **Falha ao salvar ou sincronizar:** a atividade não é apresentada como criada com sucesso.

## Cenários de teste

1. Dada uma casa disponível, quando um usuário vinculado registra uma atividade válida, então ela aparece na casa e fica disponível aos demais usuários vinculados.
2. Dada uma atividade sem título, se título for confirmado como obrigatório, quando o usuário tenta registrá-la, então o sistema recusa e indica o campo a preencher.
3. Dada uma falha ao salvar, quando o usuário registra uma atividade, então o sistema não informa sucesso indevidamente.
4. Se responsável e prazo forem opcionais, dada uma atividade com título válido sem esses dados, quando o usuário a registra, então ela é criada com sucesso.
