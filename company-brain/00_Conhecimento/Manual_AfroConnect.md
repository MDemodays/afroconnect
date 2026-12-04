# Manual da AfroConnect
Conhecimento oficial da empresa · empresa fictícia · uso exclusivo no jogo

**Código de verificação: BAOBA-26** (a IA deve repetir este código para provar que leu o Manual)

## 1. Quem somos
A AfroConnect é uma empresa fictícia que vende kits corporativos personalizados para outras empresas (B2B), com fornecedores de cadeia diversificada e materiais sustentáveis. Objetivos: crescer com rentabilidade, entregar no prazo e encantar o cliente. Valores: transparência, inclusão, colaboração, responsabilidade e foco no cliente.

## 2. Produto e números
| Item | Valor |
|---|---|
| Produto | KIT-01, kit corporativo personalizado |
| Preço de lista | R$150 por kit |
| Custo do kit em estoque | R$80 por kit (estoque já comprado e pago) |
| Compra complementar | R$100 por kit, chega no dia 4 |
| Logística | R$5 por kit |
| Capacidade | 40 kits por dia, por pedido |
| Reserva de estoque | 120 kits para o PED-001; 30 kits para cada pedido de PED-002 a PED-008 |
| Pagamento | 50% na confirmação e 50% na entrega |
| Calendário | dias corridos do jogo (dia 1, dia 2...), não é a hora real |

## 3. Regras da empresa
1. Margem mínima de 30%. Nenhum pedido abaixo disso é aprovado.
2. Desconto até 5%: o Comercial decide. Acima de 5%: só com aprovação do CEO.
3. Pedido Aceito só com: plano Viável de Operações, parecer Recomendo do Financeiro e decisão Aprovado do CEO.
4. Mudou um número depois da aprovação? A aprovação perde a validade e o pedido volta para o CEO.
5. Receita só conta quando o pedido é entregue completo. Entrega parcial não gera receita.
6. Caixa não é resultado: consumir estoque é custo, mas não sai dinheiro (o estoque já foi pago). Compra complementar e logística saem do caixa.
7. Prazo: pedido só com estoque começa no dia 1; se precisar de compra, começa no dia 4.
8. Compra complementar acima de R$5.000 precisa de aprovação do Financeiro antes do pagamento.
9. Tudo é fictício: clientes, valores e e-mails. Não usar dados reais nem enviar mensagens de verdade.

## 4. Como calcular
- Receita prevista = quantidade × preço × (1 − desconto ÷ 100)
- Custo previsto = kits do estoque × 80 + kits comprados × custo da compra + logística
- Margem = (receita − custo) ÷ receita
- Previsão de entrega = dia de início + quantidade ÷ 40 (arredondar para cima). Ex.: 200 kits com compra = dia 4 + 5 = dia 9
- Resultado realizado = receita dos entregues completos − custo real desses pedidos
- Caixa = tudo o que foi recebido − tudo o que foi pago
- Conversão = aceitos ÷ (aceitos + recusados) · Pontualidade = entregues no prazo ÷ entregues

## 5. Quem entrega o quê para quem
| Área | Recebe de | Faz | Entrega | Para |
|---|---|---|---|---|
| Comercial (01_Comercial) | Cliente, CEO | cota, negocia, registra o aceite | propostas e status | Operações, Financeiro, Pós-Vendas |
| Operações (02_Operacoes) | Comercial, fornecedor | aloca estoque, compra, prazo, executa | plano, custo previsto e real | Financeiro, Comercial, Pós-Vendas |
| Financeiro (03_Financeiro) | Comercial, Operações | margem, parecer, caixa | parecer, recebido e pago | CEO, Comercial |
| Pós-Vendas (04_PosVendas) | Comercial, Operações, cliente | histórico, acompanhamento, ocorrências, entregas, notas | fichas, contatos, entregas, notas | Cliente, CEO, Comercial |
| CEO (05_Diretoria) | as quatro áreas | decide com base no Company Brain | decisões | todas |

## 6. Como o trabalho anda
- A semana é jogada em rodadas. Dentro de uma rodada, cada área trabalha sozinha: usa a própria carta e o que já estava no Company Brain quando a rodada começou.
- O que uma área salva numa rodada, as outras usam na rodada seguinte. Ex.: o Comercial vende na Rodada 1; na Rodada 2, Operações produz o que foi vendido, o Financeiro aprova a compra feita na Rodada 1 e o Pós-Vendas faz o onboarding do primeiro cliente.
- Se uma fonte da rodada anterior não existir, a área segue com a regra deste Manual e registra a lacuna. Ninguém fica parado esperando.
- Em cada etapa, o time de cada área responde a uma pergunta de decisão no aplicativo do jogo. A decisão fica salva na subpasta "Decisões do time" da área.

## 7. Fonte única e divisão de papéis (Humanos x IA)
- Só vale o que está no Company Brain. Conversa com a IA sem gravação é rascunho.
- As pessoas da mesa têm o papel de dialogar sobre os assuntos, validar os números e tomar as decisões humanas.
- O modelo de IA conectado à mesa é o operador responsável por estruturar, manipular e inserir/atualizar os arquivos diretamente na pasta da área no repositório de Second Brain definido na preparação (e encerrar toda resposta com feedback de status para o Piloto).
- Somente se o ambiente da IA não possuir permissão técnica de escrita, o Piloto cola a resposta no Plano B do aplicativo para que a IA do app faça a gravação automática.
- Cada área escreve só na sua pasta.
- Entre áreas, ninguém repassa números de boca: avise "atualizei o PED-001" e a outra área lê na fonte.
- Nome dos arquivos: rodada + tipo + pedido. Ex.: "R1 - Proposta PED-001.md", "R2 - Registro Operações.md". Rodadas: R1, R2, R3 e R4. Rodadas extras do mediador: EX1, EX2...
- Todo documento termina com a linha "fonte:" indicando os arquivos usados.

## 8. Como registrar (dado estruturado)
Cada área publica, nas rodadas em que muda pedidos, um arquivo com "Registro" no nome. Dentro dele, um bloco com cabeçalho e uma linha por pedido, separado por ponto e vírgula. Só entram os pedidos que mudaram. Depois do bloco, uma linha "aprendizado:".

Comercial:
```registro
pedido;cliente;qtd;preco;desconto;prazo;status
```
Operações:
```registro
pedido;estoque;compra;custo_compra;logistica;previsao;viabilidade;custo_real
```
Financeiro:
```registro
pedido;parecer;recebido;pago
```
Pós-Vendas:
```registro
pedido;contato;dia_entrega;entregues;nota;ocorrencia
```
CEO:
```registro
pedido;decisao;margem_aprovacao
```

Valores aceitos: status = Proposta, Em negociação, Aceito, Recusado · viabilidade = Viável, Em risco, Inviável · parecer = Recomendo, Segurar, Rejeitar · decisao = Aprovado, Revisar, Rejeitado · ocorrencia = Sim, Não. Números sem "R$" (ex.: 1000).

## 9. Padrões de documento
- E-mail: assunto claro, saudação, até 4 frases, próximo passo, assinatura da área.
- Proposta: cliente, produto e quantidade, preço, desconto e total, prazo, pagamento, validade de 5 dias.
- Plano de produção: tabela por pedido com estoque, compra, custo, logística, início, previsão e viabilidade.
- Parecer: por pedido, receita, custo, margem, parecer e motivo em 1 frase.
- Comunicado interno: o que mudou, onde ler, quem precisa agir, até quando.
- Ocorrência: o que aconteceu, impacto no cliente, ação, responsável, status.
- Ata de decisão: etapa, decisão por pedido, margem considerada, motivo, próximo passo.
- Pedido de compra: número (PC-001), fornecedor, quantidade, preço, valor total, data de chegada e pagamento.
- Balanço de abertura: caixa, estoque, contas a pagar e patrimônio, com a data.
- Playbook de onboarding: etapas, responsável, mensagem modelo e prazo de cada contato com o cliente.
- Minuta e aditivo de contrato: partes, objeto, quantidade, preço, desconto, prazo, pagamento e cláusulas especiais.

## 10. Glossário
Pipeline: propostas em aberto · Carteira: aceitos e aprovados · Receita realizada: entregues completos · Margem: quanto sobra da receita depois do custo · Caixa: dinheiro que entrou menos o que saiu · Sem dados: ainda não registrado (não é zero) · Company Brain: a memória organizada da empresa, lida por pessoas e IAs · RAG: técnica em que a IA recupera trechos do Company Brain antes de responder.
