# R3 · Registro Operações · Expedição e bloqueios

**AfroConnect | Mesa 02 | Código BAOBA-26**
**Situação:** programação registrada; sem liberação, fabricação ou expedição comprovadas.

## Registro estruturado

O bloco abaixo contém os pedidos com **nova programação de expedição ou decisão operacional** nesta rodada. Valores de custo real permanecem vazios por falta de comprovação. O campo `previsao` é a previsão calculada pelo Manual, **não o dia de saída da transportadora**.

```registro
pedido;estoque;compra;custo_compra;logistica;previsao;viabilidade;custo_real
PED-002;30;0;0;150;2;Em risco;
PED-003;30;0;0;150;2;Em risco;
PED-001;120;80;10400;1000;9;Em risco;
```

**Notas de interpretação:** PED-002 e PED-003 usam estoque reservado, sem compra adicional planejada; logística R$5/kit e sem frete expresso. D2 é conclusão/entrega teórica segundo fórmula do Manual para início D1, não entrega realizada. PED-001 mantém previsão D9 apenas **condicional** a início D4, que está **bloqueado** por decisão CEO Revisar. Não confundir D9 com confirmação de expedição ou entrega.

## Conferência de aprovação e execução

- **PED-001:** CEO **Revisar**; Comercial **Em negociação**; Financeiro **Segurar**; Operações **Em risco**. **Decisão: não iniciar produção antes da aprovação.** PC-001 chega D4, mas a chegada não autoriza fabricar. Compra complementar de 30 kits ainda sem autorização comprovada. Não registrar custo real ou consumo de estoque.
- **PED-002 e PED-003:** CEO **Aprovado**; Comercial **Em negociação**; ainda sem parecer Financeiro Recomendo e plano Operações Viável individualizados nos registros consultados. **Prioridade de preparação**, sem liberação de produção ou expedição.
- **PED-004:** CEO **Rejeitado**; não incluir na ordem de expedição apesar de priorização anterior da Mesa 02.
- **PED-005:** CEO Aprovado, porém Comercial **Recusado**. Não produzir nem expedir.
- **PED-006:** CEO Aprovado, Comercial Em negociação; sem liberação.
- **PED-007 e PED-008:** CEO Aprovado, Comercial Proposta; sem liberação.

## Ordem de expedição OE-001

- Saída regular **D6**, condicionada: PED-002 (30 kits) e PED-003 (30 kits), somente após todas as liberações e confirmação de conclusão da produção.
- Saída regular **D9**: contingência para pedidos que perderem a janela D6, mediante nova checagem dos prazos dos clientes.
- **Frete expresso:** não contratado; adicional de R$150 por pedido, se posteriormente autorizado.
- **Previsão de entrega ao cliente:** **indeterminada**, porque não há prazo de trânsito da transportadora. Saídas D6/D9 não podem ser apresentadas como entregas.
- **Produção/expedição realizada:** sem comprovantes, não lançar como executada.
- **Estoque físico e custo real:** não apurados nesta rodada; não registrar baixa ou pagamento fictício.

## Próximas providências

1. Comercial: obter status Aceito e confirmar versões dos PED-002 e PED-003.
2. Financeiro: emitir parecer individual Recomendo para cada versão.
3. Operações: conferir estoque físico e capacidade agregada, atualizar planos para Viável se cabível.
4. Transportadora: informar prazo de trânsito da saída D6 e D9, inclusive expresso, para validar entrega nos prazos D8/D9.
5. CEO/Comercial: revisar PED-001; manter produção bloqueada até aprovação válida.

aprendizado: O registro distingue decisão do CEO, liberação de produção, saída da transportadora e entrega comprovada, impedindo receita ou custos realizados fictícios.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 05_Diretoria/R2 - Registro CEO.md; 01_Comercial/R2 - Registro Comercial.md; 03_Financeiro/R2 - Registro Financeiro.md; 02_Operacoes/R2 - Plano de producao revisado PPF-002.md; 02_Operacoes/R2 - Regra de liberação da produção.md; 02_Operacoes/R3 - Ordem de expedicao OE-001.md; carta logística informada à Mesa 02 na rodada atual.
