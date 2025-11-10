# Guia de Deploy e Operações

## Pré-requisitos

Antes de iniciar o deploy, certifique-se de ter instalado:

- [Git](https://git-scm.com/downloads)
- [Node.js 20.17+](https://nodejs.org/pt)
- [PostgreSQL 18+](https://hub.docker.com/_/postgres)

## Estrutura do Projeto

O projeto é composto por dois módulos principais:

- **Backend:** API RESTful desenvolvida em TypeScript para gerenciar dados meteorológicos e usuários
- **Frontend:** Interface web desenvolvida em TypeScript utilizando framework Next.js

## Configuração do Backend

### 1. Variáveis de Ambiente

Na pasta do backend, crie um arquivo `.env` com as seguintes configurações:

```env
DB_NAME='Nome da database do banco'
DB_USER='postgres'
DB_PASSWORD='Senha do banco de dados'
DB_HOST='IP do banco de dados'
DB_PORT=5432
```

### 2. Instalação de Dependências

```bash
npm install
```

### 3. Execução do Backend

Para ambiente de desenvolvimento:
```bash
npm start
```

Para ambiente de produção:
```bash
npm run build
npm run start:prod
```

## Configuração do Frontend

### 1. Instalação de Dependências

Na pasta do frontend, execute:

```bash
npm install
```

### 2. Execução do Frontend

Para ambiente de desenvolvimento:
```bash
npm run dev
```

Para ambiente de produção:
```bash
npm run build
npm run start
```

## Documentação da API

Todas as rotas do backend são documentadas através do **Swagger**.

Para acessar a documentação:
1. Inicie o servidor backend
2. Acesse: `http://localhost:{porta}/api-docs`

<img src = "https://raw.githubusercontent.com/SkyFlyTeam/Atmos-documentation/refs/heads/main/docs/img/swagger.png">

A documentação Swagger inclui:
- Todas as rotas disponíveis
- Parâmetros esperados
- Exemplos de requisições e respostas
- Códigos de status HTTP
- Modelos de dados

## Deploy Automático (CI/CD)

### GitHub Actions + AWS

O processo de deploy é totalmente automatizado através de **GitHub Actions** integrado à **AWS (Amazon Web Services)**.

#### Fluxo de Deploy

```
[Push/Merge] → [GitHub Actions] → [Build & Test] → [Deploy AWS]
```

#### Pipelines Configurados

**1. Pipeline de Desenvolvimento (`develop`)**
- Executado em push/merge para branch `develop`
- Roda testes unitários e de integração
- Deploy automático em ambiente de staging

**2. Pipeline de Release (`release`)**
- Executado em push/merge para branch `release`
- Roda todos os testes novamente
- Build de produção
- Deploy em ambiente de pre-produção

**3. Pipeline de Produção (`main`)**
- Executado em push/merge para branch `main`
- Validação final de testes
- Build de produção otimizado
- Deploy em ambiente de produção
- Geração de release notes

### Variáveis de Ambiente no CI/CD

As seguintes **secrets** devem ser configuradas no GitHub:

```
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
DB_NAME
DB_USER
DB_PASSWORD
DB_HOST
DB_PORT
```

## Monitoramento e Logs

### Logs da Aplicação

Para visualizar logs em produção:

```bash
# Backend
npm run logs

# Frontend
npm run logs:frontend
```

### Métricas Monitoradas

- **Uptime:** Disponibilidade do sistema
- **Latência:** Tempo de resposta das APIs
- **Taxa de erro:** Falhas nas requisições
- **Uso de recursos:** CPU, memória, disco

## Rollback

Em caso de problemas após deploy:

### Rollback Manual
```bash
git checkout main
git revert <commit-hash>
git push origin main
```

### Rollback Automático
O pipeline detecta falhas e executa rollback automático se:
- Testes de integração falharem após deploy
- Health check falhar por mais de 3 tentativas
- Taxa de erro ultrapassar 10%

## Ambientes

| Ambiente | Branch | URL | Descrição |
|----------|--------|-----|-----------|
| Desenvolvimento | `develop` | dev.atmos.com | Ambiente de desenvolvimento contínuo |
| Staging | `release` | staging.atmos.com | Ambiente de homologação |
| Produção | `main` | atmos.com | Ambiente de produção |

## Troubleshooting

### Backend não inicia

**Problema:** Erro de conexão com banco de dados

**Solução:**
1. Verifique se PostgreSQL está rodando
2. Confirme credenciais no `.env`
3. Teste conexão: `psql -h DB_HOST -U DB_USER -d DB_NAME`

### Frontend com erro de build

**Problema:** Dependências incompatíveis

**Solução:**
```bash
rm -rf node_modules package-lock.json
npm install
npm run build
```

### Deploy falhou no CI/CD

**Problema:** Testes falharam

**Solução:**
1. Verifique logs no GitHub Actions
2. Execute testes localmente: `npm test`
3. Corrija erros e faça novo commit

## Checklist de Deploy

Antes de fazer deploy para produção:

- [ ] Todos os testes passando localmente
- [ ] Code review aprovado (mínimo 2 aprovações)
- [ ] Documentação atualizada
- [ ] Variáveis de ambiente configuradas
- [ ] Backup do banco de dados realizado
- [ ] Changelog atualizado
- [ ] Rollback plan definido
- [ ] Notificação da equipe sobre deploy

## Suporte

Para problemas relacionados ao deploy:

1. Verifique logs da aplicação
2. Consulte documentação do GitHub Actions
3. Entre em contato com o Scrum Master
4. Abra issue no repositório com label `deployment`
