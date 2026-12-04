# R1 · Estoque e demanda · Financeiro

> Atualização R2 (04/12/2026, 12:00): o fornecedor reajustou os kits do PED-001 de R$ 100 para R$ 130. Os números desta leitura valem para o preço de R$ 100; os valores vigentes estão em `R2 - Aprovação do PC-001.md` e `R2 - Registro Financeiro.md`.

Código do Manual: BAOBA-26. Leitura da fonte única em 04/12/2026, 11:54.

## FATO · Estoque
| Item | Kits | R$ |
|---|---:|---:|
| Estoque inicial (já pago, R$ 80/kit) | 300 | 24.000 |
| PC-001 (50 kits × R$ 100, chega no dia 4) | 50 | 5.000 |
| **Oferta total** | **350** | **29.000** |
| Reservas do Manual: 120 do PED-001 + 7 × 30 dos PED-002 a PED-008 | 330 | — |
| **Saldo livre depois das reservas** | **20** | — |

Já no dia 1 as reservas (330) superam o estoque físico (300) em 30 kits; o PC-001 cobre esse buraco e deixa 20 kits livres.

## FATO · Demanda registrada
| Pedido | Kits | Situação | Conta |
|---|---:|---|---|
| PED-001 · Instituto Horizonte | 200 | Proposta com 5% (R$ 28.500) | Margem 34,74%: (28.500 − 18.600) ÷ 28.500 |
| PED-002 a PED-008 | 210 | Só reserva do Manual, nenhum registrado | 7 × 30 kits |
| Previsão da semana (carta de Operações) | ~400 | Previsão, não pedido | — |

Plano de Operações para o PED-001: 120 kits do estoque + 80 comprados (R$ 8.000), início no dia 4, entrega no dia 9, viabilidade **Em risco**.

## FATO · Os dois furos
1. **Oferta × demanda:** 350 kits de oferta contra 410 kits reservados (PED-001 completo + PED-002 a PED-008) = **falta 60 kits** (R$ 6.000 a R$ 100).
2. **PC-001 × plano do PED-001:** o PC-001 compra **50 kits**, mas o plano do PED-001 exige **80** — faltam **30 kits (R$ 3.000)** para o próprio pedido grande. Os dois documentos de Operações não conversam entre si.

## FATO · O que trava o PED-001
- Financeiro: margem de 34,74%, acima do piso — o parecer é favorável.
- Operações: plano **Em risco**, e o Manual só aceita pedido com plano **Viável** (§3, regra 3).
- CEO: o desconto de 5% está na alçada do Comercial (§3, regra 2), mas o Aceito exige decisão do CEO de qualquer forma.

## ALERTA · Carta R2 já na caixa de entrada
A Carta R2ops avisa que os kits destinados ao PED-001 sobem de R$ 100 para **R$ 130**. Recalculando:
- Custo: 120 × 80 + 80 × 130 + 1.000 = 9.600 + 10.400 + 1.000 = **R$ 21.000**.
- Margem com 5%: (28.500 − 21.000) ÷ 28.500 = **26,32%** → abaixo do piso.
- Margem com 0%: (30.000 − 21.000) ÷ 30.000 = **30,00%** → exatamente no piso, sem folga.
- Ou seja: com o preço novo, o PED-001 **só passa sem desconto algum**.

## SUGESTÃO
- Pedir a Operações que reconcilie PC-001 (50 kits) com o plano do PED-001 (80 kits) antes de a compra ser aprovada.
- Não aprovar compra nova para os PED-002 a PED-008 antes de eles existirem como proposta: reserva de Manual não é pedido.
- Tratar o reajuste de R$ 130 como gatilho de renegociação do desconto com o cliente, não como detalhe de custo.

fonte: 02_Operacoes/Caixa de entrada/Carta R1 - Estoque e fornecedor.md; 02_Operacoes/R1 - Pedido de compra PC-001.md; 02_Operacoes/R1 - Plano e Registro PED-001.md; 01_Comercial/R1 - Proposta PED-001.md; 01_Comercial/R1 - Registro Comercial.md; 02_Operacoes/Caixa de entrada/Carta R2 - O fornecedor mudou o preço.md; 00_Conhecimento/Manual_AfroConnect.md (§2, §3, §4)
