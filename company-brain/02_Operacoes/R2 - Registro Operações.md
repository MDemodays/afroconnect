# R2 · Registro de Operações

**AfroConnect | Mesa 2 · Operações**  
**Código do Manual:** BAOBA-26  
**Base:** Plano de produção PPF-002, decisões Comercial e Financeiro e Manual AfroConnect.  
**Status da execução:** planejamento operacional registrado; produção física não comprovada e não liberada.

## Registro estruturado das alterações

```registro
pedido;estoque;compra;custo_compra;logistica;previsao;viabilidade;custo_real
PED-001;120;80;10400;1000;9;Em risco;
```

O Dia 9 é uma previsão **condicional**, calculada para início no Dia 4 e capacidade de 40 kits por dia por pedido. O campo custo_real permanece vazio porque não há execução comprovada.

## Execução do controle operacional na Rodada 2

| Item | Ação registrada | Resultado |
|---|---|---|
| PED-001 | Revisão da necessidade de materiais e custo com preço reajustado | 120 kits de estoque previstos + 80 complementares necessários |
| PED-001 | Recalcular custo previsto | 120 × 80 + 80 × 130 + 200 × 5 = R$21.000 |
| PED-001 | Reavaliar prazo | Início D4 se liberado; entrega completa prevista D9 |
| PED-001 | Verificar viabilidade | **Em risco**: compra, margem, aprovação e capacidade global pendentes |
| PC-001 | Conciliar compra original de 50 kits com complemento necessário de 80 kits do PED-001 | Faltam 30 kits se todos os 50 forem efetivamente destinados ao PED-001 |
| PED-002 a PED-004 | Monitorar sinalização favorável do cliente | Sem liberação de produção: faltam dados comerciais completos e aprovações |
| PED-005 | Retirar da fila de produção após recusa do cliente | Não produzir; revisar reserva de 30 kits |
| PED-006 | Manter em acompanhamento | Aguardando decisão do cliente |
| PED-007 e PED-008 | Manter sem ordem de produção | Nenhuma proposta confirmada no registro consultado |

## Compras, caixa e aprovações

- PC-001 original: 50 kits a R$100 = R$5.000, com confirmação do fornecedor ainda não demonstrada.
- Carta R2 de Operações: preço dos complementares destinados ao PED-001 passa a R$130 por kit, demais unidades permanecem a R$100.
- Necessidade total de compra para PED-001: 80 kits × R$130 = **R$10.400**.
- Se 50 kits do PC-001 forem realocados ao PED-001, eles custariam R$6.500; faltariam mais 30 kits a R$130 = R$3.900. Realocação, aditamento e compra adicional não foram confirmados.
- Registro do Financeiro R2: caixa de R$20.000 e reserva mínima de R$10.000, aprovando limite de **R$10.000** de compras no cenário de 80 kits a R$100. A hipótese de compra dos 80 a R$130 por R$10.400 excede esse limite em R$400 e não está liberada nesse cenário; exigiria nova decisão de caixa, entrada efetiva do cliente ou autorização do CEO conforme regras registradas.
- A condição comercial atual de 5% de desconto produz receita de R$28.500 e margem **26,32%**, abaixo do piso de 30%. Sem desconto, a margem calculada seria 30,00%, sujeita ao aceite do cliente e à aprovação interna.
- Comercial decidiu recusar multa por atraso e oferecer prioridade, mas o aceite do cliente e a decisão de aprovação do CEO não foram comprovados.

## Controle de produção e estoque

**Produção efetivamente realizada:** sem dados registrados; não assumir zero como medição física e não dar baixa fictícia no estoque.

**Saldo físico atual:** não apurado em inventário pós-abertura. Os 300 kits são a base inicial do jogo e as reservas não constituem consumo realizado.

**Produção do PED-001:** não liberada. Condições: formalização da negociação, parecer Recomendo, aprovação do CEO, 80 kits complementares confirmados e recebidos, e validação de capacidade operacional compartilhada.

**Entrega:** não realizada nem contabilizada. Receita realizada do PED-001 não reconhecida.

## Próximas ações dos responsáveis

1. **Financeiro:** definir expressamente volume e valor aprovados a R$130 por kit e condição de pagamento, conciliando o limite de caixa.
2. **Fornecedor:** confirmar aditamento do PC-001 e disponibilidade dos 30 kits adicionais com data de entrega.
3. **Comercial e CEO:** resolver preço/desconto, multa recusada, aceite do cliente e aprovação formal.
4. **Operações:** conferir estoque físico e capacidade, liberar execução apenas com pré-requisitos atendidos e registrar kits realmente produzidos e custos reais.
5. **Comercial:** fornecer registros completos de PED-002 a PED-004 e atualizar as demais propostas para nova análise de capacidade.

aprendizado: Registrar custos e bloqueios na fonte única permite avançar no controle operacional sem confundir planejamento com produção executada ou compras autorizadas.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 02_Operacoes/R2 - Plano de producao revisado PPF-002.md; 02_Operacoes/R1 - Pedido de compra PC-001.md; 02_Operacoes/R2 - Solicitação de aprovação PC-001 e PED-001.md; 02_Operacoes/Caixa de entrada/Carta R2 - O fornecedor mudou o preço.md; 01_Comercial/R2A - Registro Comercial.md; 01_Comercial/Decisões do time/05 - Rodada 2 negociar e produzir.md; 03_Financeiro/R2 - Aprovação do PC-001.md.
