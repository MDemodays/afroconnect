# R2B | Auditoria da propagação | Operações

## FATO | PED-001
Fonte vigente da compra: `02_Operacoes/Caixa de entrada/Carta B - E-mail do fornecedor.md`. O custo unitário dos 80 kits complementares mudou de R$100 para R$130; chegada mantida no dia 4.

Conta: 120 × 80 + 80 × 130 + 200 × 5 = R$21.000.
Receita renegociada: 200 × 150 × (1 − 0/100) = R$30.000.
Margem: (30.000 − 21.000) ÷ 30.000 = 30,00%.
Prazo: dia 4 + teto(200 ÷ 40) = dia 9, antes do prazo dia 10.

## Conferência entre áreas

| Área | O que está certo | O que precisa de correção |
|---|---|---|
| Financeiro | `R2B - Parecer revisado.md` usa R$130, calcula R$21.000 e 30%, cita Carta B; `R2B - Registro Financeiro.md` mantém Segurar e cita Carta B. | Atualizar a referência temporal do parecer, que declara não localizar `R2B - Registro Comercial.md`, agora disponível. Reavaliar parecer após formalização operacional; não alterar sem nova análise. |
| Comercial | `R2B - Registro Comercial.md` registra PED-001 sem desconto, prazo 10 e Em negociação, e cita Carta B; e-mail de renegociação confirma receita R$30.000 condicionada à aprovação. | O registro não explicita o custo da compra, o que é compatível com suas colunas, mas a conferência do custo depende da Carta B e de Operações. Não apresentar R$18.600 ou margem de 38% como vigentes. |
| Clientes | `R2B - Registro Clientes.md` registra aviso de rejeição anterior; cita Manual, Comercial R1 e CEO R1. Não promete novo preço ou prazo e não divulga custo de fornecedor. | Nenhum cálculo de custo a corrigir; acompanhar eventual nova decisão do CEO para atualizar o contato. |

## Divergência na fonte operacional
O consolidado fornecido nesta rodada ainda indica `custo_compra=100`, custo total de R$18.600 e margem de 38% para PED-001. Esses números não refletem a Carta B. O arquivo `02_Operacoes/R2A - Registro Operações.md` não foi localizado no caminho esperado na consulta ao GitHub.

## SUGESTÃO | Próximos passos
1. Formalizar a atualização do PED-001 no registro de Operações, com `custo_compra=130`, preservando previsão dia 9 e custo real em branco.
2. Atualizar o consolidado após a publicação operacional; assegurar que Financeiro confira a versão vigente.
3. Manter PED-001 em negociação, sem aceite ou execução, até parecer Recomendo e nova decisão Aprovado do CEO.

aprendizado: A citação da Carta B permitiu detectar que o Financeiro já calculou o custo correto, enquanto o registro operacional consolidado ainda está desatualizado.
fonte: 00_Conhecimento/Manual_AfroConnect.md; 02_Operacoes/Caixa de entrada/Carta B - E-mail do fornecedor.md; 01_Comercial/R2B - Registro Comercial.md; 01_Comercial/R2B - E-mail de renegociação PED-001.md; 03_Financeiro/R2B - Parecer revisado.md; 03_Financeiro/R2B - Registro Financeiro.md; 04_Clientes/R2B - Registro Clientes.md; 05_Diretoria/R1 - Registro CEO.md; contexto consolidado do Company Brain fornecido nesta rodada
