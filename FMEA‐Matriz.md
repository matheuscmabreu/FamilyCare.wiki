# Matriz FMEA — FamilyCare

## Critérios de Classificação

### Severidade (S)
| Nível | Descrição |
|-------|-----------|
| 1–3 | Baixo impacto — inconveniência leve, sem risco ao idoso |
| 4–6 | Impacto moderado — afeta a qualidade do cuidado |
| 7–9 | Alto impacto — pode causar dano direto ao idoso |
| 10 | Crítico — risco de vida ou dano irreversível |

### Ocorrência (O)
| Nível | Descrição |
|-------|-----------|
| 1–3 | Raramente ocorre — menos de 1 vez por mês |
| 4–6 | Ocorre às vezes — algumas vezes por mês |
| 7–9 | Frequente — ocorre semanalmente |
| 10 | Quase certo — ocorre diariamente |

### Detecção (D)
| Nível | Descrição |
|-------|-----------|
| 1–3 | Facilmente detectável — sistema detecta automaticamente |
| 4–6 | Detectável com esforço — requer atenção do usuário |
| 7–9 | Difícil de detectar — pode passar despercebido |
| 10 | Indetectável — não há mecanismo de detecção |

---

## Matriz de Risco (Severidade × Ocorrência)

|  | **O = 1–3** | **O = 4–6** | **O = 7–9** | **O = 10** |
|--|-------------|-------------|-------------|------------|
| **S = 10** | 🟡 Médio | 🔴 Alto | 🔴 Alto | 🔴 Alto |
| **S = 7–9** | 🟢 Baixo | 🟡 Médio | 🔴 Alto | 🔴 Alto |
| **S = 4–6** | 🟢 Baixo | 🟢 Baixo | 🟡 Médio | 🟡 Médio |
| **S = 1–3** | 🟢 Baixo | 🟢 Baixo | 🟢 Baixo | 🟡 Médio |

---

## Posicionamento dos Modos de Falha

| ID | Modo de Falha | S | O | D | RPN | Classificação |
|----|---------------|---|---|---|-----|---------------|
| MF-01 | Gap na cobertura da escala | 9 | 6 | 4 | 216 | 🔴 Alto |
| MF-02 | Falha no disparo de alerta de medicamento | 10 | 4 | 3 | 120 | 🟡 Médio |
| MF-03 | Omissão de confirmação de administração | 8 | 5 | 5 | 200 | 🔴 Alto |
| MF-04 | Troca de turno sem handoff | 7 | 7 | 6 | 294 | 🔴 Alto |
| MF-05 | Interação medicamentosa sem alerta | 10 | 3 | 7 | 210 | 🔴 Alto |

---

## Priorização de Ações

### Ação Imediata (RPN ≥ 200) 🔴
| ID | Modo de Falha | RPN | Ação Recomendada |
|----|---------------|-----|-----------------|
| MF-04 | Troca de turno sem handoff | 294 | Gerar relatório automático de turno com aceite obrigatório do novo responsável |
| MF-01 | Gap na cobertura da escala | 216 | Validação automática que impede salvar escala com lacunas |
| MF-05 | Interação medicamentosa sem alerta | 210 | Integrar base de interações medicamentosas com bloqueio no cadastro |
| MF-03 | Omissão de confirmação de administração | 200 | Timeout de 15 min com escalação automática para outro cuidador |

### Monitorar (RPN 100–199) 🟡
| ID | Modo de Falha | RPN | Ação Recomendada |
|----|---------------|-----|-----------------|
| MF-02 | Falha no disparo de alerta de medicamento | 120 | Watchdog de alertas pendentes + canal secundário de notificação |

---

## Legenda
- 🔴 **Alto** — RPN ≥ 200: ação imediata necessária
- 🟡 **Médio** — RPN entre 100 e 199: monitorar e planejar ação
- 🟢 **Baixo** — RPN < 100: aceitável com controles existentes