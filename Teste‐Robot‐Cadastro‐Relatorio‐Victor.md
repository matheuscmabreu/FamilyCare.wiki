# Relatório de Execução de Testes — Robot Framework — Cadastro

## Tela testada

Tela de Cadastro — `http://localhost:5000/auth/cadastro`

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
robot --outputdir tests/robot/results tests/robot/cadastro.robot
```

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos

**Resultado esperado:** Mensagem "Cadastro realizado! Faça login."  
**Resultado obtido:** Mensagem "Cadastro realizado! Faça login."  
**Status:** ✅ Aprovado

![CT01 - Cadastro sucesso](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/tests/robot/results/cadastro-ct01-sucesso.png)

---

### CT02 — Cadastro com senhas diferentes

**Resultado esperado:** Mensagem "As senhas não coincidem."  
**Resultado obtido:** Mensagem "As senhas não coincidem."  
**Status:** ✅ Aprovado

![CT02 - Senhas diferentes](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/tests/robot/results/cadastro-ct02-senhas-diferentes.png)

---

### CT03 — Cadastro com email já cadastrado

**Resultado esperado:** Mensagem "Este e-mail já está cadastrado."  
**Resultado obtido:** Mensagem "Este e-mail já está cadastrado."  
**Status:** ✅ Aprovado

![CT03 - Email duplicado](https://raw.githubusercontent.com/victorsampaio12/FamilyCare/main/tests/robot/results/cadastro-ct03-email-duplicado.png)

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

Todos os casos de teste automatizados da tela de cadastro foram executados com sucesso utilizando Robot Framework e SeleniumLibrary, confirmando o comportamento esperado para cadastro com dados válidos, senhas diferentes e email já cadastrado.