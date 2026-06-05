# Implementação do Teste no Postman — Cadastro de Cuidador

## Endpoint

`POST /api/cadastro`

## Configuração da requisição

| Campo        | Valor                                |
| ------------ | ------------------------------------ |
| Método       | POST                                 |
| URL          | http://localhost:5000/api/cadastro   |
| Content-Type | application/json                     |

---

## CT-PE-01 — Senha inválida (menos de 6 caracteres)

### Body (Request)

```json
{
  "nome": "Rodger Dias",
  "email": "rodger@teste.com",
  "senha": "123"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de senha inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha inválida");
});
pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("SENHA_INVALIDA");
});
```

---

## CT-PE-02 — Dados válidos

### Body (Request)

```json
{
  "nome": "Rodger Dias",
  "email": "rodger@teste.com",
  "senha": "123456"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Cadastrado com sucesso");
});
pm.test("Status deve ser sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});
pm.test("Dados do cuidador retornados", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("id");
    pm.expect(json.dados.email).to.eql("rodger@teste.com");
});
```

---

## CT-BVA-01 — Fronteira inferior: senha com 5 caracteres

### Body (Request)

```json
{
  "nome": "Rodger Dias",
  "email": "rodger.bva1@teste.com",
  "senha": "12345"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Senha com 5 caracteres deve ser rejeitada", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("SENHA_INVALIDA");
});
```

---

## CT-BVA-02 — Fronteira exata: senha com 6 caracteres

### Body (Request)

```json
{
  "nome": "Rodger Dias",
  "email": "rodger.bva2@teste.com",
  "senha": "123456"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Senha com 6 caracteres deve ser aceita", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});
```

---

## CT-TD-01 — Nome vazio

### Body (Request)

```json
{
  "nome": "",
  "email": "rodger@teste.com",
  "senha": "123456"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de nome obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome obrigatório");
});
```

---

## CT-TD-02 — Email duplicado

### Body (Request)

```json
{
  "nome": "Rodger Dias",
  "email": "maria@helpage.com",
  "senha": "123456"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});
pm.test("Mensagem de email duplicado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email já cadastrado");
});
pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("EMAIL_DUPLICADO");
});
```
