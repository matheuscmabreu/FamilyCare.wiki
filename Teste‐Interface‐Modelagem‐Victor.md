# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela testada

Tela de Login — `http://localhost:5000/auth/login`

## Técnica aplicada: Particionamento de Equivalência

## Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Acesso sem autenticação | Usuário tenta acessar página protegida sem estar logado | Redirecionado para login com mensagem "Faça login para continuar" |
| P2 | Credenciais incorretas | Usuário preenche email ou senha errados | Mensagem de erro "E-mail ou senha incorretos" exibida na tela |
| P3 | Credenciais válidas | Usuário preenche email e senha corretos | Redirecionado para o Dashboard com saudação personalizada |

## Casos de Teste

### CT01 — Partição P1: Acesso sem autenticação

**Passo a passo:**
1. Abrir o navegador
2. Acessar `http://localhost:5000/` sem estar logado
3. Verificar comportamento da tela

**Resultado esperado:** Redirecionado para login com mensagem de aviso amarela "Faça login para continuar"

![UI login sem autenticação](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/ui-login-vazio.png)

---

### CT02 — Partição P2: Credenciais incorretas

**Passo a passo:**
1. Acessar `http://localhost:5000/auth/login`
2. Preencher email e senha incorretos
3. Clicar em **Entrar**
4. Verificar mensagem de erro

**Resultado esperado:** Mensagem de erro vermelha "E-mail ou senha incorretos" exibida acima do formulário

![UI login erro](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/ui-login-erro.png)

---

### CT03 — Partição P3: Credenciais válidas

**Passo a passo:**
1. Acessar `http://localhost:5000/auth/login`
2. Preencher email `maria@helpage.com` e senha `123456`
3. Clicar em **Entrar**
4. Verificar redirecionamento

**Resultado esperado:** Redirecionado para o Dashboard com saudação "Olá, Maria 👋"

![UI login sucesso](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/ui-login-sucesso.png)