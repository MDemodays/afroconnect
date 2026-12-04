# Company Brain AfroConnect
Sessão: Sessão Company Brain

Esta pasta é a **fonte única** da empresa fictícia AfroConnect durante o jogo The AI First Company.
O jogo lê esta pasta para montar o cockpit. Ele só enxerga o que for salvo aqui.

## Estrutura
- 00_Conhecimento: o Manual (regras, números, formato dos registros)
- 01_Comercial, 02_Operacoes, 03_Financeiro, 04_PosVendas: documentos e registros de cada mesa
- Caixa de entrada (dentro de cada mesa): a carta de cada rodada, entregue pelo jogo só para a mesa
- Decisões do time (dentro de cada mesa): as respostas do time às perguntas de cada etapa, gravadas pelo jogo
- 05_Diretoria: decisões do CEO (gravadas pelo jogo)

## Regras
1. Cada mesa escreve só na sua pasta.
2. Arquivos com "Registro" no nome alimentam os números do cockpit. Use o formato do Manual.
3. Demais arquivos (propostas, e-mails, atas) são o conhecimento qualitativo: a IA do CEO lê tudo no final.
4. As pessoas da mesa focam no diálogo e nas decisões; o modelo de IA conectado é quem manipula e insere os dados diretamente na pasta da mesa neste repositório. Se o ambiente da IA bloquear escrita direta, o Piloto cola o texto no Plano B do aplicativo para gravação automática.
5. Dentro de uma rodada, cada mesa trabalha sozinha com a própria carta e com o que já estava aqui no início dela. O que ela salvar vira fonte das outras mesas na rodada seguinte.
6. Rodadas extras do mediador usam o prefixo EX (ex.: "EX1 - Pedido urgente - Comercial.md").
