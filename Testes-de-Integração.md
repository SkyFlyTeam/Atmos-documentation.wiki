## 1. Objetivo
Validar a **integração** e o **fluxo de dados** entre os módulos da aplicação, contemplando:
- Fluxos ponta a ponta (`API → Controlador → Banco`) 
- Transmissão de dados entre componentes;
<br>

## 2. Escopo
Os testes devem abranger:
- **Fluxos críticos de negócio (MVP);**
- **Persistência e consistência de dados** entre bancos (MongoDB e PostgreSQL);

<br>

**Fora de escopo:**
- Testes **unitários**;
- Testes de **UI** no frontend;
- **Teste de sistema**.

<br>

## 3. Arquitetura e Ambiente de Teste
- **Execução:** GitHub Actions (runner Linux – Ubuntu).
- **Dados:** fixtures/scripts para popular bancos de teste.
- **Isolamento:** dados removidos ao final de cada execução de teste (isolamento total).
- **Requisitos:** ambiente isolado e sem impacto em produção.

<br>

## 4. Ferramentas e Frameworks
- **Backend (API/Express):** Jest + Supertest
- **Frontend (React):** Jest + React Testing Library
- **Microsserviços (Python):** Pytest
- **Simulação MQTT:** Paho MQTT Client

<br>

## 5. Dados de Teste
Os dados necessários para os testes serão gerados por **fixtures/scripts** que populam o banco de dados de teste com **dados fictícios**.  
Todos os dados devem ser **excluídos ao final** da execução, independentemente do resultado.

<br>

## 6. Critérios de Sucesso e Falha
**Critérios de sucesso (geral):**
- **Retorno da API** esperado (formato correto, status condizente com a operação);
- **Banco de dados atualizado** corretamente (ex.: registro inserido, evento registrado).

<br>

**Critérios de falha:**
- **Erros de integração** (falha na conexão a bancos/serviços);
- **Respostas inesperadas** (ex.: `500` quando deveria ser `200`);
- **Falhas no comportamento esperado** (ex.: falha na criação do usuário, dados inconsistentes no banco).

<br>

## 7. Análise de Viabilidade e Custos
O processo é **viável** quando há **entrega contínua** e **processo de desenvolvimento definido**.  
**Custos financeiros:** não há custos adicionais, pois os testes rodarão na infraestrutura do **GitHub Actions**, que fornece ambiente gratuito de execução.

<br>

## 8. Fluxo de Testes no Desenvolvimento
Os testes de integração serão executados em **Merge Requests (MR)**, devido ao custo de processamento e ao tempo de execução.

### 8.1 Planejamento do Projeto
- O **PO**, durante o desenvolvimento do backlog, descreve os **critérios de aceitação** de cada US;
- Definição do **main tester**, responsável por criar as **tasks de testes** e **validar** o que será testado;
- Montagem e **configuração das ferramentas** para execução dos testes.

### 8.2 Planejamento da Sprint
- O **main tester**, junto com o **PO**, define **quais funcionalidades** serão testadas conforme a **prioridade para o cliente**;
- **Criação das tasks de teste** e vinculação com as tasks dependentes na ferramenta de gestão da equipe.

### 8.3 Desenvolvimento (FEAT → DEVELOP)
- Cada desenvolvedor é responsável por uma funcionalidade; após concluir as tasks relacionadas, será **desenvolvido o teste de integração** (quando aplicável).  
  Para isso, cria-se uma **branch de teste** a partir da **última `feat`**, seguindo o padrão da equipe; com os testes **passando localmente**, realiza-se o **merge** dessa branch de teste na `feat` correspondente.
- O desenvolvedor deve rodar todos os testes localmente primeiro
- No **MR para `develop`**, **todos os testes** (incluindo o recém-adicionado) são executados. Em caso de falha, o **desenvolvedor corrige** na própria branch.
- Com **sucesso nos testes**, a branch é integrada em `develop`.

### 8.4 Desenvolvimento (DEVELOP → RELEASE)
- No **MR para `release`**, **todos os testes de integração rodam novamente**.  
  Em caso de falhas, os erros são reportados para a equipe e são criadas **branches de hotfix** a partir de `develop`.

### 8.5 Desenvolvimento (RELEASE → MAIN)
- Após **bugfixes** e com **todos os testes aprovados**, cria-se o **MR para `main`**, onde os testes **rodam novamente**.

<br>

### 9. Como desenvolver Testes de Integração

Para escrever testes de integração é necessário que todas as tasks relacionadas estejam concluídas e mergeadas corretamente. É esperado que o teste de integração teste a funcionalidade relacionada a ela e todos os componentes envolvendo a si estejam transmitindo dados e se comunicando corretamente. Todos os testes devem ser criados na pasta /test/integration e ser testados localmente antes de ser enviado para a origin. Após ser enviado, ele irá rodar pela pipeline e deve funcionar corretamente assim como foi localmente. 
