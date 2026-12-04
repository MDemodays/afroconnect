# Registro | Comercial | R3
```registro
pedido;cliente;qtd;preco;desconto;prazo;status
PED-001;Instituto Horizonte;200;150;0;10;Em negociação
PED-002;Escola Nova Aurora;30;150;3;8;Em negociação
PED-003;Ubuntu Pay;30;150;5;9;Em negociação
PED-004;Rede Café Quilombo;30;150;0;7;Recusado
```
Só entram os pedidos que mudaram nesta rodada. PED-005 (Recusado), PED-006 (Em negociação), PED-007 e PED-008 (Proposta) seguem como no R2.

## Mudanças (FATO)
- **PED-001:** o CEO marcou Revisar e a cliente aceita rever o desconto se o dia 10 ficar garantido. Proposta: desconto de 5% para 0% (total R$30.000, margem de 30,0%) com garantia do dia 10 condicionada a início até o dia 5. Detalhes em `R3 - Aditivo PED-001.md`. O PED-001 só vira Aceito depois de o CEO aprovar a revisão. **Isto reabre o cancelamento registrado em R2** (`Decisões do time/06 - Cancelamento PED-001.md`): a mesa confirma que reabre.
- **Correção na R4:** PED-002 e PED-003 voltam a Em negociação, porque o Manual exige plano Viável e parecer Recomendo além do CEO. Ver `R4 - Registro Comercial.md`.
- **PED-002 e PED-003 (texto original da R3):** CEO Aprovado e cliente aceitou as condições. Registrados como Aceito, conforme a instrução da rodada. Operações ainda não publicou o plano Viável e o Financeiro ainda não deu o parecer Recomendo individuais; o Manual (seção 3, regra 3) exige os dois para o Aceito, então a confirmação de ambos fica pendente.
- **PED-004:** o cliente aceitou, mas o CEO marcou Rejeitado, sem motivo registrado em `05_Diretoria`. Registrado como Recusado (o status do Manual que corresponde). A mesa decide como comunicar o cliente.
- **PED-005:** CEO Aprovado, mas o cliente fechou com outro fornecedor. Continua Recusado.
- **PED-006, PED-007 e PED-008:** CEO Aprovado, mas o cliente ainda não aceitou. Não viram Aceito sem o aceite do cliente.

aprendizado: O status Aceito exige a decisão do CEO e o aceite do cliente juntos; ler as duas fontes evita aceitar pedido que o cliente ainda não fechou (frase proposta pela IA; a mesa deve validar).
fonte: 01_Comercial/Caixa de entrada/Carta R3 - Revisar o PED-001.md; 01_Comercial/R2 - Registro Comercial.md; 01_Comercial/R3 - Aditivo PED-001.md; 05_Diretoria/R2 - Registro CEO.md; 02_Operacoes/R3 - Registro Operações.md; 00_Conhecimento/Manual_AfroConnect.md
