# Metodologia Scrum

## Visão Geral

O projeto Atmos adota a **Metodologia Ágil Scrum** para gerenciar o desenvolvimento, garantindo entregas incrementais, feedback contínuo do cliente e melhoria constante do processo de trabalho da equipe.

## Estrutura do Projeto

### Divisão em Sprints
O desenvolvimento é dividido em **3 sprints** (ciclos de entrega), cada uma com duração definida e objetivos claros alinhados com o Product Backlog.

### Papéis Definidos

#### Product Owner (PO)
- **Responsabilidades:**
  - Gestão do Product Backlog
  - Interface direta com o cliente (Tecsus)
  - Definição de critérios de aceitação das User Stories
  - Priorização das funcionalidades
  - Validação das entregas
  
#### Scrum Master
- **Responsabilidades:**
  - Garantir aplicação correta do Scrum
  - Coordenar o time de desenvolvimento
  - Facilitar cerimônias (Daily, Planning, Review, Retrospective)
  - Manter documentação do projeto atualizada
  - Remover impedimentos da equipe

#### Scrum Team (Desenvolvedores)
- **Responsabilidades:**
  - Implementar funcionalidades planejadas
  - Desenvolver testes (unitários e integração)
  - Revisar código de outros membros
  - Estimar esforço das tasks
  - Participar ativamente de todas as cerimônias

## Cerimônias Scrum

### Sprint Planning
- **Quando:** Início de cada sprint
- **Duração:** 2-4 horas
- **Participantes:** Todo o time
- **Objetivo:** 
  - Definir o Sprint Backlog a partir do Product Backlog
  - Detalhar User Stories em tasks técnicas
  - Estimar esforço das tasks
  - Distribuir responsabilidades entre membros

### Daily Scrum (Stand-up)
- **Quando:** Diariamente
- **Duração:** 15 minutos
- **Participantes:** Todo o time
- **Formato:**
  - O que fiz ontem?
  - O que farei hoje?
  - Tenho algum impedimento?

### Sprint Review
- **Quando:** Final de cada sprint
- **Duração:** 1-2 horas
- **Participantes:** Time + Cliente
- **Objetivo:**
  - Demonstrar funcionalidades concluídas
  - Coletar feedback do cliente
  - Validar critérios de aceitação
  - Atualizar Product Backlog conforme necessário

### Sprint Retrospective
- **Quando:** Após a Sprint Review
- **Duração:** 1 hora
- **Participantes:** Time interno (sem cliente)
- **Objetivo:**
  - Analisar eficácia e eficiência da equipe
  - Identificar o que funcionou bem
  - Identificar pontos de melhoria
  - Definir ações concretas de melhoria

## Gestão do Backlog

### Product Backlog
- **Definição:** Documento aprovado pelo cliente com todos os requisitos do projeto
- **Responsável:** Product Owner
- **Conteúdo:**
  - Requisitos Funcionais (RFN)
  - Requisitos Não Funcionais (RNF)
  - User Stories priorizadas
  - Critérios de aceitação

### Sprint Backlog
- **Definição:** Subconjunto do Product Backlog selecionado para a sprint
- **Responsável:** Scrum Team (com orientação do PO)
- **Conteúdo:**
  - User Stories da sprint
  - Tasks técnicas detalhadas
  - Estimativas de esforço
  - Responsáveis por cada task

## Ferramenta de Gestão

### Jira
- **Uso:** Gestão de tarefas, prazos e status
- **Recursos utilizados:**
  - Board Scrum com colunas (To Do, In Progress, Review, Done)
  - Épicos para agrupamento de funcionalidades
  - User Stories vinculadas a requisitos
  - Tasks vinculadas a User Stories
  - Sprint Planning e burndown charts
  - Dashboards de métricas (CFR, MTTR, etc.)

## Definição de Pronto (DoD - Definition of Done)

Uma tarefa é considerada **pronta** quando:

1. ✅ Código implementado e revisado
2. ✅ Testes unitários escritos e passando
3. ✅ Testes de integração escritos e passando (quando aplicável)
4. ✅ Code review aprovado por pelo menos 2 membros
5. ✅ Documentação atualizada
6. ✅ Build passando no CI/CD
7. ✅ Merge realizado na branch develop
8. ✅ Critérios de aceitação validados

## Fluxo de Trabalho

### 1. Planejamento do Projeto
- PO desenvolve Product Backlog com cliente
- PO descreve critérios de aceitação de cada User Story
- Definição do **main tester** responsável pelas tasks de teste
- Configuração de ferramentas (Jira, GitHub, CI/CD)

### 2. Planejamento da Sprint
- PO e main tester definem funcionalidades prioritárias
- Criação de tasks de desenvolvimento e teste
- Vinculação de tasks dependentes no Jira
- Estimativa e distribuição de tasks

### 3. Execução da Sprint
- Desenvolvedores trabalham nas tasks atribuídas
- Daily Scrum para sincronização
- Code reviews constantes
- Testes contínuos (unitários e integração)
- Atualização de status no Jira

### 4. Entrega e Validação
- Sprint Review com demonstração ao cliente
- Coleta de feedback
- Sprint Retrospective interna
- Atualização do Product Backlog
- Preparação para próxima sprint

## Métricas Acompanhadas

- **Velocity:** Pontos entregues por sprint
- **Burndown:** Progresso diário da sprint
- **CFR (Change Failure Rate):** Taxa de falhas em mudanças
- **MTTR (Mean Time to Repair):** Tempo médio de correção
- **Deployment Frequency:** Frequência de deploys

## Comunicação

- **Daily:** Stand-up diário de 15 minutos
- **Slack/Teams:** Comunicação assíncrona do dia a dia
- **Jira:** Centralização de comentários técnicos nas tasks
- **GitHub:** Code reviews e discussões técnicas nos PRs
