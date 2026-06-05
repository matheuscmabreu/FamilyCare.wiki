# Relatório de Execução — Teste de Interface: Cadastro de Idoso

## Funcionalidade

Tela de cadastro de idoso (`/idosos/novo`) — RF-03

## Ferramenta utilizada

Robot Framework + SeleniumLibrary + Firefox

## Resumo dos resultados

| Caso de Teste | Técnica | Entrada                            | Resultado Esperado                   | Resultado Obtido | Status      |
| ------------- | ------- | ---------------------------------- | ------------------------------------ | :--------------: | :---------: |
| CT-PE-01      | PE      | Nome + data válidos                | Cadastrado com sucesso               | Passou           | ✅ Passou   |
| CT-PE-02      | PE      | Nome vazio                         | Campo inválido (HTML5)               | Passou           | ✅ Passou   |
| CT-PE-03      | PE      | Data vazia                         | Campo inválido (HTML5)               | Passou           | ✅ Passou   |
| CT-BVA-01     | BVA     | Data = ontem (`2026-06-04`)        | Cadastrado com sucesso               | Passou           | ✅ Passou   |
| CT-BVA-02     | BVA     | Data = hoje (`2026-06-05`)         | Cadastrado com sucesso               | Passou           | ✅ Passou   |
| CT-BVA-03     | BVA     | Data = amanhã (`2026-06-06`)       | Erro: data futura                    | Passou           | ✅ Passou   |
| CT-TD-01      | TD      | Todos os campos válidos            | Cadastrado com sucesso               | Passou           | ✅ Passou   |
| CT-TD-02      | TD      | Nome vazio + data válida           | Campo `nome` inválido (HTML5)        | Passou           | ✅ Passou   |
| CT-TD-03      | TD      | Nome válido + sem data             | Campo `data_nascimento` inválido     | Passou           | ✅ Passou   |
| CT-TD-04      | TD      | Data futura                        | Erro: data futura                    | Passou           | ✅ Passou   |

**Total: 10 testes | 10 passaram | 0 falharam**

---

## Evidências de execução

### CT-PE-01 — Cadastro com dados válidos

Preenchendo nome `Ana Souza` e data `1948-07-22`, o sistema redirecionou para a lista de idosos e exibiu a mensagem de sucesso.

![Idoso cadastrado com sucesso](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/tests/robot/results/idosos/selenium-screenshot-1.png)

---

### CT-PE-02 — Nome vazio

Sem preencher o campo nome, ao clicar em Cadastrar o navegador bloqueou o envio e marcou o campo `nome` como inválido via validação HTML5 `required`. A URL permaneceu em `/idosos/novo`.

![Campo nome inválido](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/tests/robot/results/idosos/selenium-screenshot-2.png)

---

### CT-PE-03 — Data vazia

Sem preencher a data de nascimento, ao clicar em Cadastrar o navegador bloqueou o envio e marcou o campo `data_nascimento` como inválido via `required`. A URL permaneceu em `/idosos/novo`.

---

### CT-BVA-01 — Data ontem (2026-06-04)

Data imediatamente anterior à data atual foi aceita sem erros. Idoso cadastrado com sucesso.

---

### CT-BVA-02 — Data hoje (2026-06-05)

Data igual à data atual foi aceita sem erros. Idoso cadastrado com sucesso.

---

### CT-BVA-03 — Data amanhã (2026-06-06)

Data futura foi rejeitada pelo servidor. A página exibiu a mensagem de erro: _"Data de nascimento não pode estar no futuro"_.

---

### CT-TD-04 — Data futura (tabela de decisão)

Combinação com todos os campos preenchidos mas data no futuro retornou erro do servidor conforme esperado.

---

## Conclusão

Todos os casos de teste passaram. A tela de cadastro de idoso valida corretamente os campos obrigatórios via HTML5 no lado cliente (campos vazios) e via backend para regras de negócio específicas (data futura). As três técnicas de modelagem — PE, BVA e TD — cobriram as partições válidas, inválidas e os limites do campo de data, garantindo cobertura adequada da funcionalidade.
