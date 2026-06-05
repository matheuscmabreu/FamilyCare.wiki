# CT-BVA-02 — Cadastro de Cuidador: Senha com 6 Caracteres (Fronteira Exata)

**Técnica:** Análise de Valor de Fronteira (BVA)  
**Funcionalidade:** `POST /api/cadastro`  
**Responsável:** Rodger Vidal Dias

## Objetivo

Verificar que a senha com exatamente 6 caracteres (valor mínimo válido) é aceita.

## Dados de Entrada

```json
{
  "nome": "Rodger Dias",
  "email": "rodger.bva2@teste.com",
  "senha": "123456"
}
```

## Resultado Esperado

- **Status HTTP:** `201 Created`
- **status:** `sucesso`

## Resultado Obtido

✅ **Passou** — Senha com 6 caracteres aceita e cuidador criado com sucesso.

![Resultado CT-BVA-02](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-sucesso.png)
