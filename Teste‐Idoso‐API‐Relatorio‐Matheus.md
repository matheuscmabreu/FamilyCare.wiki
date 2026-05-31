# Relatório de Execução de Testes — API de Cadastro de Idoso

## Endpoint testado

`POST /api/idosos`

## Ambiente de testes

| Campo | Valor |
|-------|-------|
| Ferramenta | Postman |
| Ambiente | Local |
| Base URL | http://localhost:5000 |
| Data de execução | 29/05/2026 |

## Casos de Teste e Evidências

### CT01 — Dados válidos

**Resultado esperado:** 201 — Idoso cadastrado com sucesso
**Resultado obtido:** 201 — Idoso cadastrado com sucesso
**Status:** ✅ Aprovado
<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/f56a89d1-cd51-4ed7-85d6-6cf02bb507fd" />


---

### CT02 — Nome vazio

**Resultado esperado:** 400 — Nome obrigatório
**Resultado obtido:** 400 — Nome obrigatório
**Status:** ✅ Aprovado
<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/884e4124-de22-4e19-944c-f0008716c1fe" />


---

### CT03 — Data de nascimento ausente

**Resultado esperado:** 400 — Data de nascimento obrigatória
**Resultado obtido:** 400 — Data de nascimento obrigatória
**Status:** ✅ Aprovado
<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/f03410ae-f213-4285-b3f9-63b0c15755c6" />


---

### CT04 — Data em formato inválido

**Resultado esperado:** 400 — Data de nascimento inválida
**Resultado obtido:** 400 — Data de nascimento inválida
**Status:** ✅ Aprovado
<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/ceda4628-0618-42c0-960a-3c1e4697510d" />

---

### CT05 — Data de nascimento no futuro

**Resultado esperado:** 400 — Data de nascimento não pode estar no futuro
**Resultado obtido:** 400 — Data de nascimento não pode estar no futuro
**Status:** ✅ Aprovado
<img width="918" height="835" alt="image" src="https://github.com/user-attachments/assets/0594b82e-af2a-4c95-9459-43879140bb5c" />

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 5 | 5 | 0 |

## Conclusão

Todos os casos de teste do endpoint `POST /api/idosos` foram executados com sucesso, confirmando o comportamento esperado para dados válidos (com cálculo automático da idade), nome vazio, data de nascimento ausente, data em formato inválido e data no futuro. A funcionalidade de Cadastro de Idoso (RF-03) atende aos critérios de aceitação validados por particionamento de equivalência.
