# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela testada

Tela de Cadastro de Medicamento — `http://localhost:5000/medicamentos/novo`

> Acesso protegido: é necessário estar autenticado. O teste realiza login automaticamente.

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos | Nome, dosagem e data de início preenchidos corretamente, idoso selecionado | Redirecionado para `/medicamentos/` com mensagem "cadastrado com sucesso" |
| P2 | Nome vazio | Campo nome em branco (obrigatório) | Navegador bloqueia o envio; permanece na tela de cadastro |
| P3 | Data de início vazia | Campo data de início em branco (obrigatório) | Navegador bloqueia o envio; permanece na tela de cadastro |

## Casos de Teste

### CT01 — Partição P1: Dados válidos

| Campo | Valor |
|-------|-------|
| Idoso | Maria Silva |
| Nome | Dipirona |
| Dosagem | 500mg |
| Data de início | 2026-05-30 |

**Resultado esperado:** Redirecionado para `/medicamentos/` e mensagem "cadastrado com sucesso".

---

### CT02 — Partição P2: Nome vazio

| Campo | Valor |
|-------|-------|
| Idoso | Maria Silva |
| Nome | *(vazio)* |
| Dosagem | 500mg |
| Data de início | 2026-05-30 |

**Resultado esperado:** Cadastro não é concluído (campo obrigatório bloqueado pelo HTML5); permanece em `/medicamentos/novo`.

---

### CT03 — Partição P3: Data de início vazia

| Campo | Valor |
|-------|-------|
| Idoso | Maria Silva |
| Nome | Dipirona |
| Dosagem | 500mg |
| Data de início | *(vazio)* |

**Resultado esperado:** Cadastro não é concluído (campo obrigatório bloqueado pelo HTML5); permanece em `/medicamentos/novo`.
