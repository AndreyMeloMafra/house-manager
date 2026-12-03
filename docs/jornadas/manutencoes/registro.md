# Micro jornada: registrar manutenção

## Objetivo

Registrar uma necessidade, ocorrência ou serviço de manutenção para a casa selecionada.

## Ator

Usuário vinculado à casa.

## Informações propostas

Campos sujeitos a validação; ainda não foram aprovados como obrigatórios ou opcionais:

- **Casa:** casa ativa à qual a manutenção será associada.
- **Título ou resumo:** descrição breve do problema ou serviço; proposta de campo obrigatório.
- **Descrição:** detalhes do problema ou trabalho necessário.
- **Local na casa:** cômodo ou área relacionada; opcional.
- **Prioridade:** urgência percebida; níveis e critérios a definir.
- **Data planejada:** quando se espera que o serviço ocorra; regra de agendamento a definir.
- **Responsável ou prestador:** usuário, profissional ou empresa relacionada ao serviço; fluxo a definir.
- **Custo e anexos:** informações complementares a avaliar.

## Fluxo de sucesso

1. O usuário seleciona a casa e inicia o registro.
2. Informa o resumo e, se necessário, descrição, local, prioridade e outros dados disponíveis.
3. O sistema valida os dados, associa a manutenção à casa ativa e confirma o registro.
4. A manutenção fica disponível aos demais usuários vinculados à casa.

## Fluxos de falha

- **Dados inválidos ou incompletos:** a manutenção não é registrada e o sistema indica o que corrigir.
- **Responsável inválido:** se a pessoa ou prestador não puder ser associado conforme as regras, o sistema informa o problema.
- **Casa indisponível ou sem acesso:** a manutenção não é associada a outra casa.
- **Falha ao salvar ou sincronizar:** o sistema não confirma o registro como concluído.

## Cenários de teste

1. Dada uma casa disponível, quando um usuário vinculado registra uma manutenção válida, então ela aparece na casa e fica disponível aos demais usuários vinculados.
2. Dada uma manutenção sem resumo, se o resumo for confirmado como obrigatório, quando o usuário tenta registrá-la, então o sistema recusa e indica o campo a preencher.
3. Dada uma falha ao salvar, quando o usuário registra uma manutenção, então o sistema não informa sucesso indevidamente.
4. Se prioridade, data planejada e responsável forem opcionais, dada uma manutenção com resumo válido sem esses dados, quando o usuário a registra, então ela é criada com sucesso.
