# CT-PE-01 — Cadastro de filho com dados válidos e inválidos
 
| Campo | Valor |
|-------|-------|
| **ID do Caso de Teste** | CT-PE-01 |
| **Teste Relacionado** | T1 |
| **Requisito / Modo de Falha** | R1 — O sistema deve permitir cadastrar filhos responsáveis pelo cuidado do idoso |
| **Técnica de Teste** | Partição de Equivalência |
| **Estado** | I — Implementado |
 
---
 
## Partições Identificadas
 
| Campo | Partição Válida | Partição Inválida |
|-------|----------------|-------------------|
| Nome | String com 2 a 100 caracteres alfabéticos | Vazio, somente números, caracteres especiais |
| Telefone | 10 ou 11 dígitos numéricos (com DDD) | Menos de 10 dígitos, letras, vazio |
| E-mail | Formato nome@domínio.extensão | Sem @, sem domínio, vazio |
 
---
 
## Casos de Teste
 
### Caso 1 — Todas as partições válidas
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Sistema acessível; tela de cadastro de filhos aberta; idoso já cadastrado |
| **Dados de Entrada** | Nome: "Carlos Silva", Telefone: "11987654321", E-mail: "carlos@email.com" |
| **Passos** | 1. Acessar tela de cadastro de filhos 2. Preencher nome: "Carlos Silva" 3. Preencher telefone: "11987654321" 4. Preencher e-mail: "carlos@email.com" 5. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema salva o cadastro com sucesso e exibe mensagem de confirmação. Filho aparece na lista de responsáveis. |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição válida para todos os campos |
 
### Caso 2 — Nome inválido (vazio)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Sistema acessível; tela de cadastro de filhos aberta |
| **Dados de Entrada** | Nome: "" (vazio), Telefone: "11987654321", E-mail: "carlos@email.com" |
| **Passos** | 1. Acessar tela de cadastro de filhos 2. Deixar campo nome vazio 3. Preencher telefone e e-mail válidos 4. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema impede o salvamento e destaca o campo nome com a mensagem: "Campo obrigatório." |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição inválida para o campo nome |
 
### Caso 3 — Telefone inválido (letras)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Sistema acessível; tela de cadastro de filhos aberta |
| **Dados de Entrada** | Nome: "Carlos Silva", Telefone: "abc", E-mail: "carlos@email.com" |
| **Passos** | 1. Acessar tela de cadastro de filhos 2. Preencher nome válido 3. Preencher telefone: "abc" 4. Preencher e-mail válido 5. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema impede o salvamento e exibe: "Telefone inválido. Informe 10 ou 11 dígitos numéricos." |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição inválida para o campo telefone |
 
### Caso 4 — E-mail inválido (sem @)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Sistema acessível; tela de cadastro de filhos aberta |
| **Dados de Entrada** | Nome: "Carlos Silva", Telefone: "11987654321", E-mail: "carlosemail.com" |
| **Passos** | 1. Acessar tela de cadastro de filhos 2. Preencher nome e telefone válidos 3. Preencher e-mail: "carlosemail.com" 4. Clicar em "Salvar" |
| **Resultado Esperado** | Sistema impede o salvamento e exibe: "E-mail inválido. Utilize o formato nome@domínio.com." |
| **Resultado Obtido** | — |
| **Observações** | Representante da partição inválida para o campo e-mail |