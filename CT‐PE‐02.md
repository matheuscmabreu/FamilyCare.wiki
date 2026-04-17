# CT-PE-02 — Alerta de medicamento com horários válidos e inválidos
 
| Campo | Valor |
|-------|-------|
| **ID do Caso de Teste** | CT-PE-02 |
| **Teste Relacionado** | TF2 |
| **Requisito / Modo de Falha** | F2 — Sistema não dispara alerta de medicamento no horário correto |
| **Técnica de Teste** | Partição de Equivalência |
| **Estado** | C — Em construção |
 
---
 
## Partições Identificadas
 
| Campo | Partição Válida | Partição Inválida |
|-------|----------------|-------------------|
| Horário do medicamento | Formato HH:MM entre 00:00 e 23:59 | Horário fora do formato (25:00, -1:00, "abc"), vazio |
| Nome do medicamento | String com 2 a 200 caracteres | Vazio |
| Dosagem | Número positivo com unidade (mg, ml, gotas) | Zero, negativo, sem unidade, vazio |
 
---
 
## Casos de Teste
 
### Caso 1 — Horário, nome e dosagem válidos
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com perfil ativo; cuidador logado; pelo menos um filho na escala |
| **Dados de Entrada** | Medicamento: "Losartana", Dosagem: "50mg", Horário: "08:00" |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Informar nome: "Losartana" 3. Informar dosagem: "50mg" 4. Informar horário: "08:00" 5. Salvar 6. Aguardar horário programado |
| **Resultado Esperado** | Sistema salva o medicamento e dispara notificação push ao cuidador ativo às 08:00 (±1 min) com nome e dosagem. |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição válida para todos os campos |
 
### Caso 2 — Horário inválido (25:00)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com perfil ativo; tela de cadastro de medicamentos aberta |
| **Dados de Entrada** | Medicamento: "Losartana", Dosagem: "50mg", Horário: "25:00" |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Informar nome e dosagem válidos 3. Informar horário: "25:00" 4. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema rejeita o cadastro e exibe: "Horário inválido. Informe um horário entre 00:00 e 23:59." |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição inválida para horário |
 
### Caso 3 — Dosagem inválida (zero)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com perfil ativo; tela de cadastro de medicamentos aberta |
| **Dados de Entrada** | Medicamento: "Losartana", Dosagem: "0mg", Horário: "08:00" |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Informar nome e horário válidos 3. Informar dosagem: "0mg" 4. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema rejeita o cadastro e exibe: "Dosagem deve ser um valor positivo." |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição inválida para dosagem |
 
### Caso 4 — Nome do medicamento vazio
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com perfil ativo; tela de cadastro de medicamentos aberta |
| **Dados de Entrada** | Medicamento: "" (vazio), Dosagem: "50mg", Horário: "08:00" |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Deixar campo nome vazio 3. Informar dosagem e horário válidos 4. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema impede salvamento e exibe: "Campo obrigatório: nome do medicamento." |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição inválida para nome |