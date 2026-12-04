# Registro | Comercial | R4
Só entram os pedidos que mudaram nesta rodada. Os demais seguem como estão no R3.

```registro
pedido;cliente;qtd;preco;desconto;prazo;status
PED-002;Escola Nova Aurora;30;150;3;8;Em negociação
PED-003;Ubuntu Pay;30;150;5;9;Em negociação
```

## Mudanças (FATO)
- **PED-002 e PED-003: corrigidos de Aceito para Em negociação.** Na R3 eu tinha registrado Aceito, mas o Manual (seção 3, regra 3) exige plano Viável de Operações, parecer Recomendo do Financeiro e decisão Aprovado do CEO. O CEO aprovou os dois, mas o plano Viável e o parecer Recomendo individuais não estão publicados (`02_Operacoes/R3 - Registro Operações.md` e `03_Financeiro/R3 - Registro Financeiro.md`).
- **PED-002:** a cliente quer repetir o pedido (`Carta R4 - Fechamento comercial.md`). O novo pedido ainda não tem número, quantidade, preço nem prazo, então não entra no registro.
- **PED-001: segue Em negociação.** O CEO marcou Revisar em `05_Diretoria/R2 - Registro CEO.md` e não há aprovação da revisão. Sem ela, o pedido não pode virar Aceito, mesmo que a carta R4 cite entrega no dia 9 (ver Resumo).
- **PED-004 e PED-005: seguem Recusados.** **PED-006, PED-007 e PED-008: sem mudança.**

aprendizado: um status só sobe para Aceito quando as três aprovações estão na fonte; ao registrar antes delas, o Comercial inflou a conversão e a carteira (frase proposta pela IA; a mesa deve validar).
fonte: 01_Comercial/Caixa de entrada/Carta R4 - Fechamento comercial.md; 01_Comercial/R3 - Registro Comercial.md; 01_Comercial/R3 - Aditivo PED-001.md; 05_Diretoria/R2 - Registro CEO.md; 02_Operacoes/R3 - Registro Operações.md; 03_Financeiro/R3 - Registro Financeiro.md; 00_Conhecimento/Manual_AfroConnect.md (seções 3 e 4)
