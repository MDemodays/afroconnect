# Coleta do mapa da área · Operações

**Fato.** A Mesa 2 validou os três temas abaixo. As fontes citadas indicam o que já está documentado. Os riscos e as formas de registro são sugestões de Operações.

| O que a área precisa saber | Camada | Onde está documentado hoje | Risco identificado | Como estruturar no Company Brain |
|---|---|---|---|---|
| O que foi combinado com o cliente e até quando entregar? | Informação | O Manual, seções 5 e 9, atribui a proposta ao Comercial e define seus campos. A proposta vigente de cada pedido precisa ser identificada. | Produzir a quantidade errada ou prometer uma data incompatível com o prazo combinado. | No plano de Operações, vincular a proposta vigente ao pedido e comparar produto, quantidade, prazo combinado e previsão de entrega. |
| Quantos kits ainda podem ser alocados? | Dado para cada movimentação; informação para o saldo disponível | O Manual, seção 2, define reservas por pedido. A posição física atual precisa de inventário e movimentações da rodada. | Contar o mesmo kit para dois pedidos ou comprar material já disponível. | Registrar entradas, saídas e reservas em aberto por pedido. Em cada atualização, calcular disponível = saldo físico − reservas em aberto. |
| Quando acionar um processo interno e como acompanhar seu resultado? | Conhecimento para a regra; informação para o indicador | O Manual, seções 3, 4 e 6, define os gatilhos de aprovação, a pontualidade e a troca de informações entre rodadas. A implementação de automações e painel ainda precisa ser confirmada. | Produzir com aprovação vencida ou perceber um atraso só depois da entrega. | Se um número mudar após a aprovação, sinalizar o pedido para nova decisão do CEO. Atualizar a previsão a cada mudança interna e a pontualidade a cada entrega: pedidos entregues no prazo ÷ pedidos entregues. Sem entregas, exibir “sem base”. As outras áreas usam o registro na rodada seguinte. |

## Propostas para a Etapa 3

- **Conhecimento tácito a validar:** como a pessoa que planeja a produção percebe, antes do atraso, que uma reserva de estoque ou a chegada de uma compra comprometeu o prazo prometido? A mesa ainda precisa dizer se esse saber depende de alguém.
- **Frase de aprendizado sugerida:** “Quando prazo, estoque e decisão ficam ligados ao mesmo pedido, quem assume a operação consegue entender o que mudou e qual é o próximo passo.”

fonte: Coleta guiada pela Mesa 2 (Operações); 00_Conhecimento/Manual_AfroConnect.md, seções 2 a 6 e 9.
