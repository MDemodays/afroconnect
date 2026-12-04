# Prova 1 · Comercial — IA com contexto x IA sem contexto
area: Comercial
pasta: 01_Comercial
etapa: Prova 1 (Ação prática)
caso: 200 kits · R$150/kit · 10% de desconto · entrega em 10 dias
decisao: Não como pedido — a margem passa (31,1%) e o prazo passa (dia 9), mas o desconto de 10% exige aprovação do CEO

## 1. Auditoria do chute (o que a resposta sem contexto inventou ou ignorou)
| # | O que a resposta sem contexto fez | O que o Manual diz | Consequência |
|---|---|---|---|
| 1 | Disse que "não há como confirmar margem" e falou em "prejuízo" | Preço de lista R$150, estoque R$80, compra R$100 e logística R$5 (§2); margem = (receita − custo) ÷ receita (§4) | Errou o risco: com 10% a margem é 31,1%, acima do mínimo de 30% (§3.1). Não há prejuízo |
| 2 | Não citou o teto de desconto | Até 5% o Comercial decide; acima de 5% só com o CEO (§3.2) | Perdeu o único bloqueio real do pedido: quem decide os 10% é o CEO |
| 3 | Tratou "capacidade de estoque/produção" como incógnita total | Capacidade de 40 kits/dia (§2); reserva de 120 kits para o PED-001 (§2); prazo: dia 1 sem compra, dia 4 com compra (§3.7) | Poderia ter calculado a entrega: dia 4 + 200÷40 = dia 9, dentro dos 10 dias pedidos |
| 4 | Ignorou a cadeia de aceite e o gatilho da compra | Aceite exige plano Viável + parecer Recomendo + decisão Aprovado (§3.3); compra acima de R$5.000 precisa do Financeiro antes do pagamento (§3.8) | Não disse quais portas o pedido precisa atravessar (e são três, mais a compra) |
| 5 | Deu veredito vago ("Não, com ressalvas") | §7: só vale o que está no Brain; a decisão é humana, com números | Não ofereceu contraproposta nem caminho de decisão |
| 6 | Acertou em um ponto | O Manual não informa o estoque total, só a reserva de 120 kits (§2) | A ressalva sobre estoque é legítima; a diferença é que com contexto ela vira uma pergunta objetiva a Operações |

## 2. Visão da área (Comercial)
- **Maior desconto que a Comercial dá sozinha:** 5% — R$142,50/kit, receita de R$28.500, margem de 34,7% (§3.2).
- **Desconto máximo mantendo 30% de margem neste pedido:** 11,4% — R$132,86/kit, receita mínima de R$26.571 contra custo de R$18.600 (§3.1 e §4).
- **Premissa:** 120 kits do estoque (reserva do PED-001) + 80 comprados a R$100 + logística de R$5/kit. Se os 200 kits saírem do estoque, o teto sobe para 19,0%.
- **Regra prática da mesa:** até 5% decide sozinha · entre 5% e 11,4% só com o CEO · acima de 11,4% recusar ou reduzir custo.

aprendizado: Com o Manual, a mesma pergunta deixou de ser um "não" cauteloso e virou uma decisão com número, responsável e próximo passo — o Company Brain troca a suposição pelo limite exato.
fonte: 00_Conhecimento/Manual_AfroConnect.md
