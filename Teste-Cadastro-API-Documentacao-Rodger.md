# Documentação da API — Cadastro de Cuidador

## Endpoint

`POST /api/cadastro`

## Descrição

Responsável pelo registro de novos cuidadores (familiares) no sistema FamilyCare.

## Requisição

### Headers

| Key          | Value            |
| ------------ | ---------------- |
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "email": "string",
  "senha": "string"
}
```

## Respostas

### 201 — Cadastro realizado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Pedro Teste",
    "email": "pedro@teste.com",
    "dataCriacao": "2026-06-05T10:00:00"
  }
}
```

### 400 — Nome obrigatório

```json
{
  "status": "erro",
  "mensagem": "Nome obrigatório",
  "codigoErro": "NOME_OBRIGATORIO"
}
```

### 400 — Email inválido

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
}
```

### 400 — Senha inválida

```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA"
}
```

### 409 — Email já cadastrado

```json
{
  "status": "erro",
  "mensagem": "Email já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO"
}
```
