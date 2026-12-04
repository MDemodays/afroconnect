# R4 · Fechamento comercial · Comercial

area: Comercial
rodada: R4
etapa: Fechamento da semana comercial

## FATO | O que aconteceu na execução (dia 11)

| Pedido | Kits | Dia da entrega | Prazo comercial | Situação |
|---|---:|---:|---:|---|
| PED-001 | 200 | 9 | 10 | Entregue no prazo, com 1 dia de folga |
| PED-002 | 60 | 11 | 10 | **1 dia de atraso**, com R$150 de frete expresso — margem real cai de 40,35% para 38,60% |
| PED-003 | 40 | 2 | 8 | Entregue no prazo |
| PED-004 | 30 | 2 | 7 | Entregue no prazo |
| PED-006 | 20 | 2 | 9 | Entregue no prazo |

## FATO | Lacuna de fonte: a aprovação do CEO do PED-001

`05_Diretoria/` tem apenas o `R2 - Registro CEO.md`, que marca o PED-001 como **Rejeitado** (26,32%). Não há decisão de R3 nem de R4 gravada pelo aplicativo — mas a carta de fechamento registra o PED-001 **entregue no dia 9**, o que só acontece com aprovação.

**Como a mesa resolveu:** fechou o PED-001 como **Aceito**, pela regra do Manual §6 (seguir pela regra e registrar a lacuna), com a margem de execução de **32,99%** — cenário de 150 kits de estoque + 50 comprados a R$130 (custo R$19.500 sobre receita de R$29.100). **Pendência:** o aplicativo precisa gravar a decisão do CEO, senão o cockpit exibe pedido entregue sem margem de aprovação.

## FATO | Indicadores da semana

| Indicador | Conta | Valor |
|---|---|---:|
| **Pipeline** ao fechar o PED-001 | nenhuma proposta em aberto | **R$0** |
| **Pipeline** com as duas propostas novas | 9.000 (PED-007) + 3.000 (PED-008) | **R$12.000** |
| **Carteira** (aceitos + aprovados) | 29.100 + 8.550 + 5.820 + 4.500 + 2.940 | **R$50.910** (5 pedidos) |
| **Conversão** | 5 ÷ (5 aceitos + 1 recusado) = 5 ÷ **6** | **83,3%** |

Denominador da conversão: 6 pedidos decididos (PED-001 a PED-006); o PED-005 foi recusado pelo cliente e entra nele.

## FATO | As duas propostas da próxima semana (padrão do Manual §9)

| Item | **PED-007** | **PED-008** |
|---|---|---|
| Cliente | Construtora Vale Verde (construção) — recompra | Sindicato dos Metalúrgicos (associação) — nova proposta |
| Produto e quantidade | KIT-01 · 60 kits | KIT-01 · 20 kits |
| Preço | R$150 por kit | R$150 por kit |
| Desconto e total | **0%** · R$9.000 | **0%** · R$3.000 |
| Prazo | entrega até o dia 10 (previsão dia 6) | entrega até o dia 9 (previsão dia 5) |
| Pagamento | 50% na confirmação (R$4.500) + 50% na entrega (R$4.500) | 50% na confirmação (R$1.500) + 50% na entrega (R$1.500) |
| Validade | 5 dias | 5 dias |
| Margem prevista | (9.000 − 6.300) ÷ 9.000 = **30,00%** | (3.000 − 2.100) ÷ 3.000 = **30,00%** |
| Compra necessária | 60 kits a R$100 + R$300 de logística = R$6.300 | 20 kits a R$100 + R$100 de logística = R$2.100 |

**Compra conjunta:** 80 kits, R$8.000 + R$400 de logística = **R$8.400**, acima do teto de R$5.000 → exige aprovação do Financeiro antes do pagamento (regra 8). Uma aprovação serve para os dois pedidos.

## FATO | Por que 0% e não o desconto da semana passada

Com estoque zero, todo kit novo custa R$100 + R$5 de logística: margem = 1 − 105 ÷ (150 × (1 − desconto)). A 5% (alçada do Comercial), a margem seria 26,32% e os dois pedidos ficariam abaixo do piso de 30%. A 0%, ambos fecham em 30,00% — e a soma dos resultados (R$2.700 + R$900 = R$3.600) é maior que o resultado do PED-002 a 5% (R$2.250).

## SUGESTÃO

- **Financeiro:** aprovar a compra conjunta de R$8.400; o caixa de R$41.060 cobre com folga e mantém a reserva de R$10.000 (sobram R$32.660).
- **Operações:** confirmar chegada no dia 4 e previsão de PED-007 no dia 6 e PED-008 no dia 5; o estoque é zero, então os dois pedidos dependem 100% da compra.
- **CEO:** registrar decisão dos dois pedidos — sem o Aprovado eles não viram Aceito (regra 3) — e gravar a decisão pendente do PED-001.
- **Próxima semana:** manter 0% de desconto até reconstruir estoque; a prospecção do cliente novo do segmento de educação deve seguir como proposta a 0%, sem comprometer caixa antes do aceite.

aprendizado: Fechar a semana com a fonte incompleta é diferente de fechar sem número: a mesa registrou a lacuna da decisão do CEO, calculou a margem de execução com o estoque que existia e só então olhou adiante — e o que viu foi que o desconto virou luxo, porque sem estoque a única margem de 30% é a do preço cheio.
fonte: 00_Conhecimento/Manual_AfroConnect.md; 01_Comercial/Caixa de entrada/Carta R4 - Fechamento comercial.md; 01_Comercial/R3 - Registro Comercial.md; 01_Comercial/R3 - Aditivo PED-001.md; 01_Comercial/R4 - Registro Comercial.md; 02_Operacoes/R3 - Encerramento e custo real.md; 03_Financeiro/R3 - Fechamento financeiro.md; 05_Diretoria/R2 - Registro CEO.md
