# Atmos - Sistema de Coleta de Dados de Estações Meteorológicas

## Visão do Projeto 🚀

Nos tempos atuais, acidentes relacionados a condições meteorológicas (como deslizamentos de terra, inundações etc.) têm se tornado cada vez mais frequentes. Como consequência, áreas mais carentes da região de São José dos Campos sofrem de forma mais intensa com essas situações e, o mais grave: não possuem nenhum tipo de aviso ou alerta em casos de incidentes dessa magnitude.

Diante desse cenário, em parceria com a empresa Tecsus, desenvolvemos o **Atmos**, uma aplicação web moderna e responsiva, capaz de monitorar o clima e as condições do solo por meio de estações meteorológicas distribuídas pela cidades. Essa funcionalidade permite que a aplicação envie alertas em situações de risco, contribuindo para a prevenção de acidentes e a proteção da população.

---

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

## Objetivo 🎯

O sistema Atmos tem como objetivo principal:

- **Monitorar** condições meteorológicas em tempo real através de estações distribuídas
- **Prevenir** acidentes relacionados ao clima através de alertas automatizados
- **Proteger** populações em áreas de risco com informações precisas e tempestivas
- **Educar** estudantes do ensino médio sobre meteorologia através de guias interativos

## Público-Alvo 👥

- **Administradores:** Gestores do sistema responsáveis pela configuração e monitoramento
- **Usuários Comuns:** Cidadãos que receberão alertas e acompanharão dados meteorológicos
- **Estudantes:** Público do ensino médio interessado em aprender sobre meteorologia

## Principais Funcionalidades 🌟

### Monitoramento em Tempo Real
- Coleta automática de dados de múltiplas estações meteorológicas
- Visualização de parâmetros (temperatura, umidade, pressão, etc.)
- Dashboards com gráficos informativos e análises estatísticas

### Sistema de Alertas
- Envio automático de alertas baseados em condições meteorológicas extremas
- Notificações via web e navegador
- Configuração personalizada de parâmetros de alerta

### Gestão de Estações
- Conexão simplificada de novas estações
- Configuração individual de parâmetros e unidades de medida
- Personalização de nomes e imagens das estações

### Educação e Interatividade
- Guias explicativos sobre parâmetros meteorológicos
- Conteúdo didático para público estudantil
- Relatórios e análises de dados coletados

## Stack Tecnológica 💻

- **Backend:** Node.js + TypeScript
- **Frontend:** React + Next.js
- **Ingestão de Dados:** Python consumindo MQTT (Mosquitto)
- **Bancos de Dados:** MongoDB (dados brutos) + PostgreSQL (dados tratados)
- **Infraestrutura:** AWS com deploy automático via GitHub Actions
