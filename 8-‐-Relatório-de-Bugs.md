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