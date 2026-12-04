# Mapa da área · Comercial (01_Comercial)
Mesa 1 · AfroConnect (empresa fictícia) · FATO = Manual; nada aqui é decisão nova

## Papel da área
Cota, negocia e registra o aceite dos pedidos.

## Quem entrega o quê para quem
| Recebe de | Faz | Entrega | Para |
|---|---|---|---|
| Cliente, CEO | cota, negocia, registra o aceite | propostas e status | Operações, Financeiro, Clientes |

## Formato do registro (publicado a cada rodada, só pedidos que mudaram)
```registro
pedido;cliente;qtd;preco;desconto;prazo;status
```
Status aceitos: Proposta, Em negociação, Aceito, Recusado. Números sem "R$". Depois do bloco, uma linha "aprendizado:".

## Regras que valem para o Comercial
1. Margem mínima de 30%; abaixo disso nenhum pedido é aprovado.
2. Desconto até 5%: o Comercial decide. Acima de 5%: só com aprovação do CEO.
3. Pedido só vira Aceito com plano Viável (Operações), parecer Recomendo (Financeiro) e decisão Aprovado (CEO).
4. Se um número mudar depois da aprovação, a aprovação perde a validade e o pedido volta ao CEO.
5. Proposta: cliente, produto e quantidade, preço, desconto e total, prazo, pagamento, validade de 5 dias.

## Números de referência (KIT-01)
Preço de lista R$150 · custo em estoque R$80 · compra complementar R$100 (chega no dia 4) · logística R$5 · capacidade 40 kits/dia por pedido · pagamento 50% na confirmação e 50% na entrega.

## Fluxo entre áreas
Cliente/CEO → Comercial (proposta) → Operações (plano e prazo) e Financeiro (parecer) → CEO (decisão) → Comercial registra o aceite → Clientes.
Entre áreas, ninguém repassa números de boca: avisa "atualizei o PED-xxx" e a outra área lê na fonte.

fonte: 00_Conhecimento/Manual_AfroConnect.md (seções 3, 5, 6, 7 e 8)
