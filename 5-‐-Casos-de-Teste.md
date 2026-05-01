# Cenários e Casos de Teste

## Visão Geral

Este documento descreve os cenários e casos de teste da API de K-pop, com base nas User Stories e Regras de Negócio.

Cada caso de teste contém:
- ID
- Descrição
- Pré-condição
- Passos
- Resultado esperado

---

# Épico 1 – Autenticação

---

## US01 – Login com sucesso

### Cenário: Login válido

**CT01 – Realizar login com credenciais válidas**
- Pré-condição: Usuário cadastrado
- Passos:
  1. Enviar POST `/login`
  2. Informar credenciais válidas
- Resultado esperado:
  - Status **200**
  - Retorno de token válido

---

## US02 – Login inválido

### Cenário: Login com erro

**CT02 – Login com credenciais inválidas**
- Pré-condição: Nenhuma
- Passos:
  1. Enviar POST `/login`
  2. Informar credenciais inválidas
- Resultado esperado:
  - Status **401**
  - Mensagem de erro

---

## US03 – Acesso com token

### Cenário: Acesso autorizado

**CT03 – Acessar rota protegida com token válido**
- Pré-condição: Usuário autenticado
- Passos:
  1. Enviar requisição para rota protegida
  2. Incluir token válido no header
- Resultado esperado:
  - Status **200**

---

### Cenário: Acesso não autorizado

**CT04 – Acessar rota sem token**
- Pré-condição: Nenhuma
- Passos:
  1. Enviar requisição sem token
- Resultado esperado:
  - Status **401**

---

---

# Épico 2 – Gestão de Grupos

---

## US04 – Criar grupo

### Cenário: Criação com sucesso

**CT05 – Criar grupo com dados válidos**
- Pré-condição: Usuário autenticado
- Passos:
  1. Enviar POST `/groups`
  2. Informar nome válido
- Resultado esperado:
  - Status **201**
  - Grupo criado com sucesso

---

### Cenário: Erro de validação

**CT06 – Criar grupo sem nome**
- Pré-condição: Usuário autenticado
- Passos:
  1. Enviar POST `/groups` sem campo `name`
- Resultado esperado:
  - Status **400**

---

**CT07 – Criar grupo com nome vazio**
- Pré-condição: Usuário autenticado
- Passos:
  1. Enviar POST `/groups` com `name=""`
- Resultado esperado:
  - Status **400**

---

### Cenário: Duplicidade

**CT08 – Criar grupo duplicado**
- Pré-condição: Grupo já cadastrado
- Passos:
  1. Enviar POST `/groups` com nome já existente
- Resultado esperado:
  - Status **400**

---

---

## US05 – Listar grupos

### Cenário: Listagem

**CT09 – Listar grupos com sucesso**
- Pré-condição: Nenhuma
- Passos:
  1. Enviar GET `/groups`
- Resultado esperado:
  - Status **200**
  - Lista de grupos

---

---

## US06 – Atualizar grupo

### Cenário: Atualização com sucesso

**CT10 – Atualizar grupo existente**
- Pré-condição: Grupo cadastrado
- Passos:
  1. Enviar PUT `/groups/{id}`
  2. Informar dados válidos
- Resultado esperado:
  - Status **200**

---

### Cenário: Grupo inexistente

**CT11 – Atualizar grupo inexistente**
- Pré-condição: Nenhuma
- Passos:
  1. Enviar PUT `/groups/{id}` com ID inválido
- Resultado esperado:
  - Status **404**

---

---

## US07 – Deletar grupo

### Cenário: Exclusão com sucesso

**CT12 – Deletar grupo existente**
- Pré-condição: Grupo cadastrado
- Passos:
  1. Enviar DELETE `/groups/{id}`
- Resultado esperado:
  - Status **200**

---

### Cenário: Grupo inexistente

**CT13 – Deletar grupo inexistente**
- Pré-condição: Nenhuma
- Passos:
  1. Enviar DELETE `/groups/{id}` com ID inválido
- Resultado esperado:
  - Status **404**

---

# Rastreabilidade

| Caso de Teste | User Story |
|--------------|-----------|
| CT01 | US01 |
| CT02 | US02 |
| CT03 | US03 |
| CT04 | US03 |
| CT05 | US04 |
| CT06 | US04 |
| CT07 | US04 |
| CT08 | US04 |
| CT09 | US05 |
| CT10 | US06 |
| CT11 | US06 |
| CT12 | US07 |
| CT13 | US07 |

---

# Observações

- Todos os casos de teste foram baseados nas regras de negócio definidas  
- Os cenários cobrem tanto fluxos positivos quanto negativos  
- Esses testes podem ser automatizados com Mocha/Chai  

---