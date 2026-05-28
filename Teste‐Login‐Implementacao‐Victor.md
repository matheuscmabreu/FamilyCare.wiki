# Implementação do Teste no Postman — Login de Cuidador

## Endpoint

`POST /api/login`

## Configuração da requisição

| Campo | Valor |
|-------|-------|
| Método | POST |
| URL | http://localhost:5000/api/login |
| Content-Type | application/json |

## Caso de Teste CT01 — Email inválido

### Body (Request)

```json
{
  "email": "emailsemarroba",
  "senha": "123456"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de email inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
```

---

## Caso de Teste CT02 — Senha ausente

### Body (Request)

```json
{
  "email": "maria@helpage.com",
  "senha": ""
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de senha obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha obrigatória");
});
```

---

## Caso de Teste CT03 — Credenciais incorretas

### Body (Request)

```json
{
  "email": "maria@helpage.com",
  "senha": "senhaerrada"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});
pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

---

## Caso de Teste CT04 — Credenciais válidas

### Body (Request)

```json
{
  "email": "maria@helpage.com",
  "senha": "123456"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});
pm.test("Status deve ser sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
});
```