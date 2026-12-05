# Qual número uma spec recebe depois que a anterior foi arquivada?

<!-- Exemplo preenchido do próprio Superflow. Ao escrever outra análise, substitua título, caso, diagramas, fontes e conclusão pelos do assunto. Os títulos de retomada são lidos pelo QG. -->

## Entendimento integrado atual

Uma equipe tem a spec 007 aberta, a 012 arquivada e uma minispec 900 dentro de uma entrega antiga. Ao criar a próxima entrega com o nome alpha, espera encontrar **013-alpha** no disco e no cadastro. Esse número conta a história das entregas do projeto. Arquivar conserva o lugar da 012 nessa história. A numeração interna de uma entrega pertence a outro conjunto.

### Quais pastas entram na conta?

```mermaid
flowchart TD
    R["specs/"] --> A["007-antiga"]
    R --> H["archived/ · contêiner"]
    H --> B["012-arquivada"]
    R --> S["sem-numero/ · spec com status.md"]
    S --> C["900-interna · minispec"]
    A --> N["Números ocupados do projeto: 007 e 012"]
    B --> N
    N --> D["Próximo número automático: 013"]
```

A distinção que muda o resultado é entre **um contêiner de entregas** e **uma entrega que contém trabalho interno**. Uma busca só na raiz perderia a 012 e sugeriria 008. Uma busca recursiva por qualquer prefixo encontraria a 900 e sugeriria 901. O comando examina as pastas de primeiro nível e os filhos imediatos de contêineres sem cadastro próprio. Ao reconhecer uma spec pelo prefixo ou pelo seu status, encerra aquele ramo. [Implementação de spec_numbers](../../scripts/superflow.py)

### O que acontece quando alguém pede o número antigo?

```mermaid
sequenceDiagram
    actor Pessoa
    participant CLI as Comando new
    participant Disco as Diretório de specs
    Pessoa->>CLI: Criar 012-gamma
    CLI->>Disco: Consultar números ocupados
    Disco-->>CLI: 012 pertence a archived/012-arquivada
    CLI-->>Pessoa: Número já usado, com a pasta que o ocupa
    Note over CLI,Disco: A recusa ocorre antes de criar a pasta de destino.
```

A regra se aplica quando o projeto habilita numbered_specs e o pedido é de primeiro nível. Pedir explicitamente um número livre conserva esse número. Criar uma filha, como 020-beta/filha, conserva seu caminho. Quem produz essa diferença é create_spec no comando de criação. O QG recebe o ID já decidido.

## Decisões abertas

O comportamento pedido já existe. O teste do comando cria 013-alpha, confere o ID em status.md, tenta reutilizar 012 e verifica que a pasta recusada ficou ausente. Ele também cria uma filha dentro de 020-beta. O cenário exercita chamadas sucessivas; a disputa entre duas criações simultâneas exigiria outra observação. [Caso exercitado no CLI](../../scripts/test_commands.py)

<!-- Em uma investigação longa, use “Leitura de retomada” e “Índice da análise” quando ajudarem a navegar. Para uma escolha pendente, mostre o caso que separa as opções, a recomendação e quem decide. -->
