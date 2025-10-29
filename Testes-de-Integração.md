# Fluxo de Testes

## Testes Unitários



## Testes de Integração

1. Objetivo  
- Validar a integração e o fluxo de dados entre os módulos da aplicação, como fluxos ponta a ponta (API → controlador → banco) e a comunicação dos microsserviços da aplicação (Envio de dados dos sensores → Receptor de dados → Processador de dados → API).   

2. Escopo 
Os testes devem abranger: 
- Fluxos críticos de negócio (MVP); 
- Comunicação entre microsserviços; 
- Persistência e consistência de dados entre bancos (MongoDB e PostgreSQL); 
- Consumo das APIs pelo frontend; 

Fora de escopo: 
- Testes unitários; 
- Testes de UI no frontend; 
- Teste de sistema; 