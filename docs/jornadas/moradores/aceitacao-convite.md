# Micro jornada: aceitar convite para uma casa

## Objetivo

Vincular uma pessoa convidada à casa após sua aceitação do convite.

## Atores

- Usuário que recebeu o convite.
- Criador que enviou o convite.

## Fluxo de sucesso

1. A pessoa convidada consulta o convite recebido.
2. Aceita o convite.
3. O sistema cria o vínculo com a casa.
4. A casa aparece na lista de casas da pessoa convidada, e ela passa a acessar os dados compartilhados conforme as regras comuns.

## Fluxos de falha

- **Convite indisponível:** se não houver um convite válido, o vínculo não é criado e o sistema informa a situação.
- **Falha ao aceitar:** o vínculo não é apresentado como concluído e o sistema informa a falha.

## Cenários de teste

1. Dado um convite válido, quando a pessoa o aceita, então passa a estar vinculada à casa.
2. Dado um convite aceito, quando a pessoa consulta sua lista de casas, então a casa aparece disponível.
3. Dado um convite inválido ou indisponível, quando a pessoa tenta aceitá-lo, então não é criado um vínculo.
4. Dada uma falha ao aceitar o convite, então o sistema não confirma o vínculo como concluído.

## Decisões pendentes

- Como recusar convites e tratar expiração ou reenvio.
