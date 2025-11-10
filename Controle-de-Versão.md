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

## Exemplo de Release Notes

```markdown
# Release v1.3.0

## Novas Funcionalidades (Minor)
- Adicionado sistema de alertas meteorológicos
- Implementado dashboard com gráficos estatísticos
- Criado guias educativos para estudantes

## Melhorias
- Otimização de consultas ao banco de dados
- Melhoria na responsividade do frontend

## Correções
- Corrigido bug na conversão de unidades de temperatura
- Ajustado cálculo de alertas em condições extremas
```

---

Esta estrutura garante que qualquer pessoa do time ou colaborador externo entenda rapidamente o impacto de uma atualização apenas observando o número da versão.
