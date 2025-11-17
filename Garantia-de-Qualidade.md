# 📘 Garantia de qualidade (QA)

## 🏁 Introdução — Objetivo da Área de QA
A área de **Garantia de qualidade (QA)** tem como objetivo **prevenir defeitos**, **medir a saúde do produto** e **automatizar verificações** para que problemas sejam detectados **antes** de afetar o usuário.

**Com os testes implementados (unitários, integrados e de sistema), o QA garante que:**
1) **O código** é confiável: regras de negócio e validações essenciais passam em testes **unitários**;  
2) **A integração** entre componentes funciona: **APIs, bancos (MongoDB/PostgreSQL) e ingestor** trocam dados corretamente em **testes de integração**;  
3) **Os fluxos críticos do produto** funcionam ponta a ponta: da publicação no **MQTT (Mosquitto)** até a exibição no **Frontend**, comprovado por **testes de sistema/E2E**;  
4) **A qualidade é visível e mensurável**: cobertura de testes e métricas de processo são acompanhadas no pipeline (**GitHub Actions**) e no **Jira**, permitindo **decisões rápidas** e ações corretivas.

---

## 1. Product Backlog

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Cobertura de requisitos funcionais | **% de requisitos mapeados em User Stories = 100%** (todos os requisitos funcionais identificados aparecem em pelo menos uma US). |
| Qualidade da estrutura das User Stories | **% de US no formato padrão** (“Como…, quero…, para…”) **≥ 95%**, verificado a cada revisão de backlog. |
| Priorização por valor de negócio | **% de US com Rank e Prioridade preenchidos = 100%**; itens com maior valor de negócio aparecem no top 20% do backlog (verificado por PO + P2). |
| Valor de negócio explícito | **% de US com campo “Valor de Negócio” preenchido ≥ 95%**, com descrição clara (ex.: redução de tempo, aumento de receita, mitigação de risco). |
| Estimativa de esforço | **% de US com estimativa (Story Points ou horas) = 100%** antes de entrarem em qualquer Sprint. |
| Validação com Parceiro Acadêmico | **≥ 1 sessão de validação formal por Release**, com ata ou comentário registrado (evidência em ferramenta ou documento). |
| Atualização do backlog | **Backlog revisado ≥ 1 vez por Sprint**; “idade” de itens de alta prioridade sem revisão ≤ 2 Sprints. |
| US prontas para planejamento | **% de US do topo do backlog que atendem ao DoR ≥ 90%** antes do Sprint Planning. |

---

## 2. Sprint Backlog

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Planejamento antecipado | **Data de criação/atualização do Sprint Backlog ≥ 24h antes do início da Sprint**. |
| Alinhamento com prioridade | **≥ 80% da capacidade da Sprint ocupada por US de alta prioridade (topo do Product Backlog)**. |
| Itens com DoR cumprido | **% de US da Sprint que cumprem 100% do DoR = 100%**. Nenhum item entra “meio pronto”. |
| Tamanho das tarefas | **% de tarefas com duração estimada < 8h ≥ 95%**. |
| Precisão do planejamento | **Itens concluídos / Itens planejados da Sprint entre 80% e 120%**, evitando sub ou superplanejamento crônico. |
| Capacidade vs. velocidade | Diferença entre **capacidade planejada** e **velocidade histórica** ≤ 20%. |
| Itens extras (previsão) | **% do esforço em itens “extras/forecast” ≤ 30%** da capacidade total da Sprint. |

---

## 3. Wireframe / Protótipo

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Cobertura de fluxos principais | **≥ 90% dos fluxos de negócio críticos** possuem tela/fluxo representado em wireframe ou protótipo. |
| Validação com cliente | **≥ 1 sessão de validação de protótipo por Release**, com feedback registrado e ações associadas. |
| Alinhamento com equipe | **100% das Sprints com novas telas** devem ter um **walkthrough de protótipo com a equipe** antes do desenvolvimento. |
| Aderência ao protótipo | Em Sprint Review, **nº de divergências críticas entre sistema entregue e protótipo ≤ 3 por Sprint**. |
| Responsividade planejada | **100% das telas-chave** possuem indicação de comportamento em **desktop + mobile** (ou justificativa de não responsividade). |
| Reincidência de ajustes de UI | **≤ 10% dos itens reabertos** por problemas de layout/UX que já estavam definidos no protótipo. |

---

## 4. Definition of Ready (DoR) / Definition of Done (DoD)

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Aderência ao DoR | **% de US em Sprint que cumprem todos os itens do DoR = 100%** (não existem exceções sem justificativa explícita). |
| Exceções ao DoR | **Nº de exceções ao DoR por Sprint = 0** (ou ≤ 1, desde que justificadas e aprovadas pelo PO + Master). |
| Aderência ao DoD | **% de itens concluídos com checklist DoD totalmente marcado ≥ 95%**. |
| Itens reabertos pós-“Done” | **% de itens reabertos após marcados como “Done” ≤ 5%** por Sprint (indicador de DoD bem definido). |
| Revisão de DoR/DoD | **Revisão dos documentos de DoR/DoD pelo menos 1 vez a cada 2 Sprints**, com registro de versão. |

---

## 5. Estrutura de Branches e Commits (Git Flow)

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Uso de branches de feature | **% de novas funcionalidades desenvolvidas em `feature/*` ≥ 95%**. |
| Merges diretos em main/develop | **Nº de commits diretos em `main` ou `develop` = 0**, todos via PR/MR. |
| Padrão de commits | **≥ 90% dos commits** seguem o padrão definido (ex.: Conventional Commits com tipo + ID da issue). |
| PRs vinculados a tarefas | **% de PRs que referenciam ID de tarefa/issue ≥ 95%**. |
| Lead time de branch | Tempo médio entre **criação da branch `feature/*` e merge em `develop` ≤ 7 dias**. |
| Commits granulares | **% de PRs com < 20 arquivos modificados ≥ 80%**, evitando PRs gigantes e difíceis de revisar. |

---

## 6. Padrões de Código

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Arquitetura | **90 % do Código seguindo a Arquitetura Baseada em Componentes**, garantindo alto reuso e manutenibilidade. |
| Duplicação de código | Índice de duplicação (ferramenta como Sonar) **≤ 5%** em módulos principais. |
| Complexidade ciclomática | **Nenhuma função/método com complexidade > 10** sem justificativa/documentação. |
| PRs reprovados por padrão de código | **% de PRs reprovados exclusivamente por violação de padrão de código ≤ 20%**, com tendência de queda ao longo das Sprints. |
| Responsividade das principais telas | **100% das telas classificadas como “críticas” (login, dashboards principais, fluxo de compra/ação principal)** funcionam em ao menos 2 breakpoints (ex.: mobile e desktop) sem bugs visuais graves. |

---

## 7. Testes Unitários, Integrados e Métricas Operacionais

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Testes unitários por tarefa | **% de tarefas de código com novos testes ou atualização de testes ≥ 90%**. |
| Cobertura de testes (API) | **Cobertura global de código do backend ≥ 80%**, medido por ferramenta (ex.: Jest, JUnit + Sonar). |
| Cobertura de testes (Web) | **Cobertura global de código do frontend ≥ 70%**, medido por ferramenta de testes (ex.: Jest, Vitest, Cypress, etc.). |
| Execução automática de testes | **100% dos PRs** disparam pipeline de testes automatizados; PRs não podem ser mergeados se pipeline falhar. |
| Change Failure Rate (CFR) | CFR = **(nº de deploys que geraram incidente / nº total de deploys) ≤ 10%**, medido por mês. |
| MTTR (Mean Time To Recovery) | MTTR = **tempo médio entre abertura e resolução dos incidentes de produção ≤ 72 horas**, por mês. |
| Frequência de deploy | **Deploy para produção/homologação ≥ 1 vez por semana**, média móvel em 4 semanas. |
| Uptime de serviços críticos | **Uptime do Ingestor (ou serviço crítico) ≥ 99%** no mês (métricas de monitoramento). |
| Testes integrados/end-to-end | **≥ 1 fluxo de negócio crítico** (o principal) coberto por testes integrados/E2E até a metade do projeto; **≥ 3 fluxos críticos** cobertos até o final. |

---

## 8. Requisitos para Pull Request (PR)

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Uso de template de PR | **% de PRs abertos usando o template padrão = 100%**. |
| PRs com 2 revisores | **% de PRs com ≥ 2 revisores atribuídos ≥ 95%**. |
| PRs com checklist preenchido | **% de PRs com checklist de validação (incluindo testes) totalmente marcado ≥ 95%**. |
| PRs com testes executados | **% de PRs em que o autor marca explicitamente “testes executados” = 100%** (e pipeline confirma). |
| Ciclos de Changes Requested | **Média de ciclos de “Changes Requested” por PR ≤ 3**, acima disso acende alerta de refinamento/comunicação. |
| Tempo de review | **Tempo médio entre abertura do PR e primeiro review ≤ 3 dias úteis**; **tempo até merge ≤ 7 dias**. |
| PRs sem revisão | **Nº de PRs mergeados sem revisão = 0**. |

---

## 9. Ambiente de Produção

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Automação de deploy | **≥ 90% dos deploys** ocorrem via pipeline automatizado (CI/CD), não de forma manual. |
| Incidentes em produção | **Nº de incidentes críticos em produção ≤ 2 por mês** (ajustar à realidade do projeto). |
| Sucesso de deploy | **% de deploys bem-sucedidos (sem rollback) ≥ 95%**. |
| Configurações seguras | **100% dos segredos (tokens, senhas, keys)** armazenados em **secrets/variáveis de ambiente**; **0 segredos versionados em código**. |
| Tempo de deploy | **Tempo médio de execução do pipeline de deploy ≤ 30 minutos** (da tag/merge à aplicação no ambiente). |
| Testes em produção/homologação | **100% dos deploys** executam smoke tests pós-deploy (automáticos ou manuais). |

---

## 10. Sprint Review

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Realização da Review | **% de Sprints com Sprint Review realizada = 100%**. |
| Participação do Parceiro Acadêmico | **Parceiro Acadêmico presente em ≥ 70% das Sprint Reviews** ou recebe gravação/resumo em 100% dos casos. |
| Demonstração dos itens da Meta | **≥ 90% das User Stories ligadas à Meta da Sprint** demonstradas em ambiente funcional. |
| Feedback registrado | **100% das Reviews** geram registro de feedback (positivo, negativo, sugestões) em ata, issue ou documento. |
| Ajuste de backlog pós-Review | **≥ 1 ação de ajuste de backlog** (repriorização, inclusão/remoção de US) registrada a partir de feedback da Review ao longo do projeto. |

---

## 11. Sprint Retrospective

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Realização da Retrospective | **% de Sprints com Retrospective realizada = 100%**. |
| Ações de melhoria definidas | **Nº médio de ações de melhoria por Sprint entre 1 e 3**, evitando tanto ausência quanto excesso de ações. |
| Execução das ações | **% de ações de melhoria concluídas na Sprint seguinte ≥ 70%**. |
| Aplicação do PACER | **100% dos membros avaliados via PACER** pelo menos 1 vez por ciclo de avaliação (ex.: a cada 2 Sprints). |
| Participação da equipe | **≥ 90% dos membros** presentes nas Retrospectives (ou com contribuição assíncrona registrada). |

---

## 12. Processo (Fluxo de Trabalho e Alocação de Tarefas)

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| SLA To Do → In Progress | **% de tarefas que saem de “To Do” para “In Progress” em ≤ 3 dias úteis ≥ 90%**. |
| SLA In Progress → PR | **% de tarefas que geram PR em ≤ 7 dias corridos após irem para “In Progress” ≥ 90%**. |
| SLA Abertura PR → 1º Review | **% de PRs que recebem primeiro review em ≤ 3 dias úteis ≥ 90%**. |
| Throughput por Sprint | Tendência de **itens concluídos por Sprint estável ou crescente**, com variação ≤ 20% entre Sprints (desconsiderando Sprints atípicas). |
| Taxa de trabalho ativo | (Tempo de trabalho ativo / tempo total da Sprint) ≈ **80%**, monitorado por relatos em Daily/controle de tempo. |
| Violação de WIP | **% de dias em que algum membro possui > 1 tarefa em progresso ≤ 20%**. |
| Burndown atualizado | **% de dias úteis da Sprint com burndown atualizado ≥ 90%**. |
| Bloqueios registrados | **100% dos bloqueios relevantes** registrados no quadro (flag “blocked”) com responsável e ação definida. |

### Sprint 1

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

### Sprint 2 

| Chave da Task | Responsável                | Story Points | Pendente ⮕ Em andamento | Em andamento ⮕ PR | PR ⮕ Concluído | Em andamento ⮕ Concluído |
| ---           | ---                        | ---          | ---                     | ---               | ---            | ---                       |
| AT-32         | Guilherme Dias Martinez    | 8            | 0d 0h 36m               | 6d 13h 38m        | 0d 21h 48m     | 7d 11h 26m                |
| AT-33         | André Luís Salerno         | 2            | 0d 0h 41m               | 6d 9h 34m         | 2d 17h 3m      | 9d 2h 37m                 |
| AT-34         | André Luís Salerno         | 3            | 0d 0h 51m               | 6d 9h 27m         | 0d 18h 35m     | 7d 4h 2m                  |
| AT-35         | André Luís Salerno         | 2            | 0d 14h 34m              | 3d 21h 36m        | 4d 12h 11m     | 8d 9h 47m                 |
| AT-36         | Sarah Montuani Batagioti   | 2            | 0d 3h 16m               | 4d 20h 39m        | 7d 15h 32m     | 12d 12h 11m               |
| AT-37         | Brenno Lyrio               | 3            | 0d 3h 38m               | 3d 19h 17m        | 1d 13h 43m     | 5d 8h 60m                 |
| AT-38         | Brenno Lyrio               | 5            | 0d 3h 43m               | 5d 21h 28m        | 1d 13h 42m     | 7d 11h 10m                |
| AT-39         | André Luís Salerno         | 2            | 0d 3h 54m               | 5d 21h 17m        | 1d 21h 51m     | 7d 19h 8m                 |
| AT-40         | Sarah Montuani Batagioti   | 3            | 0d 3h 16m               | 4d 20h 39m        | 7d 15h 32m     | 12d 12h 11m               |
| AT-41         | André Luís Salerno         | 2            | 0d 3h 26m               | 7d 5h 1m          | 2d 17h 17m     | 9d 22h 18m                |
| AT-42         | André Luís Salerno         | 5            | 0d 3h 31m               | 7d 4h 49m         | 2d 18h 31m     | 9d 23h 20m                |
| AT-44         | Brenno Lyrio               | 2            | 16d 3h 19m              | 1d 15h 23m        | 0d 13h 3m      | 2d 4h 26m                 |
| AT-45         | Brenno Lyrio               | 2            | 0d 14h 33m              | 2d 3h 8m          | 4d 16h 9m      | 6d 19h 17m                |
| AT-46         | Arthur Johannes            | 3            | 1d 15h 6m               | 8d 6h 57m         | 1d 4h 41m      | 9d 11h 38m                |

---

## 13. Documentação no GitHub

| Indicador | Resultado esperado (métrica de qualidade) |
| --- | --- |
| Presença de artefatos obrigatórios | **100% dos itens obrigatórios** (título do projeto, membros, descrição do desafio, backlog, pasta docs) presentes no repositório. |
| Atualização por Sprint | **Documentação atualizada pelo menos 1 vez por Sprint**, com registro de data/versão. |
| Manual de instalação | **Manual de instalação testado** ao menos 1 vez por alguém que não participou diretamente da configuração, sem falhas críticas. |
| Manual do usuário | **Cobertura de ≥ 80% dos fluxos principais** no manual do usuário (login, ações principais, relatórios). |
| Links válidos | **≥ 95% dos links do README e docs** verificados como válidos (sem 404) a cada Release. |
| Tempo de desatualização | **Tempo máximo entre mudança relevante no sistema e atualização correspondente na documentação ≤ 1 Sprint**. |

