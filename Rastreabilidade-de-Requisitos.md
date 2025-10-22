# Rastreabilidade de Requisitos

<span id="requisitos_funcionais">

## Requisitos funcionais

- **RFN01. Conectar novas estações meteorológicas:** A aplicação deve ter a capacidade de conectar-se a novas estações meteorológicas (físicas) de maneira simples e rápida;

- **RFN02. Coleta de dados meteorológicos:** A aplicação deve ter a capacidade de coletar e armazenar os dados enviados pelas estações meteorológicas, a partir de diferentes sensores (dinâmico), de forma segura e persistente bem como interpretar tais dados;

- **RFN03. Dashboards:** A aplicação deve conter uma dashboard que apresenta de forma gráfica os parâmetros das estações, individualmente e de forma geral;

- **RFN04. Configuração de parâmetros de estações:** A aplicação deve ter a capacidade de configurar individualmente a unidade de medida dos parâmetros recebidos além dos nomes de suas respectivas estações;

- **RFN05. Alertas meteorológicos:** A aplicação deve enviar alertas e notificações baseadas em condições meteorológicas específicas;

- **RFN06. Guias interativos:** A aplicação deve conter guias interativos sobre os parâmetros e possíveis riscos;

- **RFN07. Cadastro e gestão de administradores:** A aplicação deve ter a capacidade de cadastrar e gerenciar usuários administradores;

- **RFN08. Geração de relatórios:** Desenvolvimento de pelo menos três relatórios distintos que
proporcionem insights sobre os dados coletados.

<br>
<span id="requisitos_nao_funcionais">

## Requisitos Não funcionais

- **RNF01. Experiência do Usuário (UX):** O design dos dashboards deve priorizar usabilidade e estética para maximizar o engajamento dos usuários;

- **RNF02. Engajamento Estudantil:** A aplicação deve fomentar o interesse de alunos do ensino médio por meio da aplicação prática de conceitos em um contexto de aprendizagem baseada em problemas;

- **RNF03. Documentação de APIs:** Deve haver documentação detalhada para todas as rotas da API, incluindo exemplos de requisições e respostas;

- **RNF04. Pipeline de Integração Contínua (IC):** Implementação de pipeline de IC para automação de testes, linting e validações de código;

- **RNF05. Deploy Automático:** Configuração de processos automáticos de deploy para garantir atualizações consistentes e rastreáveis do sistema.

<br>

<span id="backlog">

## 🎯 Backlog do Produto

| RFN | Rank | Prioridade | User story | Estimativa | Sprint | Critérios de aceitação |
|-----|------|------------|------------|------------|--------|-------------------------|
| 04 | 01 | Alta | Eu como ADMINISTRADOR e USUÁRIO COMUM desejo visualizar as estações conectadas | 08 | 1 | - TODOS OS USUÁRIOS devem visualizar as estações conectadas; <br> - Todas as estações devem exibir o nome e imagem referente; <br> - Paginação contendo 15 itens cada; Barra de pesquisa por nome; |
| 04 | 02 | Alta | Eu como ADMINISTRADOR E USUÁRIO COMUM desejo visualizar os parâmetros dentro de uma estação. | 03 | 1 | - TODOS OS USUÁRIOS devem visualizar os parâmetros das estações e suas devidas unidades se cadastradas; <br> - Parâmetros sem unidade de medida definida devem ser sinalizados por meio um elemento gráfico; |
| 04 | 03 | Alta | Eu como ADMINISTRADOR desejo cadastrar e alterar parâmetros de uma estação. | 05 | 1 | - O ADMINISTRADOR deve conseguir alterar as unidades de medida dos parâmetros de uma estação em específico; <br> - Os parâmetros não alterados devem permanecer com seus respectivos valores após alteração de outros; <br> - Deve ser gravada a data da alteração de tal parâmetro; |
| 04 | 04 | Alta | Eu como ADMINISTRADOR desejo alterar o nome e imagem da estação conectada. | 02 | 1 | - O ADMINISTRADOR deve conseguir alterar o nome e imagem de uma estação; <br> - O nome ou imagem não alterado deve permanecer o mesmo após alteração do outro; <br> - Nome é um campo obrigatório; |
| 07 | 05 | Alta | Eu como ADMINISTRADOR desejo efetuar login para acessar funcionalidades exclusivas do meu papel. | 08 | 1 | - O ADMINISTRADOR deve conseguir efetuar login devidamente na aplicação; |
| 07 | 06 | Baixa | Eu como SUPER ADMINISTRADOR desejo cadastrar outros usuários administradores para facilitar a administração da aplicação. | 03 | 1 | - O SUPER ADMINISTRADOR deve conseguir cadastrar devidamente um novo administrador; | 
| 07 | 07 | Baixa | Eu como ADMINISTRADOR desejo alterar minhas próprias informações de cadastro para a manutenção do perfil. | 02 | 1 | - O ADMINISTRADOR deve conseguir alterar suas informações com sucesso; |
| 05 | 08 | Baixa |Eu como ADMINISTRADOR desejo cadastrar tipos de alertas para visualizar que tipo de alertas os usuários poderão receber. | 03 | 1 | - O ADMINISTRADOR deve conseguir cadastrar/editar tipos com sucesso; <br> - TODOS OS USUÁRIOS devem poder visualizar os tipos de alertas cadastrados | 
| 02 | 09 | Alta | Eu como ADMINISTRADOR desejo receber dados simulados para alimentar a aplicação. | 13 | 2 | A aplicação deve receber dados (mockados por hora) dos sensores devidamente; <br> - A aplicação deve armazenar os dados da aplicação devidamente; <br> - A aplicação deve garantir a recepção dos dados mesmo sob requisições grandes; |
| 02 | 10 | Alta | Eu como ADMINISTRADOR E USUÁRIO COMUM desejo que os dados recebidos sejam interpretados para dados palpáveis. | 05 | 2 | - A aplicação deve interpretar os dados recebidos conforme os parâmetros configurados por estação. | 
| 03 | 11 | Média | Eu como ADMINISTRADOR E USUÁRIO COMUM desejo visualizar uma dashboard com gráficos informativos sobre a variação dos parâmetros das estações. | 08 | 2 | As dashboards devem possuir filtros por período e estação; <br> - O usuário deve ter a capacidade de definir a unidade de medida padrão da dashboard; <br> - As dashboards devem apresentar conceitos estatísticos; | 
| 01 | 13 | Alta | Eu como ADMINISTRADOR desejo conectar estações à aplicação para poder exibir e manipular seus parâmetros. | 05 | 3 | - A estação deve ter a capacidade de se conectar a aplicação por wifi; <br> - A instalação da estação deve ser simples e rápida; |
| 02 | 14 | Alta | Eu como ADMINISTRADOR desejo receber parâmetros das estações para administrar e visualizar tais dados. | 08 | 3 | - A estação deve coletar os parâmetros à partir dos sensores e enviá-los para o broker (datalogger); <br> - A estação deve garantir que, mesmo que um data não tenha sida coletado devidamente, os outros sejam enviados sem problemas; |
| 05 | 15 | Média | Eu como ADMINISTRADOR E USUÁRIO COMUM desejo receber alertas sobre condições meteorológicas extremas. | 08 | 3 | - O ADMINISTRADOR E USUÁRIO COMUM devem receber alertas sob condições meteorológicas extremas; <br> - O alerta deve ser exibido tanto em notificação do website bem como fora dele (Notificações do navegador); |
| 06 | 16 | Baixa | Eu como USUÁRIO COMUM desejo visualizar guias explicativos sobre os parâmetros e sua coleta para compreender os conceitos físicos por trás dos mesmos. | 05 | 3 | Os guias devem ser ilustrados atrativos para o público infanto-juvenil; <br> - Todos os parâmetros devem apresentar os guias com informações sobre, a coleta, a unidade de medida, a física e no que isso afeta o ambiente (no caso de situação excessiva ou escassa); <br> - Além disso guias sobre a estação; |

<br>

## 📃 Backlog da Sprint

| **RFN** | **Rank** | **Prioridade** | **User Story** | **Estimativa** | **Sprint** | **Critérios de Aceitação** |
|---------|----------|----------------|----------------|----------------|------------|---------------------------|
| 04 | 01 | Alta | Eu como ADMINISTRADOR e USUÁRIO COMUM desejo visualizar as estações conectadas | 08 | 1 | - TODOS OS USUÁRIOS devem visualizar as estações conectadas; <br> - Todas as estações devem exibir o nome e imagem referente; <br> - Paginação contendo 15 itens cada; Barra de pesquisa por nome; |
| 04 | 02 | Alta | Eu como ADMINISTRADOR E USUÁRIO COMUM desejo visualizar os parâmetros dentro de uma estação. | 03 | 1 | - TODOS OS USUÁRIOS devem visualizar os parâmetros das estações e suas devidas unidades se cadastradas; <br> - Parâmetros sem unidade de medida definida devem ser sinalizados por meio um elemento gráfico; |
| 04 | 03 | Alta | Eu como ADMINISTRADOR desejo cadastrar e alterar parâmetros de uma estação. | 05 | 1 | - O ADMINISTRADOR deve conseguir alterar as unidades de medida dos parâmetros de uma estação em específico; <br> - Os parâmetros não alterados devem permanecer com seus respectivos valores após alteração de outros; <br> - Deve ser gravada a data da alteração de tal parâmetro; |
| 04 | 04 | Alta | Eu como ADMINISTRADOR desejo alterar o nome e imagem da estação conectada. | 02 | 1 | - O ADMINISTRADOR deve conseguir alterar o nome e imagem de uma estação; <br> - O nome ou imagem não alterado deve permanecer o mesmo após alteração do outro; <br> - Nome é um campo obrigatório; |
| 07 | 05 | Alta | Eu como ADMINISTRADOR desejo efetuar login para acessar funcionalidades exclusivas do meu papel. | 08 | 1 | - O ADMINISTRADOR deve conseguir efetuar login devidamente na aplicação; |
| 07 | 06 | Baixa | Eu como SUPER ADMINISTRADOR desejo cadastrar outros usuários administradores para facilitar a administração da aplicação. | 03 | 1 | - O SUPER ADMINISTRADOR deve conseguir cadastrar devidamente um novo administrador; | 
| 07 | 07 | Baixa | Eu como ADMINISTRADOR desejo alterar minhas próprias informações de cadastro para a manutenção do perfil. | 02 | 1 | - O ADMINISTRADOR deve conseguir alterar suas informações com sucesso; |
| 05 | 08 | Baixa |Eu como ADMINISTRADOR desejo cadastrar tipos de alertas para visualizar que tipo de alertas os usuários poderão receber. | 03 | 1 | - O ADMINISTRADOR deve conseguir cadastrar/editar tipos com sucesso; <br> - TODOS OS USUÁRIOS devem poder visualizar os tipos de alertas cadastrados | 

# Fluxo

## 1. Criação de Tasks e Épicos

**Objetivo:** Rastrear o trabalho no nível de execução, vinculando histórias e épicos.  
**Responsáveis:** PO e Time de Desenvolvimento.

### Processo
1. **Criar um pai/épico com código do rank do backlog.**  
   - Exemplo: `US-RANK1 – Implementar cadastro de estações`.
2. **Criar as tasks específicas, referenciando o épico.**  
   - Exemplo: `Task: Criar API de cadastro (Pai: US-RANK1)`.

#### Boas práticas
- Manter nomes claros e consistentes.
- Sempre relacionar tasks ao épico correspondente.
- Documentar dependências entre tasks.

---

## 2. Criação de Branch e Commit para Rastreabilidade

**Objetivo:** Garantir rastreabilidade entre requisitos, tarefas e código.  
**Responsáveis:** Time de Desenvolvimento.

### 2.1 Criação da Branch
- **Padrão:** `AT-[ID]-descricao-curta`
- **Exemplo:** `AT-2-implementacao-crud-estacoes`

### 2.2 Commit
- **Mensagem deve conter chave da task + tag + descrição curta.**
- **Estrutura:**  
  `AT-[ID] tag: descrição`
- **Exemplo:**  
  `AT-2 feat: implementar CRUD de estações`

### 2.3 Pull Request
- **O título da PR deve conter a chave da task.**
- **Estrutura:**  
  `AT-[ID] descrição da implementação`
- **Exemplo:**  
  `AT-2 implementação CRUD de estações`

#### Boas práticas
- Descrever no corpo da PR o contexto, o que foi feito e como testar.
- Solicitar revisão de pelo menos 2 pessoa do time.

---

## 3. Processo de Integração na Branch `develop`

**Objetivo:** Garantir que todo código adicionado à branch `develop` seja revisado e validado, mantendo a qualidade e a estabilidade do projeto.  
**Responsáveis:** Time de Desenvolvimento.

## Fluxo de Aprovação
Para que uma nova funcionalidade (feature branch) seja integrada à branch `develop`, ela deve passar por duas etapas obrigatórias de aprovação:

1. **Revisão por Pares (Aprovação Manual)**
   - Após finalizar o desenvolvimento, o programador abre um Pull Request (PR).
   - Outros desenvolvedores da equipe devem revisar as alterações propostas. A aprovação manual deles é o primeiro requisito para que o código possa avançar.

## Conclusão do Processo
- **Merge para `develop`:** O Pull Request só pode ser integrado (merged) à branch `develop` após ser aprovado.
- **Correções Necessárias:** Se houver reprovação em qualquer uma das etapas, o PR é bloqueado. O desenvolvedor responsável deve realizar os ajustes necessários e submeter o código para uma nova rodada de aprovações.

<br>

![Sem título](https://github.com/user-attachments/assets/1d7cf2d1-75bc-4782-9e6b-f6b9f37b52ca)
