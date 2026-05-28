# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela testada

Tela de Login — `http://localhost:5000/auth/login`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Credenciais válidas | Email e senha corretos e cadastrados | Redirecionado para o Dashboard com saudação "Olá" |
| P2 | Email não cadastrado | Email válido mas não existe no sistema | Mensagem "E-mail ou senha incorretos." |
| P3 | Senha incorreta | Email correto mas senha errada | Mensagem "E-mail ou senha incorretos." |

## Casos de Teste

### CT01 — Partição P1: Credenciais válidas

| Campo | Valor |
|-------|-------|
| Email | maria@helpage.com |
| Senha | 123456 |

**Resultado esperado:** Redirecionado para o Dashboard com texto "Olá"

---

### CT02 — Partição P2: Email não cadastrado

| Campo | Valor |
|-------|-------|
| Email | naoexiste@helpage.com |
| Senha | 123456 |

**Resultado esperado:** Mensagem "E-mail ou senha incorretos."

---

### CT03 — Partição P3: Senha incorreta

| Campo | Valor |
|-------|-------|
| Email | maria@helpage.com |
| Senha | senhaerrada |

**Resultado esperado:** Mensagem "E-mail ou senha incorretos."