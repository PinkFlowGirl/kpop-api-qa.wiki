# Casos de Testes – API K-Pop 

## Objetivo

Este documento contém os Casos de Testes da API de gerenciamento de sistema de shows de K-pop, cobrindo autenticação, grupos, conforme boas práticas da ISO/IEC/IEEE 29119.

---

## Escopo

Endpoints cobertos:

* Auth (Login/Register)
* Groups

---

## Test Cases – Auth

TC-POST-01 – Cadastro válido de grupo

Descrição: Validar criação de grupo com dados válidos.
Pré-condição: API ativa

- Entrada:
```json
{
  "name": "IVE",
  "debutYear": 2021,
  "fandom": "DIVE",
  "generation": 4
}
```
- Resultado esperado: 201 Created
- Retorna objeto criado com ID
- Dados persistidos corretamente


---

### TC-POST-02 – Nome obrigatório ausente

Request:

{
  "debutYear": 2021,
  "fandom": "DIVE",
  "generation": 4
}

* **Endpoint:** POST /auth/register
* **Passos:**

  1. Enviar email já cadastrado
* **Resultado esperado:**

  * Status 409
  * Mensagem de conflito

---

### TC-03 – Login com credenciais válidas

* **Endpoint:** POST /auth/login
* **Passos:**

  1. Enviar email e senha válidos
* **Resultado esperado:**

  * Status 200
  * Token JWT retornado

---

### TC-04 – Login com senha inválida

* **Endpoint:** POST /auth/login
* **Passos:**

  1. Enviar email válido e senha incorreta
* **Resultado esperado:**

  * Status 401

---

## 4. Test Cases – Groups

### TC-05 – Criar grupo K-pop

* **Endpoint:** POST /groups
* **Pré-condição:** Usuário autenticado
* **Passos:**

  1. Enviar nome do grupo e membros
* **Resultado esperado:**

  * Status 201
  * Grupo criado

---

### TC-06 – Listar grupos

* **Endpoint:** GET /groups
* **Passos:**

  1. Fazer requisição
* **Resultado esperado:**

  * Status 200
  * Lista de grupos retornada

---

### TC-07 – Buscar grupo por ID inexistente

* **Endpoint:** GET /groups/:id
* **Passos:**

  1. Informar ID inválido
* **Resultado esperado:**

  * Status 404

---

## 5. Test Cases – Shows

### TC-08 – Criar show com sucesso

* **Endpoint:** POST /shows
* **Pré-condição:** Grupo existente
* **Passos:**

  1. Enviar data, local, grupo
* **Resultado esperado:**

  * Status 201

---

### TC-09 – Criar show com data inválida

* **Endpoint:** POST /shows
* **Passos:**

  1. Enviar data no passado
* **Resultado esperado:**

  * Status 400

---

### TC-10 – Listar shows

* **Endpoint:** GET /shows
* **Passos:**

  1. Fazer requisição
* **Resultado esperado:**

  * Status 200

---

## 6. Test Cases – Tickets

### TC-11 – Comprar ingresso com sucesso

* **Endpoint:** POST /tickets
* **Pré-condição:** Show com vagas disponíveis
* **Passos:**

  1. Enviar ID do show
  2. Confirmar compra
* **Resultado esperado:**

  * Status 201
  * Ingresso criado

---

### TC-12 – Comprar ingresso em show lotado

* **Endpoint:** POST /tickets
* **Passos:**

  1. Tentar compra em show sem vagas
* **Resultado esperado:**

  * Status 409
  * Mensagem de lotação atingida

---

### TC-13 – Listar ingressos do usuário

* **Endpoint:** GET /tickets
* **Pré-condição:** Usuário autenticado
* **Resultado esperado:**

  * Status 200
  * Lista de ingressos

---

## 7. Critérios Gerais

* Todos os endpoints devem validar autenticação quando aplicável
* Todas as respostas devem seguir padrão JSON
* Erros devem retornar mensagens claras e status HTTP corretos

---

## 8. Observações

Este documento pode ser expandido conforme evolução da API (ex: validações adicionais, testes de carga, testes de concorrência para ingressos).
