# Registro Comercial · R2A

```registro
pedido;cliente;qtd;preco;desconto;prazo;status
PED-001;Instituto Horizonte;200;150;5;10;Em negociação
```

## Respostas dos clientes (Carta R2, FATO)
- **PED-001 (Ana Lima):** gostou da proposta. Para assinar, pede cláusula de multa de 2% por dia de atraso e entrega garantida até o dia 10. Status: Em negociação. Minuta em `R2A - Minuta de contrato PED-001.md`.
- **PED-002, PED-003, PED-004:** aceitaram a proposta nas condições enviadas. Status: Em negociação, porque o Aceito exige plano Viável, parecer Recomendo e Aprovado do CEO.
- **PED-005:** fechou com outro fornecedor por preço. Status: Recusado.
- **PED-006:** pediu mais uma semana para decidir. Status: Em negociação.

## Pendente de dados da mesa
Cliente, quantidade, preço, desconto e prazo de PED-002 a PED-006 não foram informados à IA e não existem no Company Brain. Estes cinco pedidos só entram no bloco acima quando a mesa passar os campos. Operações assumiu 30 kits para cada um no PCO-001, mas isso não é registro do Comercial.

## Alerta para o CEO (FATO, fontes abaixo)
A carta de Operações informa que os kits complementares do PED-001 passam de R$100 para R$130. Com o novo custo: 120 × 80 + 80 × 130 + 200 × 5 = R$21.000.
- A 5% de desconto: receita R$28.500, margem 26,3%, abaixo do mínimo de 30%.
- A 10%: margem 22,2%.
- A 0%: receita R$30.000, margem 30,0%, sem folga.
O plano de Operações publicado (R1) ainda usa R$100 e a classificação "Em risco". Esse alerta vem da carta da Mesa 2, ainda sem registro oficial de Operações com o novo custo.

aprendizado: O preço do fornecedor mudou o custo do PED-001 depois da proposta, e só quem lê a fonte única percebe que a margem de 5% deixou de fechar.
fonte: 01_Comercial/Caixa de entrada/Carta R2 - Os clientes responderam.md; 01_Comercial/R1 - Registro Comercial.md; 02_Operacoes/Caixa de entrada/Carta R2 - O fornecedor mudou o preço.md; 02_Operacoes/R1 - Plano e Registro PED-001.md; 03_Financeiro/00 - Checklist de aprovação financeira.md; 00_Conhecimento/Manual_AfroConnect.md
