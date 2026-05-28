# Documentação da API — Cadastro de Cuidador

## Endpoint

`POST /api/cadastro`

## Descrição

Responsável pelo cadastro de novos cuidadores no sistema FamilyCare.

## Requisição

### Headers

| Key | Value |
|-----|-------|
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

### 201 — Cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Cadastrado com sucesso",
  "dados": {
    "id": 4,
    "nome": "Carlos Teste",
    "email": "carlos@teste.com",
    "dataCriacao": "2026-05-28T14:22:42.855107"
  }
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

### 400 — Email inválido

```json
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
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

### 409 — Email já cadastrado

```json
{
  "status": "erro",
  "mensagem": "Email já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO"
}
```