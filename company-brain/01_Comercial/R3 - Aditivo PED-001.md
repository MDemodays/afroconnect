# R3 · Aditivo PED-001 · Instituto Horizonte

area: Comercial
rodada: R3
status: Em negociação — aguarda plano Viável de Operações, parecer do Financeiro e novo Aprovado do CEO

## 1. O que este aditivo altera na minuta da R2

| Item | Minuta R2 | **Aditivo R3** |
|---|---|---|
| Desconto | 5% | **3%** |
| Valor total | R$28.500 | **R$29.100** (200 × 150 × 0,97) |
| Parcelas | R$14.250 + R$14.250 | **R$14.550 + R$14.550** |
| Multa por atraso (2% ao dia) | R$570/dia | **R$582/dia** |
| Teto da multa (10% do pedido) | R$2.850 | **R$2.910** |
| Entrega | até o dia 10 | até o dia 10, **garantida em contrato** |
| Margem do pedido | 26,32% | **27,84%** |

## 2. Cláusulas do aditivo

1. **Desconto de 3%.** R$145,50 por kit, total de R$29.100 — resposta ao pedido da Ana Lima ("podemos rever o desconto se a entrega até o dia 10 ficar garantida no contrato"). O desconto segue dentro da alçada do Comercial (até 5%, Manual §3.2).
2. **Entrega garantida até o dia 10**, com previsão de produção no dia 9 (1 dia de folga). O descumprimento aciona a multa da minuta: 2% ao dia sobre R$29.100 (R$582 por dia), limitada a 10% (R$2.910).
3. **Condição suspensiva:** a garantia só vale se Operações publicar plano Viável confirmando a chegada dos kits complementares no dia 4.
4. **Aprovação em dois atos:** o desconto é decisão do Comercial, mas a margem fica **abaixo do piso de 30%** (Manual §3.1) e o número mudou depois da decisão da R2 (Manual §3.4). O CEO precisa registrar decisão expressa sobre o PED-001, e o pedido só vira Aceito depois disso (Manual §3.3).

## 3. Conta do pedido — cenário do registro vigente

Custo de `02_Operacoes/R2 - Registro Operações.md`, linha `PED-001;120;80;130;1000;9;Viável;`:

| Item | Conta | Valor |
|---|---|---:|
| Receita | 200 × 150 × 0,97 | R$29.100 |
| Custo | 120 × 80 + 80 × 130 + 1.000 | R$21.000 |
| Resultado | 29.100 − 21.000 | R$8.100 |
| **Margem** | 8.100 ÷ 29.100 | **27,84%** |

Faltam **2,16 pontos** para o piso. Para chegar a 30% com essa receita, o custo teria de cair para R$20.370 — R$630 a menos.

## 4. Conta do pedido — cenário com o estoque após as entregas da R3

Posição registrada em `02_Operacoes/R3 - Encerramento e custo real.md`: 150 kits em estoque depois das quatro entregas da semana.

| Item | Conta | Valor |
|---|---|---:|
| Receita | 200 × 150 × 0,97 | R$29.100 |
| Custo | 150 × 80 + 50 × 130 + 1.000 | R$19.500 |
| Resultado | 29.100 − 19.500 | R$9.600 |
| **Margem** | 9.600 ÷ 29.100 | **32,99%** |

Com esse estoque, o aditivo a 3% **cumpre o piso sem exceção**: a compra cai de 80 para 50 kits, de R$10.400 para R$6.500.

## 5. Exposição da multa (2% ao dia = R$582)

| Atraso | Custo da multa | Margem no cenário de R$21.000 | Margem no cenário de R$19.500 |
|---|---:|---:|---:|
| 1 dia | R$582 | 25,84% | 30,99% |
| 2 dias | R$1.164 | 23,84% | 28,99% |
| Teto (10%) | R$2.910 | 17,84% | 22,99% |

Cada dia de atraso consome exatamente 2 pontos percentuais de margem.

## 6. SUGESTÃO

- **Aprovar B no cenário de R$19.500.** É a única versão da decisão da mesa que respeita o piso sem o CEO ter de abrir exceção à regra 1: 3% de desconto com 150 kits de estoque dá 32,99%.
- **Pedir a Operações a confirmação do estoque de 150 kits** antes da assinatura — é o número que separa 27,84% de 32,99%.
- **Reativar o PC-001 reduzido**: 50 kits a R$130 = R$6.500, ainda acima do teto de R$5.000, então exige aprovação do Financeiro antes do pagamento (regra 8).
- **Negociar o teto da multa em 5% (R$1.455)** em vez de 10%: no cenário do piso justo, o teto cheio levaria a margem a 22,99%.

aprendizado: Baixar o desconto de 5% para 3% devolve R$600 de receita e 1,52 ponto de margem, mas não fecha o piso sozinho — e o que fecha não é negociar preço com o cliente, é olhar o estoque real na fonte: com 150 kits disponíveis, a mesma decisão da mesa passa de 27,84% para 32,99% sem pedir exceção a nenhuma regra.
fonte: 00_Conhecimento/Manual_AfroConnect.md; 01_Comercial/Caixa de entrada/Carta R3 - Revisar o PED-001.md; 01_Comercial/R2 - Minuta de Contrato PED-001.md; 01_Comercial/R2 - Registro Comercial.md; 02_Operacoes/R2 - Registro Operações.md; 02_Operacoes/R3 - Encerramento e custo real.md; 05_Diretoria/R2 - Registro CEO.md; 03_Financeiro/R2 - Parecer financeiro.md
