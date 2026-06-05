# CT-TD-02 — Cadastro de Cuidador: Email Duplicado

**Técnica:** Tabela de Decisão (TD)  
**Funcionalidade:** `POST /api/cadastro`  
**Responsável:** Rodger Vidal Dias

## Objetivo

Verificar que o sistema rejeita o cadastro quando o email informado já está registrado.

## Pré-condições

- Email `maria@helpage.com` já cadastrado no banco de dados

## Dados de Entrada

```json
{
  "nome": "Rodger Dias",
  "email": "maria@helpage.com",
  "senha": "123456"
}
```

## Resultado Esperado

- **Status HTTP:** `409 Conflict`
- **mensagem:** `"Email já cadastrado"`
- **codigoErro:** `EMAIL_DUPLICADO`

## Resultado Obtido

✅ **Passou** — Email duplicado rejeitado com status 409 conforme esperado.

![Resultado CT-TD-02](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-email-duplicado.png)
