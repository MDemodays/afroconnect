# R1 · Projeção de caixa da semana · Financeiro

> Atualização R2 (04/12/2026, 12:00): o fornecedor reajustou os kits do PED-001 de R$ 100 para R$ 130. Os números desta leitura valem para o preço de R$ 100; os valores vigentes estão em `R2 - Aprovação do PC-001.md` e `R2 - Registro Financeiro.md`.

Código do Manual: BAOBA-26. Dia 1. Base: Carta R1fin (caixa R$ 20.000; estoque 300 kits a R$ 80 já pagos; sem dívidas).

## FATO · Como o caixa se move
- Entradas: 50% na confirmação e 50% na entrega (Manual §2).
- Saídas: compra complementar paga na chegada (dia 4) e logística na entrega (Carta R1fin).
- Consumir estoque **não** tira caixa: é custo já pago (Manual §3, regra 6).
- Reserva mínima definida pela mesa: **R$ 10.000**.

## FATO · Capacidade de compra com o caixa de hoje
| Referência | Conta | Resultado |
|---|---|---:|
| Caixa livre acima da reserva | 20.000 − 10.000 | R$ 10.000 |
| Kits que cabem nessa folga (compra + logística) | 10.000 ÷ 105 | **95 kits** (9.975) |
| Kits até zerar o caixa, sem reserva | 20.000 ÷ 105 | 190 kits (19.950) |

## CENÁRIOS DA SEMANA

**Cenário A · Sem pedidos registrados (situação de hoje)**
Nenhum PED no Brain, logo nenhuma entrada e nenhuma saída prevista. Caixa fica em **R$ 20.000** todos os dias; reserva intacta. Este é o cenário real da semana, porque não há carteira.

**Cenário B · Ilustrativo com o exemplo do Manual (200 kits, 10% de desconto)**
| Momento | Entrada | Saída | Caixa |
|---|---:|---:|---:|
| Abertura | — | — | 20.000 |
| Confirmação (50% de 27.000) | +13.500 | — | 33.500 |
| Dia 4 · compra de 80 kits | — | −8.000 | 25.500 |
| Dia 9 · entrega (logística 1.000 + 50% restante) | +13.500 | −1.000 | 38.000 |

Menor caixa da semana: **R$ 25.500** — nunca encosta na reserva.

**Cenário C · Pior caso: compra paga antes de qualquer confirmação**
Compra de 100 kits no dia 4 sem entrada de cliente: 20.000 − 10.500 = **R$ 9.500**, abaixo da reserva de R$ 10.000. Com 95 kits: R$ 10.025, praticamente no limite.

## O que a carta de Operações antecipa (leitura, não pedido)
A Carta R1ops traz a previsão do Comercial de ~400 kits vendidos na semana e 300 kits em estoque — o que sugere uma compra de cerca de 100 kits (R$ 10.000) para o PC-001, ainda não registrado no Brain. Com logística, o desembolso seria de R$ 10.500 e o caixa cairia para **R$ 9.500**, abaixo da reserva de R$ 10.000. Se a compra ficar em 95 kits, o caixa para em R$ 10.025 — no limite.

## SUGESTÃO
- Aprovar a compra da R2 **condicionada** a: valor dentro dos R$ 10.000 livres e confirmação de 50% de algum pedido recebida antes do dia 4. Sem essas duas condições, a compra só com aval do CEO (que pode autorizar usar parte da reserva).
- Toda compra acima de R$ 5.000 já exige aprovação do Financeiro antes do pagamento (Manual §3, regra 8) — a condição acima é o critério que vou aplicar nessa aprovação.
- Revisar a reserva ao fim da primeira semana de entregas, com caixa realizado no lugar de projeção.

fonte: 00_Conhecimento/Manual_AfroConnect.md (§2, §3.6, §3.8, §4); 03_Financeiro/Caixa de entrada/Carta R1 - Abertura do caixa.md; 03_Financeiro/R1 - Balanço de abertura.md
