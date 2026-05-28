# Relatório de Execução de Testes — Interface de Login

## Tela testada

Tela de Login — `http://localhost:5000/auth/login`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Navegador | Firefox |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 28/05/2026 |

## Casos de Teste e Evidências

### CT01 — Acesso sem autenticação

**Resultado esperado:** Redirecionado para login com mensagem "Faça login para continuar"  
**Resultado obtido:** Redirecionado para login com mensagem "Faça login para continuar"  
**Status:** ✅ Aprovado

![UI login sem autenticação](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/ui-login-vazio.png)

---

### CT02 — Credenciais incorretas

**Resultado esperado:** Mensagem "E-mail ou senha incorretos" exibida na tela  
**Resultado obtido:** Mensagem "E-mail ou senha incorretos" exibida na tela  
**Status:** ✅ Aprovado

![UI login erro](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/ui-login-erro.png)

---

### CT03 — Credenciais válidas

**Resultado esperado:** Redirecionado para Dashboard com saudação "Olá, Maria 👋"  
**Resultado obtido:** Redirecionado para Dashboard com saudação "Olá, Maria 👋"  
**Status:** ✅ Aprovado

![UI login sucesso](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/ui-login-sucesso.png)

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Todos os casos de teste da interface de login foram executados com sucesso. A tela apresentou comportamento correto para acesso sem autenticação, credenciais incorretas e credenciais válidas, com mensagens de feedback adequadas em cada cenário.