# Pesquisa arquitetural do Analyst

Esta é uma técnica do Analyst, não uma etapa nova do Superflow. A síntese,
os diagramas, as recomendações e as decisões abertas continuam no
`ANALYST.md` do recorte. A investigação pode concluir que nada deve mudar.

## Cercar a pergunta e reconstruir o que existe

Escreva a pergunta cuja resposta permite escolher uma solução. Identifique
o contrato vigente, quem o decide e o que está fora do recorte. Parta do
caminho realmente consumido, não do nome de um módulo. Siga a causa até a
leitura final: entradas, identidade, dono, transformações, escrita, estados,
falhas, recuperação e consumidores afetados. Faça o inventário completo
das superfícies dentro desse recorte quando a decisão exigir cobertura.

Vincule cada afirmação à decisão, símbolo e revisão, teste ou observação
que a sustenta. Separe **decidido**, **implementado**, **observado**,
**hipótese** e **proposta**. Ausência de um handler ou teste não prova a
ausência do comportamento; procure o mecanismo equivalente.

## Demonstrar a lacuna e comparar soluções

Para cada achado, confronte contrato vigente, comportamento, delta e
consequência no mesmo cenário. Classifique-o como coberto, lacuna
confirmada, cobertura parcial, dúvida não comprovada, evolução opcional
ou conflito com decisão vigente. Uma dúvida não é uma tarefa de correção.

Compare preservar o que existe, corrigir no dono atual, estender o
mecanismo ou criar algo novo. Para acrescentar um estado, componente,
serviço ou caminho, demonstre a insuficiência do que já existe e o custo
da alternativa em manutenção, migração e uso. Pesquise referências
externas quando a comparação puder mudar a decisão; prefira contratos
oficiais e código original. Uma diferença externa pode inspirar uma
alternativa, mas não prova um defeito no próprio projeto.

## Provar o que pode mudar a recomendação

Escolha a menor observação que distingue as alternativas. Descreva um
caso que confirme a regra e um contraexemplo onde a proposta possa
falhar. Preserve negativas relevantes do ciclo: a mesma causa pode
afetar ocorrências diferentes, uma escrita pode ser recusada e um
leitor pode precisar preservar o estado anterior. Use diagramas para
mostrar a fronteira ou a ordem que decide o caso, não para enfeitar
uma conclusão. Prova proposta não é teste executado.

## Integrar no Analyst

No entendimento integrado, deixe a recomendação, a evidência, o menor
delta, o que permanece e como verificar. Mostre decisão material aberta
com consequência e recomendação. Uma proposta não revoga uma decisão
vigente e não autoriza Build, PLAN ou implementação.

Paralelize apenas perguntas independentes quando isso reduzir trabalho e
o ambiente permitir. Não há contagem fixa de agentes nem de relatórios.
Um autor confronta as fontes e integra o resultado. Material extenso
ou caro de reproduzir pode ficar em `research/`, referenciado na análise,
sem criar outro contrato. Antes de apresentar a recomendação, aplique a
revisão pertinente declarada pelo projeto; reaproveite parecer válido.
