# Controle de Versão

Este projeto utiliza **Versionamento Semântico** (Semantic Versioning) seguindo o padrão `x.y.z` para identificar e comunicar mudanças entre releases.

## Formato da Versão

Nosso sistema de versionamento segue a estrutura `x.y.z`, onde:

- **`x` (Major/Principal):** Incrementado quando há **grandes mudanças** que podem quebrar compatibilidade com versões anteriores, como refatorações de arquitetura, mudanças na API pública ou alterações estruturais significativas.

- **`y` (Minor/Menor):** Incrementado para **novas funcionalidades e melhorias** que mantêm compatibilidade com versões anteriores. Inclui adição de features, otimizações e aprimoramentos que não alteram o comportamento existente.

- **`z` (Patch/Correção):** Incrementado para **correções menores** como bug fixes, ajustes de segurança, correções de documentação ou incrementos de compilação que não afetam funcionalidades.

## Regras de Incremento

- Quando a versão **Major** é incrementada, as versões **Minor** e **Patch** são resetadas para zero (ex: `1.5.3` → `2.0.0`)
- Quando a versão **Minor** é incrementada, a versão **Patch** é resetada para zero (ex: `1.5.3` → `1.6.0`)
- Cada versão deve aumentar numericamente: `1.9.0` → `1.10.0` → `1.11.0`

## Exemplos de Versionamento

| Mudança | Versão Anterior | Nova Versão | Justificativa |
|---------|----------------|-------------|---------------|
| Correção de bug crítico | `1.2.5` | `1.2.6` | Patch: correção que mantém compatibilidade |
| Nova funcionalidade | `1.2.6` | `1.3.0` | Minor: adição compatível com versão anterior |
| Refatoração da API | `1.3.2` | `2.0.0` | Major: mudança que quebra compatibilidade |

## Política de Release

- **Versão 1.0.0:** Primeira versão estável com API pública definida
- **Versões x.y.z (x ≥ 1):** Seguem rigorosamente as regras do versionamento semântico

## Identificação de Versões

As versões são marcadas através de:
- **Tags Git:** `v1.2.3`, `v2.0.0-beta`, `v1.5.1`
- **Releases:** Cada versão possui release notes detalhando as mudanças
- **CHANGELOG.md:** Registro histórico de todas as alterações por versão

---

Esta estrutura garante que qualquer pessoa do time ou colaborador externo entenda rapidamente o impacto de uma atualização apenas observando o número da versão.


----

# Padrão de Branch

Este documento define o padrão de nomenclatura e fluxo de branches, commits e pull requests para garantir rastreabilidade entre requisitos, tarefas e código.

## 1. Criação de Branch

### Padrão de Nomenclatura
```
AT-[ID]-descricao-curta
```

**Onde:**
- `AT`: Prefixo padrão para identificação de tarefas
- `[ID]`: Número identificador único da tarefa
- `descricao-curta`: Descrição resumida da funcionalidade (usar kebab-case)

### Exemplo
```bash
git checkout -b AT-2-implementacao-crud-estacoes
```

## 2. Padrão de Commit

### Estrutura da Mensagem
```
AT-[ID] tag: descrição
```

**Componentes:**
- `AT-[ID]`: Referência da tarefa
- `tag`: Tipo de alteração (seguindo padrões do Conventional Commits)
- `descrição`: Explicação concisa do que foi implementado

### Tags Recomendadas
- `feat`: Nova funcionalidade
- `fix`: Correção de bug
- `docs`: Alterações na documentação
- `style`: Mudanças de formatação/estilo
- `refactor`: Refatoração de código
- `test`: Adição ou correção de testes
- `chore`: Tarefas de manutenção

### Exemplo
```bash
git commit -m "AT-2 feat: implementar CRUD de estações"
```

## 3. Pull Request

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

1. **Contexto**: Por que essa mudança foi necessária?
2. **O que foi feito**: Lista das principais alterações implementadas
3. **Como testar**: Instruções passo-a-passo para validar as mudanças

#### Template Sugerido:
```markdown
## Contexto
[Descreva o problema ou necessidade que motivou esta implementação]

## O que foi implementado
- [ ] Funcionalidade A
- [ ] Funcionalidade B
- [ ] Correção C

## Como testar
1. Faça checkout da branch
2. Execute os comandos...
3. Verifique se...

## Observações
[Informações adicionais relevantes para os revisores]
```

## 4. Boas Práticas

### Revisão de Código
- **Obrigatório:** Pelo menos 2 aprovações do time antes do merge
- **Recomendado:** Revisão por desenvolvedores seniores em mudanças críticas

### Qualidade do Código
- Commits devem ser atômicos (uma funcionalidade/correção por commit)
- Branches devem ter escopo bem definido
- Mensagens de commit devem ser claras e descritivas

### Processo de Merge
1. Garantir que todos os testes passem
2. Resolver conflitos antes da revisão
3. Squash commits quando apropriado
4. Deletar branch após merge aprovado

## 5. Exemplos Completos

### Fluxo Completo de uma Tarefa

```bash
# 1. Criar branch
git checkout -b AT-15-autenticacao-jwt

# 2. Fazer commits
git commit -m "AT-15 feat: adicionar middleware de autenticação JWT"
git commit -m "AT-15 test: implementar testes para autenticação JWT"
git commit -m "AT-15 docs: atualizar documentação da API"

# 3. Criar Pull Request
Título: "AT-15 implementação de autenticação JWT"
```

### Outros Exemplos de Branches
```
AT-23-correcao-validacao-email
AT-45-integracao-api-externa
AT-67-otimizacao-consultas-banco
AT-89-implementacao-cache-redis
```

---

Este padrão garante que todas as alterações no código sejam facilmente rastreáveis até sua origem (tarefa/requisito) e facilita a manutenção e debugging do projeto.