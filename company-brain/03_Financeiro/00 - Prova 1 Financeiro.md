# Prova 1 · Financeiro — IA com contexto x IA sem contexto
area: Financeiro
pasta: 03_Financeiro
etapa: Prova 1 (Ação prática)
caso: 200 kits · R$150/kit · 10% de desconto · entrega em 10 dias
decisao: Recomendo, condicionado — a margem de 31,11% passa do piso de 30%, mas a folga é de apenas 1,11 ponto e a compra de R$8.000 exige a minha aprovação antes do pagamento

## 1. Auditoria do chute (o que a resposta sem contexto inventou ou ignorou)
| # | O que a resposta sem contexto fez | O que o Manual diz | Consequência |
|---|---|---|---|
| 1 | Disse que "sem custo unitário não há como saber a margem" | Estoque a R$80, compra a R$100, logística R$5 (§2) | A margem é calculável: 31,11%, acima do piso de 30% (§3.1) |
| 2 | Falou em "risco de prejuízo" e recomendou recusar | Custo de 120 × 80 + 80 × 100 + 1.000 = R$18.600 sobre receita de R$27.000 (§4) | O pedido dá R$8.400 de resultado; recusar seria abrir mão de margem positiva |
| 3 | Não mediu a folga contra o piso | Piso de 30% (§3.1) | A folga é de R$300 sobre a receita: um desconto adicional de 1 ponto percentual já derruba o pedido |
| 4 | Não citou o teto de desconto nem quem decide | Até 5% o Comercial decide; acima disso, só o CEO (§3.2) | Os 10% pedidos são decisão do CEO — e o teto que preserva 30% é 11,43% |
| 5 | Não mencionou aprovação de compra | Compra acima de R$5.000 exige o Financeiro antes do pagamento (§3.8) | A compra de R$8.000 passa do teto: sem a minha aprovação, não sai |
| 6 | Não separou caixa de custo | Estoque já pago é custo sem saída de caixa; compra e logística saem do caixa (§3.6) | O desembolso é R$9.000, não R$18.600 — o pedido não exige caixa que a empresa não tenha |

## 2. Visão da área (Financeiro)
- **Receita:** 200 × 150 × 0,90 = **R$27.000**. **Custo:** 120 × 80 + 80 × 100 + 1.000 = **R$18.600**. **Resultado:** **R$8.400**.
- **Margem:** 8.400 ÷ 27.000 = **31,11%**. Folga sobre o piso: R$300 (1,11 ponto percentual).
- **Desconto máximo que ainda preserva 30%:** receita mínima 18.600 ÷ 0,70 = R$26.571,43 → R$132,86 por kit → **11,43%**.
- **Caixa:** +R$13.500 na confirmação, −R$8.000 na compra (com aprovação), −R$1.000 de logística, +R$13.500 na entrega = **+R$18.000** de caixa gerado. O estoque de R$9.600 é custo já pago, não desembolso novo.
- **Regra prática da mesa:** margem ≥ 30% para Recomendo · 30% a 32% é margem de risco, com atenção a qualquer mudança de custo · compra acima de R$5.000 não é paga sem parecer · receita só entra na entrega completa.

aprendizado: Com o Manual, o "não há como saber" virou três números — 31,11% de margem, R$300 de folga e 11,43% de desconto-teto —, e o caixa mostrou que o pedido se paga antes de a entrega acontecer.
fonte: 00_Conhecimento/Manual_AfroConnect.md
