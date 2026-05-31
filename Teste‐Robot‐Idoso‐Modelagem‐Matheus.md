# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela testada

Tela de Cadastro de Idoso — `http://localhost:5000/idosos/novo`

> Acesso protegido: é necessário estar autenticado. O teste realiza login automaticamente antes dos casos.

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos | Nome e data de nascimento preenchidos corretamente | Mensagem "Idoso '...' cadastrado com sucesso." e idoso na listagem |
| P2 | Nome vazio | Campo nome em branco (obrigatório) | Navegador bloqueia o envio; permanece na tela de cadastro |
| P3 | Data de nascimento vazia | Campo data de nascimento em branco (obrigatório) | Navegador bloqueia o envio; permanece na tela de cadastro |

## Casos de Teste

### CT01 — Partição P1: Dados válidos

| Campo | Valor |
|-------|-------|
| Nome | Joaquim Pereira |
| Data de nascimento | 1950-03-15 |

**Resultado esperado:** Mensagem "cadastrado com sucesso" e nome exibido na listagem de idosos.

---

### CT02 — Partição P2: Nome vazio

| Campo | Valor |
|-------|-------|
| Nome | *(vazio)* |
| Data de nascimento | 1950-03-15 |

**Resultado esperado:** Cadastro não é concluído (campo obrigatório bloqueado pelo HTML5); permanece em `/idosos/novo`.

---

### CT03 — Partição P3: Data de nascimento vazia

| Campo | Valor |
|-------|-------|
| Nome | Joaquim Pereira |
| Data de nascimento | *(vazio)* |

**Resultado esperado:** Cadastro não é concluído (campo obrigatório bloqueado pelo HTML5); permanece em `/idosos/novo`.
