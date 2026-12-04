# R2 · Plano de produção · Operações

Código do Manual: BAOBA-26. Mesa 2 · Operações.

## FATO | O que mudou desde o PC-001

O fornecedor reajustou **os kits destinados ao PED-001**: de R$100 para **R$130 por kit**. Os demais kits do PC-001 seguem a R$100 e a chegada continua no dia 4. O PC-001 fechado na R1 em R$10.000 passa a **R$12.400** (80 × 130 + 20 × 100).

## FATO | Plano por pedido

| Pedido | Estoque | Compra | Preço compra | Custo compra | Logística | Início | Previsão | Prazo | Viabilidade |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| PED-001 | 120 | 80 | 130 | R$10.400 | R$1.000 | 4 | 9 | 10 | Viável |
| PED-002 | 60 | 0 | — | R$0 | R$300 | 1 | 3 | 10 | Viável |
| PED-003 | 40 | 0 | — | R$0 | R$200 | 1 | 2 | 8 | Viável |
| PED-004 | 30 | 0 | — | R$0 | R$150 | 1 | 2 | 7 | Viável |
| PED-005 | 30 | 20 | 100 | R$2.000 | R$250 | 4 | 6 | 10 | Viável |
| PED-006 | 20 | 0 | — | R$0 | R$100 | 1 | 2 | 9 | Viável |

## FATO | Contas

**Prazos** (início + teto(qtd ÷ 40)): PED-001 4 + 5 = dia 9 · PED-002 1 + 2 = dia 3 · PED-003 1 + 1 = dia 2 · PED-004 1 + 1 = dia 2 · PED-005 4 + 2 = dia 6 · PED-006 1 + 1 = dia 2.

**Custo previsto** (estoque × 80 + compra × preço + logística):

| Pedido | Conta | Custo |
|---|---|---:|
| PED-001 | 120 × 80 + 80 × 130 + 1.000 | R$21.000 |
| PED-002 | 60 × 80 + 300 | R$5.100 |
| PED-003 | 40 × 80 + 200 | R$3.400 |
| PED-004 | 30 × 80 + 150 | R$2.550 |
| PED-005 | 30 × 80 + 20 × 100 + 250 | R$4.650 |
| PED-006 | 20 × 80 + 100 | R$1.700 |
| **Total** | | **R$38.400** |

## FATO | Dois pontos de atenção

1. **Estoque livre: zero.** Os 300 kits do inventário ficam integralmente alocados (120 + 60 + 40 + 30 + 30 + 20). Qualquer pedido novo ou aumento de quantidade não tem estoque para cobrir e vira compra a R$100 com chegada no dia 4.
2. **O reajuste derruba a margem do PED-001.** Custo de R$21.000 sobre receita de R$28.500 (200 × 150 × 0,95) dá **26,32%**, abaixo do piso de 30%. Não é decisão de Operações, mas o Financeiro precisa ver o número: a viabilidade produtiva é Viável; a viabilidade econômica não.

## SUGESTÃO

- **Realocar o estoque liberado se o PED-005 for recusado.** O cliente do Banco Cooperativo do Sul recusou a proposta (Carta R2com). Se a recusa for registrada pelo Comercial, 30 kits de estoque ficam livres e podem substituir 30 dos 80 comprados a R$130: o PED-001 passaria a 150 × 80 + 50 × 130 + 1.000 = **R$19.500**, R$1.500 a menos que os R$21.000 de hoje, com margem de **31,58%** (28.500 − 19.500 = 9.000). Depende de o Comercial publicar a recusa e do CEO aprovar a troca de alocação.
- **Congelar a compra no dia 4** até o Financeiro aprovar o PC-001 reajustado (regra 8): R$12.400 acima do teto de R$5.000.
- **Pedir confirmação escrita da chegada no dia 4.** É a única folga do PED-001 — sem ela, a previsão do dia 9 vira dia 10 no limite do prazo.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 02_Operacoes/Caixa de entrada/Carta R2 - O fornecedor mudou o preço.md; 02_Operacoes/R1 - Pedido de compra PC-001.md; 01_Comercial/R1 - Registro Comercial.md; 01_Comercial/Caixa de entrada/Carta R2 - Os clientes responderam.md
