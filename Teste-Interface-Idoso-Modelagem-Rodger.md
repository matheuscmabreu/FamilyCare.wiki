# Modelagem de Teste de Interface — Cadastro de Idoso

## Funcionalidade

Tela de cadastro de idoso (`/idosos/novo`) — RF-03: Cadastrar perfil do idoso.

## Ferramenta

Robot Framework + SeleniumLibrary + Firefox

## Técnicas Aplicadas

---

## 1. Particionamento de Equivalência (PE)

O formulário possui dois campos obrigatórios: **nome** e **data de nascimento**.

### Partições de Equivalência

| Índice | Campo            | Partição           | Descrição                         | Resultado Esperado                    |
| ------ | ---------------- | ------------------ | --------------------------------- | ------------------------------------- |
| P1     | nome             | Válido             | Nome preenchido corretamente      | Idoso cadastrado, redireciona à lista |
| P2     | nome             | Inválido (vazio)   | Nome em branco                    | Bloqueio pelo HTML5 `required`        |
| P3     | data_nascimento  | Válida             | Data no passado no formato correto| Idoso cadastrado, redireciona à lista |
| P4     | data_nascimento  | Inválida (vazia)   | Data não preenchida               | Bloqueio pelo HTML5 `required`        |

### Casos de Teste — PE

| ID       | Nome         | Data Nascimento | Resultado Esperado                       |
| -------- | ------------ | --------------- | ---------------------------------------- |
| CT-PE-01 | `Ana Souza`  | `1948-07-22`    | Cadastro concluído, redireciona à lista  |
| CT-PE-02 | *(vazio)*    | `1948-07-22`    | Formulário bloqueado, campo `nome` inválido |
| CT-PE-03 | `Ana Souza`  | *(vazio)*       | Formulário bloqueado, campo `data_nascimento` inválido |

---

## 2. Análise de Valor de Fronteira (BVA)

O campo **data de nascimento** não aceita datas futuras (validação no backend: `nascimento > date.today()`).

Os valores de fronteira são:

| Caso     | Data                  | Relação com hoje | Resultado Esperado                          |
| -------- | --------------------- | ---------------- | ------------------------------------------- |
| BVA-1    | Ontem (`2026-06-04`)  | 1 dia antes      | 201 — Cadastrado com sucesso                |
| BVA-2    | Hoje (`2026-06-05`)   | Exatamente hoje  | 201 — Cadastrado com sucesso (dia atual OK) |
| BVA-3    | Amanhã (`2026-06-06`) | 1 dia no futuro  | Erro — data futura não permitida            |

### Casos de Teste — BVA

| ID        | Nome         | Data Nascimento | Resultado Esperado                    |
| --------- | ------------ | --------------- | ------------------------------------- |
| CT-BVA-01 | `Ana Souza`  | `2026-06-04`    | Cadastro concluído                    |
| CT-BVA-02 | `Ana Souza`  | `2026-06-05`    | Cadastro concluído                    |
| CT-BVA-03 | `Ana Souza`  | `2026-06-06`    | Erro: data de nascimento no futuro    |

---

## 3. Tabela de Decisão (TD)

Combinações de nome e data preenchidos/vazios:

| ID       | Nome preenchido | Data preenchida | Data no futuro | Resultado Esperado                              |
| -------- | :-------------: | :-------------: | :------------: | ----------------------------------------------- |
| CT-TD-01 | ✅               | ✅               | ❌              | Cadastro concluído com sucesso                  |
| CT-TD-02 | ❌               | ✅               | ❌              | Bloqueio: campo `nome` obrigatório (HTML5)      |
| CT-TD-03 | ✅               | ❌               | ❌              | Bloqueio: campo `data_nascimento` obrigatório   |
| CT-TD-04 | ✅               | ✅               | ✅              | Erro: data de nascimento não pode ser futura    |
