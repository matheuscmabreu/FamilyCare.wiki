# Relatório de Execução de Testes — Robot Framework — Cadastro de Idoso

## Tela testada

Tela de Cadastro de Idoso — `http://localhost:5000/idosos/novo`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Ferramenta | Robot Framework 7.4.2 |
| Biblioteca | SeleniumLibrary 6.9.0 |
| Navegador | Firefox 151.0.2 |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 29/05/2026 |

## Comando executado

```bash
robot --outputdir tests/robot/results/idosos tests/robot/idosos.robot
```

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos

**Resultado esperado:** Mensagem "cadastrado com sucesso" e nome na listagem
**Resultado obtido:** Mensagem "cadastrado com sucesso" e nome na listagem
**Status:** ✅ Aprovado

**Colocar o print:** tela de listagem de idosos após o cadastro (mensagem verde de sucesso + "Joaquim Pereira" na lista)

---

### CT02 — Cadastro sem nome

**Resultado esperado:** Cadastro bloqueado; permanece na tela de cadastro
**Resultado obtido:** Cadastro bloqueado; permanece na tela de cadastro
**Status:** ✅ Aprovado

**Colocar o print:** tela `/idosos/novo` com o aviso do navegador "Preencha este campo" no campo Nome

---

### CT03 — Cadastro sem data de nascimento

**Resultado esperado:** Cadastro bloqueado; permanece na tela de cadastro
**Resultado obtido:** Cadastro bloqueado; permanece na tela de cadastro
**Status:** ✅ Aprovado

**Colocar o print:** tela `/idosos/novo` com o aviso do navegador "Preencha este campo" no campo Data de nascimento

---

## Arquivos gerados pelo Robot Framework

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/results/idosos/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/results/idosos/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/victorsampaio12/FamilyCare/blob/main/tests/robot/results/idosos/output.xml) |

**Colocar o print (opcional):** o `report.html` aberto no navegador, mostrando "3 tests, 3 passed, 0 failed"

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 3 | 3 | 0 |

## Conclusão

Todos os casos de teste automatizados da tela de Cadastro de Idoso foram executados com sucesso utilizando Robot Framework e SeleniumLibrary, confirmando o comportamento esperado para cadastro com dados válidos e o bloqueio correto quando os campos obrigatórios (nome e data de nascimento) não são preenchidos. A funcionalidade de Cadastro de Idoso (RF-03) atende aos critérios de aceitação validados por particionamento de equivalência.
