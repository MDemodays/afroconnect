# Prova 1 · Financeiro — IA com contexto x IA sem contexto
area: Financeiro
pasta: 03_Financeiro
etapa: Prova 1 (Ação prática)
caso: 200 kits · R$150/kit · 10% de desconto · entrega em 10 dias
decisao: Recomendo, condicionado à aprovação do CEO — margem de 31,11% passa do piso de 30% por apenas 1,11 ponto, e o desconto de 10% está fora da alçada do Comercial

## 1. Auditoria do chute (resposta sem contexto: "Sim — condicionado")

| # | O que a resposta sem contexto fez | O que o Manual diz | Consequência |
|---|---|---|---|
| 1 | Disse "sim" sem calcular a margem | Piso de 30%, nenhum pedido abaixo disso é aprovado (§3, regra 1) | É o único teste que podia virar a resposta em "não" — e foi ignorado |
| 2 | Não abriu receita, custo nem margem | Fórmulas de receita, custo e margem (§4) e números do produto (§2) | Sem conta não há parecer: "sim" virou opinião |
| 3 | Escreveu "condicionado" sem dizer a quê | Desconto acima de 5% exige o CEO (§3, regra 2) | A condição real era essa, e ela não foi nomeada — cada leitor preenche a sua |
| 4 | Não verificou se 200 kits cabem no prazo | Reserva de 120 kits no PED-001, 30 kits por pedido, compra a R$100 que chega no dia 4, capacidade de 40 kits/dia (§2) | O pedido precisa de 80 kits comprados e entrega no dia 9, não no dia 10 |
| 5 | Não separou quem decide o quê | Aceito = plano Viável (Operações) + parecer Recomendo (Financeiro) + decisão Aprovado (CEO) (§3, regra 3) | O Financeiro não "aceita" nada: ele emite parecer. A resposta assumiu um poder que a área não tem |
| 6 | Não olhou o caixa | Estoque já pago não sai do caixa; compra e logística saem (§3, regra 6); compra acima de R$5.000 exige aprovação do Financeiro antes do pagamento (§3, regra 8) | O desembolso é R$9.000, não R$18.600 — e a compra de R$8.000 passa do teto |

O que ela inventou: a condição. O que ela ignorou: os seis testes acima. Acertou o "sim" por sorte — e resposta certa por sorte continua não sendo parecer.

## 2. Visão da área (Financeiro) — a conta aberta

| Passo | Conta | Valor |
|---|---|---:|
| Receita bruta | 200 × 150 | R$ 30.000 |
| Desconto | 30.000 × 10% | −R$ 3.000 |
| **Receita** | 30.000 − 3.000 | **R$ 27.000** |
| Estoque | 120 kits × 80 | R$ 9.600 |
| Compra | 80 kits × 100 | R$ 8.000 |
| Logística | 200 × 5 | R$ 1.000 |
| **Custo total** | 9.600 + 8.000 + 1.000 | **R$ 18.600** |
| Resultado | 27.000 − 18.600 | R$ 8.400 |
| **Margem** | 8.400 ÷ 27.000 | **31,11%** |

- **Folga sobre o piso:** 30% de 27.000 = R$ 8.100; resultado de R$ 8.400 → **R$ 300 de folga (1,11 ponto)**. Desconto-teto neste pedido: 18.600 ÷ 0,70 = R$ 26.571,43 → R$ 132,86/kit → **11,43%**.
- **Prazo:** precisa de compra, começa no dia 4; 200 ÷ 40 = 5 dias → **dia 9**, um dia antes do prazo.
- **Caixa:** +13.500 na confirmação − 8.000 na compra (dia 4) − 1.000 de logística + 13.500 na entrega = **+18.000**. Caixa nunca cai abaixo de R$ 25.500; a reserva de R$ 10.000 fica intacta.
- **Por que exige o CEO:** o desconto de 10% passa da alçada de 5% do Comercial (§3, regra 2), e a margem está a 1,11 ponto do piso — qualquer custo extra derruba o pedido e anula a aprovação (§3, regra 4).

## 3. Regra prática da mesa
Margem ≥ 30% para Recomendo · margem entre 30% e 32% é margem de risco, com atenção a qualquer mudança de custo · desconto acima de 5% é decisão do CEO · compra acima de R$ 5.000 não é paga sem aprovação do Financeiro · receita só existe na entrega completa.

aprendizado: Com o Company Brain, o "sim" sem conta virou três números que sustentam a decisão — 31,11% de margem, R$ 300 de folga e 11,43% de desconto-teto —, e o caixa mostrou que o pedido se paga antes da entrega.
fonte: 00_Conhecimento/Manual_AfroConnect.md
