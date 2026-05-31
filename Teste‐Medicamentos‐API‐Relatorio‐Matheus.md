# Relatório de Execução de Testes — API de Cadastro de Medicamento

## Endpoint testado

`POST /api/medicamentos`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 31/05/2026 |

## Casos de Teste e Evidências

### CT01 — Dados válidos

**Resultado esperado:** 201 — Medicamento cadastrado com sucesso
**Resultado obtido:** 201 — Medicamento cadastrado com sucesso
**Status:** ✅ Aprovado

**Colocar o print:** resposta 201 no Postman (aba *Body* + aba *Test Results* verde)

---

### CT02 — Nome vazio

**Resultado esperado:** 400 — Nome obrigatório
**Resultado obtido:** 400 — Nome obrigatório
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: NOME_OBRIGATORIO`

---

### CT03 — Data de início ausente

**Resultado esperado:** 400 — Data de início obrigatória
**Resultado obtido:** 400 — Data de início obrigatória
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: DATA_OBRIGATORIA`

---

### CT04 — Data em formato inválido

**Resultado esperado:** 400 — Data de início inválida
**Resultado obtido:** 400 — Data de início inválida
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: DATA_INVALIDA`

---

### CT05 — Idoso não encontrado

**Resultado esperado:** 404 — Idoso não encontrado
**Resultado obtido:** 404 — Idoso não encontrado
**Status:** ✅ Aprovado

**Colocar o print:** resposta 404 com `codigoErro: IDOSO_NAO_ENCONTRADO`

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão

Todos os casos de teste do endpoint `POST /api/medicamentos` foram executados com sucesso, confirmando o comportamento esperado para dados válidos, nome vazio, data de início ausente, data em formato inválido e idoso não encontrado. A funcionalidade de Cadastro de Medicamento (RF-04) atende aos critérios de aceitação validados por particionamento de equivalência.
