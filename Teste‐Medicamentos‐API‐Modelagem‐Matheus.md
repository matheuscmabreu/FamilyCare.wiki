# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`POST /api/medicamentos`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos | Nome, idosoId e dataInicio preenchidos corretamente | 201 — Medicamento cadastrado com sucesso |
| P2 | Nome vazio | Campo nome em branco | 400 — Nome obrigatório |
| P3 | Data de início ausente | Campo dataInicio em branco | 400 — Data de início obrigatória |
| P4 | Data em formato inválido | Data fora do formato ISO (ex: 30/05/2026) | 400 — Data de início inválida |
| P5 | Idoso não existe | ID de idoso não cadastrado no sistema | 404 — Idoso não encontrado |

## Casos de Teste

### CT01 — Partição P1: Dados válidos

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": "2026-05-30",
  "instrucoes": "Tomar a cada 6 horas"
}
```

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso

**Colocar o print:** resposta 201 no Postman (status + body com ID do medicamento)

---

### CT02 — Partição P2: Nome vazio

```json
{
  "nome": "",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": "2026-05-30"
}
```

**Resultado esperado:** 400 — Nome obrigatório

**Colocar o print:** resposta 400 com `codigoErro: NOME_OBRIGATORIO`

---

### CT03 — Partição P3: Data de início ausente

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": ""
}
```

**Resultado esperado:** 400 — Data de início obrigatória

**Colocar o print:** resposta 400 com `codigoErro: DATA_OBRIGATORIA`

---

### CT04 — Partição P4: Data em formato inválido

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 1,
  "dataInicio": "01/06/2026"
}
```

**Resultado esperado:** 400 — Data de início inválida

**Colocar o print:** resposta 400 com `codigoErro: DATA_INVALIDA`

---

### CT05 — Partição P5: Idoso não existe

```json
{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "idosoId": 99999,
  "dataInicio": "2026-05-30"
}
```

**Resultado esperado:** 404 — Idoso não encontrado

**Colocar o print:** resposta 404 com `codigoErro: IDOSO_NAO_ENCONTRADO`
