# 📘 Garantia de qualidade (QA)

## 🏁 Introdução — Objetivo da Área de QA

A área de **Garantia de Qualidade (QA)** tem como principal objetivo assegurar a **excelência do produto**, tanto no que diz respeito à **qualidade técnica do código** quanto à eficiência e **consistência dos processos de desenvolvimento e operação**. A QA atua na prevenção de defeitos, garantindo que problemas sejam identificados e corrigidos antes de impactar o usuário final e otimizando os fluxos de trabalho para um desenvolvimento contínuo e ágil.

Além disso, a **integração com o processo de DevOps** é fundamental para o sucesso da QA, pois alinha o trabalho de desenvolvimento com os ciclos de entrega contínua e automação de testes, integrando feedback rápido e controles de qualidade durante todo o ciclo de vida do software. O objetivo do processo de **DevOps** em conjunto com a QA é garantir que a **qualidade do código** seja verificada em tempo real, através de pipelines de **CI/CD**, com **testes automatizados** sendo executados a cada nova entrega, enquanto os **processos** de integração, deploy e monitoramento são otimizados para reduzir o tempo de inatividade e aumentar a confiabilidade do produto.


## 1. Cerimonias do Scrum 

| Indicador (critério de sucesso) | Status (Sim/Não) |
| --- | --- |
| Todos os requisitos funcionais identificados estão representados em pelo menos uma User Story no Product Backlog. | Sim |
| As User Stories estão escritas majoritariamente no formato “Como…, quero…, para…”. | Sim |
| Todas as User Stories possuem campos de **Rank** e **Prioridade** preenchidos. | Sim |
| Cada User Story possui **Valor de Negócio** explícito e compreensível. | Sim |
| Todas as User Stories elegíveis para planejamento possuem estimativa de esforço (Story Points ou horas). | Sim |
| O Product Backlog foi revisado e atualizado pelo menos uma vez nesta Sprint. | Sim |
| As User Stories no topo do backlog (candidatas à próxima Sprint) atendem ao DoR definido pelo time. | Sim |
| As User Stories da Sprint foram decompostas em tarefas com duração prevista **menor que 1 semana**. | Sim |
| A relação entre itens planejados e itens concluídos ficou em um intervalo saudável (nem subplanejamento, nem sobrecarga). | Sim |
| A capacidade planejada do time está coerente com a velocidade histórica (não muito acima, nem muito abaixo). | Sim |
| O Product Backlog e Sprint Backlog foram criados/atualizados **antes do início da Sprint**. | Sim |
| Existe um documento ou checklist de **DoR** acessível a todo o time. | Sim |
| Nenhuma User Story entrou na Sprint sem cumprir todos os itens do DoR | Sim |
| Todas as User Stories concluídas nesta Sprint passaram pelo checklist de **DoD**. | Sim |
| Não houve volume crítico de itens reabertos após marcados como “Done” por falhas de critério de aceitação ou testes. | Sim |
| Sprint Review ser realizada ao final de cada Sprint. | Sim |
| Uma Sprint Retrospective foi realizada após a Sprint Review (ou até o fim da Sprint). | Sim |
| A maioria dos membros do time participou ativamente da Retrospective (ou deixou contribuições registradas). | Sim |
| Foram identificados e registrados pontos positivos e dificuldades encontradas na Sprint. | Sim |
| O modelo de avaliação de desempenho (**PACER**) foi aplicado conforme o combinado (no ciclo/Sprint planejado). | Sim |


## 2. Wireframe / Protótipo

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Cobertura de fluxos principais | **≥ 90% dos fluxos de negócio críticos** possuem tela/fluxo representado em wireframe ou protótipo. |
| Validação com cliente | **≥ 1 sessão de validação de protótipo por Sprint**, com feedback registrado e ações associadas. |
| Alinhamento com equipe | **100% das Sprints com novas telas** devem ter um **walkthrough de protótipo com a equipe** antes do desenvolvimento. |
| Aderência ao protótipo | Em Sprint Review, **nº de divergências entre sistema entregue e protótipo ≤ 15% por Sprint**. |
| Responsividade planejada | **100% das telas** são prototipadas para atuar em **desktop + mobile**. |
| Reincidência de ajustes de UI | **≤ 10% dos itens reabertos** por problemas de layout/UX que já estavam definidos no protótipo. |
| Completude do Wireframe (Lo-Fi) | **100% dos fluxos críticos do produto** devem estar representados em wireframe de baixa fidelidade (Lo-Fi) antes do início do projeto. |
| Completação do protótipo de alta fidelidade (Hi-Fi) | **100% das telas** da Sprint em **protótipo de alta fidelidade** (Hi-Fi) precisam estar finalizadas **antes** do início da Sprint. |
| Conclusão do protótipo de alta fidelidade antes da Sprint | **100% das telas** da Sprint a iniciar devem ter o **protótipo de alta fidelidade pronto** |


## 3. Estrutura de Branches, Commits e PR (Git Flow)

| Indicador (critério de sucesso) | Status (Sim/Não) |
| --- | --- |
| Novas funcionalidades devem ser desenvolvidas em novas branch com nome `AT-N°-feature*`. | Sim |
| Sem commits diretos em `main` ou `develop`, todos devem ser feitos via PR/MR. | Sim |
| Commits seguem o padrão definido de `AT-N° tipo: descrição`. | Sim |
| PRs precisam referenciar o ID de tarefa/issue no título ou descrição do PR. | Sim |
| PRs precisam usar o template e ser preenchido corretamente | Sim |
| Tempo médio entre criação da branch de feature e merge em `develop` ≤ 14 dias. | Sim |
| PRs só são mergeados com ≥ 2 revisores atribuídos e ambos aprovarem. | Sim |
| Média de ciclos de “Changes Requested” por PR ≤ 3. | Sim |
| Tempo médio entre abertura do PR e primeiro review ≤ 3 dias úteis. | Sim |
| **Hotfix** deve ser desenvolvido em uma branch `hotfix/*`, baseada em `release` e mergeada de volta em `release` e `develop`. | Sim |
| **Release** deve ser desenvolvido em uma branch `release`, baseada em `develop`, e mergeada em `main`. | Sim |
| **Integração na main** deve ser feita apenas após a revisão completa do ciclo na `release` para garantir que o código de produção esteja estável. | Sim |
| **Tagging de versões**: Todo merge para `main` deve ser acompanhado de uma tag de versão com o formato `vX.X`. | Sim |
| **Rebase** é utilizado nas branches de feature antes de um merge em `develop` para evitar histórico poluído. | Sim |

## 4. Padrões de Código

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Arquitetura | **90 % do Código seguindo a Arquitetura Baseada em Componentes**, garantindo alto reuso e manutenibilidade. |
| Duplicação de código | Índice de duplicação **≤ 10%** em módulos principais. |
| Complexidade ciclomática | **Nenhuma função/método com complexidade > 10** sem justificativa/documentação. |
| PRs reprovados por padrão de código | **Máximo de 30% de PRs reprovados exclusivamente por violação de padrão de código**, com tendência de queda ao longo das Sprints. |
| Nomeação clara de variáveis e funções | **Variáveis e funções precisam ter nomes autoexplicativos** |
| Comentários claros e necessários | **Funções/métodos devem ter comentários** explicando o que fazem, quando o comportamento não for autoexplicativo. |
| Validação de entradas | **Todas entradas de dados** (parâmetros, formulários, etc.) devem ser validadas antes de serem processadas, evitando exceções inesperadas. |
| Tratamento de erros | **Todas as falhas/erros esperados** devem ser tratados de maneira adequada (ex.: com `try/catch`, `if/else`, ou retornos de erro amigáveis ao usuário). |
| Testes automatizados | **100% das funções críticas** devem ter testes automatizados cobrindo os casos principais e de falha. |
| Ordenação e organização do código | **O código** deve ser organizado em **módulos, classes e funções** de forma lógica e clara, dividindo as responsabilidades. |

---

## 5. Testes Unitários e Integrados

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Testes unitários por tarefa | **90% de tarefas de código devem ter novos testes ou atualização de testes**. |
| Cobertura de testes (API) | **Cobertura global de código do backend ≥ 80%**. |
| Cobertura de testes (Web) | **Cobertura global de código do frontend ≥ 70%**. |
| Execução automática de testes | **100% dos PRs** disparam pipeline de testes automatizados; PRs não podem ser mergeados se pipeline falhar. |
| MTTR (Mean Time To Recovery) | MTTR = **tempo médio entre abertura e resolução dos incidentes de produção ≤ 72 horas**, por mês. |
| Toda tarefa precisa ter teste unitário | **100% das tarefas de desenvolvimento devem incluir pelo menos um teste unitário**, aprovado para que o PR seja aceito. |
| Estrutura de pastas para testes | Testes unitários devem ser criados na pasta `/tests/unit` e testes integrados na pasta `/tests/integration`. |
| Desenvolvimento e revisão de testes unitários | O desenvolvedor **deve entregar um teste unitário** válido para a nova feature junto com a task, e o revisor **deve verificar** se o teste é de valor e cobre o comportamento da feature. |
| Manutenção de testes em PR | Quando a feature quebra um teste anteriormente funcional, é dever do desenvolvedor **resolver o erro no teste** antes de entregar a task. |
| Testes integrados devem ser testados localmente | **Todos os testes integrados** devem ser testados localmente antes de serem enviados para a origin, garantindo que funcionem no ambiente de desenvolvimento. |
| Dados de teste | Os dados necessários para os testes **devem ser gerados por fixtures/scripts** que populam o banco de dados de teste com dados fictícios e **devem ser excluídos ao final da execução**, independentemente do resultado. |
| Critérios de sucesso e falha | **Critérios de sucesso (geral):** retorno da API esperado (formato correto, status condizente com a operação); banco de dados atualizado corretamente (registro inserido, evento registrado). |

## 6. Ambiente de Produção

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Automação de deploy | **≥ 90% dos deploys** ocorrem via pipeline automatizado (CI/CD), não de forma manual. |
| Incidentes em produção | **Nº de incidentes críticos em produção ≤ 2 por mês**. |
| Sucesso de deploy | **95% de deploys bem-sucedidos (sem rollback)**. |
| Configurações seguras | **100% dos segredos (tokens, senhas, keys)** armazenados em **secrets/variáveis de ambiente**; **0 segredos versionados em código**. |
| Tempo de deploy | **Tempo médio de execução do pipeline de deploy ≤ 30 minutos** (da tag/merge à aplicação no ambiente). |


## 7. Processo (Fluxo de Trabalho e Alocação de Tarefas)

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| SLA To Do → In Progress | **Tarefas que saem de “To Do” para “In Progress” em ≤ 3 dias úteis**. |
| SLA In Progress → PR | **Tarefas que geram PR em ≤ 7 dias corridos após irem para “In Progress”**. |
| SLA Abertura PR → 1º Review | **PRs que recebem primeiro review em ≤ 3 dias úteis**. |
| Throughput por Sprint | Tendência de **itens concluídos por Sprint estável ou crescente**, com variação ≤ 20% entre Sprints (desconsiderando Sprints atípicas). |
| Taxa de trabalho ativo | (Tempo de trabalho ativo / tempo total da Sprint) ≈ **80%**, monitorado por relatos em Daily/controle de tempo. |

---

<details>
  <summary>Resultados Sprint 1</summary>

  | Chave da Task | Responsável | Story Points | Pendente ⮕ Em andamento | Em andamento ⮕ PR | PR ⮕ Concluído | Em andamento ⮕ Concluído |
  | --- | --- | --- | --- | --- | --- | --- |
  | AT-2 | Guilherme Benedito | 1 | 0d 13h 15m | 0d 13h 17m | 1d 11h 20m | 2d 0h 38m |
  | AT-3 | André Salerno | 2 | 10d 1h 50m | 5d 11h 7m | 3d 3h 52m | 8d 14h 59m |
  | AT-4 | Gustavo Muraoka | 2 | 8d 2h 21m | 12d 8h 28m | 0d 2h 1m | 12d 10h 29m |
  | AT-5 | Brenno Lyrio | 2 | 13d 10h 10m | 1d 23h 34m | 0d 15h 18m | 2d 14h 52m |
  | AT-6 | Gustavo Muraoka | 1 | 14d 2h 39m | 4d 10h 38m | 0d 3h 27m | 4d 14h 5m |
  | AT-8 | Guilherme Benedito | 1 | 2d 13h 57m | 1d 18h 15m | 3d 20h 23m | 5d 14h 39m |
  | AT-9 | Brenno Lyrio | 2 | 2d 9h 51m | - | - | 15d 17h 41m |
  | AT-11 | Karen Gonçalves | 2 | 8d 3h 7m | 1d 12h 48m | 2d 15h 37m | 4d 4h 26m |
  | AT-12 | Karen Gonçalves | 1 | 3d 12h 41m | 1d 20h 8m | 2d 20h 0m | 4d 16h 8m |
  | AT-13 | Sarah Batagioti | 2 | 10d 0h 40m | 7d 2h 44m | 1d 13h 2m | 8d 15h 46m |
  | AT-15 | Brenno Lyrio | 2 | 2d 9h 50m | 10d 22h 24m | 2d 18h 28m | 13d 16h 52m |
  | AT-17 | Arthur Johannes | 2 | 4d 3h 40m | 11d 11h 13m | 0d 10h 23m | 11d 21h 36m |
  | AT-18 | Guilherme Benedito | 1 | 1d 2h 24m | 0d 0h 7m | 7d 7h 34m | 7d 7h 41m |
  | AT-19 | Arthur Johannes | 2 | 15d 15h 3m | 3d 13h 31m | 0d 6h 29m | 3d 20h 1m |
  | AT-20 | Arthur Johannes | 3 | 15d 14h 58m | 3d 13h 37m | 0d 6h 29m | 3d 20h 6m |
  | AT-22 | André Salerno | 3 | 6d 14h 57m | 4d 21h 52m | 7d 3h 30m | 12d 1h 22m |
  | AT-24 | Sarah Batagioti | 2 | 0d 2h 58m | 16d 0h 39m | 2d 12h 56m | 18d 13h 35m |
  | AT-25 | Guilherme Benedito | - | 14d 14h 37m | 0d 11h 38m | 3d 12h 48m | 4d 0h 26m |
  | AT-26 | Guilherme Benedito | - | 14d 12h 30m | 0d 13h 40m | 0d 1h 41m | 0d 15h 21m |
  | AT-27 | Guilherme Benedito | - | 10d 13h 48m | 0d 10h 57m | 4d 2h 42m | 4d 13h 40m |

</details>

---

<details>
  <summary>Resultados Sprint 2</summary>

  | Chave da Task | Responsável | Story Points | Pendente ⮕ Em andamento | Em andamento ⮕ PR | PR ⮕ Concluído | Em andamento ⮕ Concluído |
  | --- | --- | --- | --- | --- | --- | --- |
  | AT-32 | Guilherme Dias Martinez | 8 | 0d 0h 36m | 6d 13h 38m | 0d 21h 48m | 7d 11h 26m |
  | AT-33 | André Luís Salerno | 2 | 0d 0h 41m | 6d 9h 34m | 2d 17h 3m | 9d 2h 37m |
  | AT-34 | André Luís Salerno | 3 | 0d 0h 51m | 6d 9h 27m | 0d 18h 35m | 7d 4h 2m |
  | AT-35 | André Luís Salerno | 2 | 0d 14h 34m | 3d 21h 36m | 4d 12h 11m | 8d 9h 47m |
  | AT-36 | Sarah Montuani Batagioti | 2 | 0d 3h 16m | 4d 20h 39m | 7d 15h 32m | 12d 12h 11m |
  | AT-37 | Brenno Lyrio | 3 | 0d 3h 38m | 3d 19h 17m | 1d 13h 43m | 5d 8h 60m |
  | AT-38 | Brenno Lyrio | 5 | 0d 3h 43m | 5d 21h 28m | 1d 13h 42m | 7d 11h 10m |
  | AT-39 | André Luís Salerno | 2 | 0d 3h 54m | 5d 21h 17m | 1d 21h 51m | 7d 19h 8m |
  | AT-40 | Sarah Montuani Batagioti | 3 | 0d 3h 16m | 4d 20h 39m | 7d 15h 32m | 12d 12h 11m |
  | AT-41 | André Luís Salerno | 2 | 0d 3h 26m | 7d 5h 1m | 2d 17h 17m | 9d 22h 18m |
  | AT-42 | André Luís Salerno | 5 | 0d 3h 31m | 7d 4h 49m | 2d 18h 31m | 9d 23h 20m |
  | AT-44 | Brenno Lyrio | 2 | 16d 3h 19m | 1d 15h 23m | 0d 13h 3m | 2d 4h 26m |
  | AT-45 | Brenno Lyrio | 2 | 0d 14h 33m | 2d 3h 8m | 4d 16h 9m | 6d 19h 17m |
  | AT-46 | Arthur Johannes | 3 | 1d 15h 6m | 8d 6h 57m | 1d 4h 41m | 9d 11h 38m |

</details>

---

## 8. Documentação no GitHub

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Presença de artefatos obrigatórios | **Deve ter todos itens obrigatórios** (título do projeto, membros, descrição do desafio, backlog, pasta docs) presentes no repositório. |
| Atualização por Sprint | **Documentação atualizada pelo menos 1 vez por Sprint**, com registro de data/versão. |
| Manual de instalação | **Manual de instalação testado** ao menos 1 vez por alguém que não participou diretamente da configuração, sem falhas críticas. |
| Manual do usuário | **Cobertura de ≥ 90% dos fluxos principais** no manual do usuário (login, ações principais, relatórios). |
| Links válidos | **Todos os links do README e docs** verificados como válidos (sem 404) a cada Release. |
| Tempo de desatualização | **Tempo máximo entre mudança relevante no sistema e atualização correspondente na documentação ≤ 1 Sprint**. |

