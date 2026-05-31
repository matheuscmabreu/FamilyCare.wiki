# Documentação da API — Cadastro de Medicamento

## Endpoint

`POST /api/medicamentos`

## Descrição

Responsável pelo cadastro de medicamentos no sistema FamilyCare. Valida dados obrigatórios e verifica se o idoso existe (RF-04).

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "nome": "string",
  "idosoId": "integer",
  "dataInicio": "string (YYYY-MM-DD)",
  "dosagem": "string (opcional)",
  "instrucoes": "string (opcional)",
  "dataFim": "string (YYYY-MM-DD) (opcional)",
  "horarios": "array (opcional)"
}
```

## Respostas

### 201 — Cadastrado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Medicamento cadastrado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Dipirona",
    "dosagem": "500mg",
    "dataInicio": "2026-05-30",
    "dataCriacao": "2026-05-31T21:32:27.215661"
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

### 400 — Data de início obrigatória

```json
{
  "status": "erro",
  "mensagem": "Data de início obrigatória",
  "codigoErro": "DATA_OBRIGATORIA"
}
```

### 400 — Data de início inválida

```json
{
  "status": "erro",
  "mensagem": "Data de início inválida",
  "codigoErro": "DATA_INVALIDA"
}
```

### 404 — Idoso não encontrado

```json
{
  "status": "erro",
  "mensagem": "Idoso não encontrado",
  "codigoErro": "IDOSO_NAO_ENCONTRADO"
}
```
