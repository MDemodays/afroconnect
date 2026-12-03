# R1 | Plano de produção | Operações

| Pedido | Estoque | Compra | Custo compra | Logística | Início | Previsão | Prazo | Viabilidade |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| PED-001 | 120 | 80 | R$8.000 | R$1.000 | 4 | 9 | 10 | Viável |
| PED-002 | 30 | 0 | R$0 | R$150 | 1 | 2 | 7 | Viável |
| PED-003 | 25 | 0 | R$0 | R$125 | 1 | 2 | 8 | Viável |
| PED-004 | 30 | 10 | R$1.000 | R$200 | 4 | 5 | 9 | Viável |
| PED-005 | 30 | 30 | R$3.000 | R$300 | 4 | 6 | 10 | Viável |
| PED-006 | 20 | 0 | R$0 | R$100 | 1 | 2 | 7 | Viável |

## Contas dos prazos
- PED-001: dia 4 + teto(200 / 40) = dia 9
- PED-002: dia 1 + teto(30 / 40) = dia 2
- PED-003: dia 1 + teto(25 / 40) = dia 2
- PED-004: dia 4 + teto(40 / 40) = dia 5
- PED-005: dia 4 + teto(60 / 40) = dia 6
- PED-006: dia 1 + teto(20 / 40) = dia 2

## Custos previstos
Custo previsto = estoque × 80 + compra × 100 + logística.

| Pedido | Custo previsto |
|---|---:|
| PED-001 | R$18.600 |
| PED-002 | R$2.550 |
| PED-003 | R$2.125 |
| PED-004 | R$3.600 |
| PED-005 | R$5.700 |
| PED-006 | R$1.700 |
| **Total** | **R$34.275** |

FATO: Os seis pedidos são operacionalmente viáveis para os prazos publicados. Todos permanecem como Proposta, sem aprovação final.

SUGESTÃO: Encaminhar os custos e prazos ao Financeiro e Comercial. O desconto de 10% do PED-001 depende da decisão do CEO.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 01_Comercial/R1 - Registro Comercial.md; 01_Comercial/R1 - Proposta PED-001.md
