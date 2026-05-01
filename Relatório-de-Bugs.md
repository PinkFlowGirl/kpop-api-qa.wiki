# Bug Report - Kpop API

## Introdução
Esta página contém defeitos identificados durante os testes da API.

---

## Bug 1 - Validação incorreta em debutYear

### Descrição
A API aceita valores não numéricos no campo `debutYear`.

### Severidade
Alta

### Resultado esperado
Status 400

### Resultado atual
Status 201

---

## Bug 2 - Members vazio permitido

### Descrição
API permite criação de grupo com array de membros vazio.

### Severidade
Média

### Resultado esperado
Status 400

### Resultado atual
Status 201