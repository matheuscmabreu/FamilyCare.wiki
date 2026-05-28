# Documentação da API — Login de Cuidador

## Endpoint

`POST /api/login`

## Descrição

Responsável pela autenticação de cuidadores cadastrados no sistema FamilyCare.

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "email": "string",
  "senha": "string"
}
```

## Respostas

### 200 — Login realizado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Maria Silva",
    "email": "maria@helpage.com",
    "ehAdmin": true
  }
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

### 400 — Senha obrigatória

```json
{
  "status": "erro",
  "mensagem": "Senha obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA"
}
```

### 401 — Credenciais inválidas

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS"
}
```