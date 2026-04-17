# CT-AVB-02 — Timeout de confirmação de medicamento nos limites
 
| Campo | Valor |
|-------|-------|
| **ID do Caso de Teste** | CT-AVB-02 |
| **Teste Relacionado** | TF3 |
| **Requisito / Modo de Falha** | F3 — Cuidador não confirma administração e o sistema não detecta a omissão |
| **Técnica de Teste** | Análise de Valor de Borda |
| **Estado** | P — Pendente |
 
---
 
## Bordas Identificadas
 
O sistema deve aguardar 15 minutos após o disparo do alerta para acionar a escalação ao próximo responsável. A borda está no minuto 15 após o alerta.
 
| Variável | Limite |
|----------|:------:|
| Tempo para escalação | 15 minutos após alerta |
 
---
 
## Casos de Teste
 
### Caso 1 — Confirmação 1 minuto antes do timeout (14min)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Alerta de medicamento disparado para Filho A às 08:00; Filho B cadastrado como próximo |
| **Dados de Entrada** | Confirmação de administração às 08:14 (14 min após alerta) |
| **Passos** | 1. Sistema dispara alerta às 08:00 para Filho A 2. Aguardar 14 minutos 3. Filho A confirma administração às 08:14 |
| **Resultado Esperado** | Sistema registra confirmação normalmente. Nenhum alerta de escalação é enviado a Filho B. |
| **Resultado Obtido** | — |
| **Observações** | 1 minuto antes da borda do timeout |
 
### Caso 2 — Confirmação exatamente no limite do timeout (15min)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Alerta de medicamento disparado para Filho A às 08:00; Filho B cadastrado como próximo |
| **Dados de Entrada** | Confirmação de administração às 08:15 (15 min após alerta) |
| **Passos** | 1. Sistema dispara alerta às 08:00 para Filho A 2. Aguardar 15 minutos 3. Filho A tenta confirmar administração às 08:15 |
| **Resultado Esperado** | Sistema aciona escalação para Filho B simultaneamente. Se Filho A confirmar no mesmo instante, o sistema registra a confirmação e cancela a escalação com nota no log. |
| **Resultado Obtido** | — |
| **Observações** | Valor exatamente na borda — comportamento de condição de corrida deve ser tratado |
 
### Caso 3 — Sem confirmação 1 minuto após o timeout (16min)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Alerta de medicamento disparado para Filho A às 08:00; Filho B cadastrado como próximo |
| **Dados de Entrada** | Nenhuma confirmação até 08:16 (16 min após alerta) |
| **Passos** | 1. Sistema dispara alerta às 08:00 para Filho A 2. Aguardar 16 minutos sem confirmar |
| **Resultado Esperado** | Sistema já acionou escalação para Filho B (no minuto 15). Filho B recebe alerta: "Medicamento [nome] não confirmado por [Filho A]. Verifique imediatamente." Log registra evento de escalação. |
| **Resultado Obtido** | — |
| **Observações** | 1 minuto após a borda — escalação já deve ter ocorrido |
 
### Caso 4 — Confirmação imediata (0min)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Alerta de medicamento disparado para Filho A; Filho A com app aberto |
| **Dados de Entrada** | Confirmação imediata (menos de 1 min após alerta) |
| **Passos** | 1. Sistema dispara alerta para Filho A 2. Filho A confirma imediatamente |
| **Resultado Esperado** | Sistema registra confirmação com timestamp. Nenhuma escalação é programada. |
| **Resultado Obtido** | — |
| **Observações** | Valor mais distante possível da borda — caminho feliz |