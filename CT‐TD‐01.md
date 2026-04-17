# CT-TD-01 — Geração de relatório de handoff na troca de turno
 
| Campo | Valor |
|-------|-------|
| **ID do Caso de Teste** | CT-TD-01 |
| **Teste Relacionado** | T5 / TF4 |
| **Requisito / Modo de Falha** | R5 — Gerar relatório de handoff / F4 — Troca de turno sem handoff |
| **Técnica de Teste** | Tabela de Decisão |
| **Estado** | P — Pendente |
 
---
 
## Tabela de Decisão
 
### Condições
 
| Condição | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|----------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Turno anterior possui eventos registrados? | S | S | S | S | N | N | N | N |
| Próximo responsável está disponível no app? | S | S | N | N | S | S | N | N |
| Responsável atual clicou em "Encerrar turno"? | S | N | S | N | S | N | S | N |
 
### Ações
 
| Ação | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 |
|------|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Gerar relatório com eventos | X | - | X | - | - | - | - | - |
| Gerar relatório sem eventos (vazio) | - | - | - | - | X | - | X | - |
| Enviar notificação push ao próximo responsável | X | - | - | - | X | - | - | - |
| Enviar SMS ao próximo responsável (fallback) | - | - | X | - | - | - | X | - |
| Exigir confirmação de recebimento | X | - | X | - | X | - | X | - |
| Manter turno ativo (não encerrar) | - | X | - | X | - | X | - | X |
| Registrar alerta: "Turno não encerrado formalmente" | - | X | - | X | - | X | - | X |
 
> **S** = Sim, **N** = Não, **X** = Ação executada, **-** = Não se aplica
 
---
 
## Casos de Teste
 
### Caso 1 — Regra R1: Cenário ideal completo
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Filho A em turno com 2 medicamentos e 1 refeição registrados; Filho B online no app |
| **Dados de Entrada** | Filho A clica em "Encerrar turno" |
| **Passos** | 1. Filho A registra eventos durante o turno 2. Filho A clica em "Encerrar turno" 3. Sistema gera relatório 4. Filho B recebe notificação push 5. Filho B confirma recebimento |
| **Resultado Esperado** | Relatório gerado com resumo dos eventos. Filho B recebe push e confirma. Sistema registra handoff completo com timestamps. |
| **Resultado Obtido** | — |
| **Observações** | Cenário ideal — todas as condições favoráveis |
 
### Caso 2 — Regra R3: Próximo responsável offline
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Filho A em turno com eventos registrados; Filho B com app fechado (offline) |
| **Dados de Entrada** | Filho A clica em "Encerrar turno" |
| **Passos** | 1. Filho A clica em "Encerrar turno" 2. Sistema gera relatório com eventos 3. Sistema tenta enviar push — falha (Filho B offline) 4. Sistema envia SMS como fallback 5. Filho B recebe SMS e confirma pelo app posteriormente |
| **Resultado Esperado** | Relatório gerado. Push falha. SMS enviado com link para o relatório. Sistema aguarda confirmação. |
| **Resultado Obtido** | — |
| **Observações** | Testa o fallback de notificação via SMS |
 
### Caso 3 — Regra R4: Turno não encerrado, responsável offline, com eventos
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Filho A em turno com eventos; Filho B offline; horário de troca chegou |
| **Dados de Entrada** | Filho A não clica em "Encerrar turno" |
| **Passos** | 1. Horário de troca de turno chega 2. Filho A não encerra o turno 3. Verificar comportamento do sistema |
| **Resultado Esperado** | Sistema mantém turno de Filho A ativo. Registra alerta no log: "Turno não encerrado formalmente por [Filho A] no horário previsto [HH:MM]." Envia notificação a Filho A lembrando de encerrar. |
| **Resultado Obtido** | — |
| **Observações** | Cenário crítico — risco de gap na cobertura sem handoff |