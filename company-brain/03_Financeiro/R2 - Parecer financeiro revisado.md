# R2 · Parecer financeiro revisado · Financeiro

Código do Manual: BAOBA-26. Resposta à nota do CEO em 04/12/2026, 12:09: "o parecer do PED-001 foi Recomendo, mas o registro de Operações mostra a compra a R$ 130. Qual número vale?"

## FATO · Qual número vale: R$ 130
O `02_Operacoes/R2 - Registro Operações.md` registra `custo_compra = 10400` (80 × R$ 130) e o texto do mesmo arquivo traz a conta 120 × 80 + 80 × 130 + 200 × 5 = R$ 21.000. A Carta R2ops confirma o reajuste e a Mesa 2 informou que o preço é firme. Os R$ 100 do PC-001 original valem para as 50 unidades — não para o complemento do PED-001.

## FATO · De onde veio o "Recomendo"
| Momento | Custo usado | Margem | Parecer |
|---|---:|---:|---|
| R1, 11:31 (consulta) | R$ 18.600 (80 kits a R$ 100) | 31,11% | Recomendo, condicionado ao CEO |
| R2, 12:00 (custo vigente) | **R$ 21.000** (80 kits a R$ 130) | **26,32%** | **Segurar** |

O "Recomendo" é da R1, com o preço antigo. **Não existe parecer Recomendo com R$ 130** — o reajuste derrubou a margem 4,79 pontos.

## FATO · Margem de cada pedido com o custo vigente
| Pedido | Situação | Custo | Receita | Margem | Parecer |
|---|---|---:|---:|---:|---|
| PED-001 (200 kits, 5%) | Em negociação | R$ 21.000 | R$ 28.500 | **26,32%** | **Segurar** |
| PED-001 a 0% | hipótese | R$ 21.000 | R$ 30.000 | 30,00% | Recomendo, no piso |
| PED-002, 003, 004 | Em negociação | sem dados | sem dados | — | Não emitido |
| PED-005 | Recusado | — | — | — | Fora do registro |
| PED-006 | Em negociação | sem dados | sem dados | — | Não emitido |

## FATO · Regra de desconto máximo com o custo atual
Desconto máximo = 1 − custo por kit ÷ (0,70 × 150).

| Composição do pedido | Custo médio/kit | Desconto máximo | Margem no limite |
|---|---:|---:|---:|
| Só estoque (R$ 80 + 5) | R$ 85,00 | **19,05%** | 30,00% |
| Só compra a R$ 100 (105) | R$ 105,00 | **0,00%** | 30,00% |
| Só compra a R$ 130 (135) | R$ 135,00 | **inviável** | 10,00% no máximo, a preço de lista |
| Mix do PED-001: 120 estoque + 80 a R$ 130 | R$ 105,00 | **0,00%** | 30,00% |
| Mix enxuto: 120 estoque + 50 a R$ 130 (170 kits) | R$ 99,71 | **5,04%** | 30,00% |

**Preço-alvo do fornecedor:** para os 5% voltarem a fechar 30%, o kit comprado precisa cair para **R$ 116,88 ou menos** ((0,70 × 28.500 − 9.600 − 1.000) ÷ 80). A R$ 100, a margem volta a 34,74%.

## SUGESTÃO
- Manter **Segurar** a 5% e sinalizar ao Comercial que o pedido vira Recomendo a 0% (30,00%) ou com fornecedor a R$ 116,88 ou menos.
- Pedir a Operações que atualize a linha que ainda cita "R$ 10.000 a R$ 100": a autorização vigente é R$ 6.500 a R$ 130.
- Não comprar kit a R$ 130 para pedido com desconto: o kit comprado já nasce no piso.

fonte: 02_Operacoes/R2 - Registro Operações.md; 02_Operacoes/Caixa de entrada/Carta R2 - O fornecedor mudou o preço.md; 01_Comercial/R2 - Registro Comercial.md; 03_Financeiro/R2 - Registro Financeiro.md; 03_Financeiro/R1 - Parecer consulta 200 kits.md; 00_Conhecimento/Manual_AfroConnect.md (§2, §3, §4)
