# 🌦️ Atmos - Sistema de Coleta de Dados de Estações Meteorológicas

> **Monitoramento meteorológico inteligente para prevenção de acidentes e proteção da população**

---

## 📖 Sobre o Projeto

Bem-vindo à documentação oficial do **Atmos**, um sistema completo de monitoramento meteorológico desenvolvido em parceria com a **Tecsus** para a cidade de São José dos Campos.

### 🎯 O Problema

Nos tempos atuais, acidentes relacionados a condições meteorológicas (como deslizamentos de terra, inundações etc.) têm se tornado cada vez mais frequentes. Como consequência, **áreas mais carentes da região de São José dos Campos sofrem de forma mais intensa** com essas situações e, o mais grave: **não possuem nenhum tipo de aviso ou alerta** em casos de incidentes dessa magnitude.

### 💡 A Solução

O **Atmos** é uma aplicação web moderna e responsiva, capaz de:
- 🌡️ **Monitorar** o clima e as condições do solo em tempo real
- 📡 **Coletar** dados de estações meteorológicas distribuídas pela cidade
- ⚠️ **Enviar alertas** automáticos em situações de risco
- 🛡️ **Prevenir acidentes** e proteger a população
- 📊 **Gerar insights** através de dashboards interativas
- 📚 **Educar** estudantes sobre meteorologia

---

## 📚 Navegue pela Documentação

### 💡 Produto
Entenda o que o Atmos faz e como funciona:
- **[[Visão do Produto]]** - Objetivos, público-alvo e principais funcionalidades
- **[[Requisitos]]** - Requisitos funcionais, não funcionais e backlog priorizado
- **[[Arquitetura do Sistema]]** - Componentes, fluxo de dados e stack tecnológica
- **[[Resultados]]** - Entregáveis funcionais e não funcionais do projeto

### ⚙️ Processos
Como trabalhamos e organizamos o desenvolvimento:
- **[[Metodologia Scrum]]** - Sprints, cerimônias, papéis e fluxo de trabalho
- **[[Visão Geral de Processos]]** - Visão consolidada integrando Scrum, versionamento e Git Flow
- **[[Fluxo de Desenvolvimento]]** - Padrões de branches, commits, PRs e fluxo Git
- **[[Controle de Versão]]** - Versionamento semântico e política de releases

### 🤖 DevOps
Qualidade, testes e infraestrutura:
- **[[Garantia de Qualidade]]** - Métricas, SLIs, SLOs e ferramentas de QA
- **[[Rastreabilidade de Requisitos]]** - Rastreamento de requisitos e validação
- **[[Testes Unitários]]** - Estratégia e implementação de testes unitários
- **[[Testes de Integração]]** - Testes end-to-end e integração contínua
- **[[Guia de Deploy]]** - Instalação, configuração e deploy automático

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia |
|--------|------------|
| **Hardware** | ESP32 + Sensores Meteorológicos |
| **Mensageria** | MQTT (Mosquitto) |
| **Ingestão** | Python + Paho MQTT Client |
| **Processamento** | Python |
| **Banco Bruto** | MongoDB |
| **Banco Tratado** | PostgreSQL |
| **Backend** | Node.js + Express + TypeScript |
| **Frontend** | React + Next.js + TypeScript |
| **Deploy** | AWS + GitHub Actions |
| **Testes** | Jest (JS/TS) + Pytest (Python) |
| **Gestão** | Jira + GitHub |

---

## 🎯 Principais Funcionalidades

### 🌡️ Monitoramento em Tempo Real
- Coleta automática de dados meteorológicos (temperatura, umidade, pressão, etc.)
- Visualização em tempo real através de dashboards interativas
- Histórico completo de medições

### ⚠️ Sistema de Alertas Inteligente
- Detecção automática de condições meteorológicas extremas
- Notificações via web e navegador
- Configuração personalizável de parâmetros de alerta

### 🎛️ Gestão de Estações
- Conexão WiFi simples e rápida de novas estações ESP32
- Configuração individual de parâmetros e unidades de medida
- Personalização de nomes e imagens

### 📊 Dashboards e Relatórios
- Gráficos informativos com análises estatísticas
- Filtros por período e estação
- Geração de relatórios personalizados

### 📚 Guias Educativos
- Conteúdo didático para estudantes do ensino médio
- Explicações sobre parâmetros meteorológicos
- Material ilustrado e interativo

---

## 👥 Equipe e Metodologia

### Papéis Scrum
- **Product Owner (PO):** Interface com cliente e gestão do backlog
- **Scrum Master:** Coordenação do time e documentação
- **Scrum Team:** Desenvolvimento, testes e code review

### Processo de Desenvolvimento
- 🔄 **Metodologia:** Scrum com sprints de duração definida
- 🔀 **Versionamento:** Git Flow com branches `main`, `release` e `develop`
- ✅ **Qualidade:** Testes unitários + integração + code review obrigatório
- 🚀 **Deploy:** CI/CD automático via GitHub Actions + AWS

📌 **Saiba mais:** [[Metodologia Scrum]]

---

## 📊 Métricas de Qualidade

Acompanhamos continuamente as seguintes métricas:

| Métrica | Meta | Descrição |
|---------|------|-----------|
| **Cobertura de testes (API)** | ≥ 80% | Garante qualidade do backend |
| **Cobertura de testes (Web)** | ≥ 70% | Garante qualidade do frontend |
| **CFR (Change Failure Rate)** | ≤ 10% | Taxa de falhas em mudanças |
| **MTTR** | ≤ 72h | Tempo médio de correção |
| **Deploy Frequency** | ≥ 1/semana | Frequência de entregas |
| **Uptime (Ingestor)** | ≥ 99% | Disponibilidade do sistema |

📌 **Veja todas as métricas:** [[Garantia de Qualidade]]

---

## 👥 Equipe e Metodologia

O projeto Atmos é desenvolvido seguindo as melhores práticas de engenharia de software:

- **Metodologia Ágil:** Scrum com sprints de duração definida
- **Versionamento:** Git Flow com padrões de branches e commits
- **Qualidade:** Testes automatizados e code review obrigatório
- **Deploy:** CI/CD automático via GitHub Actions

📌 **Saiba mais sobre nossos processos:** [[Metodologia Scrum]]

---

## � Qualidade e Métricas

Mantemos padrões rigorosos de qualidade com métricas definidas para garantir a excelência do sistema:

- **Cobertura de testes:** ≥ 80% para backend e ≥ 70% para frontend
- **Change Failure Rate (CFR):** ≤ 10%
- **Deploy Frequency:** ≥ 1 deploy por semana
- **Uptime do sistema:** ≥ 99%

📌 **Veja todas as métricas:** [[Garantia de Qualidade]]

---

## 📝 Sobre a Documentação

Esta documentação está organizada em três grandes áreas:

- **💡 Produto:** Tudo sobre o que o sistema faz e suas funcionalidades
- **⚙️ Processos:** Como trabalhamos e organizamos o desenvolvimento
- **🤖 DevOps:** Qualidade, testes, deploy e infraestrutura

---

<div align="center">

**Desenvolvido pela SkyFly Team em parceria com Tecsus**

**Fatec São José dos Campos - 4º Semestre**

</div>