# Plano de Testes

## 1. Objetivo

Este plano de testes tem como objetivo garantir a qualidade da API de grupos de K-pop, validando que todas as funcionalidades atendem às User Stories e às Regras de Negócio definidas.

---

## 2. Escopo

Serão testadas as seguintes funcionalidades:

### Autenticação
- Login de usuário
- Validação de token
- Acesso a rotas protegidas

### Gestão de Grupos
- Cadastro de grupos
- Listagem de grupos
- Atualização de grupos
- Exclusão de grupos

---

## 3. Fora do Escopo

- Interface gráfica (frontend)
- Integrações externas
- Testes de segurança avançados

---

## 4. Tipos de Teste

Serão realizados os seguintes tipos de teste:

- Testes funcionais  
- Testes de integração  
- Testes automatizados  
- Testes de performance  

---

## 5. Ferramentas

- Postman (testes manuais)
- Mocha + Chai (testes automatizados)
- k6 (testes de performance)
- Swagger (documentação da API)

---

## 6. Ambiente de Teste

- Node.js
- API rodando localmente (`localhost`)
- Banco de dados em memória

---

## 7. Critérios de Entrada

Os testes só poderão iniciar quando:

- A API estiver em execução  
- Todas as rotas estiverem implementadas  
- O ambiente estiver configurado corretamente  

---

## 8. Critérios de Saída

Os testes serão considerados concluídos quando:

- Todos os cenários de teste forem executados  
- Bugs forem identificados e documentados  
- Resultados forem registrados  

---

## 9. Riscos

- Falhas na autenticação  
- Dados inconsistentes  
- Problemas de performance sob carga  
- Erros de validação não tratados  

---

## 10. Estratégia de Testes

A estratégia adotada será:

- Validação das regras de negócio através de testes funcionais  
- Cobertura das User Stories com cenários de teste  
- Automação dos principais fluxos  
- Execução de testes de carga com k6  

---

## 11. Rastreabilidade

Os testes serão baseados em:

- User Stories (documentadas no Wiki)  
- Regras de Negócio (documentadas no Wiki)  

Cada cenário de teste estará vinculado a uma ou mais User Stories.

---

## 12. Observações

- Este plano de testes serve como guia para execução e validação da qualidade da API  
- Deve ser atualizado conforme novas funcionalidades forem adicionadas  
- Todos os testes devem ser documentados e reproduzíveis  

---