# CT-PE-01 — Cadastro de Cuidador: Senha Inválida

**Técnica:** Particionamento de Equivalência  
**Funcionalidade:** `POST /api/cadastro`  
**Responsável:** Rodger Vidal Dias

## Objetivo

Verificar que o sistema rejeita o cadastro quando a senha possui menos de 6 caracteres.

## Pré-condições

- Servidor rodando em `http://localhost:5000`
- Nenhum cuidador com o email `rodger@teste.com` cadastrado

## Dados de Entrada

```json
{
  "nome": "Rodger Dias",
  "email": "rodger@teste.com",
  "senha": "123"
}
```

## Passos

1. Enviar requisição `POST /api/cadastro` com o body acima
2. Verificar status code da resposta
3. Verificar mensagem retornada no JSON

## Resultado Esperado

- **Status HTTP:** `400 Bad Request`
- **Body:**
```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA"
}
```

## Resultado Obtido

✅ **Passou** — Status 400 e mensagem `"Senha inválida"` retornados conforme esperado.

![Resultado CT-PE-01](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-senha-invalida.png)
