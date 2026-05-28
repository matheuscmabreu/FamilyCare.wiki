# Relatório de Execução de Testes — API de Login

## Endpoint testado

`POST /api/login`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 28/05/2026 |

## Casos de Teste e Evidências

### CT01 — Email inválido

**Resultado esperado:** 400 — Email inválido  
**Resultado obtido:** 400 — Email inválido  
**Status:** ✅ Aprovado

![Login email inválido](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/login-email-invalido.png)

---

### CT02 — Senha ausente

**Resultado esperado:** 400 — Senha obrigatória  
**Resultado obtido:** 400 — Senha obrigatória  
**Status:** ✅ Aprovado

![Login senha ausente](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/login-senha-ausente.png)

---

### CT03 — Credenciais incorretas

**Resultado esperado:** 401 — Credenciais inválidas  
**Resultado obtido:** 401 — Credenciais inválidas  
**Status:** ✅ Aprovado

![Login credenciais erradas](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/login-credenciais-erradas.png)

---

### CT04 — Credenciais válidas

**Resultado esperado:** 200 — Login realizado com sucesso  
**Resultado obtido:** 200 — Login realizado com sucesso  
**Status:** ✅ Aprovado

![Login sucesso](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/login-sucesso.png)

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão

Todos os casos de teste do endpoint `POST /api/login` foram executados com sucesso, confirmando o comportamento esperado para credenciais válidas, email inválido, senha ausente e credenciais incorretas.