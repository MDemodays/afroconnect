# R1 · Plano de Operações · PED-001

**Decisão da Mesa 2:** Em risco. A contraproposta comercial vigente considera 200 kits, desconto de 5% e entrega até o dia 10.

| Pedido | Estoque previsto | Compra prevista | Custo previsto | Início previsto | Entrega prevista | Viabilidade |
|---|---:|---:|---:|---|---|---|
| PED-001 | 120 kits | 80 kits | R$ 18.600 | Dia 4 | Dia 9 | Em risco |

**Base da análise:** compra de 80 × R$ 100 = R$ 8.000 e logística de 200 × R$ 5 = R$ 1.000. Custo previsto = 120 × R$ 80 + R$ 8.000 + R$ 1.000 = R$ 18.600. Produção de 200 ÷ 40 = 5 dias. Com início no dia 4, a entrega cai no dia 9. Se o início passar para o dia 6, a entrega cai no dia 11.

**Condições para reavaliar:** confirmar a disponibilidade dos 120 kits reservados e a chegada dos 80 complementares. A compra requer aprovação financeira antes do pagamento. A classificação atual mantém pendente a condição operacional para aceite.

```registro
pedido;estoque;compra;custo_compra;logistica;previsao;viabilidade;custo_real
PED-001;120;80;8000;1000;9;Em risco;
```
aprendizado: Um dia de atraso no início consome toda a folga da entrega.
fonte: decisão da Mesa 2 nesta conversa, 01_Comercial/R1 - Proposta PED-001.md e 00_Conhecimento/Manual_AfroConnect.md (§§2 a 4 e 8).
