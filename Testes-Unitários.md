# Testes unitários:
## índice
1. Da unidade de testes;
2. Da arquitetura dos testes;
3. Do ambiente de testes;
4. Da execução de testes;
5. Da análise de testes;

## 1. Da unidade de teste:
<p>Nesse tópico falaremos da unidade de teste. Isso se refere ao que deve ser testado em testes unitários.</p>
<p>Em um quadro geral, testes unitários se referem a uma maneira de testar partes isoladas e pequenas do código, com a finalidade de verificar o comportamento esperado. TESTES UNITÁRIOS NÃO DEVEM DEPENDEM DE OUTRAS PARTES DO SISTEMA (Banco de dados, APIs e etc).</p>
<p>Em primeiro momento, devem ser testadas funções isoladas e funções anônimas. Funções isoladas se referem a funções dentro do código que possuem funcionalidades únicas. Sobre tais funções, devem ser testadas as respostas esperadas além do comportamento esperado caso não possua retorno. Já as funções anônimas se referem a funções que são exportadas dentro de uma variável constante (arquitetura que utilizamos no backend).</p>
<p>Em segundo momento, devem ser testados os métodos de classe. Assim como nas funções isoladas, devem ser  testadas as respostas esperadas além do comportamento esperado pelo método.</p>
<p>Em terceiro plano, devem ser testados módulos (micro-serviço) individuais ou componentes com comportamento específico.</p>
<p>Em quarto em último plano, devem ser testados casos de quina e tratamento de erros. Neste passo nos referimos a inputs com valores incorretos (string em input de inteiro por exemplo), inputs vazios e inputs dados.</p>

## 

