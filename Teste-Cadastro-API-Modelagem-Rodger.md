# Modelagem de Teste de API — Cadastro de Cuidador

## Endpoint

`POST /api/cadastro`

## Técnicas Aplicadas

Este endpoint foi modelado com três técnicas combinadas: **Particionamento de Equivalência (PE)**, **Análise de Valor de Fronteira (BVA)** e **Tabela de Decisão (TD)**.

---

## 1. Particionamento de Equivalência (PE)

### Partições de Equivalência

| Índice | Campo  | Partição          | Descrição                              | Resultado Esperado             |
| ------ | ------ | ----------------- | -------------------------------------- | ------------------------------ |
| P1     | nome   | Inválido (vazio)  | Nome não informado ou apenas espaços   | 400 — Nome obrigatório         |
| P2     | email  | Inválido          | Email sem `@` ou vazio                 | 400 — Email inválido           |
| P3     | senha  | Inválida          | Senha com menos de 6 caracteres        | 400 — Senha inválida           |
| P4     | email  | Duplicado         | Email já existente no banco            | 409 — Email já cadastrado      |
| P5     | todos  | Válidos           | Nome, email e senha todos válidos      | 201 — Cadastrado com sucesso   |

### Casos de Teste — PE

#### CT-PE-01 — Partição P3: Senha inválida (menos de 6 caracteres)

```json
{
  "nome": "Rodger Dias",
  "email": "rodger@teste.com",
  "senha": "123"
}
```

**Resultado esperado:** `400` — Senha inválida

![Cadastro senha inválida](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-senha-invalida.png)

---

#### CT-PE-02 — Partição P5: Dados válidos

```json
{
  "nome": "Rodger Dias",
  "email": "rodger@teste.com",
  "senha": "123456"
}
```

**Resultado esperado:** `201` — Cadastrado com sucesso

![Cadastro sucesso](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-sucesso.png)

---

## 2. Análise de Valor de Fronteira (BVA)

O campo **senha** exige mínimo de 6 caracteres. Os valores de fronteira são:

| Caso   | Valor    | Comprimento | Resultado Esperado         |
| ------ | -------- | ----------- | -------------------------- |
| BVA-1  | `12345`  | 5 (abaixo)  | 400 — Senha inválida       |
| BVA-2  | `123456` | 6 (limite)  | 201 — Cadastrado com sucesso |
| BVA-3  | `1234567`| 7 (acima)   | 201 — Cadastrado com sucesso |

### Casos de Teste — BVA

#### CT-BVA-01 — Fronteira inferior: senha com 5 caracteres

```json
{
  "nome": "Rodger Dias",
  "email": "rodger.bva1@teste.com",
  "senha": "12345"
}
```

**Resultado esperado:** `400` — Senha inválida

![Cadastro senha inválida BVA](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-senha-invalida.png)

---

#### CT-BVA-02 — Fronteira exata: senha com 6 caracteres

```json
{
  "nome": "Rodger Dias",
  "email": "rodger.bva2@teste.com",
  "senha": "123456"
}
```

**Resultado esperado:** `201` — Cadastrado com sucesso

![Cadastro sucesso BVA](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-sucesso.png)

---

## 3. Tabela de Decisão (TD)

Combinações das condições de entrada e seus efeitos:

| ID     | Nome vazio | Email inválido | Senha < 6 | Email duplicado | Resultado Esperado             |
| ------ | :--------: | :------------: | :-------: | :-------------: | ------------------------------ |
| TD-01  | ✅          | ❌              | ❌         | ❌               | 400 — Nome obrigatório         |
| TD-02  | ❌          | ✅              | ❌         | ❌               | 400 — Email inválido           |
| TD-03  | ❌          | ❌              | ✅         | ❌               | 400 — Senha inválida           |
| TD-04  | ❌          | ❌              | ❌         | ✅               | 409 — Email já cadastrado      |
| TD-05  | ❌          | ❌              | ❌         | ❌               | 201 — Cadastrado com sucesso   |

### Casos de Teste — TD

#### CT-TD-01 — Nome vazio

```json
{
  "nome": "",
  "email": "rodger@teste.com",
  "senha": "123456"
}
```

**Resultado esperado:** `400` — Nome obrigatório

---

#### CT-TD-02 — Email duplicado

```json
{
  "nome": "Rodger Dias",
  "email": "maria@helpage.com",
  "senha": "123456"
}
```

**Resultado esperado:** `409` — Email já cadastrado

![Cadastro email duplicado](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-email-duplicado.png)
