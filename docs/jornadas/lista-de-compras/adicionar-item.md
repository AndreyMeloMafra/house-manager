# Micro jornada: adicionar item à lista de compras

## Objetivo

Registrar um item que precisa ser comprado para a casa selecionada.

## Ator

Usuário vinculado à casa.

## Informações propostas

Campos sujeitos a validação; ainda não foram aprovados como obrigatórios ou opcionais:

- **Casa:** casa ativa que receberá o item.
- **Nome do item:** descrição do produto ou necessidade; proposta de campo obrigatório.
- **Quantidade:** quantidade desejada; recomendada quando aplicável.
- **Unidade:** unidade da quantidade, como unidade, pacote ou quilo; opcional.
- **Categoria e prioridade:** apoiam a organização da lista.
- **Recorrente:** indica que o item costuma precisar de reposição.
- **Valor estimado:** referência de custo antes da compra.
- **Observação:** detalhes úteis, como marca ou tamanho; opcional.

## Fluxo de sucesso

1. O usuário seleciona a casa e inicia o cadastro do item.
2. Informa o nome e, se necessário, quantidade, unidade e observação.
3. O sistema valida os dados e associa o item à casa ativa.
4. O sistema confirma o registro e disponibiliza o item aos demais usuários vinculados à casa.

## Fluxos de falha

- **Permissão insuficiente:** usuário com papel Morador infantil ou Visitante não pode editar a lista de compras.
- **Dados inválidos ou incompletos:** o item não é incluído e o sistema indica o que precisa ser corrigido.
- **Casa indisponível ou sem acesso:** o item não é associado a outra casa por engano.
- **Falha ao salvar ou sincronizar:** o sistema não informa que o registro foi concluído.

## Cenários de teste

1. Dada uma casa disponível, quando um usuário vinculado registra um item válido, então ele aparece na lista da casa e fica disponível aos demais usuários vinculados.
2. Dado um item sem nome, se nome for confirmado como obrigatório, quando o usuário tenta registrá-lo, então o sistema recusa a inclusão e informa que o nome precisa ser preenchido.
3. Dada uma falha ao salvar, quando o usuário registra um item, então o sistema não confirma a inclusão como concluída.
4. Se quantidade for opcional, dado um nome válido sem quantidade, quando o usuário registra o item, então ele é criado com sucesso.
5. Dado um usuário com papel Morador infantil ou Visitante, quando tenta adicionar um item, então o sistema recusa a alteração.
