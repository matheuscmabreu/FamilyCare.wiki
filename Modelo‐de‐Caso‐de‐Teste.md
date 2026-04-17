# Modelo de Caso de Teste
 
## Template
 
Todos os casos de teste do projeto FamilyCare devem seguir o modelo abaixo. O objetivo é padronizar a documentação para facilitar a execução, rastreabilidade e auditoria dos testes.
 
---
 
### Estrutura do Caso de Teste
 
| Campo | Descrição |
|-------|-----------|
| **ID do Caso de Teste** | Identificador único (ex: CT-PE-01, CT-AVB-01, CT-TD-01) |
| **Título** | Nome descritivo e sucinto do teste |
| **Teste Relacionado** | Referência ao teste de aceite (T#) ou teste de controle de falha (TF#) |
| **Requisito / Modo de Falha** | Referência ao requisito (R#) ou modo de falha (F#) que está sendo verificado |
| **Técnica de Teste** | Partição de Equivalência, Análise de Valor de Borda ou Tabela de Decisão |
| **Pré-condições** | Estado do sistema antes da execução do teste |
| **Dados de Entrada** | Valores ou condições fornecidas ao sistema |
| **Passos** | Sequência numerada de ações para executar o teste |
| **Resultado Esperado** | Comportamento que o sistema deve apresentar |
| **Resultado Obtido** | (preenchido na execução) Comportamento real observado |
| **Estado** | P (Pendente), C (Em construção), I (Implementado), A (Aprovado), R (Reprovado) |
| **Observações** | Notas adicionais, restrições ou dependências |
 
---
 
## Convenção de IDs
 
Os IDs dos casos de teste seguem o padrão **CT-[TÉCNICA]-[NÚMERO]**, onde:
 
| Prefixo | Técnica |
|---------|---------|
| CT-PE | Partição de Equivalência |
| CT-AVB | Análise de Valor de Borda |
| CT-TD | Tabela de Decisão |
 
---
 
## Técnicas de Teste de Caixa Preta Utilizadas
 
### 1. Partição de Equivalência
 
Divide os dados de entrada em classes (partições) onde todos os valores de uma mesma classe devem produzir o mesmo comportamento no sistema. Seleciona-se um representante de cada classe para reduzir a quantidade de testes sem perder cobertura.
 
**Tipos de partição:**
- **Válida:** valores que o sistema deve aceitar e processar corretamente
- **Inválida:** valores que o sistema deve rejeitar ou tratar como erro
### 2. Análise de Valor de Borda (AVB)
 
Testa os valores nos limites das partições de equivalência, onde erros são estatisticamente mais frequentes. Para cada fronteira, testa-se o valor exatamente no limite, imediatamente abaixo e imediatamente acima.
 
### 3. Tabela de Decisão
 
Modela combinações de condições (entradas) e suas respectivas ações (saídas). Cada coluna da tabela representa uma regra — uma combinação única de condições que leva a um conjunto específico de ações do sistema.