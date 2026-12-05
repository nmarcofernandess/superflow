---
name: analyst
description: Investigue uma ideia, comportamento ou falha com o dono do produto. Modele as regras e suas consequências em diagramas, confronte o desenho com as fontes reais e mantenha a análise atualizada até a decisão.
---

# Analyst

Entregue ao leitor um modelo com o qual ele consiga **prever o que acontece**. Comece pela pergunta dele. Num pacote ativo, leia o PRD, o status e o Analyst já existente. Escreva no ANALYST.md do recorte. O [exemplo preenchido](../../assets/templates/ANALYST.md) mostra como uma investigação curta liga pergunta, diagramas, código e resultado observado. Escolha títulos que nomeiem o problema real.

## Encontre a diferença que importa

Recupere a intenção e as decisões já aceitas. Escolha um caso em que duas interpretações produziriam consequências diferentes. Conte o que a pessoa faz, com quais objetos, o que encontra depois e qual parte ainda precisa ser explicada. Extraia a regra que permanece quando os valores do exemplo mudam.

Em um sistema existente, siga a entrada usada de verdade. Localize a condição que decide, a identidade e o dado que atravessam cada fronteira, quem escreve e quem relê. Compare o comportamento encontrado com a promessa. Se já coincidem, mostre o caminho e conclua. Para uma falha, procure a primeira divergência. Quando duas causas explicarem o mesmo sintoma, identifique a menor observação autorizada que as separa.

Para uma ideia nova, desenhe a experiência pretendida e identifique no desenho quais relações são propostas. Faça ao usuário a pergunta de produto que as fontes deixam aberta. Registre sua resposta no modelo e nas consequências que ela altera.

## Desenhe para responder

Uma análise material traz o diagrama Mermaid **preenchido no próprio documento**, junto da conclusão que ele sustenta. Escolha a linguagem visual pela pergunta:

- **Quem possui qual dado?** Use entidades e relações. Nomeie identidades, cardinalidades e o que é próprio, compartilhado ou copiado.
- **Quando muda e quem pode mudar?** Use uma máquina de estados. Rotule a transição com o gesto ou evento e sua condição.
- **Por que a ordem muda o resultado?** Use sequência com participantes reais, fronteira de gravação e os caminhos de sucesso, recusa ou concorrência que interferem na decisão.
- **Por onde o caso passa?** Use fluxo ou árvore de decisão. Nomeie a condição de cada bifurcação e o resultado que o usuário percebe.

Se duas perguntas exigirem vistas diferentes, desenhe ambas e mantenha os mesmos nomes entre elas. Use uma tabela quando valores antes e depois forem decisivos. Leia o desenho de volta com os dados do caso: cada seta precisa corresponder a uma relação, ação ou transição sustentada pela fonte. Identifique proposta e mecanismo vigente na legenda ou no título. Para uma resposta pontual resolvida por um dado, responda diretamente.

## Confronte o desenho

Aplique a interpretação concorrente ao mesmo caso e mostre onde seu resultado diverge. Selecione os limites relevantes à promessa: cancelamento, dado antigo, reabertura, ação em lote ou duas gravações em ordem inversa, por exemplo. Pare quando puder explicar o efeito. Para UI, reconcilie gesto, dados disponíveis, componente específico, estado e mensagem. Antes de recomendar uma nova capacidade, examine o contrato existente, quem já o consome e o efeito de estendê-lo.

Aproxime cada afirmação decisiva da sua fonte: símbolo e revisão para código mutável, decisão para intenção, ação e resultado para observação. Quando a evidência só permitir uma dedução, diga qual parte ainda carece de observação. Uma investigação pode terminar em causa desconhecida com a informação exata que falta.

## Deixe a decisão utilizável

Abra o documento com a conclusão em linguagem do domínio. Entregue as razões, o desenho e o caso que permitiria refutá-la. Se houver escolha humana, apresente as consequências concretas, sua recomendação e a pergunta também no chat. Quando a decisão estiver tomada, deixe para Build a obrigação de produto, seu responsável, o contrato afetado, os consumidores e o comportamento de aceite.

Na lousa viva, use “Entendimento integrado atual” para a conclusão e “Decisões abertas” para a escolha pendente. O QG também reconhece “Leitura de retomada” e “Índice da análise”. Atualize o texto **e seus diagramas** após pesquisa ou decisão, antes de responder. Preserve uma razão superada quando ela explicar por que um caminho foi abandonado. A mudança de promessa pertence ao PRD; a arquitetura aceita depois de Build atualiza a SPEC; a sequência já em execução é reconciliada no PLAN. Prossiga para a próxima fase somente com a autorização correspondente.
