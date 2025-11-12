# Especificação de Requisitos do Sistema Atmos

Este documento detalha todos os requisitos funcionais e não funcionais do sistema Atmos, especificando comportamentos esperados, restrições técnicas e critérios de aceitação.

---

## 📋 Índice
1. [Requisitos Funcionais](#requisitos-funcionais)
2. [Requisitos Não Funcionais](#requisitos-não-funcionais)
3. [Priorização e Dependências](#priorização-e-dependências)
4. [Rastreabilidade](#rastreabilidade)

---

## Requisitos Funcionais

Os requisitos funcionais definem **o que** o sistema deve fazer, descrevendo funcionalidades específicas que atendem às necessidades do usuário e do cliente.

### RFN01. Conectar Novas Estações Meteorológicas

**Descrição:**
A aplicação deve permitir a conexão de novas estações meteorológicas físicas (dispositivos ESP32) ao sistema de forma simples, rápida e segura, sem necessidade de configurações complexas.

**Justificativa:**
Facilitar a expansão da rede de monitoramento meteorológico, permitindo que novas estações sejam adicionadas conforme a demanda, especialmente em áreas de risco que ainda não possuem cobertura.

**Critérios de Aceitação:**
- Estação deve conectar-se via WiFi ao broker MQTT
- Processo de instalação deve levar no máximo 10 minutos
- Sistema deve detectar automaticamente nova estação conectada
- Interface administrativa deve exibir status de conexão em tempo real
- Deve suportar até 50 estações simultâneas

**Atores Envolvidos:**
- Administrador (responsável pela instalação)
- Sistema (detecção automática)

---

### RFN02. Coleta de Dados Meteorológicos

**Descrição:**
A aplicação deve coletar, armazenar e interpretar dados enviados pelas estações meteorológicas a partir de diferentes sensores (temperatura, umidade, pressão atmosférica, pluviometria, velocidade do vento, etc.) de forma segura, persistente e escalável.

**Justificativa:**
Os dados meteorológicos são a base do sistema. A coleta confiável e a interpretação correta desses dados são essenciais para todas as funcionalidades subsequentes, incluindo dashboards, alertas e relatórios.

**Critérios de Aceitação:**
- Sistema deve receber dados via protocolo MQTT
- Dados brutos devem ser armazenados no MongoDB
- Dados processados devem ser armazenados no PostgreSQL
- Suportar diferentes tipos de sensores dinamicamente
- Latência de ingestão (publish → MongoDB) deve ser ≤ 2 segundos (p95)
- Taxa de perda de mensagens deve ser ≤ 0,1%
- Sistema deve interpretar dados conforme unidades de medida configuradas
- Garantir integridade dos dados mesmo sob alta carga

**Atores Envolvidos:**
- Estações meteorológicas (envio de dados)
- Sistema de ingestão (coleta e persistência)
- Processador de dados (interpretação e transformação)

---

### RFN03. Dashboards Interativas

**Descrição:**
A aplicação deve apresentar dashboards interativas que exibam graficamente os parâmetros das estações meteorológicas, tanto individualmente quanto de forma consolidada, permitindo análise visual e temporal dos dados.

**Justificativa:**
Dashboards facilitam a compreensão dos dados meteorológicos para diferentes perfis de usuários (administradores, população geral, estudantes), transformando dados brutos em informação acessível e acionável.

**Critérios de Aceitação:**
- Visualização individual por estação
- Visualização consolidada de todas as estações
- Gráficos de linha para evolução temporal
- Gráficos de barras para comparação entre estações
- Filtros por período (última hora, dia, semana, mês, personalizado)
- Filtros por estação específica
- Atualização automática em tempo real (ou intervalo de 30 segundos)
- Apresentar conceitos estatísticos (média, máxima, mínima, desvio padrão)
- Interface responsiva (desktop, tablet, mobile)
- Exportação de gráficos em formato PNG/PDF

**Atores Envolvidos:**
- Administrador
- Usuário comum
- Estudantes

---

### RFN04. Configuração de Parâmetros de Estações

**Descrição:**
A aplicação deve permitir que administradores configurem individualmente as unidades de medida dos parâmetros recebidos, os nomes das estações e metadados associados, garantindo flexibilidade na gestão do sistema.

**Justificativa:**
Diferentes contextos podem exigir diferentes unidades de medida (Celsius vs Fahrenheit, mm vs polegadas, etc.). Além disso, nomes descritivos facilitam a identificação geográfica das estações.

**Critérios de Aceitação:**
- Alterar unidades de medida por parâmetro e por estação
- Alterar nome da estação
- Alterar imagem/ícone representativo da estação
- Parâmetros não alterados devem manter valores anteriores
- Sistema deve registrar data e hora de cada alteração (auditoria)
- Alterações devem refletir imediatamente nas dashboards
- Validação de inputs (ex: nome obrigatório, unidades válidas)
- Interface intuitiva para configuração

**Atores Envolvidos:**
- Administrador

---

### RFN05. Alertas Meteorológicos

**Descrição:**
A aplicação deve enviar alertas e notificações automáticas baseadas em condições meteorológicas específicas e limiares configuráveis, informando usuários sobre situações de risco iminente.

**Justificativa:**
A prevenção de acidentes é o objetivo principal do sistema. Alertas em tempo real podem salvar vidas ao notificar a população sobre riscos como deslizamentos, inundações e tempestades severas.

**Critérios de Aceitação:**
- Configuração de limiares por parâmetro (ex: chuva > 50mm/h)
- Configuração de tipos de alerta (baixo, médio, alto risco)
- Notificações dentro da aplicação web (in-app)
- Notificações via navegador (push notifications)
- Notificações devem incluir: tipo de alerta, estação afetada, parâmetro crítico, orientações
- Histórico de alertas enviados
- Permitir que usuários se inscrevam para receber alertas
- Sistema de priorização de alertas (críticos aparecem primeiro)
- Alertas não devem ser duplicados em curto período (debounce)

**Atores Envolvidos:**
- Administrador (configuração)
- Sistema (detecção automática)
- Usuários comuns (recebimento)

---

### RFN06. Guias Interativos Educacionais

**Descrição:**
A aplicação deve conter guias interativos e ilustrados explicando os parâmetros meteorológicos, processos de coleta, impactos ambientais e possíveis riscos, com foco no público estudantil do ensino médio.

**Justificativa:**
Fomentar o interesse de estudantes por ciências ambientais e meteorologia, transformando o sistema em ferramenta educacional além de preventiva.

**Critérios de Aceitação:**
- Guia para cada parâmetro meteorológico (temperatura, umidade, pressão, etc.)
- Explicação sobre unidades de medida
- Conceitos físicos em linguagem acessível
- Informações sobre coleta via sensores
- Impactos ambientais e na sociedade
- Material ilustrado e visualmente atrativo
- Vídeos explicativos ou animações (opcional)
- Quiz ou atividades interativas (opcional)
- Acessível a partir das dashboards

**Atores Envolvidos:**
- Usuário comum
- Estudantes

---

### RFN07. Cadastro e Gestão de Administradores

**Descrição:**
A aplicação deve permitir o cadastro, autenticação e gestão de usuários administradores com diferentes níveis de acesso, garantindo controle sobre funcionalidades críticas do sistema.

**Justificativa:**
Funcionalidades administrativas (configuração de estações, gestão de alertas, etc.) devem ser restritas a usuários autorizados para garantir segurança e integridade do sistema.

**Critérios de Aceitação:**
- Sistema de login seguro (autenticação JWT)
- Cadastro de novos administradores por super administrador
- Níveis de acesso: Super Admin e Admin
- Perfil de usuário com informações editáveis
- Recuperação de senha via email
- Logout seguro
- Sessão com expiração automática
- Logs de atividades administrativas (auditoria)
- Validação de email único
- Senha deve atender requisitos mínimos de segurança

**Atores Envolvidos:**
- Super Administrador (cadastro de outros admins)
- Administrador (gestão própria)

---

### RFN08. Geração de Relatórios

**Descrição:**
A aplicação deve gerar pelo menos três tipos distintos de relatórios baseados nos dados coletados, proporcionando insights detalhados sobre padrões meteorológicos, tendências e eventos críticos.

**Justificativa:**
Relatórios consolidados facilitam análises de longo prazo, tomada de decisões estratégicas e prestação de contas para stakeholders e autoridades.

**Critérios de Aceitação:**
- **Relatório de Resumo Mensal:** Estatísticas consolidadas do mês (média, máx, mín)
- **Relatório de Alertas:** Histórico de alertas emitidos com análise de frequência
- **Relatório Comparativo:** Comparação entre estações ou períodos
- Exportação em PDF e CSV
- Gráficos e tabelas incluídos
- Filtros por período e estação
- Geração sob demanda ou agendada
- Interface para customização de relatórios

**Atores Envolvidos:**
- Administrador
- Gestores/Autoridades

---

## Requisitos Não Funcionais

Os requisitos não funcionais definem **como** o sistema deve operar, especificando qualidades, restrições técnicas e características de desempenho.

### RNF01. Experiência do Usuário (UX)

**Descrição:**
O design da interface, especialmente das dashboards, deve priorizar usabilidade, acessibilidade e estética para maximizar o engajamento dos usuários e facilitar a interpretação dos dados meteorológicos.

**Justificativa:**
Uma interface intuitiva e atraente aumenta a adoção do sistema e torna a informação meteorológica acessível para diferentes perfis de usuários, incluindo aqueles sem conhecimento técnico.

**Critérios de Aceitação:**
- Interface responsiva para desktop, tablet e mobile
- Tempo de aprendizado < 15 minutos para usuários novos
- Paleta de cores acessível (contraste adequado para leitura)
- Ícones e elementos visuais consistentes
- Feedback visual para todas as ações do usuário
- Carregamento de páginas < 3 segundos
- Design seguindo princípios de Material Design ou similar
- Testes de usabilidade com pontuação SUS ≥ 70

**Categoria:** Usabilidade

---

### RNF02. Engajamento Estudantil

**Descrição:**
A aplicação deve fomentar o interesse de alunos do ensino médio por ciências e meteorologia através da aplicação prática de conceitos em contexto de aprendizagem baseada em problemas (PBL).

**Justificativa:**
Transformar o sistema em ferramenta educacional amplia seu impacto social, preparando jovens para compreender e lidar com questões ambientais e climáticas.

**Critérios de Aceitação:**
- Conteúdo didático alinhado com currículo do ensino médio
- Linguagem acessível e adequada à faixa etária (14-18 anos)
- Exemplos práticos e contextualizados
- Conexão clara entre teoria (física, química) e prática (sensores, dados reais)
- Elementos gamificados (opcional): badges, conquistas, desafios
- Feedback positivo em pesquisas com estudantes (≥ 80% aprovação)

**Categoria:** Educacional / Social

---

### RNF03. Documentação de APIs

**Descrição:**
Todas as rotas da API RESTful devem possuir documentação detalhada, incluindo descrição, parâmetros, exemplos de requisições e respostas, códigos de status e tratamento de erros.

**Justificativa:**
Documentação completa facilita manutenção, integração com outros sistemas e onboarding de novos desenvolvedores, reduzindo tempo de desenvolvimento e bugs.

**Critérios de Aceitação:**
- Documentação via Swagger/OpenAPI
- Todas as rotas documentadas (100%)
- Exemplos de requisições (curl, JavaScript, Python)
- Exemplos de respostas (success e error)
- Descrição de todos os parâmetros (obrigatórios e opcionais)
- Códigos de status HTTP explicados
- Esquemas de dados (models/schemas)
- Autenticação e autorização documentadas
- Acessível via endpoint `/api-docs`
- Atualização automática conforme código

**Categoria:** Documentação

---

### RNF04. Pipeline de Integração Contínua (CI)

**Descrição:**
Implementação de pipeline de CI para automação de testes (unitários e integração), linting, validações de código e verificação de qualidade em todos os pull requests e merges.

**Justificativa:**
CI garante que código novo não introduza bugs, mantém padrões de qualidade e acelera o processo de desenvolvimento com feedback rápido sobre problemas.

**Critérios de Aceitação:**
- Pipeline configurado no GitHub Actions
- Execução automática em PRs e merges
- Testes unitários (≥ 80% cobertura backend, ≥ 70% frontend)
- Testes de integração
- Linting (ESLint, Prettier, Ruff, Black)
- Análise estática de código
- Build de sucesso obrigatório para merge
- Relatório de cobertura publicado no PR
- Tempo de execução do pipeline < 10 minutos
- Notificações de falha via GitHub e Slack

**Categoria:** Qualidade / DevOps

---

### RNF05. Deploy Automático (CD)

**Descrição:**
Configuração de processos automáticos de deploy (Continuous Deployment) para garantir que atualizações sejam publicadas de forma consistente, rastreável e sem intervenção manual.

**Justificativa:**
Deploy automático reduz erros humanos, acelera entregas, permite rollback rápido e garante que todas as mudanças sejam rastreáveis e versionadas.

**Critérios de Aceitação:**
- Deploy automático para ambiente de desenvolvimento (branch `develop`)
- Deploy automático para staging (branch `release`)
- Deploy automático para produção (branch `main`)
- Integração com AWS ou plataforma similar
- Rollback automático em caso de falha
- Health checks pós-deploy
- Zero downtime durante deploy (blue-green ou similar)
- Logs de deploy acessíveis
- Notificações de deploy via Slack/Email
- Deploy frequency ≥ 1 por semana
- Tags de versão criadas automaticamente

**Categoria:** DevOps / Infraestrutura

---

### RNF06. Performance e Escalabilidade

**Descrição:**
O sistema deve manter desempenho adequado sob carga crescente de estações e usuários, garantindo tempos de resposta aceitáveis e escalabilidade horizontal.

**Critérios de Aceitação:**
- Tempo de resposta da API < 200ms (p95)
- Dashboard carrega em < 3 segundos
- Suportar até 50 estações simultâneas
- Suportar até 500 usuários simultâneos
- Latência de ingestão ≤ 2s (p95)
- Banco de dados otimizado com índices
- Cache implementado para queries frequentes
- Arquitetura permite escalabilidade horizontal

**Categoria:** Performance

---

### RNF07. Segurança

**Descrição:**
O sistema deve proteger dados sensíveis, garantir autenticação e autorização adequadas e prevenir vulnerabilidades comuns.

**Critérios de Aceitação:**
- Autenticação JWT com expiração
- Senhas hasheadas (bcrypt ou similar)
- HTTPS obrigatório em produção
- Proteção contra SQL Injection, XSS, CSRF
- Rate limiting nas APIs
- Validação de inputs
- Logs de auditoria para ações críticas
- Secrets gerenciados via variáveis de ambiente
- Sem dados sensíveis em código ou logs

**Categoria:** Segurança

---

### RNF08. Disponibilidade e Confiabilidade

**Descrição:**
O sistema deve manter alta disponibilidade, minimizar downtime e garantir recuperação rápida em caso de falhas.

**Critérios de Aceitação:**
- Uptime ≥ 99% (ingestor e APIs)
- MTTR (Mean Time to Repair) ≤ 72h
- Backups automáticos diários
- Monitoramento de saúde do sistema
- Alertas automáticos em caso de falhas
- Perda de mensagens ≤ 0,1%

**Categoria:** Confiabilidade

---

## Rastreabilidade

Cada requisito é rastreado através de:

- **User Stories** no backlog do produto
- **Tasks** no Jira vinculadas aos requisitos
- **Branches** e **commits** no Git referenciando tasks
- **Testes** automatizados validando requisitos
- **Documentação** técnica e de usuário

### Exemplo de Rastreabilidade

```
RFN07 → US-05 → AT-15 → Branch (AT-15-autenticacao-jwt) → Commits → Testes → Deploy
```

📌 **Veja o backlog completo:** [[Rastreabilidade-de-Requisitos]]

---

## Glossário

- **ESP32:** Microcontrolador com WiFi utilizado nas estações meteorológicas
- **MQTT:** Protocolo de mensageria leve para IoT
- **JWT:** JSON Web Token, padrão de autenticação
- **p95:** Percentil 95, significa que 95% das requisições são mais rápidas que o valor especificado
- **SUS:** System Usability Scale, métrica de usabilidade
- **PBL:** Problem-Based Learning, aprendizagem baseada em problemas

---

**Documento mantido por:** Scrum Master  
**Última atualização:** Novembro 2025  
**Versão:** 1.0
