# Micro jornada: criar casa

## Objetivo

Registrar uma casa e definir como morador responsável o usuário que a está criando.

## Ator

Usuário que cria a casa.

## Informações necessárias

Todos os campos abaixo são obrigatórios:

- **Nome:** identificação apresentada para a casa.
- **Logradouro:** rua, avenida ou outro tipo de via.
- **Número:** número do imóvel.
- **Complemento:** complemento do endereço.
- **Morador responsável:** usuário que está criando a casa; definido pelo sistema a partir do usuário autenticado.

## Fluxo de sucesso

1. O usuário inicia o cadastro de uma casa.
2. Informa nome, logradouro, número e complemento.
3. O sistema valida os dados e aplica a [regra de validação de endereço](./validacao.md).
4. O sistema registra a casa, associa o usuário criador como morador responsável com o papel **Morador criador** e apresenta confirmação.
5. A casa fica disponível na lista do usuário para ser selecionada.

## Fluxos de falha

- **Campo obrigatório ausente ou inválido:** a casa não é criada e o sistema indica os campos a corrigir.
- **Endereço já associado ao usuário:** a casa não é criada em duplicidade; ver [validação de casa](./validacao.md).
- **Falha ao salvar:** o sistema não confirma a criação como concluída e informa que houve uma falha.

## Cenários de teste

1. Dado um usuário e todos os campos obrigatórios válidos, quando ele cria uma casa, então ela é registrada e o usuário é seu morador responsável com o papel **Morador criador**.
2. Dada a ausência ou invalidade de qualquer campo obrigatório, quando o usuário tenta criar uma casa, então o sistema recusa o cadastro e identifica os dados a corrigir.
3. Dada uma falha ao salvar, quando o usuário cria uma casa, então o sistema não a apresenta como criada com sucesso.
