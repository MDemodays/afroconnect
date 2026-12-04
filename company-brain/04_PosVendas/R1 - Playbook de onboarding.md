# R1 · Playbook de onboarding · Pós-Vendas

Código do Manual: BAOBA-26. Mesa 4 · Pós-Vendas.

## FATO | Etapas do onboarding

| # | Etapa | Quando | Responsável | Mensagem modelo (assunto) | Prazo de resposta |
|---|---|---|---|---|---|
| 1 | Boas-vindas | No dia em que o CEO registrar **Aprovado** e o Comercial publicar **Aceito** | Pós-Vendas | "AfroConnect \| Seu pedido [PEDIDO] foi confirmado — próximos passos" | 1 dia útil |
| 2 | Confirmação de produção | No dia 4, quando chega a compra complementar | Pós-Vendas | "AfroConnect \| [PEDIDO]: produção iniciada, entrega prevista para o dia [PRAZO]" | 1 dia útil |
| 3 | Aviso de entrega | 1 dia antes da previsão operacional | Pós-Vendas | "AfroConnect \| [PEDIDO] sai para entrega amanhã" | Mesmo dia |
| 4 | Pós-entrega e nota | Até 2 dias após a entrega | Pós-Vendas | "AfroConnect \| Como foi a experiência com o [PEDIDO]?" | 3 dias úteis |

## FATO | Regras que o playbook não pode furar

- Nenhum contato confirma pedido antes do Aprovado do CEO (regra 3) — a etapa 1 só existe depois das três portas: plano Viável, parecer Recomendo e decisão Aprovado.
- O prazo comunicado é sempre o **prazo comercial** publicado pelo Comercial; a previsão interna de Operações é informação de gestão, não promessa.
- Atraso, falta de item ou reclamação gera **ocorrência registrada** no arquivo com "Registro" e documento de ocorrência no padrão do Manual (§9) — não vira conversa informal.
- Nenhuma compensação, brinde ou desconto é oferecido ao cliente pelo Pós-Vendas: não há custo previsto no Manual para isso e a alçada é do Comercial/CEO.

## FATO | O que o playbook precisa da fonte para funcionar

| Dado | Vem de | Situação na R1 |
|---|---|---|
| Status Aceito do pedido | 01_Comercial (Registro) | Aguardando a rodada de vendas |
| Previsão operacional e dia de início | 02_Operacoes (Registro) | Aguardando o plano de produção |
| Prazo comercial e condição aceita | 01_Comercial (Registro/Proposta) | Aguardando a rodada de vendas |
| Dia efetivo da entrega | 02_Operacoes (custo real/entrega) | Só existe na execução |

## SUGESTÃO

- Aplicar o playbook a partir do primeiro pedido Aceito e Aprovado, registrando cada contato no arquivo com "Registro" (coluna contato).
- Revisar os prazos de resposta ao fim da primeira rodada de entregas, com base no que o cliente devolver.

fonte: 00_Conhecimento/Manual_AfroConnect.md; 04_PosVendas/00 - Prova 1 Pós-Vendas.md; 04_PosVendas/00 - Mapa da área.md
