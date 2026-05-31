# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`POST /api/idosos`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos | Nome preenchido e data de nascimento válida no passado | 201 — Idoso cadastrado com sucesso |
| P2 | Nome vazio | Campo nome em branco | 400 — Nome obrigatório |
| P3 | Data ausente | Campo dataNascimento em branco | 400 — Data de nascimento obrigatória |
| P4 | Data em formato inválido | Data fora do formato ISO (ex: 15/03/1950) | 400 — Data de nascimento inválida |
| P5 | Data no futuro | Data de nascimento posterior à data atual | 400 — Data de nascimento não pode estar no futuro |

## Casos de Teste

### CT01 — Partição P1: Dados válidos

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": "1950-03-15",
  "condicoes": "Hipertensão",
  "observacoes": "Alergia a penicilina"
}
```

**Resultado esperado:** 201 — Idoso cadastrado com sucesso

**Colocar o print:** resposta 201 no Postman (status + body com `idade` calculada)

---

### CT02 — Partição P2: Nome vazio

```json
{
  "nome": "",
  "dataNascimento": "1950-03-15"
}
```

**Resultado esperado:** 400 — Nome obrigatório

**Colocar o print:** resposta 400 com `codigoErro: NOME_OBRIGATORIO`

---

### CT03 — Partição P3: Data de nascimento ausente

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": ""
}
```

**Resultado esperado:** 400 — Data de nascimento obrigatória

**Colocar o print:** resposta 400 com `codigoErro: DATA_OBRIGATORIA`

---

### CT04 — Partição P4: Data em formato inválido

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": "15/03/1950"
}
```

**Resultado esperado:** 400 — Data de nascimento inválida

**Colocar o print:** resposta 400 com `codigoErro: DATA_INVALIDA`

---

### CT05 — Partição P5: Data de nascimento no futuro

```json
{
  "nome": "Joaquim Pereira",
  "dataNascimento": "2090-01-01"
}
```

**Resultado esperado:** 400 — Data de nascimento não pode estar no futuro

**Colocar o print:** resposta 400 com `codigoErro: DATA_FUTURA`
