# Fluxo de Desenvolvimento

Este documento define o padrão completo de trabalho com Git, incluindo nomenclatura de branches, commits, pull requests e fluxo de integração de código.

## Estratégia de Branches

O projeto utiliza **Git Flow** com três branches principais:

- **`main`** → Versão estável (produção)
- **`release`** → Preparação para publicação
- **`develop`** → Desenvolvimento ativo

<img src = "https://github.com/SkyFlyTeam/Atmos-documentation/blob/main/docs/img/Processos.png?raw=true">

---

## 1. Padrão de Nomenclatura de Branches

### Formato
```
AT-[ID]-descricao-curta
```

**Componentes:**
- `AT`: Prefixo padrão para identificação de tarefas
- `[ID]`: Número identificador único da tarefa no Jira
- `descricao-curta`: Descrição resumida da funcionalidade (kebab-case)

### Exemplos
```bash
AT-2-implementacao-crud-estacoes
AT-15-autenticacao-jwt
AT-23-correcao-validacao-email
AT-45-integracao-api-externa
AT-67-otimizacao-consultas-banco
AT-89-implementacao-cache-redis
```

### Criação de Branch
```bash
# Sempre criar a partir de develop atualizada
git checkout develop
git pull origin develop
git checkout -b AT-2-implementacao-crud-estacoes
```

---

## 2. Padrão de Commits

### Estrutura da Mensagem
```
AT-[ID] tag: descrição
```

**Componentes:**
- `AT-[ID]`: Referência da tarefa no Jira
- `tag`: Tipo de alteração (Conventional Commits)
- `descrição`: Explicação concisa do que foi implementado

### Tags Recomendadas

| Tag | Uso | Exemplo |
|-----|-----|---------|
| `feat` | Nova funcionalidade | `AT-2 feat: implementar CRUD de estações` |
| `fix` | Correção de bug | `AT-15 fix: corrigir validação de email` |
| `docs` | Documentação | `AT-23 docs: atualizar README com guia de instalação` |
| `style` | Formatação/estilo | `AT-34 style: aplicar prettier no código` |
| `refactor` | Refatoração | `AT-45 refactor: extrair lógica de validação` |
| `test` | Testes | `AT-56 test: adicionar testes unitários para AuthService` |
| `chore` | Manutenção | `AT-67 chore: atualizar dependências` |

### Exemplos de Commits
```bash
git commit -m "AT-2 feat: implementar CRUD de estações"
git commit -m "AT-15 test: implementar testes para autenticação JWT"
git commit -m "AT-23 docs: atualizar documentação da API"
git commit -m "AT-34 fix: corrigir cálculo de alertas meteorológicos"
```

---

## 3. Pull Request (PR)

### Título da PR
```
AT-[ID] descrição da implementação
```

**Exemplo:**
```
AT-2 implementação CRUD de estações
```

### Template de PR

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

---

## 4. Fluxo Completo de Desenvolvimento

### Fase 1: Desenvolvimento (FEAT → DEVELOP)

**1. Criar branch de feature**
```bash
git checkout develop
git pull origin develop
git checkout -b AT-15-autenticacao-jwt
```

**2. Desenvolver com commits atômicos**
```bash
git commit -m "AT-15 feat: adicionar middleware de autenticação JWT"
git commit -m "AT-15 test: implementar testes para autenticação JWT"
git commit -m "AT-15 docs: atualizar documentação da API"
```

**3. Criar branch de teste (quando aplicável)**
```bash
git checkout -b AT-15-test-autenticacao-jwt
# Implementa testes de integração
git commit -m "AT-15 test: adicionar testes de integração para JWT"
```

**4. Merge da branch de teste na feature**
```bash
git checkout AT-15-autenticacao-jwt
git merge AT-15-test-autenticacao-jwt
```

**5. Abrir Pull Request para `develop`**
- Todos os testes (unitários + integração) executam automaticamente
- Em caso de falha, desenvolvedor corrige na própria branch
- **Mínimo de 2 aprovações** necessárias
- Code review obrigatório

**6. Merge em `develop`**
- Após aprovação, merge é realizado
- Branch de feature é deletada

---

### Fase 2: Release (DEVELOP → RELEASE)

**1. Criar MR para `release`**
- Todos os testes rodam novamente
- Validação completa do código

**2. Em caso de falhas**
- Erros são reportados para a equipe
- Criação de **branches de hotfix**:
```bash
git checkout develop
git checkout -b AT-99-hotfix-validacao-estacao
# Corrige o problema
git commit -m "AT-99 fix: corrigir validação de estação"
# Abre PR para develop
```

**3. Aprovação**
- Após todos os testes passarem
- Merge em `release`

---

### Fase 3: Produção (RELEASE → MAIN)

**1. Criar MR para `main`**
- Testes executam mais uma vez
- Validação final

**2. Aprovação e Deploy**
- Após aprovação, merge em `main`
- **Deploy automático** via GitHub Actions
- Tag de versão criada automaticamente

---

## 5. Boas Práticas

### ✅ Commits
- Commits atômicos (uma funcionalidade/correção por commit)
- Mensagens claras e descritivas
- Sempre referenciar o ID da task (AT-XX)

### ❌ Evitar
- Commits genéricos ("fix", "update", "changes")
- Commits grandes com múltiplas alterações não relacionadas
- Commits sem testes

### ✅ Branches
- Escopo bem definido
- Nome descritivo em kebab-case
- Criar a partir de `develop` atualizada
- Deletar após merge aprovado

### ❌ Evitar
- Trabalhar diretamente em `develop`, `release` ou `main`
- Branches com escopo muito amplo
- Branches abandonadas sem merge ou delete

### ✅ Pull Requests
- Preencher template completo
- Garantir que todos os testes passam
- Resolver conflitos antes da revisão
- Responder comentários dos revisores
- Pelo menos 2 aprovações antes do merge

### ❌ Evitar
- Merge sem aprovação
- Ignorar falhas nos testes
- PRs sem descrição ou contexto
- PRs muito grandes (> 500 linhas)

### ✅ Code Review
- Revisar lógica de negócio
- Verificar testes adequados
- Validar padrões de código
- Sugerir melhorias construtivamente
- Aprovar apenas quando código estiver pronto

---

## 6. Rastreabilidade

O padrão garante rastreabilidade completa do código:

```
Requisito (RFN) → User Story → Task (Jira AT-XX) → Branch → Commits → PR → Merge
```

### Exemplo Completo de Rastreabilidade

- **RFN07:** Cadastro e gestão de administradores
- **User Story:** "Eu como SUPER ADMIN desejo cadastrar outros administradores"
- **Task Jira:** AT-15 - Implementar autenticação JWT
- **Branch:** `AT-15-autenticacao-jwt`
- **Commits:** 
  - `AT-15 feat: adicionar middleware de autenticação JWT`
  - `AT-15 test: implementar testes para autenticação JWT`
  - `AT-15 docs: atualizar documentação da API`
- **PR:** `AT-15 implementação de autenticação JWT`
- **Merge:** Em `develop`, depois `release`, depois `main`

---

## 7. Resolução de Conflitos

### Quando ocorrem conflitos

**1. Atualizar branch antes de resolver**
```bash
git checkout develop
git pull origin develop
git checkout AT-15-autenticacao-jwt
git merge develop
```

**2. Resolver conflitos manualmente**
- Editar arquivos com conflitos
- Escolher qual versão manter
- Remover marcadores de conflito (`<<<<`, `====`, `>>>>`)

**3. Commit da resolução**
```bash
git add .
git commit -m "AT-15 chore: resolver conflitos com develop"
git push origin AT-15-autenticacao-jwt
```

---

## 8. Comandos Úteis

### Verificar status
```bash
git status
git log --oneline -10
```

### Atualizar branch local
```bash
git fetch origin
git pull origin develop
```

### Desfazer último commit (mantendo alterações)
```bash
git reset --soft HEAD~1
```

### Ver diferenças
```bash
git diff develop
git diff AT-15-autenticacao-jwt
```

### Limpar branches locais deletadas remotamente
```bash
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -D
```

---

Este fluxo garante qualidade, rastreabilidade e colaboração eficiente entre todos os membros da equipe.
