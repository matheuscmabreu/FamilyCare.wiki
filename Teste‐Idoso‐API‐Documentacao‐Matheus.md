# Documentação da API — Cadastro de Idoso

## Endpoint

`POST /api/idosos`

## Descrição

Responsável pelo cadastro de idosos no sistema FamilyCare. Calcula automaticamente a idade a partir da data de nascimento (RF-03).

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "dataNascimento": "string (YYYY-MM-DD)",
  "condicoes": "string (opcional)",
  "observacoes": "string (opcional)"
}
```

## Respostas

### 201 — Cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Joaquim Pereira",
    "idade": 76,
    "dataNascimento": "1950-03-15",
    "dataCriacao": "2026-05-29T18:00:14.667734"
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

### 400 — Data de nascimento obrigatória

```json
{
  "status": "erro",
  "mensagem": "Data de nascimento obrigatória",
  "codigoErro": "DATA_OBRIGATORIA"
}
```

### 400 — Data de nascimento inválida

```json
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA"
}
```

### 400 — Data de nascimento no futuro

```json
{
  "status": "erro",
  "mensagem": "Data de nascimento não pode estar no futuro",
  "codigoErro": "DATA_FUTURA"
}
```
