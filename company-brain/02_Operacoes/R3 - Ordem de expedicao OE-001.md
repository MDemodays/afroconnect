# R3 · Ordem de expedição OE-001 · Mesa 02

**AfroConnect | Operações | Código BAOBA-26**
**Base:** Plano PPF-002 (R2), decisão CEO R2 e carta logística informada na R3.
**Status:** Programação condicionada. **Nenhuma expedição liberada ou realizada.**

## Decisão sobre o PED-001

**Não iniciar antes da aprovação.** O CEO registrou `PED-001;Revisar;-2856.49` no arquivo da Diretoria. O valor da margem na ata está inconsistente com o custo validado, mas a decisão **Revisar** é inequívoca. O custo corrigido é R$21.000 e a margem com 5% de desconto é 26,32%. O Financeiro registrou **Segurar**; o Comercial, **Em negociação**; Operações, **Em risco**. Não existe base para marcar produção iniciada, consumir materiais ou despachar.

O PC-001 **chega no Dia 4**, conforme informação desta rodada. A chegada da compra não constitui aprovação do PED-001, nem resolve a falta dos 30 kits complementares caso a alocação de 50 unidades do PC-001 seja mantida para ele.

## Matriz de elegibilidade

| Pedido | CEO R2 | Comercial R2 | Financeiro/Operações | Decisão de expedição |
|---|---|---|---|---|
| PED-001 | Revisar | Em negociação | Segurar / Em risco | **Bloqueado** |
| PED-002 | Aprovado | Em negociação | Parecer Recomendo e plano Viável não identificados | **Preparar, não liberar** |
| PED-003 | Aprovado | Em negociação | Parecer Recomendo e plano Viável não identificados | **Preparar, não liberar** |
| PED-004 | Rejeitado | Em negociação | Sem liberação | **Bloqueado** |
| PED-005 | Aprovado | Recusado | Conflito com recusa do cliente | **Bloqueado** |
| PED-006 | Aprovado | Em negociação | Sem liberação completa | **Bloqueado até regularização** |
| PED-007 | Aprovado | Proposta | Sem liberação completa | **Bloqueado até regularização** |
| PED-008 | Aprovado | Proposta | Sem liberação completa | **Bloqueado até regularização** |

A decisão da Mesa 02 de priorizar PED-002 a PED-004 não supera a rejeição de PED-004 pelo CEO.

## Ordem de expedição planejada

**Transportadora fictícia:** saídas regulares nos Dias 6 e 9. **Frete expresso:** saída em qualquer dia, adicional de R$150 **por pedido**. Não contratar expresso sem necessidade e sem autorização.

| Sequência | Pedido | Kits | Produção teórica com estoque | Saída planejada | Chegada ao cliente | Condição |
|---:|---|---:|---|---|---|---|
| 1 | PED-002 | 30 | Início D1, previsão de conclusão D2 | **D6, condicional** | **A confirmar com transportadora** | Comercial Aceito, Financeiro Recomendo, Operações Viável, CEO Aprovado, estoque e capacidade confirmados |
| 2 | PED-003 | 30 | Início D1, previsão de conclusão D2 | **D6, condicional** | **A confirmar com transportadora** | Mesmas condições |
| Reserva | PED-002 / PED-003 | 30 cada | Se liberados a tempo | **D9, alternativa** | **A confirmar** | Se perderem janela D6 e ainda cumprirem prazo de entrega contratado |

As previsões D2 são cálculos de planejamento pelo Manual (D1 + teto(30/40)), **não evidência de produção realizada**. Capacidade agregada para produzir os dois pedidos simultaneamente deve ser validada. O Dia 6 é **dia de saída**, não data de entrega. Não foi informado tempo de trânsito; portanto, não é possível assegurar atendimento aos prazos comerciais D8 (PED-002) e D9 (PED-003). O frete expresso custa R$150 a mais por pedido, mas seu prazo de trânsito também não foi informado.

## Materiais e custo

- Reservas do Manual para PED-002 e PED-003: 30 kits cada, total 60 kits do estoque inicial, sujeitos a inventário físico e a conciliação das demais reservas.
- Logística-base: 60 × R$5 = **R$300**, previsão para os dois pedidos; adicional expresso **R$0** no plano-base.
- Expresso para um pedido: acréscimo R$150; para ambos: R$300. Não contabilizar como pago.
- PC-001 chega D4, mas não é necessário para a hipótese de PED-002 e PED-003 integralmente atendidos com o estoque reservado.
- Nenhum kit foi baixado do estoque por esta ordem.

## Liberação e comprovantes

A ordem **OE-001** é um documento de programação. Antes de emitir conhecimento de transporte ou marcar saída, conferir status Aceito, parecer Recomendo, plano Viável, aprovação CEO para a mesma versão do pedido, disponibilidade física, capacidade e janela da transportadora. Registrar data efetiva de saída, comprovante de coleta, prazo de trânsito, chegada e custo real apenas quando conhecidos.

**Status de execução:** 0 expedições **comprovadas**. Isso não equivale a medição de zero expedições físicas fora dos registros consultados.

aprendizado: Aprovação isolada do CEO não libera pedido recusado ou em negociação; saída programada não é entrega, e o PED-001 não pode iniciar enquanto estiver Revisar.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 05_Diretoria/R2 - Registro CEO.md; 01_Comercial/R2 - Registro Comercial.md; 03_Financeiro/R2 - Registro Financeiro.md; 02_Operacoes/R2 - Plano de producao revisado PPF-002.md; 02_Operacoes/R2 - Regra de liberação da produção.md; 02_Operacoes/R2 - Decisão da Mesa 02 para o CEO - Priorizar PED-002 a PED-004.md; carta logística informada à Mesa 02 na rodada atual.
