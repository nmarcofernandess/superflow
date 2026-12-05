# ANALYST — tema da entrega

Este é um ponto de partida para uma lousa viva. Substitua orientações por conteúdo real; não mantenha seções vazias por obrigação.

## O caso que decide a regra

Mostre quem age, sobre qual objeto e com quais valores. Acompanhe o resultado atual e o esperado até a próxima leitura. Exemplo de granularidade: uma proposta comercial registra duas unidades a R$ 15. O preço de catálogo passa a R$ 20. Se o usuário duplicar a proposta duas vezes e atualizar o preço em apenas uma cópia, quais quantidades e preços ele reencontra nas três? Use um caso do domínio em análise e declare de onde vem o comportamento esperado.

## Leitura de retomada

Identifique o resultado do PRD, o assunto que estamos discutindo, a última conclusão e a próxima ação autorizada. Não duplique o cursor de implementação.

## Índice da análise

Liste links para os capítulos existentes e sua situação: em exploração, decidido, depende de decisão ou descartado. Novos assuntos crescem aqui sem criar outro documento automaticamente.

## Decisões abertas

Para cada questão real: por que importa, quem decide, alternativas, recomendação e qual trabalho pode continuar sem ela. Uma pergunta dirigida ao usuário precisa aparecer também no chat. Se não há decisão humana pendente, diga isso.

## Entendimento integrado atual

Explique qual regra produz o resultado do caso, quem a decide e como o dado chega a quem o usa. Se o sistema já atende ao pedido, mostre o caminho vigente e conclua aqui. Se houver uma falha ainda sem causa determinada, registre a observação que separa as hipóteses. O leitor não precisa somar versões abandonadas para entender a proposta vigente.

## Assuntos da análise

Siga o caso até o responsável por cada mudança de estado. Mostre as identidades, o ponto exato da divergência e o que acontece ao aplicar a alternativa recomendada e a descartada. Indique o limite da demonstração e a menor observação que falta. Crie apenas os capítulos úteis. Em cada um, registre realidade observada e fonte/revisão, problema/invariante, alternativas, proposta, decisão ou pendência e interfaces com os demais capítulos.

Para componentes, não apenas cite um pattern: identifique composição atual, o que falta, opções de reuso/extensão/criação, estado e eventos, consumidores atingidos e o que precisa ser mostrado ou provado. Para lifecycle, percorra criação, uso, edição, cancelamento, falha, retomada e encerramento pertinentes.

## O que a decisão entrega

Quando houver passagem para Build, identifique o comportamento acordado, o contrato que muda, os consumidores que precisam acompanhá-lo e a observação que demonstra o resultado. Diga até onde a conclusão vale.

## Decisões substituídas e razões úteis

Conserve o que impede rediscussão acidental. Identifique o que foi substituído; histórico completo fica no Git. Pesquisa externa retida é evidência datada, não uma segunda verdade de produto.
