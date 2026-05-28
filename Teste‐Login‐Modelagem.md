# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`POST /api/login`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Email inválido | Email sem @ ou vazio | 400 — Email inválido |
| P2 | Senha ausente | Campo senha vazio | 400 — Senha obrigatória |
| P3 | Credenciais incorretas | Email válido mas senha errada | 401 — Credenciais inválidas |
| P4 | Credenciais válidas | Email e senha corretos e cadastrados | 200 — Login realizado com sucesso |

## Casos de Teste

### CT01 — Partição P1: Email inválido

```json
{
  "email": "emailsemarroba",
  "senha": "123456"
}
```

**Resultado esperado:** 400 — Email inválido

![Login email inválido](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/docs/imgs/login-email-invalido.png)

---

### CT02 — Partição P2: Senha ausente

```json
{
  "email": "maria@helpage.com",
  "senha": ""
}
```

**Resultado esperado:** 400 — Senha obrigatória

![Login senha ausente](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/docs/imgs/login-senha-ausente.png)

---

### CT03 — Partição P3: Credenciais incorretas

```json
{
  "email": "maria@helpage.com",
  "senha": "senhaerrada"
}
```

**Resultado esperado:** 401 — Credenciais inválidas

![Login credenciais erradas](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/docs/imgs/login-credenciais-erradas.png)

---

### CT04 — Partição P4: Credenciais válidas

```json
{
  "email": "maria@helpage.com",
  "senha": "123456"
}
```

**Resultado esperado:** 200 — Login realizado com sucesso

![Login sucesso](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/docs/imgs/login-sucesso.png)