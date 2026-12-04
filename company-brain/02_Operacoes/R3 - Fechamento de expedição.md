# R3 · Fechamento de expedição

**AfroConnect | Mesa 2 · Operações**  
**Base do fechamento:** resultado da simulação informado pela mesa. Entregas completas até o Dia 11.

## Expedição e custo real por pedido

| Pedido | Kits | Dia previsto por Operações | Dia entregue | Estoque usado | Compra usada | Logística regular | Frete expresso | Custo real | Situação |
|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| PED-001 | 200 | 9 | 9 | 120 × R$80 = R$9.600 | 80 × R$130 = R$10.400 | R$1.000 | R$0 | **R$21.000** | Entregue completo |
| PED-002 | 30 | 2* | 11 | 30 × R$80 = R$2.400 | R$0 | R$150 | R$150 | **R$2.700** | Atrasado, frete expresso |
| PED-003 | 30 | 2 | 2 | 30 × R$80 = R$2.400 | R$0 | R$150 | R$0 | **R$2.550** | Entregue completo |
| PED-005 | 30 | Não consta | Conforme previsão* | 30 × R$80 = R$2.400 | R$0 | R$150 | R$0 | **R$2.550** | Entregue completo |
| PED-006 | 30 | Não consta | Conforme previsão* | 30 × R$80 = R$2.400 | R$0 | R$150 | R$0 | **R$2.550** | Entregue completo |
| PED-007 | 30 | Não consta | Conforme previsão* | 30 × R$80 = R$2.400 | R$0 | R$150 | R$0 | **R$2.550** | Entregue completo |
| PED-008 | 30 | Não consta | Conforme previsão* | 30 × R$80 = R$2.400 | R$0 | R$150 | R$0 | **R$2.550** | Entregue completo |
| **Total** | **380** |  |  | **R$24.000** | **R$10.400** | **R$1.900** | **R$150** | **R$36.450** | **7 entregas completas** |

* O resultado informado determina que PED-002 foi o maior pedido posterior ao PED-001, com empate resolvido pelo menor número, e atrasou até o Dia 11. A previsão de Operações localizada para PED-002 era Dia 2. Para PED-005 a PED-008, o registro operacional consultado não contém dias previstos individuais; entrega no prazo é informada pela mesa, mas os dias não foram inventados.

## Registro estruturado

```registro
pedido;estoque;compra;custo_compra;logistica;previsao;viabilidade;custo_real
PED-001;120;80;10400;1000;9;Viável;21000
PED-002;30;0;0;300;2;Viável;2700
PED-003;30;0;0;150;2;Viável;2550
PED-005;30;0;0;150;;Viável;2550
PED-006;30;0;0;150;;Viável;2550
PED-007;30;0;0;150;;Viável;2550
PED-008;30;0;0;150;;Viável;2550
```

No PED-002, a logística total inclui R$150 regulares e R$150 expressos. Os campos de custo real incluem o custo do estoque consumido, a compra e a logística.

## Conciliação

- Estoque inicial usado: 300 kits × R$80 = R$24.000.
- Compra usada no PED-001: 80 kits × R$130 = R$10.400.
- Logística regular: 380 kits × R$5 = R$1.900.
- Frete expresso adicional: R$150.
- **Custo real total das entregas: R$24.000 + R$10.400 + R$1.900 + R$150 = R$36.450.**
- PED-004 não incluído, pois a decisão registrada do CEO foi Rejeitado.
- O cenário informado de entregas completas atualiza o estado operacional desta rodada. Status comerciais ou aprovações anteriores divergentes precisam ser reconciliados pelas respectivas mesas.

aprendizado: Registrar quantidade expedida, data de entrega e custo real por pedido permite comparar o plano com a execução e localizar os desvios de prazo e custo.

fonte: resultado de expedição informado pela Mesa 2 nesta conversa; 02_Operacoes/R2 - Registro Operações.md; 02_Operacoes/R2 - Plano de producao revisado PPF-002.md; 00_Conhecimento/Manual_AfroConnect.md (§§2, 4 e 8); 05_Diretoria/R2 - Registro CEO.md.
