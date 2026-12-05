---
name: analyst
description: Use ao começar ou retomar a exploração de uma entrega, quando uma resposta do usuário ou nova pesquisa precisar ser integrada ao entendimento técnico e às decisões abertas.
---

# Analyst vivo

Analyst é investigação e conversa persistente, não apenas a ação de produzir um relatório. Aplique o mesmo método no primeiro turno, nas respostas do usuário, nos retornos de pesquisadores e depois de compactação.

## Entrada e memória

Leia PRD/status e o Analyst existente. Numa nova entrega ativa, mantenha um `ANALYST.md` por recorte coeso, com [esta anatomia](../../assets/templates/ANALYST.md). Índice, questões abertas e entendimento integrado ficam no topo. Componentes, dados e fluxos relacionados crescem como capítulos da mesma lousa, não como Analysts mestres/filhos por reflexo.

Uma ideia guardada para depois não autoriza investigação. Um plano já aprovado não precisa repetir Analyst. Correção avulsa delimitada pode usar análise curta sem criar um pacote novo.

## Demonstre o comportamento

Abra com um caso que o dono do produto reconheça. Dê nomes aos participantes e valores aos dados que distinguem os resultados. Percorra a ação até o que a pessoa encontra ao voltar. Quando a mudança afeta várias entidades, mostre o antes e o depois de cada uma. Identifique o que o sistema faz hoje e o resultado pretendido.

Explique por que o resultado acontece. Siga o caminho efetivamente usado pelo consumidor até quem decide, grava e relê. Mostre qual identidade atravessa cada fronteira, onde a regra já funciona, onde se perde e como isso aparece no caso de abertura. Ancore as afirmações decisivas em fontes recuperáveis e identifique a revisão examinada. Escolha o desenho que esclarece a dúvida: tabela para estados, sequência para ordem temporal, relações para identidade. Uma explicação curta pode demonstrar uma regra simples.

Compare as alternativas aplicando o mesmo caso a cada uma. Procure o contraexemplo que muda a recomendação. Quando a promessa depende de concorrência, percorra as ordens relevantes de gravação; quando depende de persistência, inclua a releitura; quando depende de composição, mostre o gesto e o estado visível. Delimite onde a demonstração deixa de valer e qual observação resolveria a incerteza. Diferencie resultado esperado por arquitetura, comportamento observado e decisão ainda proposta.

Antes de encerrar, releia como quem vai julgar a proposta. O leitor consegue prever o resultado do caso, explicar o mecanismo, reconhecer uma alternativa que falha e dizer qual evidência mudaria a conclusão? Complete o elo ausente na própria análise. Ao retomar, preserve a demonstração e atualize os trechos atingidos pela nova decisão.

## Investigue a pergunta que muda a decisão

**Ideia em formação.** Descubra quem enfrenta a dificuldade, o que tenta fazer hoje e o que passaria a conseguir. Extraia do exemplo a regra que permanece quando os valores mudam. Se houver duas interpretações plausíveis, construa o menor caso em que elas produzem resultados diferentes. Mostre a consequência e peça ao dono do produto somente a escolha que lhe pertence.

**Sistema existente.** Comece pela entrada real. Siga a identidade, a forma do dado recebido e a condição que decide o resultado até o consumidor. Confira se o sistema já cumpre a promessa. Se cumpre, indique onde e encerre. Quando faltar uma capacidade, localize o primeiro responsável capaz de expressar a regra. Identifique o que pode ser configurado ou estendido e quem mais depende desse contrato. Em interface, ligue o dado ao componente, ao gesto, à mensagem e ao estado que a pessoa encontra.

**Falha de causa incerta.** Registre o sintoma observado e procure o primeiro ponto em que o resultado diverge do contrato. Se duas causas explicarem o mesmo sintoma, diga qual observação as distingue. Faça a menor verificação autorizada que responda à dúvida. Com evidência insuficiente, deixe a causa em aberto e delimite o que ainda é possível decidir.

## Transforme a investigação em uma decisão utilizável

Escreva uma conclusão que conecte a necessidade da pessoa, a obrigação do sistema e a consequência da escolha. Se uma descoberta no dado inviabilizar uma interação, revise a proposta inteira que dependia dele. Registre o motivo de abandonar uma hipótese quando ele evitar que a próxima pessoa repita a investigação.

Para Build, deixe explícitos a regra acordada, os responsáveis, o contrato entre eles, os consumidores afetados e o comportamento que permitirá aceitar a entrega. Resolva o que as fontes alcançam. Uma decisão de produto fica aberta com alternativas e recomendação; uma incerteza técnica fica com a evidência que falta e seu impacto. O Build consolida a SPEC e o Plan organiza a execução.

Em uma entrega ativa, persista os achados e as mudanças de entendimento antes de responder. No chat, dê a conclusão em linguagem do domínio, a decisão humana que realmente falta e o próximo passo autorizado. Perguntas materiais precisam chegar à conversa.

## Research e integração

Use pesquisadores somente quando houver benefício e capacidade real; um escritor integra seus resultados na lousa. Research separado é opcional: preserve inventário, experimento caro ou evidência extensa com fonte/revisão/método/limites. Essa fotografia não vira outro contrato vivo a atualizar a cada edição. Pesquisa curta pode ser destilada diretamente no Analyst com paths/símbolos recuperáveis.

Uma decisão aceita que muda a promessa atualiza PRD. Uma alteração arquitetural aceita após Build reconcilia a região da SPEC; uma proposta nova ainda em debate não a revoga. Mudou sequência em execução: reconciliar PLAN e ruling pertinente. Status recebe mudança de autorização, direção ou handoff, não cópias de toda a análise.

## Saída

Quando a análise estiver madura, apresente o desenho e eventuais limites. Havendo autorização para consolidar, Build passa as decisões a limpo na SPEC. Não avance automaticamente para Build/Plan/código se o pedido era debater. Nenhum teto de linhas justifica omitir uma decisão material.
