# R3 - Parecer revisado

**Decisão oficial:** Parecer elaborado apenas com a versão vigente do registro de Operações, citando o arquivo.

## 1. Checagem da fonte (regra A)

Fonte: `02_Operacoes/R2 - Registro Operações.md`, **commit `f7f601e`**.

| Checagem | Resultado |
|---|---|
| Bloco: `PED-001;120;80;10400;1000;9;Em risco` | 80 × R$ 130 = R$ 10.400 ✓ |
| Texto: 120 × 80 + 80 × 130 + 200 × 5 = R$ 21.000 | confere ✓ |
| Bullet citando "R$ 10.000 no cenário de 80 kits a R$ 100" | desatualizado, mas refere-se à autorização, não ao custo — não invalida o número |

**Número que vale: R$ 130 → custo R$ 21.000.**

## 2. Parecer final

| Pedido | Receita | Custo | Margem | Parecer |
|---|---:|---:|---:|---|
| PED-001, 5% | R$ 28.500 | R$ 21.000 | **26,32%** | **Segurar** |
| PED-001, 0% (hipótese) | R$ 30.000 | R$ 21.000 | 30,00% | Recomendo, no piso |
| PED-002, 003, 004, 006 | — | — | — | Não emitido — sem dados |
| PED-005 | — | — | — | Recusado |

## 3. Regra de desconto máximo (custo atual)

- Só estoque: **19,05%**
- Compra a R$ 100: **0%**
- Compra a R$ 130: **inviável**
- Mix do PED-001: **0%**
- Mix enxuto de 170 kits: **5,04%**
- Preço-alvo do fornecedor: **R$ 116,88**

## 4. Pendências e próximos passos

- PED-002, PED-003, PED-004 e PED-006 seguem sem dados para emissão de parecer.
- Operações ainda mantém o bullet com a autorização antiga (R$ 10.000 a R$ 100).
- O CEO precisa decidir entre 5%, 0% ou renegociar o fornecedor.

fonte: `02_Operacoes/R2 - Registro Operações.md` (commit `f7f601e`)