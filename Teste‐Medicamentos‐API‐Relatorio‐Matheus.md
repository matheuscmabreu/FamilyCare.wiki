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

<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/583fe5e5-3e3c-4c71-be72-6b0bf7aeaa2f" />

---

### CT02 — Nome vazio

**Resultado esperado:** 400 — Nome obrigatório
**Resultado obtido:** 400 — Nome obrigatório
**Status:** ✅ Aprovado

<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/bfb73943-11a4-4863-a4f1-ca4ef247cb0c" />

---

### CT03 — Data de início ausente

**Resultado esperado:** 400 — Data de início obrigatória
**Resultado obtido:** 400 — Data de início obrigatória
**Status:** ✅ Aprovado

<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/32e3c4d0-6237-4e18-bb9f-a61c4a4777d3" />

---

### CT04 — Data em formato inválido

**Resultado esperado:** 400 — Data de início inválida
**Resultado obtido:** 400 — Data de início inválida
**Status:** ✅ Aprovado

<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/b6c4697a-756e-4941-b68d-3f930f12552d" />

---

### CT05 — Idoso não encontrado

**Resultado esperado:** 404 — Idoso não encontrado
**Resultado obtido:** 404 — Idoso não encontrado
**Status:** ✅ Aprovado

<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/21f9eb27-c5db-4c72-9538-e19c9a142cee" />

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão

Todos os casos de teste do endpoint `POST /api/medicamentos` foram executados com sucesso, confirmando o comportamento esperado para dados válidos, nome vazio, data de início ausente, data em formato inválido e idoso não encontrado. A funcionalidade de Cadastro de Medicamento (RF-04) atende aos critérios de aceitação validados por particionamento de equivalência.
