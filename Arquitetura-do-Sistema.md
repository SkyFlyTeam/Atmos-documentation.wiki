# Arquitetura do Sistema Atmos

## Visão Geral da Arquitetura

O sistema Atmos é composto por uma arquitetura distribuída que integra hardware (estações meteorológicas ESP32), serviços de mensageria (MQTT), processamento de dados (Python), bancos de dados (MongoDB e PostgreSQL) e aplicação web (Backend Node.js + Frontend React).

<img src = "https://github.com/SkyFlyTeam/Atmos-documentation/blob/main/docs/img/Arquitetura%20do%20projeto.png?raw=true" >

## Componentes da Arquitetura

### 1. Estações Meteorológicas (Hardware)
- **Tecnologia:** ESP32 com sensores diversos
- **Função:** Coletar dados meteorológicos (temperatura, umidade, pressão, etc.)
- **Comunicação:** WiFi + protocolo MQTT
- **Características:**
  - Conexão simples e rápida à rede
  - Envio contínuo de dados em tempo real
  - Configuração dinâmica de sensores

### 2. Broker MQTT (Mosquitto)
- **Tecnologia:** Mosquitto (broker MQTT)
- **Função:** Intermediar comunicação entre estações e sistema de ingestão
- **Características:**
  - Suporte a múltiplas estações simultâneas
  - Garantia de entrega de mensagens
  - Monitoramento via tópicos `$SYS`

### 3. Sistema de Ingestão (Python)
- **Tecnologia:** Python + Paho MQTT Client
- **Função:** Consumir dados do broker e persistir no MongoDB
- **Responsabilidades:**
  - Assinatura de tópicos MQTT das estações
  - Validação inicial dos dados recebidos
  - Persistência de dados brutos no MongoDB
  - Garantia de disponibilidade (uptime ≥ 99%)

### 4. Banco de Dados Brutos (MongoDB)
- **Tecnologia:** MongoDB (NoSQL)
- **Função:** Armazenar dados meteorológicos brutos
- **Características:**
  - Alta performance para inserção em tempo real
  - Esquema flexível para diferentes tipos de sensores
  - Histórico completo de todas as medições

### 5. Processador de Dados (Python)
- **Tecnologia:** Python
- **Função:** Processar e transformar dados brutos
- **Responsabilidades:**
  - Leitura periódica do MongoDB
  - Aplicação de conversões de unidades
  - Cálculos estatísticos
  - Detecção de condições extremas para alertas
  - Persistência em PostgreSQL

### 6. Banco de Dados Tratados (PostgreSQL)
- **Tecnologia:** PostgreSQL (SQL)
- **Função:** Armazenar dados processados e estruturados
- **Características:**
  - Dados normalizados e otimizados para consultas
  - Suporte a relacionamentos complexos
  - Histórico de configurações e alterações

### 7. Backend API (Node.js + TypeScript)
- **Tecnologia:** Node.js + Express + TypeScript
- **Função:** API RESTful para gestão do sistema
- **Responsabilidades:**
  - Autenticação e autorização de usuários
  - CRUD de estações, parâmetros e configurações
  - Geração de relatórios
  - Gerenciamento de alertas
  - Documentação via Swagger

### 8. Frontend Web (React + Next.js)
- **Tecnologia:** React + Next.js + TypeScript
- **Função:** Interface web responsiva
- **Características:**
  - Dashboards interativas com gráficos
  - Visualização em tempo real dos dados
  - Sistema de notificações
  - Guias educativos
  - Gestão administrativa

## Fluxo de Dados

### Coleta e Ingestão
```
[Estação ESP32] → [Sensores] → [WiFi] → [MQTT Mosquitto] 
                                            ↓
                                    [Python Ingestor]
                                            ↓
                                       [MongoDB]
```

### Processamento
```
[MongoDB] → [Processador Python] → [PostgreSQL]
                    ↓
            [Detecção de Alertas]
```

### Visualização
```
[PostgreSQL] → [Backend Node.js] → [Frontend React] → [Usuário]
```

## Stack Tecnológica Completa

| Camada | Tecnologia |
|--------|------------|
| Hardware | ESP32 + Sensores Meteorológicos |
| Mensageria | MQTT (Mosquitto) |
| Ingestão | Python + Paho MQTT Client |
| Processamento | Python |
| Banco Bruto | MongoDB |
| Banco Tratado | PostgreSQL |
| Backend | Node.js + Express + TypeScript |
| Frontend | React + Next.js + TypeScript |
| Deploy | AWS + GitHub Actions |
| Monitoramento | GitHub Actions + Jira |
| Testes | Jest (JS/TS) + Pytest (Python) |

## Segurança

- **Autenticação:** Sistema de login para administradores
- **Autorização:** Controle de acesso baseado em papéis (RBAC)
- **Comunicação:** HTTPS para APIs, TLS para MQTT
- **Dados:** Sanitização de inputs e validação rigorosa

## Escalabilidade

- **Horizontal:** Suporte a múltiplas estações simultâneas
- **Vertical:** Otimização de consultas e índices nos bancos
- **Cache:** Implementação de cache para dados frequentes
- **Assíncrono:** Processamento em lotes para não bloquear ingestão

## Disponibilidade

- **Ingestor:** Uptime ≥ 99% com reinício automático
- **APIs:** Deploy automático com rollback rápido
- **Bancos:** Backups periódicos e replicação
- **Monitoramento:** Alertas automáticos em caso de falhas
