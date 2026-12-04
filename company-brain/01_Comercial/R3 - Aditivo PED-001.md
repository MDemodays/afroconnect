# R3 · Aditivo PED-001 · Instituto Horizonte

area: Comercial
rodada: R3
status: Em negociação — aguarda plano Viável de Operações, parecer do Financeiro e novo Aprovado do CEO

## 1. O que este aditivo altera na minuta da R2

| Item | Minuta R2 | **Aditivo R3** |
|---|---|---|
| Desconto | 5% | **0%** |
| Valor total | R$28.500 | **R$30.000** (200 × 150) |
| Parcelas | R$14.250 + R$14.250 | **R$15.000 + R$15.000** |
| Multa por atraso (2% ao dia) | R$570/dia | **R$600/dia** |
| Teto da multa (10% do pedido) | R$2.850 | **R$3.000** |
| Entrega | até o dia 10 | até o dia 10, **garantida em contrato** |
| Margem do pedido | 26,32% | **30,00%** |

## 2. Cláusulas do aditivo

1. **Desconto zerado.** O preço volta ao de lista: R$150 por kit, sem desconto, total de R$30.000 — condição que a mesa propõe em resposta ao pedido da Ana Lima ("podemos rever o desconto se a entrega até o dia 10 ficar garantida no contrato").
2. **Entrega garantida até o dia 10**, com previsão de produção no dia 9 (1 dia de folga). O descumprimento aciona a cláusula de multa da minuta: 2% ao dia sobre o valor do pedido (R$600 por dia), limitada a 10% (R$3.000).
3. **Condição suspensiva:** a garantia de entrega só vale se Operações publicar plano Viável confirmando a chegada dos 80 kits complementares no dia 4. Sem essa confirmação, o aditivo não é assinado.
4. **Aprovação:** o pedido só vira Aceito com plano Viável, parecer Recomendo do Financeiro e novo Aprovado do CEO (Manual §3.3). O número mudou em relação à decisão da R2, então a aprovação anterior não vale (Manual §3.4).

## 3. Conta do pedido (custo de 02_Operacoes/R2 - Registro Operações.md, linha `PED-001;120;80;130;1000;9;Viável;`)

| Item | Conta | Valor |
|---|---|---:|
| Receita | 200 × 150 × (1 − 0) | R$30.000 |
| Custo | 120 × 80 + 80 × 130 + 1.000 | R$21.000 |
| Resultado | 30.000 − 21.000 | R$9.000 |
| **Margem** | 9.000 ÷ 30.000 | **30,00%** |

**Exposição da multa:** 1 dia de atraso custa R$600 (resultado 8.400, margem 28,00%); 2 dias custam R$1.200 (7.800, 26,00%); o teto de R$3.000 leva o resultado a R$6.000 (20,00%).

*Correção de cálculo:* na análise da Parte 1 a multa foi calculada sobre R$28.500 (R$570/dia). Com o desconto zerado, a base passou a R$30.000 — R$600/dia e teto de R$3.000, como acima.

## 4. SUGESTÃO

- Negociar o teto da multa em 5% (R$1.500) em vez de 10%: com a margem exatamente no piso, o teto de R$3.000 é o único item do contrato capaz de levar o pedido a 20% de margem.
- Reativar o PC-001 antes da assinatura: ele foi cancelado na R3, quando o pedido estava rejeitado, e sem os 80 kits o PED-001 entrega 120 de 200 — entrega parcial não gera receita (Manual §3.5).
- Pedir ao fornecedor confirmação por escrito da chegada no dia 4: é o que sustenta a garantia que estamos assinando.

aprendizado: Trocar desconto por garantia de prazo só funciona quando o número fecha na fonte: zerar os 5% custou R$1.500 de receita e devolveu os 30% de margem, mas transferiu o risco para a operação — a multa de R$600 por dia é maior que a folga de 1 dia que o plano garante.
fonte: 00_Conhecimento/Manual_AfroConnect.md; 01_Comercial/Caixa de entrada/Carta R3 - Revisar o PED-001.md; 01_Comercial/R2 - Minuta de Contrato PED-001.md; 01_Comercial/R2 - Registro Comercial.md; 02_Operacoes/R2 - Registro Operações.md; 05_Diretoria/R2 - Registro CEO.md; 03_Financeiro/R2 - Parecer financeiro.md
