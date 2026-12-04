# Registro Financeiro · R2

```registro
pedido;parecer;recebido;pago
PED-001;Segurar;0;0
```

## REVISÃO (04/12/2026, 12:10) — a pedido do CEO
- **Número vigente: R$ 130.** O `02_Operacoes/R2 - Registro Operações.md` registra `custo_compra = 10400` (80 × 130); o R$ 100 vale só para as 50 unidades do PC-001 original.
- **O parecer "Recomendo" citado pelo CEO é da R1**, quando o custo era R$ 18.600 (31,11%). Com R$ 21.000, a margem é 26,32% e o parecer é **Segurar** — mantido após recalcular.
- **Regra de desconto máximo com o custo atual:** estoque 19,05% · compra a R$ 100 = 0% · compra a R$ 130 = inviável · mix do PED-001 = 0% · mix de 170 kits = 5,04%.
- **Preço-alvo do fornecedor:** R$ 116,88 para os 5% voltarem a fechar 30%.
- Detalhamento em `R2 - Parecer financeiro revisado.md`.

## FATO · PED-001 com o custo vigente (R$ 130 nos 80 kits comprados)
Custo = 120 × 80 + 80 × 130 + 200 × 5 = 9.600 + 10.400 + 1.000 = **R$ 21.000**.

| Desconto | Receita | Margem | Parecer |
|---:|---:|---:|---|
| 5% (proposta atual) | R$ 28.500 | **26,32%** | **Segurar** — abaixo do piso de 30% |
| 0% | R$ 30.000 | **30,00%** | Recomendo, no piso e sem folga |
| 10% (pedido original do cliente) | R$ 27.000 | 22,22% | Rejeitar |

O parecer é **Segurar**, não Rejeitar, porque o pedido não está morto: volta a passar se o desconto cair para 0% — mas aí fica exatamente no piso, sem nenhuma folga.

## FATO · A multa de 2% ao dia é risco de margem
Sobre o contrato de R$ 28.500, a multa é de **R$ 570 por dia** (R$ 600/dia se o contrato for a R$ 30.000). Um único dia de atraso derruba a margem de 30,00% para 28,00% — abaixo do piso. Cinco dias de atraso custam R$ 2.850, quase um terço do resultado de R$ 9.000.
Sem base e teto definidos, a cláusula transforma o pedido mais lucrativo da carteira no mais arriscado.

## FATO · Compra (ver R2 - Aprovação do PC-001.md)
Autorizado R$ 6.500 (50 kits × R$ 130), pagamento no dia 4 → caixa R$ 13.500. Complemento de R$ 3.900 (30 kits) pendente do CEO ou da entrada dos 50% do PED-001. Nada pago e nada recebido até aqui: por isso `recebido = 0` e `pago = 0` na linha do PED-001.

## FATO · Pedidos sem dados para parecer
- PED-002, PED-003, PED-004: clientes aceitaram as condições, mas quantidade, preço, desconto e prazo **não existem no Company Brain** — parecer não emitido. Sem dados não é zero (Manual, glossário).
- PED-006: pediu mais uma semana; mesmos campos ausentes.
- PED-005: recusado pelo cliente — fora do registro financeiro.

Assim que o Comercial publicar os campos desses pedidos, eu emito o parecer de cada um e atualizo este Registro.

aprendizado: O custo que sobe depois da proposta não muda só o número — ele rebaixa o parecer, e a multa por atraso transforma cada dia de folga em margem perdida.
fonte: 01_Comercial/R2A - Registro Comercial.md; 01_Comercial/R2A - Minuta de contrato PED-001.md; 02_Operacoes/R2 - Plano de producao revisado PPF-002.md; 02_Operacoes/R2 - Solicitação de aprovação PC-001 e PED-001.md; 03_Financeiro/R2 - Aprovação do PC-001.md; 00_Conhecimento/Manual_AfroConnect.md (§3, §4, §8)
