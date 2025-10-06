# Documentação do Sistema Atmos

## Do que se trata?
Guia para entender e como rodar todo o nosso sistema Atmos!

## Estrutura do Projeto
O projeto é composto pelo backend e frontend:

-  **Backend:**  API Restful desenvolvida em TypeScript para gerenciar dados meteorológicos, usuários 

- **Frontend:** Interface web desenvolvida em TypeScript utilizando framework Next.js

## Pré Requisitos
- [Git](https://git-scm.com/downloads)
- [Node.Js 20.17+](https://nodejs.org/pt)
- [Postgres 18+](https://hub.docker.com/_/postgres)

## Instalação Backend

Na pasta do backend:
- Crie um arquivo chamado ".env" e insira as seguintes informações:
```
DB_NAME='Nome da database do banco'
DB_USER='postgres'
DB_PASSWORD='Senha do banco de dados'
DB_HOST='Ip do bando de dados'
DB_PORT=Porta do banco de dados (5432 por padrão)
```

Instale as depêncencias do projeto:
```
npm install
```

Inicie o backend:
```
npm start
```

## Instalação Frontend

Na basta do frontend, execute:

Para instalar as dependências do projeto:
```
npm install
```

Para iniciar o projeto:
```
npm run dev
```

# Arquitetura do Sistema

### Visão Geral

### Fluxo de Dados

### Diagrama de Arquitetura

### Descrição dos Componentes

### Segurança

---

# API Atmos ( Rotas do Backend )

---

## Guia Teste de Integração