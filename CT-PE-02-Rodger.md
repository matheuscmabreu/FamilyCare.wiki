# CT-PE-02 — Cadastro de Cuidador: Dados Válidos

**Técnica:** Particionamento de Equivalência  
**Funcionalidade:** `POST /api/cadastro`  
**Responsável:** Rodger Vidal Dias

## Objetivo

Verificar que o sistema realiza o cadastro com sucesso quando todos os campos são válidos.

## Pré-condições

- Servidor rodando em `http://localhost:5000`
- Nenhum cuidador com o email `rodger@teste.com` cadastrado

## Dados de Entrada

```json
{
  "nome": "Rodger Dias",
  "email": "rodger@teste.com",
  "senha": "123456"
}
```

## Passos

1. Enviar requisição `POST /api/cadastro` com o body acima
2. Verificar status code da resposta
3. Verificar dados do cuidador retornados no JSON

## Resultado Esperado

- **Status HTTP:** `201 Created`
- **Body:**
```json
{
  "status": "sucesso",
  "mensagem": "Cadastrado com sucesso",
  "dados": {
    "id": 4,
    "nome": "Rodger Dias",
    "email": "rodger@teste.com",
    "dataCriacao": "2026-06-05T10:00:00"
  }
}
```

## Resultado Obtido

✅ **Passou** — Status 201, cuidador criado e dados retornados conforme esperado.

![Resultado CT-PE-02](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-sucesso.png)
