# CT-AVB-01 — Limites de cobertura na escala de revezamento
 
| Campo | Valor |
|-------|-------|
| **ID do Caso de Teste** | CT-AVB-01 |
| **Teste Relacionado** | T2 |
| **Requisito / Modo de Falha** | R2 — O sistema deve gerar escala de revezamento garantindo cobertura contínua (24h) sem lacunas |
| **Técnica de Teste** | Análise de Valor de Borda |
| **Estado** | C — Em construção |
 
---
 
## Bordas Identificadas
 
A escala semanal deve cobrir exatamente 168 horas (7 dias × 24h). O sistema exige no mínimo 2 filhos cadastrados para gerar escala. A duração mínima de um turno é 4 horas e a máxima é 12 horas.
 
| Variável | Limite Inferior | Limite Superior |
|----------|:--------------:|:--------------:|
| Filhos cadastrados | 2 (mínimo) | Sem limite definido |
| Duração do turno | 4h (mínimo) | 12h (máximo) |
| Cobertura semanal | 168h (exato) | 168h (exato) |
 
---
 
## Casos de Teste
 
### Caso 1 — Turno no limite mínimo (4h exatas)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | 3 filhos cadastrados; escala semanal aberta para edição |
| **Dados de Entrada** | Turno de Filho A: 08:00 às 12:00 (4h) |
| **Passos** | 1. Abrir edição da escala 2. Atribuir turno de 08:00 às 12:00 ao Filho A (4h exatas) 3. Preencher restante da escala com outros filhos 4. Salvar escala |
| **Resultado Esperado** | Sistema aceita o turno de 4h e salva a escala normalmente. |
| **Resultado Obtido** | — |
| **Observações** | Valor exatamente na borda inferior da duração do turno |
 
### Caso 2 — Turno abaixo do limite mínimo (3h59min)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | 3 filhos cadastrados; escala semanal aberta para edição |
| **Dados de Entrada** | Turno de Filho A: 08:00 às 11:59 (3h59min) |
| **Passos** | 1. Abrir edição da escala 2. Atribuir turno de 08:00 às 11:59 ao Filho A 3. Tentar salvar escala |
| **Resultado Esperado** | Sistema rejeita o turno e exibe: "Duração mínima de turno é 4 horas. Turno informado: 3h59min." |
| **Resultado Obtido** | — |
| **Observações** | Valor 1 minuto abaixo da borda inferior |
 
### Caso 3 — Turno no limite máximo (12h exatas)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | 2 filhos cadastrados; escala semanal aberta para edição |
| **Dados de Entrada** | Turno de Filho A: 08:00 às 20:00 (12h) |
| **Passos** | 1. Abrir edição da escala 2. Atribuir turno de 08:00 às 20:00 ao Filho A (12h exatas) 3. Atribuir turno complementar ao Filho B 4. Salvar escala |
| **Resultado Esperado** | Sistema aceita o turno de 12h e salva a escala normalmente. |
| **Resultado Obtido** | — |
| **Observações** | Valor exatamente na borda superior da duração do turno |
 
### Caso 4 — Turno acima do limite máximo (12h01min)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | 2 filhos cadastrados; escala semanal aberta para edição |
| **Dados de Entrada** | Turno de Filho A: 08:00 às 20:01 (12h01min) |
| **Passos** | 1. Abrir edição da escala 2. Atribuir turno de 08:00 às 20:01 ao Filho A 3. Tentar salvar escala |
| **Resultado Esperado** | Sistema rejeita o turno e exibe: "Duração máxima de turno é 12 horas. Turno informado: 12h01min." |
| **Resultado Obtido** | — |
| **Observações** | Valor 1 minuto acima da borda superior |
 
### Caso 5 — Apenas 1 filho cadastrado (abaixo do mínimo)
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Apenas 1 filho cadastrado no sistema |
| **Dados de Entrada** | Tentativa de gerar escala com 1 filho |
| **Passos** | 1. Acessar funcionalidade de gerar escala 2. Clicar em "Gerar escala" |
| **Resultado Esperado** | Sistema impede a geração e exibe: "Mínimo de 2 responsáveis necessários para gerar escala de revezamento." |
| **Resultado Obtido** | — |
| **Observações** | Valor abaixo da borda inferior do número de filhos |