# Testes unitários:
## índice
1. Unidade de testes
2. Processo de desenvolvimento
3. Quando é executado um teste unitário
4. Responsabilidades do desenvolvedor

## 1. Unidade de testes
Nossas unidades de testes são:
- Funções anônimas;
- Métodos de classe;
- Caso de uso;

## 2. Processo de desenvolvimento
### Estrutura de pastas
- Criar arquivo de teste .test.ts dentro de:
- /tests/unit

### Ferramentas de desenvolvimento
- Utilizar jest.mock() para mockar dependências fora da unidade;
- Utilizar expect() para testar saídas esperadas da unidade;
- Para o frontend utilizar o mock do next router para simular renderizações de componentes (funções anônimas) caso necessário;
- Utilizar it para exibir uma string explicativa sobre o teste;

## 3. Quando é executado um teste unitário?
Antes de enviar a task para a branch, deve ser executado localmente os testes unitários com o comando:
```npm
npm run test:unit
```
Após isso, será executado os testes automaticamente em todo commit e por PR aberto. Isso serve para a validação da equipe quanto ao que está sendo entregue, e estar ciente de quando uma funcionalidade quebrou parte da aplicação em ambiente remoto.

## 4. Responsabilidades do desenvolvedor
- O desenvolvedor sempre deve entregar juntamente da task pelo menos um teste unitário que teste a nova feature;
- Ao aprovar um PR o desenvolvedor revisor deve verificar se a task contempla um teste unitário de valor;
- Quando a feature quebra um teste anteriormente funcional, é dever do dev de tal feat resolver o erro antes de entregar a task;