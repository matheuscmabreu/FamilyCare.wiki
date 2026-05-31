# Implementação do Teste no Postman — Cadastro de Medicamento

## Endpoint

`POST /api/medicamentos`

## Configuração da requisição

| Campo | Valor |
|-------|-------|
| Método | POST |
| URL | http://localhost:5000/api/medicamentos |
| Content-Type | application/json |

## Coleção

A coleção completa do Postman está disponível no repositório:

[tests/postman/medicamentos.postman_collection.json](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/postman/medicamentos.postman_collection.json)

---

## Caso de Teste CT01 — Dados válidos

### Body (Request)

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": "2026-05-30",
  "instrucoes": "Tomar a cada 6 horas"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
pm.test("Status deve ser sucesso", function () {
    pm.expect(pm.response.json().status).to.eql("sucesso");
});
pm.test("Mensagem de sucesso", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Medicamento cadastrado com sucesso");
});
pm.test("Medicamento deve ter ID", function () {
    pm.expect(pm.response.json().dados.id).to.be.a("number");
});
```

---

## Caso de Teste CT02 — Nome vazio

### Body (Request)

```json
{
  "nome": "",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": "2026-05-30"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de nome obrigatório", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Nome obrigatório");
});
pm.test("Código de erro NOME_OBRIGATORIO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("NOME_OBRIGATORIO");
});
```

---

## Caso de Teste CT03 — Data de início ausente

### Body (Request)

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": ""
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de data obrigatória", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Data de início obrigatória");
});
pm.test("Código de erro DATA_OBRIGATORIA", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("DATA_OBRIGATORIA");
});
```

---

## Caso de Teste CT04 — Data em formato inválido

### Body (Request)

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": "01/06/2026"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de data inválida", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Data de início inválida");
});
pm.test("Código de erro DATA_INVALIDA", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## Caso de Teste CT05 — Idoso não encontrado

### Body (Request)

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 99999,
  "dataInicio": "2026-05-30"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});
pm.test("Mensagem de idoso não encontrado", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Idoso não encontrado");
});
pm.test("Código de erro IDOSO_NAO_ENCONTRADO", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("IDOSO_NAO_ENCONTRADO");
});
```
