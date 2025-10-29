# 📘 Quality Assurance (QA)

## 🏁 Introdução — Objetivo da Área de QA
A área de **Quality Assurance (QA)** tem como objetivo **prevenir defeitos**, **medir a saúde do produto** e **automatizar verificações** para que problemas sejam detectados **antes** de afetar o usuário. Em nosso projeto (estações ESP32 → **Mosquitto/MQTT** → **Python Ingestor** → **MongoDB** → Processador → **PostgreSQL** → **Backend/Frontend**), o QA garante que:
1) **O código** é íntegro, legível, seguro e testado;  
2) **Os processos** (build/test/deploy) são previsíveis e repetíveis;  
3) **O produto/dados** (estações, ingestão, pipelines, bancos) mantém **disponibilidade, latência, integridade e completude**;  
4) **As métricas** são **coletadas automaticamente** e **inspecionáveis** em dashboards/alertas para **decisão rápida**.


## 🧱 Stack (resumo)
- **Backend:** Node.js + TypeScript
- **Frontend:** React
- **Ingestão:** Python consumindo **Mosquitto (MQTT)**
- **Bancos:** **MongoDB** (dados brutos) e **PostgreSQL** (dados tratados)
- **Organização:** **Jira** (board de tarefas, prazos e status)
- **Automação mínima:** **GitHub Actions** para lint + testes + cobertura; relatório simples de métricas



## 🎯 O que vamos medir (SLIs) e metas (SLOs) com justificativa
> **SLI** = indicador medido. **SLO** = meta para o SLI.

| SLI (o que medimos) | SLO (meta) | Por quê (justificativa objetiva) |
|---|---|---|
| **Cobertura de testes — API** | **≥ 80%** | Rotas e regras do backend são o núcleo; 80% dá boa confiança sem travar o time. |
| **Cobertura de testes — Web** | **≥ 70%** | Componentes mudam com frequência; 70% cobre fluxos principais sem excesso de mocks. |
| **Cobertura de testes — Ingestor (Python)** | **≥ 75%** | Ingestão é crítica; 75% foca nas partes que podem derrubar dados. |
| **Duplicação de código** | **≤ 3%** | Evita bugs “gêmeos” e facilita manutenção com pouco esforço. |
| **CFR (Change Failure Rate)** | **≤ 10%** | Tolerável para equipe pequena; incentiva revisão e testes básicos antes do deploy. |
| **MTTR (tempo médio de reparo)** | **≤ 72h** | Sem plantão; 72h é realista para identificar e corrigir. |
| **Deployment Frequency (main/staging)** | **≥ 1/semana** | Ritmo compatível com sprints semanais e feedback contínuo. |
| **Latência ingestão p95 (publish → Mongo)** | **≤ 2s** | “Quase tempo real” para dashboards e alertas simples. |
| **Perda de mensagens** | **≤ 0,1%** | Rede pode falhar; margem pequena com retries. |
| **Atraso Mongo → Postgres p95** | **≤ 60s** | Lote curto mantém dados sincronizados sem sobrecarregar. |
| **Completude de série (por sensor/dia)** | **≥ 98%** | Aceita pequenas indisponibilidades sem comprometer análise. |
| **Uptime do ingestor (mês)** | **≥ 99,0%** | Factível com reinício automático e monitor leve. |

> **Observação:** A **implementação dos testes** (unitários e integrados) é de outra parte do projeto; aqui definimos **apenas as metas** que serão cobradas nos relatórios de QA.


## 🔎 Ferramentas para Métricas (e por que escolhemos)

| Área | Ferramenta | Por que ela | Automação no CI/CD |
|---|---|---|---|
| **Cobertura de testes** | **Relatórios nativos** (Jest `lcov.info`, Pytest `coverage.xml`) | Já estão no ecossistema; **gratuito** e simples. | GitHub Actions publica cobertura no **job summary** e gera **badge** (opcional: Codecov para visual). |
| **Qualidade de código** | **ESLint/Prettier** (JS/TS) e **Ruff/Black/mypy** (Python) | Pegam erros triviais e padronizam estilo **sem custo**. | Rodam em todos os PRs; falhas **quebram o build**. |
| **Duplicação simples** | **SonarQube Community (opcional)** | Mede duplicação/complexidade num lugar só; **free** self-host. | Step de scan no Actions; gera “Quality Gate” simples. |
| **Processo (CFR, MTTR, Deploy/semana)** | **Jira** | A equipe já usa; dashboards prontos. | (Opcional) GitHub Actions agenda script que lê a API do Jira e atualiza um `.md` com os números. |
| **Produto (latência, perda, atraso, completude, uptime)** | **Script Python “Metrics Collector”** | Um único script mede tudo via MongoDB/Mosquitto/Postgres; **controle total** sem instalar stack pesada. | **Actions agendado (cron)** executa o script, salva CSV/JSON como artefato e atualiza uma tabela `.md` de métricas. |

> Ideia central: **GitHub Actions + relatórios nativos + um script de coleta** já cobrem 90% do que precisamos **sem infraestrutura extra**.

## 🔄 Rotina de Governança de Qualidade
- **Daily:** checar painéis (builds, falhas, ingestão, alertas ativos).  
- **Weekly:** revisar SLOs violados; criar/fechar issues no Jira com causa-raiz e ação preventiva.  
- **Por Sprint:** ajustar alvos, priorizar hotspots (Sonar), manter dívida técnica sob controle.

## ✅ Por que estas ferramentas são ideais

* **GitHub Actions**: já está no repositório, é gratuito e permite **automatizar por pipeline** (lint, testes, cobertura e cron para coleta de métricas) usando **secrets** sem infra extra.
* **Relatórios nativos (Jest/Pytest)**: entregam **cobertura** out-of-the-box; números fáceis de publicar no summary do Actions ou em um **badge** (opcional: **Codecov** para visual).
* **ESLint/Prettier (JS/TS) e Ruff/Black/mypy (Python)**: padronizam e evitam erros triviais **sem custo**; rodam em todo PR e **quebram o build** quando necessário.
* **Jira**: a equipe já usa; serve para organizar tarefas e extrair métricas de **processo** (CFR, MTTR, deploy/semana) via API, que o Actions pode **atualizar automaticamente** em um `.md`.
* **Script Python “Metrics Collector”**: mede **latência, perda, atraso, completude e uptime** consumindo **MongoDB, PostgreSQL e Mosquitto `$SYS`**; roda em **cron do Actions**, gera **CSV/JSON** e atualiza a tabela de métricas sem precisar subir Prometheus/Grafana.
* **SonarQube Community**: agrega **duplicação/complexidade** em um único scan **free** com “quality gate” simples no CI.

