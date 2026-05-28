# Relatório de Execução de Testes — Robot Framework — Login

## Tela testada

Tela de Login — `http://localhost:5000/auth/login`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary |
| Navegador | Firefox 150.0.2 |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 28/05/2026 |

## Comando executado

```bash
robot --outputdir tests/robot/results tests/robot/login.robot
```

## Casos de Teste e Evidências

### CT01 — Login com credenciais válidas

**Resultado esperado:** Redirecionado para o Dashboard com texto "Olá"  
**Resultado obtido:** Redirecionado para o Dashboard com texto "Olá"  
**Status:** ✅ Aprovado

![CT01 - Dashboard após login](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/tests/robot/results/selenium-screenshot-1.png)

---

### CT02 — Login com email não cadastrado

**Resultado esperado:** Mensagem "E-mail ou senha incorretos."  
**Resultado obtido:** Mensagem "E-mail ou senha incorretos."  
**Status:** ✅ Aprovado

![CT02 - Mensagem de erro](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/tests/robot/results/selenium-screenshot-6.png)

---

### CT03 — Login com senha incorreta

**Resultado esperado:** Mensagem "E-mail ou senha incorretos."  
**Resultado obtido:** Mensagem "E-mail ou senha incorretos."  
**Status:** ✅ Aprovado

![CT03 - Mensagem de erro](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/tests/robot/results/selenium-screenshot-6.png)

---

## Arquivos gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/results/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/results/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/results/output.xml) |

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Todos os casos de teste automatizados da tela de login foram executados com sucesso utilizando Robot Framework e SeleniumLibrary, confirmando o comportamento esperado para credenciais válidas, email não cadastrado e senha incorreta.