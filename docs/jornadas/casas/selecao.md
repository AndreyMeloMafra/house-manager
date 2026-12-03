# Micro jornada: selecionar casa

## Objetivo

Definir a casa que servirá de contexto para as funcionalidades subsequentes.

## Ator

Usuário com acesso a uma ou mais casas.

## Fluxo de sucesso

1. O usuário escolhe uma casa de sua lista.
2. O sistema define essa casa como contexto ativo.
3. As jornadas subsequentes consultam e alteram informações associadas à casa selecionada.
4. O usuário pode selecionar outra casa para trocar o contexto.

## Fluxos de falha

- **Casa indisponível ou sem acesso:** a seleção não é concluída e os dados dessa casa não são apresentados.
- **Falha ao carregar os dados da casa:** o sistema informa a falha e não apresenta dados de outra casa como substituição.

## Cenários de teste

1. Dadas duas casas com informações distintas, quando o usuário seleciona cada uma, então visualiza apenas os dados da casa selecionada.
2. Dada uma casa à qual o usuário não tem acesso, quando tenta selecioná-la, então o sistema recusa a seleção.
3. Dada uma falha ao carregar a casa selecionada, então o sistema não mistura ou apresenta dados de outra casa.
