## ## TEST PLAN - API DE SHOWS DE K-POP
Versao: 1.0
Data: 01/05/2026
Projeto: K-pop Show Management API
Responsavel: Claudia de Oliveira Mangueira

1. INTRODUCAO
Este documento define o plano de testes para a API de gerenciamento de shows de K-pop, incluindo funcionalidades de cadastro de grupos

O objetivo e garantir que o sistema atenda aos requisitos funcionais e não funcionais, com foco em confiabilidade, consistência de dados e validação de regras de negocio.

2. OBJETIVOS DOS TESTES
- Validar funcionamento dos endpoints da API REST
- Garantir integridade das regras de negocio 
- Identificar falhas funcionais e de integração
- Validar respostas HTTP corretas (status codes e payloads)
- Validar documentação Swagger

3. ESCOPO DOS TESTES

Incluído no escopo:
- API de Grupos (CRUD)
- Autenticação (login, se aplicável)
- Validação de entradas (payloads inválidos)
- Testes de performance

Fora do escopo:
- Interface frontend
- Testes de segurança avançados

4. TIPOS DE TESTE
- Testes funcionais
- Testes de integração
- Testes de API
- Testes de concorrência
- Testes de performance

5. FERRAMENTAS
- Postman
- K6
- GitHub
- Swagger
- VS Code
- Mocha


6. AMBIENTE DE TESTE
- Node.js
- Express.js
- Ambiente local (localhost:3000)
- Banco de dados em memória
- Swagger em /api-docs

7. CRITÉRIOS DE ENTRADA
- API em execução sem erros críticos
- Swagger acessível
- Banco inicializado
- Endpoints implementados
- Postman collection disponível

8. CRITERIOS DE SAIDA
- 100% dos testes críticos executados
- Nenhum bug critico aberto
- Taxa de sucesso maior ou igual a 95%
- Performance dentro do esperado

9. ESTRATÉGIA DE TESTE
- Testes manuais via Postman
- Automação com Mocha, Chai e Supertest
- Testes de carga com K6

10. RISCOS E MITIGAÇÕES
- Concorrência em ingressos: testes com carga
- Inconsistência de dados: validação de integração
- API instável: monitoramento de logs

11. METRICAS DE QUALIDADE
- Taxa de testes aprovados
- Tempo de resposta
- Numero de bugs críticos
- Falhas sob carga

12. ENTREGÁVEIS
- Test Plan
- Test Cases
- Test Execution Report
- Performance Report
- Bug Reports

13. RESPONSABILIDADES
- Desenvolvimento: implementação da API
- QA: planejamento e execução de testes

