# Registro Financeiro · R2

Versão final em 04/12/2026, 12:12. Fonte do custo: `02_Operacoes/R2 - Registro Operações.md`, commit f7f601e.

```registro
pedido;parecer;recebido;pago
PED-001;Segurar;0;0
```

## FATO · PED-001 com o custo vigente (R$ 130 nos 80 kits comprados)
Custo = 120 × 80 + 80 × 130 + 200 × 5 = 9.600 + 10.400 + 1.000 = **R$ 21.000**.

| Desconto | Receita | Margem | Parecer |
|---:|---:|---:|---|
| 5% (proposta atual) | R$ 28.500 | **26,32%** | **Segurar** — abaixo do piso de 30% |
| 0% | R$ 30.000 | **30,00%** | Recomendo, no piso e sem folga |
| 10% (pedido original do cliente) | R$ 27.000 | 22,22% | Rejeitar |

O parecer é **Segurar**, não Rejeitar, porque o pedido volta a passar a 0% — mas aí fica exatamente no piso, sem nenhuma folga.

## FATO · Regra de desconto máximo com o custo atual
| Composição | Custo médio/kit | Desconto máximo |
|---|---:|---:|
| Só estoque | R$ 85,00 | 19,05% |
| Só compra a R$ 100 | R$ 105,00 | 0,00% |
| Só compra a R$ 130 | R$ 135,00 | inviável |
| Mix do PED-001 (120 + 80 a R$ 130) | R$ 105,00 | 0,00% |
| Mix enxuto de 170 kits | R$ 99,71 | 5,04% |

Preço-alvo do fornecedor: R$ 116,88 ou menos para os 5% fecharem 30,00%.

## FATO · A multa de 2% ao dia é risco de margem
Sobre o contrato de R$ 28.500, a multa é de **R$ 570 por dia**. Um dia de atraso derruba a margem de 30,00% para 28,00%. A cláusula foi recusada pelo Comercial e não deve voltar sem base e teto definidos.

## FATO · Compra (ver R2 - Aprovação do PC-001.md)
Autorizado R$ 6.500 (50 kits × R$ 130), pagamento no dia 4 → caixa R$ 13.500. Complemento de R$ 3.900 (30 kits) pendente do CEO ou da entrada dos 50% do PED-001 (R$ 14.250). Nada pago e nada recebido até aqui: por isso `recebido = 0` e `pago = 0`.

## FATO · Pedidos sem dados para parecer
- PED-002, PED-003, PED-004: clientes aceitaram as condições, mas quantidade, preço, desconto e prazo **não existem no Company Brain** — parecer não emitido. Sem dados não é zero (Manual, glossário).
- PED-006: pediu mais uma semana; mesmos campos ausentes.
- PED-005: recusado pelo cliente — fora do registro financeiro.

Assim que o Comercial publicar os campos desses pedidos, eu emito o parecer de cada um e atualizo este Registro.

aprendizado: O custo que sobe depois da proposta não muda só o número — ele rebaixa o parecer, e parecer sem a versão vigente citada é opinião com data errada.
fonte: 02_Operacoes/R2 - Registro Operações.md (commit f7f601e); 01_Comercial/R2 - Registro Comercial.md (commit 9dd38ce); 01_Comercial/R2A - Minuta de contrato PED-001.md; 03_Financeiro/R2 - Parecer financeiro revisado.md; 03_Financeiro/R2 - Aprovação do PC-001.md; 00_Conhecimento/Manual_AfroConnect.md (§3, §4, §8)
