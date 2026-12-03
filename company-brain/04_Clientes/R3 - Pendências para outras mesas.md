# R3 · Pendências para outras mesas · Clientes

**Origem da demanda: Sucesso do Cliente · Mesa 4**
Solicitante: Sucesso do Cliente (Mesa 4 · Clientes) · Líder: Maria
Para: Guardiões das Mesas 1 (Comercial), 2 (Operações) e 3 (Financeiro) e Porta-voz da Diretoria.
Motivo: ao preparar o registro R3 de entregas e notas (Carta D e Carta E), Sucesso do Cliente encontrou registros divergentes ou pendentes nas outras áreas. Sem eles, não conseguimos fechar o R3 nem responder aos clientes com segurança.

Regra do LEIA-ME: cada mesa escreve só na sua pasta. Por isso, Sucesso do Cliente não alterou nenhum arquivo de outra mesa. Os textos abaixo são SUGESTÃO: cada Guardião revisa, decide e salva na própria pasta.
Dúvidas sobre esta demanda: falar com Sucesso do Cliente (Mesa 4).

## Ordem que destrava tudo
1. Mesa 3 · Financeiro decide o parecer do PED-001.
2. Mesa 1 · Comercial alinha o status do PED-001.
3. Mesas 2 e 3 registram o R3 (Carta D).

---

## Guardião da Mesa 3 · Financeiro · pasta 03_Financeiro
Solicitado por: Sucesso do Cliente · Mesa 4

### Pendência 1 · Parecer do PED-001 (decisão da mesa)
FATO: margem prevista 9.000 ÷ 30.000 = 30,00%, igual à margem mínima do Manual. Parecer atual: Segurar (R2B - Registro Financeiro.md). O CEO já aprovou o PED-001 (R2B - Registro CEO.md), mas a regra 3 do Manual exige parecer Recomendo antes de aceitar e executar.
Decisão da mesa: emitir Recomendo ou manter Segurar e avisar o CEO.

### Pendência 2 · Registro R3 (só se o parecer for Recomendo)
Arquivo sugerido: R3 - Registro Financeiro.md

```registro
pedido;parecer;recebido;pago
PED-001;Recomendo;30000;11400
PED-002;Recomendo;4500;150
PED-003;Recomendo;3637.50;125
PED-004;Recomendo;5700;1350
```

Contas (Carta D: recebido = 100% do valor; pago = compra complementar + logística real; estoque já estava pago):
- PED-001: recebido 200 × 150 × (1 − 0/100) = 30.000; pago 80 × 130 + 1.000 = 11.400
- PED-002: recebido 30 × 150 = 4.500; pago 0 + 150 = 150
- PED-003: recebido 25 × 150 × (1 − 3/100) = 3.637,50; pago 0 + 125 = 125
- PED-004: recebido 40 × 150 × (1 − 5/100) = 5.700; pago 10 × 100 + (200 + 150) = 1.350
- PED-005 (recusado) e PED-006 (sem aceite do cliente) não entram.

---

## Guardião da Mesa 1 · Comercial · pasta 01_Comercial
Solicitado por: Sucesso do Cliente · Mesa 4

### Pendência 1 · Status do PED-001 em conflito
FATO: R2B - Registro Comercial final.md marca PED-001 como Aceito; R3 - Registro Comercial.md marca Em negociação.
Impacto para Clientes: não sabemos se avisamos a Ana Lima que o pedido está confirmado ou em análise.
Decisão da mesa: depois do parecer do Financeiro, deixar um único status vigente. Se o parecer for Recomendo, o status Aceito tem base (Carta C + CEO R2B Aprovado). Se continuar Segurar, o status fica Em negociação.

### Pendência 2 · PED-006
FATO: o CEO aprovou, mas o cliente pediu mais uma semana (Carta C). Pelo Manual, a proposta vale 5 dias.
Sugestão: manter Em negociação e, se o cliente responder depois da validade, reabrir a proposta antes de qualquer aceite. Clientes já avisou a Pousada Maré Alta sobre a validade.

---

## Guardião da Mesa 2 · Operações · pasta 02_Operacoes
Solicitado por: Sucesso do Cliente · Mesa 4

### Pendência 1 · Custo real (Carta D)
Arquivo sugerido: R3 - Registro Operações.md

```registro
pedido;estoque;compra;custo_compra;logistica;previsao;viabilidade;custo_real
PED-001;120;80;130;1000;9;Viável;21000
PED-002;30;0;0;150;2;Viável;2550
PED-003;25;0;0;125;2;Viável;2125
PED-004;30;10;100;200;5;Viável;3750
```

Contas (custo real = custo previsto; no pedido atrasado, + R$150):
- PED-001: 120 × 80 + 80 × 130 + 1.000 = 21.000
- PED-002: 30 × 80 + 150 = 2.550
- PED-003: 25 × 80 + 125 = 2.125
- PED-004: 30 × 80 + 10 × 100 + 200 + 150 = 3.750 (atrasado: maior pedido aceito depois do PED-001, com 40 kits)
Conferência com as margens do CEO: PED-002 (4.500 − 2.550) ÷ 4.500 = 43,33%; PED-003 (3.637,50 − 2.125) ÷ 3.637,50 = 41,58%; PED-004 (5.700 − 3.600) ÷ 5.700 = 36,84%.
Condição: o PED-001 só entra se o Financeiro emitir Recomendo.

---

## Porta-voz · para a Diretoria · pasta 05_Diretoria (gravada pelo jogo)
Solicitado por: Sucesso do Cliente · Mesa 4
Nada para salvar. Pontos para levar ao CEO:
- PED-001 foi aprovado sem parecer Recomendo do Financeiro (regra 3 do Manual).
- PED-006 foi aprovado sem aceite do cliente; não entra na execução da Carta D.

---

aprendizado: O Company Brain mostra onde as áreas se contradizem, mas quem corrige é a mesa dona do arquivo; Sucesso do Cliente aponta, assina a demanda e documenta, sem decidir no lugar das outras.

fonte: LEIA-ME.md; 00_Conhecimento/Manual_AfroConnect.md; 01_Comercial/R2B - Registro Comercial final.md; 01_Comercial/R3 - Registro Comercial.md; 01_Comercial/Caixa de entrada/Carta C - Respostas dos clientes.md; 02_Operacoes/R1 - Registro Operações.md; 02_Operacoes/R2A - Registro Operações.md; 03_Financeiro/R2B - Parecer revisado.md; 03_Financeiro/R2B - Registro Financeiro.md; 04_Clientes/Caixa de entrada/Carta D - Execução.md; 05_Diretoria/R2B - Registro CEO.md
