# CT-TD-01 — Cadastro de Cuidador: Nome Vazio

**Técnica:** Tabela de Decisão (TD)  
**Funcionalidade:** `POST /api/cadastro`  
**Responsável:** Rodger Vidal Dias

## Objetivo

Verificar que o sistema rejeita o cadastro quando o nome está vazio.

## Dados de Entrada

```json
{
  "nome": "",
  "email": "rodger@teste.com",
  "senha": "123456"
}
```

## Resultado Esperado

- **Status HTTP:** `400 Bad Request`
- **mensagem:** `"Nome obrigatório"`
- **codigoErro:** `NOME_OBRIGATORIO`

## Resultado Obtido

✅ **Passou** — Nome vazio rejeitado com status 400 e mensagem correta.
