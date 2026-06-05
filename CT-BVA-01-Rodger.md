# CT-BVA-01 — Cadastro de Cuidador: Senha com 5 Caracteres (Fronteira Inferior)

**Técnica:** Análise de Valor de Fronteira (BVA)  
**Funcionalidade:** `POST /api/cadastro`  
**Responsável:** Rodger Vidal Dias

## Objetivo

Verificar que a senha com exatamente 5 caracteres (um abaixo do limite mínimo) é rejeitada.

## Dados de Entrada

```json
{
  "nome": "Rodger Dias",
  "email": "rodger.bva1@teste.com",
  "senha": "12345"
}
```

## Resultado Esperado

- **Status HTTP:** `400 Bad Request`
- **codigoErro:** `SENHA_INVALIDA`

## Resultado Obtido

✅ **Passou** — Senha com 5 caracteres rejeitada conforme esperado.

![Resultado CT-BVA-01](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-senha-invalida.png)
