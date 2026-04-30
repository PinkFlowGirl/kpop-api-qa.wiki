# Testes Automatizados

## Visão Geral

Esta seção descreve a implementação e execução dos testes automatizados da API de K-pop.

Os testes automatizados têm como objetivo validar o comportamento da API de forma rápida, confiável e repetível.

---

## Tecnologias Utilizadas

- Node.js
- Mocha (framework de testes)
- Chai (biblioteca de asserções)
- Supertest (testes de API HTTP)

---

## Estrutura de Pastas

A estrutura de testes está organizada da seguinte forma:

test/
├── auth.test.js
├── groups.test.js


---

## Como executar os testes

### 1. Instalar dependências

```bash
npm install

2. Executar todos os testes

npm test

3. Executar testes específicos

npx mocha test/groups.test.js

Configuração do script de teste

No arquivo package.json, deve existir o seguinte script:

"scripts": {
  "test": "mocha test/**/*.js"
}

---


## Cobertura dos Testes

### Os testes automatizados cobrem as seguintes funcionalidades:

### Autenticação
- Login com sucesso
- Login inválido
- Geração de token
- Acesso a rotas protegidas

### Gestão de Grupos
- Criar grupo
- Listar grupos
- Atualizar grupo
- Deletar grupo

### Validações
- Campos obrigatórios
- Dados inválidos
- Requisições sem token
- IDs inexistentes

---

## Exemplo de Teste

### Criar grupo com sucesso

const request = require('supertest');
const app = require('../app');
const { expect } = require('chai');

describe('POST /groups', () => {
  it('deve criar um grupo com sucesso', async () => {
    const response = await request(app)
      .post('/groups')
      .set('Authorization', 'Bearer TOKEN_VALIDO')
      .send({ name: 'BLACKPINK' });

    expect(response.status).to.equal(201);
    expect(response.body).to.have.property('name', 'BLACKPINK');
  });
});

---

## Rastreabilidade

#### Os testes automatizados estão vinculados aos casos de teste definidos:

- CT01 → auth.test.js
- CT05 → groups.test.js
- CT06 → groups.test.js
- CT10 → groups.test.js

---

### Benefícios

- Execução rápida dos testes
- Redução de erros manuais
- Validação contínua da API
- Facilidade de manutenção

--- 

### Observações
Os testes devem ser executados sempre que houver alteração no código
Novas funcionalidades devem incluir novos testes
Testes devem cobrir cenários positivos e negativos


---



