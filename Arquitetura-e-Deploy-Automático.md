## 1. Arquitetura

A aplicação **Atmos** está hospedada em uma máquina virtual fornecida pela **Hostinger**, escolhida pelo seu excelente custo-benefício e boa capacidade computacional. O ambiente utiliza o sistema operacional **Ubuntu Linux** pela sua leveza, estabilidade e ampla compatibilidade com ferramentas de produção.  
Toda a infraestrutura é orquestrada via **Docker**, garantindo padronização, portabilidade e facilidade de manutenção.

### 1.1 Carga Esperada e Escalabilidade

O sistema foi projetado para suportar aproximadamente:

- **10 usuários simultâneos**
- **200 estações conectadas enviando dados**

A arquitetura atual foi dimensionada com margem de segurança, permitindo que o sistema escale facilmente conforme o projeto evolua.

### 1.2 Custos

Os custos estimados da infraestrutura são:

- **Máquina Hostinger:** R$ 54,99/mês  
- **Domínio:** R$ 81,99/ano  

No total, o cliente terá um investimento aproximado de **R$ 61,82 por mês**.

### 1.3 Política de Dados e Segurança

- Todas as **rotas privadas** são protegidas por autenticação.  
- Dados sensíveis — como senhas — são **criptografados**.  
- A política de persistência prevê que **todos os registros armazenados em produção devem ser mantidos**, garantindo integridade histórica e rastreabilidade.

### 1.4 Ambientes da Máquina

A máquina foi dividida em dois ambientes isolados: **Produção** e **Staging**, cada um possuindo rotas, banco de dados e tópicos dedicados.

#### 1.4.1 Produção
- Utilizado pelos usuários finais.  
- O banco de dados **não pode ser apagado**.  
- Inclui um **load balancer** para garantir estabilidade e distribuir o tráfego de forma eficiente.

#### 1.4.2 Staging
- Usado pela equipe de desenvolvimento para testes de funcionalidades e validações.  
- O ambiente é **resetado a cada nova release**, mantendo sempre um estado limpo para homologações.

### 1.5 Diagrama da Arquitetura

<img width="1200" height="500" alt="Frame 2594" src="https://github.com/user-attachments/assets/2819cb41-d3a6-4337-a3e0-bc2f5fb573a9" />

### 1.6 Teste de Carga e Teste de Estresse

<img width="1918" height="448" alt="image" src="https://github.com/user-attachments/assets/8404fdb6-190f-42a1-a99b-2e23df5190d4" />



---

## 2. Deploy Automático

O processo de deploy é totalmente automatizado por meio de um workflow configurado no **GitHub Actions**, utilizando o **GitHub Container Registry (GHCR)** para distribuição das novas imagens Docker.  
O workflow cuida tanto do deploy em **staging** quanto em **produção**, de acordo com a branch afetada.

### 2.1 Política de Deploy

- **Push na branch `release` → Deploy em Staging**  
- **Push na branch `main` → Deploy em Produção**

### 2.2 Passo a Passo do Workflow

1. Configuração do arquivo **.yml** no repositório.  
2. Definição dos **Secrets** no GitHub (incluindo chave SSH para acesso à máquina).  
3. Realização de push para as branches **main** ou **release**.  
4. Autenticação com o **GHCR**.  
5. Build de uma nova imagem Docker com o conteúdo atualizado da branch.  
6. Criação das tags:  
   - `nomeRepositorio-ambiente:SHA_do_commit` (versionamento detalhado)  
   - `latest` (facilitando consumo na máquina)  
7. Envio da imagem para o registro via `docker push`.  
8. Conexão remota na máquina via SSH.  
9. Acesso ao diretório do repositório.  
10. Atualização da imagem do serviço utilizando a tag **latest**.  
11. Reconstrução e reinicialização dos containers através do **docker-compose**.