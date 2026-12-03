# Micro jornada: validar dados e endereço da casa

## Objetivo

Validar os dados obrigatórios da casa e evitar endereços duplicados para o mesmo usuário, sem impedir que usuários diferentes cadastrem casas no mesmo endereço.

## Informações avaliadas

- **Nome:** obrigatório.
- **Logradouro:** obrigatório.
- **Número:** obrigatório.
- **Complemento:** obrigatório.
- **Usuário criador:** usuário autenticado que tenta criar a casa.
- **Casas já vinculadas ao usuário:** casas criadas pelo usuário ou às quais ele passou a ter acesso por convite.

## Fluxo de sucesso

1. O sistema recebe os dados informados durante a criação da casa.
2. Valida a presença e a validade de nome, logradouro, número e complemento.
3. Compara o endereço com os endereços das casas já vinculadas ao usuário.
4. Se os campos forem válidos e não houver endereço duplicado para esse usuário, permite a criação.
5. Um endereço igual associado a outro usuário não impede a criação da casa.

## Fluxos de falha

- **Campo ausente ou inválido:** recusar a criação e informar o campo que precisa ser corrigido.
- **Endereço duplicado para o mesmo usuário:** recusar a criação e informar que já existe uma casa com esse endereço entre as casas às quais o usuário está vinculado.

## Cenários de teste

1. Dado que o usuário está vinculado a uma casa com determinado endereço, quando tenta criar outra casa com o mesmo endereço, então o sistema impede a duplicação.
2. Dado que outro usuário está vinculado a uma casa com determinado endereço, quando o usuário atual cria uma casa no mesmo endereço, então o sistema permite a criação.
3. Dado que um campo obrigatório está ausente ou inválido, quando o sistema valida o cadastro, então a criação é recusada e o campo é identificado.

## Decisões pendentes

- Definir como normalizar e comparar endereços (por exemplo, abreviações, acentos e formatação).
- Definir se o complemento deve ser preenchido com um valor explícito quando o imóvel não tiver complemento.
