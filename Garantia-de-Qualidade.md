# 📘 Quality Assurance (QA)

## 🏁 Introdução — Objetivo da Área de QA
A área de **Quality Assurance (QA)** tem como objetivo **prevenir defeitos**, **medir a saúde do produto** e **automatizar verificações** para que problemas sejam detectados **antes** de afetar o usuário.

**Com os testes implementados (unitários, integrados e de sistema), o QA garante que:**
1) **O código** é confiável: regras de negócio e validações essenciais passam em testes **unitários**;  
2) **A integração** entre componentes funciona: **APIs, bancos (MongoDB/PostgreSQL) e ingestor** trocam dados corretamente em **testes de integração**;  
3) **Os fluxos críticos do produto** funcionam ponta a ponta: da publicação no **MQTT (Mosquitto)** até a exibição no **Frontend**, comprovado por **testes de sistema/E2E**;  
4) **A qualidade é visível e mensurável**: cobertura de testes e métricas de processo são acompanhadas no pipeline (**GitHub Actions**) e no **Jira**, permitindo **decisões rápidas** e ações corretivas.

## 💎 Sobre Qualidade de Código

| Indicador | O que é: | Como deve ser: | Resultado esperado: | Por que (racional da meta): |
|---|---|---|---|---|
| **Coverage (Cobertura)** | Percentual de linhas cobertas pelos testes (consolidado). | Enviar relatório de cobertura (Jest/nyc) no CI. | **≥ 66%** no projeto (ou no *New Code*). | Dá segurança a refatorações e reduz regressões com custo aceitável num projeto semestral. |
| **Coverage on New Code** | Cobertura apenas do código novo/modificado no período (leak). | Definir *New Code* (por data ou branch) e exigir cobertura. | **≥ 80%** no *New Code*. | Mantém padrão alto no que entra agora, evitando “dívida futura”. |
| **Bugs** | Achados que indicam defeitos reais (confiabilidade). | Quality Gate proibindo Bugs **≥ Major**. | **0 Bugs Major+**. | Evita falhas críticas percebidas pelo usuário. |
| **Vulnerabilities** | Achados de segurança (Security). | Quality Gate proibindo Vulnerabilities **≥ Major**. | **0 Vulnerabilities Major+**. | Reduz risco de incidentes de segurança. |
| **Security Hotspots** | Trechos que exigem revisão manual de segurança. | Revisar e resolver hotspots dentro da sprint. | **100% revisados** no período. | Garante *due diligence* mínima em segurança. |
| **Code Smells** | Problemas de manutenibilidade classificados por severidade. | Bloquear **Critical** no PR; criar tarefas para **Major**. | **0 Critical**, **Major < 20**. | Evita acumular dívida que encarece futuras entregas. |
| **Duplications (%)** | Percentual de código duplicado. | Quality Gate com limite máximo. | **< 3%**. | Minimiza inconsistências e reduz manutenção. |
| **Complexity / Cognitive Complexity** | Medida de complexidade do fluxo de controle e compreensão. | Monitorar média por arquivo/módulo e *top offenders*. | **Média ≤ 10** por arquivo crítico. | Código simples é mais testável e menos propenso a bugs. |
| **Maintainability Rating** | Nota (A–E) baseada em dívida técnica (smells). | Quality Gate exigindo **A**. | **A**. | Mantém saúde do código visível e padronizada. |
| **Reliability Rating** | Nota (A–E) baseada em Bugs. | Quality Gate exigindo **A**. | **A**. | Foco contínuo na ausência de defeitos conhecidos. |
| **Security Rating** | Nota (A–E) baseada em Vulnerabilities. | Quality Gate exigindo **A**. | **A**. | Padrão mínimo de segurança para release. |
| **Technical Debt** | Esforço estimado para corrigir smells (em horas/dias). | Acompanhar tendência e queimar *Critical* por sprint. | Tendência **decrescente**. | Mantém o produto sustentável no médio prazo. |
| **Debt Ratio** | Dívida técnica / esforço de desenvolvimento. | Quality Gate com teto. | **≤ 5%**. | Mantém dívida proporcional e sob controle. |
| **Quality Gate Status** | Resultado da política (gate) aplicada ao projeto/PR. | Gate obrigatório no PR e na *main*. | **Pass** para poder mergear. | Centraliza os critérios e automatiza a decisão de qualidade. |

### 🎯 Por que escolhemos o SonarQube 
Escolhemos o SonarQube porque, entre tantas ferramentas, é uma das poucas que unem governança real de qualidade com praticidade no dia a dia: ele aplica quality gates que bloqueiam o merge quando critérios objetivos não são atendidos (cobertura, duplicação, severidades), decora o PR com o diagnóstico direto onde a decisão acontece, foca em New Code para promover melhoria contínua sem paralisar o legado e oferece um painel único que consolida bugs, vulnerabilidades, security hotspots, code smells, duplicações, complexidade, ratings (A–E) e dívida técnica. Além disso, integra-se naturalmente ao CI/CD, funciona bem em monorepos e múltiplas linguagens, permite ajustar perfis de regras ao contexto do time e entrega um ROI alto: é simples de adotar, reduz discussões subjetivas em revisão e eleva o nível de qualidade de forma consistente e mensurável.

## 💎 Sobre Qualidade de Processos

| Indicador | O que é: | Como deve ser: | Resultado esperado: | Por que (racional da meta): |
|---|---|---|---|---|
| **Automação de Build, Testes e Deploy** | Pipeline que compila, testa (unit/integrado/sistema) e faz deploy quando há mudanças. | **Testes:** a cada commit na **develop/main**. **Deploy:** a cada commit na **main**. | Pipeline no **GitHub Actions** ativo e **passando** conforme regras. | Automatização reduz erros manuais, dá feedback rápido e cria histórico de qualidade. |
| **Documentação Contínua** | Atualização de RF/RNF e artefatos técnicos ao longo do desenvolvimento. | Atualizar doc a cada merge significativo; publicar versões (Pages/S3). | RFs/RNFs **sempre atualizados**. | Documentação viva reduz retrabalho e desalinhamento com stakeholders. |
| **Escalabilidade de Processos** | Manter qualidade e produtividade com aumento de demanda. | Monitorar tempos e bugs antes/depois de picos. | **Baixa degradação**; se subir, **registrar e agir**. | Detecta cedo gargalos e evita acumular dívida técnica. |
| **Gestão Visual de Tarefas – SCRUM** | Kanban/Scrum com etapas claras (To Do, In Progress, Done). | **Jira** com tasks organizadas e alinhadas à sprint. | Quadro atualizado e refletindo a realidade do time. | Transparência operacional e priorização eficaz sem adicionar novas ferramentas. |
| **Cycle Time** | Tempo de **In Progress** → **Done**. | Medir pelo histórico de status no Jira (Control Chart). | Mediana **≤ 3 dias** (histórias “M”). | Indica eficiência de execução e remoção de bloqueios. |
| **Lead Time for Changes** | **Primeiro commit** → **produção**. | Timestamps do GitHub + evento de deploy. | Mediana **≤ 2 dias** (hotfix **≤ 4h**). | Reflete a velocidade de valor entregue ao usuário. |
| **Tempo em revisão (PR Review Time)** | Abertura do PR → 1º approve. | Timestamps do PR no GitHub. | Mediana **≤ 8h úteis**. | Reduz “fila” de revisão e acelera merges seguros. |
| **Tempo até começar (Queue/Wait)** | “To Do” → “In Progress”. | Timestamps de mudança de status no Jira. | Mediana **≤ 2 dias**. | Garante que priorização vira execução de fato. |
| **Throughput** | Itens concluídos por semana/sprint. | Relatórios Jira (Created vs Resolved, Done). | Tendência **estável/crescente**. | Estima capacidade e ajuda a planejar sprints realistas. |
| **Flow Efficiency** | (Tempo de trabalho ativo) / (Tempo total). | Marcação de “bloqueado” + timestamps no Jira. | **≥ 35%** (subindo 5 p.p./mês). | Expõe ociosidade e filas; orienta melhorias de processo. |
| **Changes Requested Count (CRC)** | Nº de reviews com **CHANGES_REQUESTED** em um PR. | Workflow registra contagem por PR e etiqueta quando > 0. | Mediana **≤ 1** por PR. | Alto CRC indica retrabalho; melhorar checklists, descrição e testes locais. |

> **Notas:**  
> - As metas de cobertura e métricas são acompanhadas pelo QA; a **implementação dos testes** é responsabilidade das respectivas equipes (backend, frontend e ingestor).  
> - O pipeline no **GitHub Actions** registra cobertura e resultados; o **Jira** subsidia métricas de processo (CFR/MTTR).
