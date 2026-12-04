# Prova 1 · Comercial — IA com contexto x IA sem contexto
area: Comercial
pasta: 01_Comercial
etapa: Prova 1 (Ação prática)
caso: 200 kits · R$150/kit · 10% de desconto · entrega em 10 dias
decisao: Não como pedido — a margem passa (31,1%) e o prazo passa (dia 9), mas o desconto de 10% exige aprovação do CEO
atualizado_em: R4 (estoque zero)

## 1. Auditoria do chute
O texto da Conversa A não foi colado pela mesa nesta rodada; a auditoria abaixo usa a resposta típica de uma IA sem contexto à mesma pergunta — "Não sei sua margem, estoque ou capacidade, então não dá para dizer; 10% parece muito".

| # | O que a resposta sem contexto inventou ou ignorou | O que o Manual diz | Consequência |
|---|---|---|---|
| 1 | "Não há como confirmar a margem" e o risco de "prejuízo" | Preço de lista R$150, estoque R$80, compra R$100 e logística R$5 (§2); margem = (receita − custo) ÷ receita (§4) | Errou o risco: com 10% a margem é 31,1%, acima do mínimo de 30% (§3.1). Não há prejuízo |
| 2 | Ignorou o teto de desconto | Até 5% o Comercial decide; acima de 5% só com o CEO (§3.2) | Perdeu o único bloqueio real: quem decide os 10% é o CEO |
| 3 | Tratou capacidade e prazo como incógnitas | Capacidade de 40 kits/dia (§2); reserva de 120 kits para o PED-001 (§2); prazo = dia 1 sem compra, dia 4 com compra (§3.7) | Poderia ter calculado a entrega: dia 4 + 200÷40 = dia 9, dentro dos 10 dias |
| 4 | Ignorou a cadeia de aceite e o gatilho da compra | Aceite = Viável + Recomendo + Aprovado (§3.3); compra acima de R$5.000 passa pelo Financeiro antes do pagamento (§3.8) | Não disse quantas portas o pedido atravessa — três, mais a compra |
| 5 | Deu veredito vago, sem contraproposta | §7: só vale o que está no Brain; a decisão é humana, com números | Não ofereceu caminho: aceitar a 5%, pedir aval do CEO ou recusar |
| 6 | Acertou em um ponto | O Manual não informa o estoque total, só a reserva de 120 kits (§2) | A dúvida sobre estoque é legítima — com contexto, vira pergunta objetiva a Operações |

## 2. Visão da área (Comercial)
- **Maior desconto que o Comercial dá sozinho:** **5%** — R$142,50/kit, receita de R$28.500 (§3.2). Acima disso, só com o CEO.
- **Desconto máximo mantendo 30% de margem neste pedido de 200 kits:**
  - **Premissa do R1** (120 kits do estoque a R$80 + 80 comprados a R$100 + R$5/kit de logística = R$18.600 de custo): **11,4%** — R$132,86/kit, receita mínima de R$26.571 (§3.1 e §4).
  - **Realidade de hoje (estoque zero, 200 kits a R$100 + logística = R$21.000):** **0%** — a 0% a margem é exatamente 30,00%; qualquer desconto rompe o piso.
  - Se os 200 kits saíssem todos do estoque a R$80: 19,0%.
- **Regra prática da mesa:** até 5% decide sozinha · entre 5% e 11,4% só com o CEO · acima de 11,4% recusar ou reduzir custo — e, sem estoque, o teto real desce para 0%, então a alçada de 5% só vale a pena com estoque reconstruído.

aprendizado: Com o Manual, a mesma pergunta deixou de ser um "não" cauteloso e virou um número com responsável — e o estoque mostrou que o limite não é fixo: sai de 11,4% para 0% quando os kits a R$80 acabam.
fonte: 00_Conhecimento/Manual_AfroConnect.md
