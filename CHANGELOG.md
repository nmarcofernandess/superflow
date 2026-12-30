# Changelog

## 0.23.0

- O ticket mora num lugar só, o que as orientações do projeto declaram: um quadro, sem cópia no repositório, ou, sem declaração, a pasta própria de antes.
- Pedido que já é a instrução inteira se faz direto, sem ticket.
- Ticket que vira spec entrega os passos ao plano e guarda o link e os resultados que o dono confere, sem segunda lista de passos.
- Passo é marcado quando termina, e fechar inclui reler o ticket inteiro e corrigir o que deixou de ser verdade.
- O template da SPEC recomenda dizer, para cada peça da tela, o componente canônico e se o atual já o usa corretamente.

## 0.22.0

- O ticket ganha pasta própria: `specs/<spec dona>/tickets/<slug>/`, ou `specs/tickets/<slug>/` sem spec dona, com `TICKET.md` publicado sozinho antes da execução. O quadro do projeto passa a só apontar para a pasta, e a pasta fica fora do feed e do QG.
- O ticket é uma entrega com um dono e aceite próprio: não vira plano de outra entrega, não reabre entrega fechada e substitui a minispec só quando o trabalho é pequeno e decidido.
- Prova separada em Verificação (parte do pronto) e Gesto para o dono. O `proof.html` existe só quando há gesto a aceitar e abre com o aceite e a Entrega copiados no momento do proof. Entregue no destino, gesto mostrado e aceito são estados distintos.
- Fechar, contrato de estado e orquestrar registram as mesmas regras: proof é o gesto mostrado ao dono, a mãe com minispecs organiza e não guarda plano de execução das filhas, um executor vai do começo à Entrega e o encaminhamento leva só o que o repositório não sabe.

## 0.21.0

- Nova receita ticket para pendências delimitadas que precisam chegar ao fim sem pasta de spec. O ticket vive no quadro que o projeto declara, resume PRD, Analyst, status, plano e proof, e separa Critérios de aceite, Definition of Done e Entrega (`shipar`, `devolver` ou `investigar`). Quem orquestra manda o ticket, nunca um passo, e o resultado é sucesso com recibos ou falha com a menor decisão que destrava.
- O bloco `## Execução` do status aceita `- Entrega:`, escolhida junto com o Método e validada pela CLI.

## 0.20.0

- O Analyst incorpora pesquisa arquitetural aprofundada e a aciona pela pergunta, sem plugin externo nem um segundo relatório obrigatório. A síntese fica no Analyst e a proposta passa pela revisão declarada no projeto.

## 0.19.0

- Antes de executar uma etapa, a skill lê as orientações que o projeto declara para agentes (como `AGENTS.md`) e as segue no que tocar a etapa, sem copiá-las para os artefatos da spec.

## 0.18.0

- O template passa a ser neutro. A skill deriva as regras, as entidades e os diagramas da investigação concreta.

## 0.17.0

- O Analyst entrega modelos Mermaid preenchidos. O template demonstra a numeração de specs com uma árvore de pertencimento e a sequência de recusa de um número ocupado.

## 0.16.0

- O Analyst demonstra a regra com um caso concreto, acompanha identidades e estados até a releitura e compara alternativas pelo efeito no mesmo caso. A lousa distingue comportamento observado, resultado esperado e limites de verificação.

## 0.15.0

- `new` numera specs de primeiro nível quando o projeto declara `"numbered_specs": true` em `.superflow/config.json`: próximo número de três dígitos, contando contêineres como `archived/`; número já usado é recusado; minispecs aninhadas ficam sem número.
- `new` informa o ID final em `ID:`.
- Sem a chave, o slug continua livre e nada muda para quem não numera.

## 0.14.0 — candidata (não publicada)

- Analyst vivo, pesquisa integrada e perguntas materiais visíveis na conversa.
- Build/SPEC consolidada, sem omitir decisões de composição, estado e lifecycle.
- PLAN.md nativo Superpowers com sequência textual, baldes e identidade estável para retrofit.
- Ledger e método identificados; plan.json legado preservado com seleção explícita.
- QG detalhado opt-in, cinco abas, mantendo feed v4 e status-only padrão.
- Fontes adicionais entram no fingerprint e recebem fronteiras de paths, tamanho e privacidade.
- Nenhum scheduler, CI ou executor novo no consumidor. Release/tag e instalações ainda não publicados.


## 0.12.3

- Include Chromium integration tests in local release validation, with repository-owned Playwright development setup.

## 0.12.2

- Clarify default local output paths and consumer-defined public feed URLs, with consistent feed/runtime examples.

## 0.12.1

- Report missing HTML publication destinations without blocking existing outputs or changing configuration.
- Report updated and missing destination counts, including when only feed/runtime were published.

## 0.12.0

- Portable snapshots and runtime in every generated QG, with optional HTTP refresh.
- Retain the latest valid view on network failure and preserve search/drawer state during updates.
- Optional refresh intervals and project-configured HTML publication destinations.

## 0.11.0

- Shared QG component with an HTTP feed and per-host ID selection.
- Feed publishes data and runtime; offline exports reuse the same component.
- Refresh multiple HTML components while preserving host content and scopes.

## 0.10.3

- Discover the same seven skills in Cursor through `.cursor-plugin` marketplace and plugin manifests.

## 0.10.2

- Report spec and status diagnostics as advisory output while preserving operational failure signaling.
- Allow independent spec creation with ID and destination collision protection.

## 0.10.1

- QG embutível com `qg --embed`: mesmo layout e dados do standalone, isolados por Shadow DOM, preservando a navegação do HTML hospedeiro.

## 0.10.0

- Require a human summary in status and new; project specs through feed v4.
- Preserve neutral relations with inverse navigation; keep task dependencies local to plans.
- Validate optional SPEC and plan independently with check spec.
- Show expanded minispec families, status dots and full narratives in the QG.
- Align skills and playbooks around conditional artifacts and canonical product ownership.
- Remove the personal installer and retired historical artifacts.

Breaking: existing status files need summary; replace spec dependencies with semantic relations and move active conditions into the narrative. The CLI no longer accepts check ready, proof_cmd or ship_cmd.

## 0.9.3 — 2026-09-14

- Impede o shell e as abas do QG de ampliarem a página em viewports estreitos.

## 0.9.2 — 2026-09-14

- Mantém as minispecs visíveis no acordeão quando a busca encontra a spec principal.

## 0.9.1 — 2026-09-14

- Corrige o upgrade de instalações antigas removendo os dois templates abolidos
  `analysis.md` e `technical_blueprint.md` antes de validar o staging.

## 0.9.0 — 2026-09-13

### Breaking changes

- Reduz o plugin a sete skills, cinco receitas, três contratos e quatro templates.
- Substitui o formato e os comandos anteriores por `new`, `check status`, `check ready`, `feed` e `qg`.
- Remove o runtime de campanha, WARLOG, roteamento por orçamento, plano executável e logs obrigatórios.
- Reduz `status.md` a estado binário e narrativa completa; o QG lê somente esse arquivo.
- Mostra specs e minispecs em famílias expansíveis e abre a narrativa em drawer.

### Distribution

- Adiciona `@superflow/runtime` privado para consumidores Node instalarem o runtime Python por Git pinado.
- O pacote não executa scripts de instalação e não migra repositórios consumidores automaticamente.
- Python 3.9 ou superior continua pré-requisito explícito para o runtime.

## Histórico

As versões até `0.8.0` permanecem disponíveis para consumidores que ainda usam o contrato anterior. Elas não descrevem a superfície do Superflow 0.9.0.
