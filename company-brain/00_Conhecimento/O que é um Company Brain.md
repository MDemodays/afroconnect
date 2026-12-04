# O que é um Company Brain

Etapa de abertura · conhecimento compartilhado · empresa fictícia AfroConnect · código do Manual: BAOBA-26.

## Definição curta

Company Brain (ou Second Brain corporativo) é a memória organizada da empresa: uma pasta única, com estrutura combinada, onde tudo o que importa fica escrito no mesmo lugar e no mesmo formato — para pessoas e para IAs lerem a mesma versão dos fatos. Na AfroConnect, essa pasta é o `company-brain/`, versionado no GitHub.

## As quatro peças

| Peça | O que é | Onde aparece aqui |
|---|---|---|
| **Fonte única** | Só vale o que está escrito na pasta. Conversa com a IA sem gravação é rascunho. | Manual §7; `LEIA-ME.md` |
| **Estrutura por área** | Cada mesa escreve só na sua pasta, com papel definido entre pessoas e IA. | `01_Comercial` a `05_Diretoria` |
| **Registro estruturado** | Linhas separadas por ponto e vírgula alimentam o cockpit com números; documentos livres guardam o porquê. | Manual §8 |
| **Rastro de origem** | Todo documento termina com `fonte:`, apontando os arquivos usados. | Todos os documentos |

## Como o trabalho anda

- A semana é jogada em **rodadas**. Dentro de uma rodada, cada área trabalha sozinha, com a própria carta e com o que já estava no Brain no início dela.
- O que uma área salva numa rodada vira **fonte das outras na rodada seguinte** (Manual §6). Comercial vende na R1; Operações produz na R2; Financeiro aprova a compra da R1; Pós-Vendas faz o onboarding do primeiro cliente.
- Se uma fonte da rodada anterior não existir, a área segue pela regra do Manual e **registra a lacuna** — ninguém fica parado esperando.

## IA sem contexto × IA com contexto

A mesma pergunta, feita duas vezes: *"Um cliente quer 200 kits a R$150 com 10% de desconto e entrega em 10 dias. Aceitamos?"*

| | IA sem contexto | IA com o Company Brain |
|---|---|---|
| **O que ela tem** | Só a frase da pergunta e o conhecimento genérico do modelo | A pergunta + Manual (preço, custo, capacidade, reserva, margem mínima) + registros das áreas |
| **Como responde** | Palpite prudente: "só aceite se a margem ficar positiva, confirme capacidade e peça sinal" | Conta feita: receita 27.000, custo 18.600, margem 31,11%, entrega no dia 9 contra prazo no dia 10 |
| **Conclusão** | "Não, por enquanto" — sem números que a sustentem | "Sim, condicionado à aprovação do CEO pelo desconto" — com a conta aberta |
| **Risco** | Erra para os dois lados: recusa pedido bom e aceita pedido ruim, sem que ninguém saiba por quê | Erra só se a fonte estiver errada — e o erro fica visível na conta |
| **Rastro** | Nenhum: a resposta morre na conversa | `fonte:` em cada documento, auditável por qualquer mesa |

### O que o contexto muda, na prática

1. **Número em vez de adjetivo.** Sem contexto, a IA fala de "margem saudável"; com contexto, ela diz 31,11% e mostra 120 × 80 + 80 × 100 + 1.000.
2. **Regra em vez de opinião.** O piso de 30%, a alçada de 5% e o teto de compra de R$5.000 estão escritos, e a IA os aplica igual em toda rodada.
3. **Consistência entre áreas.** Quatro mesas com o mesmo Manual chegam ao mesmo custo e à mesma margem — o que não acontece com quatro mesas "achando".
4. **Memória que sobrevive à conversa.** A resposta de hoje continua valendo amanhã, porque ficou registrada, não porque alguém lembrou.

### O que o contexto não resolve

Contexto não substitui julgamento — e nem toda informação está no Brain. Um Brain incompleto produz resposta confiante e errada; por isso a regra é "se faltar dado, pergunte, não invente", e por isso cada área registra a lacuna em vez de preencher com suposição.

## A regra que sustenta tudo

**Nada é verdade até estar na pasta.** Um desconto combinado por telefone, um prazo prometido em reunião ou um custo "mais ou menos" não existem para a empresa até virarem registro. Por isso a rodada de abertura começa pela fonte: Manual publicado, mesas com papel definido e o mapa do que cada área sabe — antes de qualquer promessa ao cliente.

fonte: LEIA-ME.md; 00_Conhecimento/Manual_AfroConnect.md
