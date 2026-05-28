# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela testada

Tela de Cadastro — `http://localhost:5000/auth/cadastro`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Dados válidos | Nome, email e senha corretos, senhas iguais | Mensagem "Cadastro realizado! Faça login." |
| P2 | Senhas diferentes | Senha e confirmação de senha divergentes | Mensagem "As senhas não coincidem." |
| P3 | Email já cadastrado | Email já existente no sistema | Mensagem "Este e-mail já está cadastrado." |

## Casos de Teste

### CT01 — Partição P1: Dados válidos

| Campo | Valor |
|-------|-------|
| Nome | Pedro Teste |
| Email | pedro@teste.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado esperado:** Mensagem "Cadastro realizado! Faça login."

---

### CT02 — Partição P2: Senhas diferentes

| Campo | Valor |
|-------|-------|
| Nome | Pedro Teste |
| Email | pedro2@teste.com |
| Senha | 123456 |
| Confirmar Senha | 654321 |

**Resultado esperado:** Mensagem "As senhas não coincidem."

---

### CT03 — Partição P3: Email já cadastrado

| Campo | Valor |
|-------|-------|
| Nome | Pedro Teste |
| Email | maria@helpage.com |
| Senha | 123456 |
| Confirmar Senha | 123456 |

**Resultado esperado:** Mensagem "Este e-mail já está cadastrado."