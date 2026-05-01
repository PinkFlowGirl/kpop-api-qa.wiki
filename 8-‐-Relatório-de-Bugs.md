# Bug Report - Kpop API

## Introdução
Esta página contém defeitos identificados durante os testes da API.

---

## Bug 1 - Duplicação de criação de grupos permitido

### Descrição
API permite criação de grupos com dados duplicados.

### Severidade
Alta

### Resultado esperado
Status 400

### Resultado atual
Status 201


## Bug 2 - TESTE DE ENDPOINT GET /API/GROUPS/ID NO POSTMAN RETORNA DADOS DE OUTRO ID

### Descrição
API permite buscar por id, mas está retornando os dados de outro ida.

### Severidade
Alta

### Resultado esperado
Status 400

### Resultado atual
Status 200


## Bug 3 - TESTE DE ENDPOINT PUT /API/GROUPS/ID NO POSTMAN NÃO ATUALIZA OS DADOS ALTERADOS

### Descrição
API não está encontrado o grupo que foi alterado.

### Severidade
Alta

### Resultado esperado
Status 200

### Resultado atual
Status 404