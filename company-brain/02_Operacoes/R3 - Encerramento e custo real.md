# R3 · Encerramento e custo real · Operações

Código do Manual: BAOBA-26. Mesa 2 · Operações.

> Lacuna registrada (Manual §6): a carta de execução da R3 ainda não foi publicada. Os dias de entrega abaixo são os do plano da R2, sem ocorrência registrada; se a carta trouxer atraso, este documento e o registro são corrigidos.

## FATO | O que a decisão do CEO mudou na produção

| Pedido | Decisão do CEO (R2) | Efeito na produção |
|---|---|---|
| PED-001 | **Rejeitado** (26,32%) | 200 kits não são produzidos; os 80 kits a R$130 saem do PC-001 |
| PED-002 | Aprovado (40,35%) | 60 kits do estoque |
| PED-003 | Aprovado (41,58%) | 40 kits do estoque |
| PED-004 | Aprovado (43,33%) | 30 kits do estoque |
| PED-005 | Revisar (34,74%) — cliente já recusou | Sem produção; os 20 kits a R$100 saem do PC-001 |
| PED-006 | Aprovado (42,18%) | 20 kits do estoque |

**Consequência direta: o PC-001 é cancelado por inteiro.** Os 100 kits complementares existiam para o PED-001 (80) e para o PED-005 (20); nenhum dos dois vai produzir. Sobra de caixa preservada: **R$12.400**. Estoque morto evitado: 80 kits a R$130 = R$10.400.

## FATO | Execução

| Pedido | Kits | Estoque | Compra | Previsão | Dia da entrega | Prazo | Custo real |
|---|---:|---:|---:|---:|---:|---:|---:|
| PED-002 | 60 | 60 | 0 | 3 | 3 | 10 | R$5.100 |
| PED-003 | 40 | 40 | 0 | 2 | 2 | 8 | R$3.400 |
| PED-004 | 30 | 30 | 0 | 2 | 2 | 7 | R$2.550 |
| PED-006 | 20 | 20 | 0 | 2 | 2 | 9 | R$1.700 |
| **Total** | **150** | **150** | **0** | | | | **R$12.750** |

Contas: PED-002 60 × 80 + 300 = 5.100 · PED-003 40 × 80 + 200 = 3.400 · PED-004 30 × 80 + 150 = 2.550 · PED-006 20 × 80 + 100 = 1.700.

**Pontualidade: 4 de 4 entregas dentro do prazo** (100%). Nenhum frete expresso, nenhuma ocorrência.

## FATO | Estoque após a rodada

| Item | Kits |
|---|---:|
| Estoque de abertura (dia 1) | 300 |
| Consumido nas entregas | −150 |
| Compra complementar | 0 |
| **Estoque final** | **150** (R$12.000 a custo) |

## FATO | PED-001 sem compra

Sem os 80 kits complementares, o PED-001 entregaria 120 de 200 kits — entrega parcial, que não gera receita (regra 5). A rejeição comercial e a impossibilidade operacional apontam para o mesmo lugar: o pedido não é executável neste formato.

## SUGESTÃO

- Financeiro: registrar o cancelamento do PC-001 como economia de R$12.400 e não como custo pago.
- Comercial/CEO: se o PED-001 voltar à mesa, a única versão executável sem compra é 120 kits do estoque (receita R$17.100, custo R$10.200, margem 40,35%) — a alternativa que o próprio briefing do Comercial já listou.
- Operações: manter os 150 kits livres para a próxima rodada; qualquer pedido acima disso volta a depender de compra a R$100 com chegada no dia 4.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 05_Diretoria/R2 - Registro CEO.md; 01_Comercial/R2 - Registro Comercial.md; 02_Operacoes/R2 - Plano de produção.md; 02_Operacoes/R1 - Pedido de compra PC-001.md; 03_Financeiro/R2 - Aprovação do PC-001.md
