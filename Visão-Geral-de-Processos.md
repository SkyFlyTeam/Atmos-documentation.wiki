# Visão Geral de Processos

Este documento apresenta uma visão consolidada de todos os processos adotados no desenvolvimento do projeto Atmos, integrando metodologia, versionamento e fluxo de trabalho.

<img src = "https://github.com/SkyFlyTeam/Atmos-documentation/blob/main/docs/img/Processos.png?raw=true">

---

## 📋 Estrutura de Processos

O desenvolvimento do Atmos é organizado em três pilares fundamentais:

1. **Metodologia Ágil (Scrum)**
2. **Controle de Versão (Semantic Versioning)**
3. **Fluxo de Desenvolvimento (Git Flow)**

---

## 🔄 1. Metodologia Scrum

### Ciclo de Desenvolvimento

O projeto é dividido em **3 sprints** com entregas incrementais.

#### Papéis Definidos

- **Product Owner (PO):** Responsável pelo produto e interface com o cliente
- **Scrum Master:** Garante aplicação do Scrum, coordena o time e mantém documentação
- **Scrum Team:** Desenvolvedores responsáveis pela implementação

#### Cerimônias

| Cerimônia | Quando | Duração | Objetivo |
|-----------|--------|---------|----------|
| **Sprint Planning** | Início da sprint | 2-4h | Definir Sprint Backlog e distribuir tasks |
| **Daily Scrum** | Diariamente | 10min | Sincronizar progresso e identificar impedimentos |
| **Sprint Review** | Final da sprint | 1-2h | Demonstrar entregas e coletar feedback |
| **Sprint Retrospective** | Após Review | 1h | Analisar eficácia da equipe e definir melhorias |

📌 **Detalhes completos:** [[Metodologia Scrum]]

---

## 📦 2. Gestão de Backlog

### Product Backlog
- Documento aprovado pelo cliente
- Contém todos os requisitos (RFN e RNF)
- Priorizado pelo Product Owner
- Base para planejamento das sprints

### Sprint Backlog
- Subconjunto do Product Backlog
- Selecionado para a sprint atual
- Detalhado em tasks técnicas
- Gerenciado no Jira

### Fluxo de Priorização
```
Product Backlog → Sprint Planning → Sprint Backlog → Tasks → Desenvolvimento
```

---

## 🏷️ 3. Controle de Versão

### Versionamento Semântico (`x.y.z`)

- **`x` (Major):** Mudanças que quebram compatibilidade
- **`y` (Minor):** Novas funcionalidades compatíveis
- **`z` (Patch):** Correções e ajustes menores

### Exemplos
- `1.2.5` → `1.2.6` (correção de bug)
- `1.2.6` → `1.3.0` (nova funcionalidade)
- `1.3.2` → `2.0.0` (mudança incompatível)

📌 **Detalhes completos:** [[Controle de Versão]]

---

## 🌳 4. Estratégia de Branches

### Branches Principais

```
main (produção) ← release (preparação) ← develop (desenvolvimento)
```

### Branches de Feature
- Criadas a partir de `develop`
- Padrão: `AT-[ID]-descricao-curta`
- Deletadas após merge

### Fluxo de Integração
1. **Feature → Develop:** Desenvolvimento e testes iniciais
2. **Develop → Release:** Preparação e validação
3. **Release → Main:** Deploy em produção

📌 **Detalhes completos:** [[Fluxo de Desenvolvimento]]

---

## ✅ 5. Definição de Pronto (DoD)

Uma tarefa é considerada **pronta** quando:

- ✅ Código implementado e revisado
- ✅ Testes unitários escritos e passando (≥ 80% backend, ≥ 70% frontend)
- ✅ Testes de integração escritos e passando (quando aplicável)
- ✅ Code review aprovado por pelo menos 2 membros
- ✅ Documentação atualizada
- ✅ Build passando no CI/CD
- ✅ Merge realizado na branch develop
- ✅ Critérios de aceitação validados

---

## 🔍 6. Code Review

### Critérios de Revisão

- **Lógica de negócio:** Implementação correta dos requisitos
- **Testes:** Cobertura adequada e testes relevantes
- **Padrões:** Seguir convenções de código da equipe
- **Performance:** Identificar possíveis gargalos
- **Segurança:** Validar inputs e proteger dados sensíveis

### Processo
1. Desenvolvedor abre PR com template preenchido
2. Pelo menos 2 revisores analisam o código
3. Revisores comentam sugestões e aprovações
4. Desenvolvedor responde e ajusta conforme necessário
5. Após 2 aprovações, merge é liberado

---

## 🚀 7. Deploy Automático (CI/CD)

### Pipeline GitHub Actions

O processo de deploy é totalmente automatizado:

```
Push/Merge → GitHub Actions → Build & Test → Deploy AWS
```

### Ambientes

| Ambiente | Branch | Trigger | Validações |
|----------|--------|---------|------------|
| **Desenvolvimento** | `develop` | Push/Merge | Testes unitários + Lint |
| **Staging** | `release` | Merge para release | Todos os testes + Build |
| **Produção** | `main` | Merge para main | Validação final + Deploy |

### Rollback Automático
- Detecta falhas em testes pós-deploy
- Health check com 3 tentativas
- Rollback se taxa de erro > 10%

📌 **Detalhes completos:** [[Guia de Deploy]]

---

## 📊 8. Ferramentas de Gestão

### Jira
- Board Scrum com colunas (To Do, In Progress, Review, Done)
- Épicos para agrupamento de funcionalidades
- User Stories vinculadas a requisitos
- Tasks vinculadas a User Stories
- Dashboards de métricas

### GitHub
- Repositórios de código
- Pull Requests e code review
- GitHub Actions para CI/CD
- Issues para bugs e melhorias

### Documentação
- Wiki do GitHub para documentação técnica
- Swagger para documentação de API
- README para guias de início rápido

---

## 🎯 9. Métricas de Processo

### Métricas Acompanhadas

| Métrica | Meta | Descrição |
|---------|------|-----------|
| **Velocity** | Crescente | Pontos entregues por sprint |
| **CFR (Change Failure Rate)** | ≤ 10% | Taxa de falhas em mudanças |
| **MTTR** | ≤ 72h | Tempo médio de correção |
| **Deploy Frequency** | ≥ 1/semana | Frequência de deploys |
| **Code Review Time** | ≤ 24h | Tempo médio de revisão |

📌 **Métricas de qualidade:** [[Garantia de Qualidade]]

---

## 🔗 10. Rastreabilidade Completa

O processo garante rastreabilidade end-to-end:

```
Cliente → RFN → User Story → Task (Jira) → Branch → Commits → PR → Merge → Deploy → Release
```

### Exemplo Prático
1. **Cliente** solicita funcionalidade
2. **PO** cria **User Story** baseada em **RFN**
3. **Team** detalha em **Task no Jira**
4. **Dev** cria **branch** `AT-15-autenticacao-jwt`
5. **Dev** faz **commits** `AT-15 feat: ...`
6. **Dev** abre **PR** `AT-15 implementação de autenticação JWT`
7. **Team** revisa e **aprova**
8. **Merge** em `develop` → `release` → `main`
9. **Deploy automático** via GitHub Actions
10. **Release** `v1.3.0` com release notes

---

## 📚 Documentação Relacionada

- **[[Metodologia Scrum]]** - Detalhes sobre cerimônias, papéis e gestão de backlog
- **[[Controle de Versão]]** - Versionamento semântico e política de releases
- **[[Fluxo de Desenvolvimento]]** - Padrões de branches, commits e PRs
- **[[Garantia de Qualidade]]** - Métricas, SLIs, SLOs e ferramentas de QA
- **[[Guia de Deploy]]** - CI/CD, ambientes e operações


## 🛠️ Documentos Produzidos

## 📊 Value Proposition Canvas

O diagrama abaixo ilustra a proposta de valor do Atmos, mostrando como o produto atende às necessidades e dores dos clientes:

<img src="https://github.com/SkyFlyTeam/Atmos-documentation/blob/main/docs/img/Value%20Proposition%20Canvas%20-%20Atmos.png?raw=true" alt="Value Proposition Canvas - Atmos">

### Entendendo o Canvas

**🎯 Perfil do Cliente (lado direito):**
- **Ganhos:** Benefícios que os clientes desejam obter
- **Tarefas:** Atividades que precisam realizar
- **Dores:** Problemas e frustrações que enfrentam

**💡 Proposta de Valor (lado esquerdo):**
- **Criadores de Ganho:** Como o produto gera valor
- **Produto & Serviço:** O que oferecemos
- **Alívio de Dores:** Como resolvemos os problemas

---

Esta estrutura integrada garante qualidade, previsibilidade e eficiência em todo o ciclo de desenvolvimento do projeto Atmos.
