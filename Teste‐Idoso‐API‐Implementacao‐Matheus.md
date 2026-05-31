# Implementação do Teste no Postman — Cadastro de Idoso

## Endpoint

`POST /api/idosos`

## Configuração da requisição

| Campo | Valor |
|-------|-------|
| Método | POST |
| URL | http://localhost:5000/api/idosos |
| Content-Type | application/json |

## Coleção

A coleção completa do Postman está disponível no repositório e pode ser importada diretamente (**Import → File**):

[tests/postman/idosos.postman_collection.json](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/postman/idosos.postman_collection.json)

---

## Caso de Teste CT01 — Dados válidos

### Body (Request)

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": "1950-03-15",
  "condicoes": "Hipertensão",
  "observacoes": "Alergia a penicilina"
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
    pm.expect(pm.response.json().mensagem).to.eql("Idoso cadastrado com sucesso");
});
pm.test("Idade calculada corretamente", function () {
    pm.expect(pm.response.json().dados.idade).to.be.a("number");
});
```

---

## Caso de Teste CT02 — Nome vazio

### Body (Request)

```json
{
  "nome": "",
  "dataNascimento": "1950-03-15"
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

## Caso de Teste CT03 — Data de nascimento ausente

### Body (Request)

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": ""
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de data obrigatória", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Data de nascimento obrigatória");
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
  "nome": "Joaquim Pereira",
  "dataNascimento": "15/03/1950"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de data inválida", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Data de nascimento inválida");
});
pm.test("Código de erro DATA_INVALIDA", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("DATA_INVALIDA");
});
```

---

## Caso de Teste CT05 — Data de nascimento no futuro

### Body (Request)

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": "2090-01-01"
}
```

### Scripts (Post-response)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});
pm.test("Mensagem de data futura", function () {
    pm.expect(pm.response.json().mensagem).to.eql("Data de nascimento não pode estar no futuro");
});
pm.test("Código de erro DATA_FUTURA", function () {
    pm.expect(pm.response.json().codigoErro).to.eql("DATA_FUTURA");
});
```
