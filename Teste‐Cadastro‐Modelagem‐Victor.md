# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`POST /api/cadastro`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Senha inválida | Senha com menos de 6 caracteres | 400 — Senha inválida |
| P2 | Email duplicado | Email já cadastrado no sistema | 409 — Email já cadastrado |
| P3 | Dados válidos | Nome, email e senha corretos | 201 — Cadastrado com sucesso |

## Casos de Teste

### CT01 — Partição P1: Senha inválida

```json
{
  "nome": "Carlos Teste",
  "email": "carlos2@teste.com",
  "senha": "123"
}
```

**Resultado esperado:** 400 — Senha inválida

![Cadastro senha inválida](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/cadastro-senha-invalida.png)

---

### CT02 — Partição P2: Email duplicado

```json
{
  "nome": "Carlos Teste",
  "email": "carlos@teste.com",
  "senha": "123456"
}
```

**Resultado esperado:** 409 — Email já cadastrado

![Cadastro email duplicado](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/cadastro-email-duplicado.png)

---

### CT03 — Partição P3: Dados válidos

```json
{
  "nome": "Carlos Teste",
  "email": "carlos@teste.com",
  "senha": "123456"
}
```

**Resultado esperado:** 201 — Cadastrado com sucesso

![Cadastro sucesso](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/cadastro-sucesso.png)