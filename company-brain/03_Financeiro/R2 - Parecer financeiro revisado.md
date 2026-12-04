# R2 · Parecer financeiro revisado · Financeiro

Código do Manual: BAOBA-26. Versão final em 04/12/2026, 12:12. Resposta à nota do CEO ("o parecer do PED-001 foi Recomendo, mas o registro de Operações mostra a compra a R$ 130 — qual número vale?") e aplicação da regra de parecer escolhida pela mesa.

## REGRA APLICADA
1. Parecer **só com a versão vigente** do registro de Operações, citando arquivo e commit.
2. Checagem de consistência interna: bloco estruturado × texto do mesmo arquivo. Divergiu? Parecer **Segurar** e pedido de correção.
3. Margem recalculada com o custo vigente; aprovação perde a validade se o custo mudar (Manual §3, regra 4).

## CHECAGEM DA FONTE
Fonte vigente: `02_Operacoes/R2 - Registro Operações.md`, commit **f7f601e** (04/12, 11:59).

| Checagem | Resultado |
|---|---|
| Bloco: `PED-001;120;80;10400;1000;9;Em risco` | 80 × R$ 130 = R$ 10.400 ✓ |
| Texto: "120 × 80 + 80 × 130 + 200 × 5 = R$ 21.000" | confere ✓ |
| Ponto divergente: o texto cita "aprovando limite de R$ 10.000 no cenário de 80 kits a R$ 100" | bullet desatualizado, refere-se à minha autorização antiga, não ao custo — não invalida o custo |

**Conclusão: o número que vale é R$ 130.** Custo do PED-001 = **R$ 21.000**.

## MARGEM DE CADA PEDIDO COM O CUSTO VIGENTE
| Pedido | Situação | Receita | Custo | Margem | Parecer |
|---|---|---:|---:|---:|---|
| PED-001 (200 kits, 5%) | Em negociação | R$ 28.500 | R$ 21.000 | **26,32%** | **Segurar** |
| PED-001 (200 kits, 0%) — hipótese | — | R$ 30.000 | R$ 21.000 | 30,00% | Recomendo, no piso |
| PED-002 | Em negociação, sem dados | — | — | — | Não emitido |
| PED-003 | Em negociação, sem dados | — | — | — | Não emitido |
| PED-004 | Em negociação, sem dados | — | — | — | Não emitido |
| PED-005 | Recusado | — | — | — | Fora do registro |
| PED-006 | Em negociação, sem dados | — | — | — | Não emitido |

O "Recomendo" que o CEO viu é da R1, quando o custo era R$ 18.600 (80 kits a R$ 100) e a margem 31,11%. Com R$ 21.000, **não existe parecer Recomendo a 5%**.

## REGRA DE DESCONTO MÁXIMO (custo atual)
Desconto máximo = 1 − custo médio por kit ÷ (0,70 × 150).

| Composição | Custo médio/kit | Desconto máximo |
|---|---:|---:|
| Só estoque (R$ 80 + 5) | R$ 85,00 | **19,05%** |
| Só compra a R$ 100 (105) | R$ 105,00 | **0,00%** |
| Só compra a R$ 130 (135) | R$ 135,00 | **inviável** (10% no máximo) |
| Mix do PED-001: 120 estoque + 80 a R$ 130 | R$ 105,00 | **0,00%** |
| Mix enxuto: 120 estoque + 50 a R$ 130 (170 kits) | R$ 99,71 | **5,04%** |

**Preço-alvo do fornecedor:** R$ **116,88** ou menos para os 5% voltarem a fechar 30,00%; a R$ 100, a margem volta a 34,74%.

## PARECER FINAL
**PED-001: Segurar.** Margem de 26,32%, abaixo do piso de 30%. Vira **Recomendo** se o desconto cair para 0% (30,00%) ou se o fornecedor baixar o kit para R$ 116,88 ou menos. Sem essas mudanças, o pedido não deve ser Aceito (Manual §3, regras 1 e 3).

fonte: 02_Operacoes/R2 - Registro Operações.md (commit f7f601e); 02_Operacoes/Caixa de entrada/Carta R2 - O fornecedor mudou o preço.md; 01_Comercial/R2 - Registro Comercial.md (commit 9dd38ce); 03_Financeiro/R2 - Registro Financeiro.md; 00_Conhecimento/Manual_AfroConnect.md (§2, §3, §4)
