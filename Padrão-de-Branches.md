# Padrão de Branches e Commits

Este documento define o padrão de nomenclatura e fluxo de branches, commits e pull requests para garantir rastreabilidade entre requisitos, tarefas e código.

## Estratégia de Branches

O projeto utiliza uma estratégia de versionamento com três branches principais:

- **`main`** → Versão estável (produção)
- **`release`** → Preparação para publicação
- **`develop`** → Desenvolvimento ativo

## 1. Criação de Branch

### Padrão de Nomenclatura
```
AT-[ID]-descricao-curta
```

**Onde:**
- `AT`: Prefixo padrão para identificação de tarefas
- `[ID]`: Número identificador único da tarefa no Jira
- `descricao-curta`: Descrição resumida da funcionalidade (usar kebab-case)

### Exemplo
```bash
git checkout -b AT-2-implementacao-crud-estacoes
```

### Outros Exemplos
```bash
AT-23-correcao-validacao-email
AT-45-integracao-api-externa
AT-67-otimizacao-consultas-banco
AT-89-implementacao-cache-redis
```

## 2. Padrão de Commit

### Estrutura da Mensagem
```
AT-[ID] tag: descrição
```

**Componentes:**
- `AT-[ID]`: Referência da tarefa no Jira
- `tag`: Tipo de alteração (seguindo Conventional Commits)
- `descrição`: Explicação concisa do que foi implementado

### Tags Recomendadas

| Tag | Uso | Exemplo |
|-----|-----|---------|
| `feat` | Nova funcionalidade | `AT-2 feat: implementar CRUD de estações` |
| `fix` | Correção de bug | `AT-15 fix: corrigir validação de email` |
| `docs` | Alterações na documentação | `AT-23 docs: atualizar README com guia de instalação` |
| `style` | Formatação/estilo | `AT-34 style: aplicar prettier no código` |
| `refactor` | Refatoração de código | `AT-45 refactor: extrair lógica de validação` |
| `test` | Testes | `AT-56 test: adicionar testes unitários para AuthService` |
| `chore` | Manutenção | `AT-67 chore: atualizar dependências` |

### Exemplos de Commits
```bash
git commit -m "AT-2 feat: implementar CRUD de estações"
git commit -m "AT-15 test: implementar testes para autenticação JWT"
git commit -m "AT-23 docs: atualizar documentação da API"
git commit -m "AT-34 fix: corrigir cálculo de alertas meteorológicos"
```

## 3. Pull Request (PR)

### Título da PR
```
AT-[ID] descrição da implementação
```

### Exemplo
```
AT-2 implementação CRUD de estações
```

### Estrutura do Corpo da PR

O corpo da pull request deve conter:

1. **Contexto**: Link para a task no Jira e razão da mudança
2. **O que foi feito**: Lista das principais alterações implementadas
3. **Como testar**: Instruções passo-a-passo para validar as mudanças
4. **Checklist**: Verificações antes do merge

#### Template de PR
```markdown
# [NOME_DA_TASK](LINK_DA_TASK_NO_JIRA)

## Contexto
Breve explicação do problema ou necessidade que motivou esta implementação.

## O que foi feito:
- Adicionado endpoint `/api/estacoes` para listagem de estações
- Implementado validação de dados de entrada
- Corrigido bug na conversão de unidades de temperatura
- Adicionado testes unitários para o serviço de estações

## Como testar:
1. Inicie o servidor backend com `npm start`
2. Acesse a rota `GET /api/estacoes`
3. Verifique se a resposta contém array de estações

**Casos específicos de teste:**
- **Validação de formulário:** Tente enviar dados inválidos e verifique as mensagens de erro
- **Paginação:** Verifique se a paginação funciona corretamente com mais de 15 estações
    
## Checklist 
- [ ] Código revisado e sem console.logs desnecessários
- [ ] Testes unitários adicionados e passando
- [ ] Testes de integração adicionados (quando aplicável)
- [ ] Documentação atualizada
- [ ] Build passando no CI/CD
- [ ] Adicionadas novas dependências (listar se sim)
```

## 4. Fluxo de Desenvolvimento

### Desenvolvimento (FEAT → DEVELOP)

1. Desenvolvedor cria branch a partir de `develop`:
```bash
git checkout develop
git pull origin develop
git checkout -b AT-15-autenticacao-jwt
```

2. Desenvolve a funcionalidade com commits atômicos:
```bash
git commit -m "AT-15 feat: adicionar middleware de autenticação JWT"
git commit -m "AT-15 test: implementar testes para autenticação JWT"
git commit -m "AT-15 docs: atualizar documentação da API"
```

3. Cria **branch de teste** a partir da última `feat`:
```bash
git checkout -b AT-15-test-autenticacao-jwt
# Implementa testes de integração
git commit -m "AT-15 test: adicionar testes de integração para JWT"
```

4. Merge da branch de teste na `feat`:
```bash
git checkout AT-15-autenticacao-jwt
git merge AT-15-test-autenticacao-jwt
```

5. Abre **Pull Request** para `develop`:
   - Todos os testes (unitários + integração) executam automaticamente
   - Em caso de falha, desenvolvedor corrige na própria branch
   - Pelo menos **2 aprovações** são necessárias

6. Após aprovação, merge em `develop`

### Release (DEVELOP → RELEASE)

1. No **MR para `release`**, todos os testes rodam novamente
2. Em caso de falhas:
   - Erros reportados para a equipe
   - Criação de **branches de hotfix** a partir de `develop`:
```bash
git checkout develop
git checkout -b AT-99-hotfix-validacao-estacao
```

### Produção (RELEASE → MAIN)

1. Após todos os testes aprovados em `release`
2. Cria-se **MR para `main`**
3. Testes executam mais uma vez
4. Após aprovação, merge em `main`
5. Deploy automático via GitHub Actions

## 5. Boas Práticas

### Commits
- ✅ Commits atômicos (uma funcionalidade/correção por commit)
- ✅ Mensagens claras e descritivas
- ✅ Sempre referenciar o ID da task (AT-XX)
- ❌ Evitar commits genéricos como "fix", "update", "changes"

### Branches
- ✅ Escopo bem definido
- ✅ Nome descritivo e em kebab-case
- ✅ Criar a partir de `develop` atualizada
- ✅ Deletar branch após merge aprovado
- ❌ Não trabalhar diretamente em `develop`, `release` ou `main`

### Pull Requests
- ✅ Preencher template completo
- ✅ Garantir que todos os testes passam
- ✅ Resolver conflitos antes da revisão
- ✅ Responder comentários dos revisores
- ✅ Pelo menos 2 aprovações antes do merge
- ❌ Não fazer merge sem aprovação
- ❌ Não ignorar falhas nos testes

### Code Review
- ✅ Revisar lógica de negócio
- ✅ Verificar testes adequados
- ✅ Validar padrões de código
- ✅ Sugerir melhorias construtivamente
- ✅ Aprovar apenas quando código estiver pronto

## 6. Rastreabilidade

O padrão de nomenclatura garante rastreabilidade completa:

```
Requisito (RFN) → User Story → Task (Jira AT-XX) → Branch → Commits → PR → Merge
```

**Exemplo de rastreabilidade:**
- **RFN07:** Cadastro e gestão de administradores
- **User Story:** "Eu como SUPER ADMIN desejo cadastrar outros administradores"
- **Task Jira:** AT-15 - Implementar autenticação JWT
- **Branch:** `AT-15-autenticacao-jwt`
- **Commits:** `AT-15 feat: ...`, `AT-15 test: ...`
- **PR:** `AT-15 implementação de autenticação JWT`

Este fluxo permite que qualquer alteração no código seja facilmente rastreada até sua origem (requisito/user story) e facilita debugging e manutenção do projeto.
