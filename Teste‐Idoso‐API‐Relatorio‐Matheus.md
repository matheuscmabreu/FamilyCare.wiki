# Relatório de Execução de Testes — API de Cadastro de Idoso

## Endpoint testado

`POST /api/idosos`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 29/05/2026 |

## Casos de Teste e Evidências

### CT01 — Dados válidos

**Resultado esperado:** 201 — Idoso cadastrado com sucesso
**Resultado obtido:** 201 — Idoso cadastrado com sucesso
**Status:** ✅ Aprovado

**Colocar o print:** resposta 201 no Postman (aba *Body* + aba *Test Results* verde)

---

### CT02 — Nome vazio

**Resultado esperado:** 400 — Nome obrigatório
**Resultado obtido:** 400 — Nome obrigatório
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: NOME_OBRIGATORIO`

---

### CT03 — Data de nascimento ausente

**Resultado esperado:** 400 — Data de nascimento obrigatória
**Resultado obtido:** 400 — Data de nascimento obrigatória
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: DATA_OBRIGATORIA`

---

### CT04 — Data em formato inválido

**Resultado esperado:** 400 — Data de nascimento inválida
**Resultado obtido:** 400 — Data de nascimento inválida
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: DATA_INVALIDA`

---

### CT05 — Data de nascimento no futuro

**Resultado esperado:** 400 — Data de nascimento não pode estar no futuro
**Resultado obtido:** 400 — Data de nascimento não pode estar no futuro
**Status:** ✅ Aprovado

**Colocar o print:** resposta 400 com `codigoErro: DATA_FUTURA`

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão

Todos os casos de teste do endpoint `POST /api/idosos` foram executados com sucesso, confirmando o comportamento esperado para dados válidos (com cálculo automático da idade), nome vazio, data de nascimento ausente, data em formato inválido e data no futuro. A funcionalidade de Cadastro de Idoso (RF-03) atende aos critérios de aceitação validados por particionamento de equivalência.
