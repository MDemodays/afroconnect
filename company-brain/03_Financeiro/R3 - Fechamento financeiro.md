# R3 · Fechamento financeiro · Financeiro

Código do Manual: BAOBA-26. Mesa 3 · Financeiro.

## FATO | Apuração por pedido

| Pedido | Receita (conta) | Custo real (conta) | Resultado | Margem | Entrega / prazo |
|---|---|---:|---:|---:|---|
| PED-001 | 0 (rejeitado) | 0 | 0 | — | não produzido |
| PED-002 | 60 × 150 × 0,95 = 8.550 | 60 × 80 + 300 = 5.100 | 3.450 | 40,35% | 3 / 10 |
| PED-003 | 40 × 150 × 0,97 = 5.820 | 40 × 80 + 200 = 3.400 | 2.420 | 41,58% | 2 / 8 |
| PED-004 | 30 × 150 = 4.500 | 30 × 80 + 150 = 2.550 | 1.950 | 43,33% | 2 / 7 |
| PED-005 | 0 (recusado pelo cliente) | 0 | 0 | — | não produzido |
| PED-006 | 20 × 150 × 0,98 = 2.940 | 20 × 80 + 100 = 1.700 | 1.240 | 42,18% | 2 / 9 |
| **Total** | **21.810** | **12.750** | **9.060** | **41,54%** | **4 de 4 no prazo** |

## FATO | Caixa

| Item | Valor |
|---|---:|
| Caixa de abertura (dia 1) | 20.000 |
| Recebido (50% na confirmação + 50% na entrega, 4 pedidos) | +21.810 |
| Pago (logística de 150 kits × R$5) | −750 |
| Compra complementar paga | 0 (PC-001 cancelado) |
| **Caixa ao fim da rodada** | **41.060** |

Reserva mínima de R$10.000 respeitada com folga de R$31.060.

## FATO | Conciliação

- Custo realizado 12.750 = estoque consumido 12.000 (150 × 80, já pago) + caixa pago 750.
- Resultado 9.060 = receita 21.810 − custo 12.750.
- Prova do caixa: caixa 41.060 − resultado 9.060 = **32.000** = caixa de abertura 20.000 + estoque consumido 12.000. Fecha sem diferença.

## FATO | Patrimônio

| Conta | Valor |
|---|---:|
| Caixa | 41.060 |
| Estoque final (150 kits × R$80) | 12.000 |
| Contas a pagar | 0 |
| **Patrimônio** | **53.060** |

Variação na rodada: 53.060 − 44.000 = **+9.060**, exatamente o resultado apurado.

## FATO | Indicadores

- **Conversão:** 4 ÷ 6 = **66,7%**. Dois pedidos fora: PED-005 (R$7.125, perdido por preço) e PED-001 (R$28.500, rejeitado por margem) — R$35.625 de receita que não entrou.
- **Pontualidade:** 4 ÷ 4 = **100%**.
- **Custo evitado:** PC-001 aprovado em R$12.400 e cancelado antes do pagamento.

## FATO | Sobre o pedido de revisão do PED-001

O briefing do Comercial pede revisão porque usou o preço de tabela do Manual (R$100). A fonte específica é a **Carta R2ops**, recebida só por Operações: os kits complementares do PED-001 passam a R$130. Não houve erro de conta — houve **conflito de fontes**, e a carta é específica e posterior ao Manual. Com a rejeição, o número deixa de pesar nesta rodada; se o CEO reabrir o pedido, o custo vigente continua sendo R$130 e a margem continua em 26,32%.

## SUGESTÃO

- Registrar a economia de R$12.400 como caixa preservado, não como resultado: resultado é o que a margem apura (R$9.060).
- Revisar a reserva mínima com base no caixa real de R$41.060 — o valor de R$10.000 foi calibrado para uma semana com compra de R$12.400, que não aconteceu.
- Se o PED-001 voltar, a única versão executável sem compra é 120 kits do estoque: receita R$17.100, custo R$10.200, margem 40,35%.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 05_Diretoria/R2 - Registro CEO.md; 01_Comercial/R2 - Registro Comercial.md; 01_Comercial/R2 - Briefing para o CEO.md; 02_Operacoes/R3 - Encerramento e custo real.md; 02_Operacoes/R3 - Registro Operações.md; 03_Financeiro/R1 - Balanço de abertura.md; 03_Financeiro/R2 - Aprovação do PC-001.md; 03_Financeiro/R2 - Parecer financeiro.md
