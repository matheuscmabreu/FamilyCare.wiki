# CT-TD-02 — Validação de cadastro de medicamento com interação
 
| Campo | Valor |
|-------|-------|
| **ID do Caso de Teste** | CT-TD-02 |
| **Teste Relacionado** | TF5 |
| **Requisito / Modo de Falha** | F5 — Sistema permite cadastro de medicamentos com interação perigosa sem alerta |
| **Técnica de Teste** | Tabela de Decisão |
| **Estado** | C — Em construção |
 
---
 
## Tabela de Decisão
 
### Condições
 
| Condição | R1 | R2 | R3 | R4 |
|----------|:--:|:--:|:--:|:--:|
| Novo medicamento possui interação com algum já cadastrado? | S | S | N | N |
| Usuário anexou autorização médica? | S | N | - | - |
 
### Ações
 
| Ação | R1 | R2 | R3 | R4 |
|------|:--:|:--:|:--:|:--:|
| Exibir alerta de interação medicamentosa | X | X | - | - |
| Permitir cadastro com registro de autorização | X | - | - | - |
| Bloquear cadastro | - | X | - | - |
| Exibir mensagem: "Cadastro requer confirmação médica" | - | X | - | - |
| Permitir cadastro normalmente | - | - | X | X |
| Registrar no log de auditoria | X | X | - | - |
 
> **S** = Sim, **N** = Não, **X** = Ação executada, **-** = Não se aplica
 
---
 
## Casos de Teste
 
### Caso 1 — Regra R1: Interação detectada com autorização médica
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com Varfarina cadastrada; usuário com documento de autorização médica |
| **Dados de Entrada** | Novo medicamento: "Ibuprofeno 400mg"; Anexo: autorização médica em PDF |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Informar "Ibuprofeno 400mg" 3. Sistema exibe alerta de interação com Varfarina 4. Usuário anexa autorização médica 5. Confirmar cadastro |
| **Resultado Esperado** | Sistema exibe alerta de interação. Após anexo da autorização, permite o cadastro. Registra no log: "Medicamento cadastrado com interação conhecida — autorização médica anexada por [usuário] em [data/hora]." |
| **Resultado Obtido** | — |
| **Observações** | Cenário com interação, mas com respaldo médico |
 
### Caso 2 — Regra R2: Interação detectada sem autorização médica
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com Varfarina cadastrada; usuário sem documento de autorização |
| **Dados de Entrada** | Novo medicamento: "Ibuprofeno 400mg"; sem anexo |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Informar "Ibuprofeno 400mg" 3. Sistema exibe alerta de interação 4. Usuário tenta confirmar sem anexar autorização |
| **Resultado Esperado** | Sistema exibe: "ATENÇÃO: Interação medicamentosa detectada entre Varfarina e Ibuprofeno (risco de sangramento). Cadastro requer confirmação médica." Cadastro permanece bloqueado. Log registra tentativa negada. |
| **Resultado Obtido** | — |
| **Observações** | Cenário crítico — sistema deve bloquear para proteger o idoso |
 
### Caso 3 — Regra R3: Sem interação detectada
 
| Campo | Valor |
|-------|-------|
| **Pré-condições** | Idoso com Losartana cadastrada; sem conflitos conhecidos |
| **Dados de Entrada** | Novo medicamento: "Paracetamol 750mg" |
| **Passos** | 1. Acessar cadastro de medicamentos 2. Informar "Paracetamol 750mg" 3. Confirmar cadastro |
| **Resultado Esperado** | Sistema não exibe alerta de interação. Medicamento cadastrado normalmente com mensagem de sucesso. |
| **Resultado Obtido** | — |
| **Observações** | Caminho feliz — sem interação |