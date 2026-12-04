# R2 · Correção do contexto consolidado

Código do Manual: BAOBA-26. Auditoria da tabela "Contexto recuperado do Company Brain" recebida pela Mesa 3 em 04/12/2026, 12:00.

## FATO · O erro que contamina a decisão
A linha do PED-001 traz **custo 842600** e **margem% -2856,49** — números impossíveis. Com receita de R$ 28.500, uma margem de −2.856% exigiria um custo de R$ 842.600, oitenta vezes o custo real.

| Campo | No contexto recuperado | Valor correto | Conta |
|---|---:|---:|---|
| receita | 28500 | R$ 28.500 | 200 × 150 × 0,95 |
| custo | **842600** | **R$ 21.000** | 120 × 80 + 80 × 130 + 200 × 5 |
| margem% | **-2856,49** | **26,32%** | (28.500 − 21.000) ÷ 28.500 |
| compra | 80 | 80 kits | plano do PED-001 |
| custo_compra | 10400 | R$ 10.400 | 80 × 130 (Carta R2ops) |
| logistica | 1000 | R$ 1.000 | 200 × 5 |
| previsao | 9 | dia 9 | dia 4 + 200 ÷ 40 |
| viabilidade | Em risco | Em risco | plano de Operações |
| parecer | Segurar | Segurar | R2 - Registro Financeiro.md |

O erro parece vir da concatenação de campos na consolidação ("84" + "2600"), não de nenhuma fonte do Brain: nenhum documento registra custo de R$ 842.600. O número correto, com o custo vigente de R$ 130, é **R$ 21.000** e a margem é **26,32%** — abaixo do piso, o que sustenta o parecer **Segurar**.

## FATO · Outras inconsistências menores
- **PED-001 · contato:** o campo traz "Kickoff do onboarding realizado", que é informação de Pós-Vendas, não do pedido financeiro. Não altera margem nem caixa.
- **PED-002 a PED-004:** aparecem com 30 kits, mas esse número é a reserva de estoque assumida por Operações no PCO-001 — não é quantidade vendida. Cliente, preço, desconto e prazo continuam **sem dados** no Brain.
- **PED-007 e PED-008:** têm reserva de 30 kits e nenhum status comercial; são reserva do Manual, não pedido.
- **PED-005:** recusado, corretamente marcado como Inviável.

## SUGESTÃO
- O cockpit deve ser recalculado com custo R$ 21.000 e margem 26,32%: uma margem de −2.856% levaria o CEO a encerrar um pedido que, a 0% de desconto, ainda fecha em 30,00%.
- Enquanto o número não for corrigido na origem, vale a fonte: `R2 - Registro Financeiro.md` (parecer Segurar) e este documento.
- Nenhum documento de outra mesa foi alterado; a correção é só de leitura e de registro na nossa pasta.

fonte: contexto consolidado recebido pela Mesa 3 (04/12/2026, 12:00); 03_Financeiro/R2 - Registro Financeiro.md; 03_Financeiro/R2 - Aprovação do PC-001.md; 02_Operacoes/R2 - Plano de producao revisado PPF-002.md; 01_Comercial/R2A - Registro Comercial.md; 00_Conhecimento/Manual_AfroConnect.md (§2, §4, §8)
