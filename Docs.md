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

# Documentação do Processo

<img src = "https://github.com/SkyFlyTeam/Atmos-documentation/blob/main/docs/img/Processos.png?raw=true">

## Visão Geral

### 1. Método Scrum
O projeto adota a **Metodologia Ágil Scrum**, dividindo o desenvolvimento em  **3 sprints** (ciclos de entrega).  
Papéis definidos:

- **Product Owner (PO):** Responsável pelo produto e interface direta com o cliente.  
- **Scrum Master:** Garante a aplicação correta do Scrum, coordena o time e mantém a documentação.  
- **Scrum Team:** Desenvolvedores responsáveis pela implementação das funcionalidades planejadas.

Ao final de cada **Sprint**, realizamos uma apresentação para o **cliente**, demonstrando as entregas concluídas.  
Em seguida, conduzimos a **Sprint Review**, momento dedicado a coletar o **feedback sobre o produto**.  
Com base nesse retorno, atualizamos o **Product Backlog**, quando necessário, para refletir novas prioridades ou ajustes identificados.

Além disso, realizamos a **Sprint Retrospective**, uma reunião interna voltada à análise da **eficácia e eficiência da equipe**.  
Nessa conversa, discutimos o que funcionou bem, o que pode ser aprimorado e definimos **ações concretas** para melhorar continuamente nosso trabalho em equipe.

---

### 2. Product Backlog
O **Product Backlog** é um documento aprovado pelo cliente que contém todos os requisitos e fases do projeto.  
A partir dele, é criado o **Sprint Backlog**, dividindo o backlog em três partes (uma para cada sprint).  
Posteriormente, o Sprint Backlog é detalhado em **tasks**, que são atribuídas aos membros da equipe de desenvolvimento.

---

### 3. Branches no GitHub
A estratégia de versionamento utiliza três branches principais:

- `develop` → Desenvolvimento ativo  
- `main` → Versão estável (produção)  
- `release` → Preparação para publicação

---

### 4. Desenvolvimento
1. O desenvolvedor cria uma **branch a partir de `develop`** para a task designada.  
2. Ao finalizar, é aberto um **Pull Request (PR)** para revisão.  
3. Revisores relacionados à task analisam e aprovam o código.  
4. Após aprovação, a branch é mesclada com `develop`.  
5. Todas as etapas incluem **testes unitários** e **testes de integração** para garantir qualidade e estabilidade.

---

### 5. Deploy Automático
O processo de deploy é realizado por meio de **GitHub Actions**, integradas à **AWS (Amazon Web Services)**.  
Ao integrar novas alterações nas branches principais, o pipeline executa o deploy de forma automática, garantindo agilidade e consistência na publicação da aplicação.

---

# Arquitetura do Sistema

<img src = "https://github.com/SkyFlyTeam/Atmos-documentation/blob/main/docs/img/Arquitetura%20do%20projeto.png?raw=true" >

---

# API Atmos ( Rotas do Backend )

Todas as rotas do backend são encontradas no Swagger, ao acessar no servidor localhost: {porta}

<img src = "https://raw.githubusercontent.com/SkyFlyTeam/Atmos-documentation/refs/heads/main/docs/img/swagger.png">


