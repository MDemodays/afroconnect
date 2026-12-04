# Prova 1 · Operações — IA com contexto x IA sem contexto
area: Operações
pasta: 02_Operacoes
etapa: Prova 1 (Ação prática)
caso: 200 kits · R$150/kit · 10% de desconto · entrega em 10 dias
decisao: Viável com ressalva — a entrega sai no dia 9 (1 dia de folga), mas a compra de 80 kits custa R$8.000 e passa do teto de R$5.000, então exige aprovação do Financeiro antes do pagamento

## 1. Auditoria do chute (o que a resposta sem contexto inventou ou ignorou)
| # | O que a resposta sem contexto fez | O que o Manual diz | Consequência |
|---|---|---|---|
| 1 | Tratou "capacidade de produção" como incógnita e sugeriu "confirmar" | Capacidade de 40 kits por dia, por pedido (§2) | A capacidade não é incógnita: 200 kits = 5 dias de produção |
| 2 | Não percebeu que o estoque resolve parte do pedido | Reserva de 120 kits para o PED-001, ao custo de R$80 (§2) | Faltam só 80 kits, e não 200 — o problema de suprimento é 2,5 vezes menor do que o chute sugeriu |
| 3 | Falou em "prazo apertado" sem calcular | Previsão = início + teto(qtd ÷ 40); com compra, início no dia 4 (§3.7 e §4) | 4 + 5 = dia 9, dentro do prazo de 10 dias, com 1 dia de folga |
| 4 | Não citou o gatilho de aprovação da compra | Compra complementar acima de R$5.000 exige o Financeiro antes do pagamento (§3.8) | A compra de 80 × R$100 = R$8.000 passa do teto: é a única porta extra do pedido |
| 5 | Não separou custo de caixa | Consumir estoque é custo, mas não sai dinheiro (§3.6) | O desembolso real é R$9.000 (compra + logística), não R$18.600 |
| 6 | Acertou em um ponto | O Manual não informa o estoque total, só a reserva de 120 kits (§2) | A dúvida sobre estoque é legítima, mas vira pergunta objetiva: quantos kits livres existem além da reserva? |

## 2. Visão da área (Operações)
- **Decomposição do pedido:** 120 kits da reserva + 80 kits comprados a R$100 = R$8.000 de compra, com chegada no dia 4.
- **Logística:** 200 × R$5 = R$1.000. **Custo previsto:** 120 × 80 + 80 × 100 + 1.000 = **R$18.600**.
- **Prazo:** início no dia 4 (pedido com compra) + teto(200 ÷ 40) = 4 + 5 = **dia 9**. Folga de **1 dia** contra o prazo comercial do dia 10.
- **Ponto de ruptura:** o dia 9 já é o teto com a compra chegando no dia 4. Um único dia de atraso do fornecedor consome toda a folga e coloca a entrega no dia 10 — o limite.
- **Regra prática da mesa:** pedido com compra só começa no dia 4 · folga mínima aceitável de 1 dia · compra acima de R$5.000 não sai sem o Financeiro · pedido sem plano Viável não entra em produção.

aprendizado: Com o Manual, o "prazo apertado" do chute virou uma conta de cinco linhas: 120 kits da reserva, 80 comprados, cinco dias de capacidade e um dia de folga — e o único bloqueio real é a aprovação de R$8.000 pelo Financeiro.
fonte: 00_Conhecimento/Manual_AfroConnect.md
