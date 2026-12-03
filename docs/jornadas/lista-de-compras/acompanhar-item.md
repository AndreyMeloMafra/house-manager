# Micro jornada proposta: acompanhar a compra de um item

1. Um morador autorizado consulta a lista da casa e filtra os itens com status **A comprar**.
2. Pode corrigir os dados do item ou marcá-lo como **Comprado**. A alteração aparece para os demais moradores com acesso à lista.
3. Quando for necessário comprar o item novamente ou corrigir uma marcação, o morador pode devolvê-lo ao status **A comprar**.

Aplicam-se as [regras de acesso e sincronização da casa](../compartilhadas/index.md). Uma falha ao salvar deve preservar o último estado confirmado e informar o erro.

A reposição automática, o registro separado do valor pago e a organização do histórico por compra ou período ficam para validação.
