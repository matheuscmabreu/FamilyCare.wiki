# Relatório de Execução — Teste de API: Cadastro de Cuidador

## Endpoint

`POST /api/cadastro`

## Ferramenta utilizada

Postman

## Resumo dos resultados

| Caso de Teste | Técnica | Entrada resumida                         | Status esperado | Status obtido | Resultado  |
| ------------- | ------- | ---------------------------------------- | :-------------: | :-----------: | :--------: |
| CT-PE-01      | PE      | Senha com 3 caracteres                   | 400             | 400           | ✅ Passou   |
| CT-PE-02      | PE      | Dados válidos completos                  | 201             | 201           | ✅ Passou   |
| CT-BVA-01     | BVA     | Senha com 5 caracteres (fronteira -)     | 400             | 400           | ✅ Passou   |
| CT-BVA-02     | BVA     | Senha com 6 caracteres (fronteira exata) | 201             | 201           | ✅ Passou   |
| CT-TD-01      | TD      | Nome vazio                               | 400             | 400           | ✅ Passou   |
| CT-TD-02      | TD      | Email já cadastrado                      | 409             | 409           | ✅ Passou   |

**Total: 6 testes | 6 passaram | 0 falharam**

---

## Detalhamento

### CT-PE-01 — Senha inválida

**Request:**
```json
{ "nome": "Rodger Dias", "email": "rodger@teste.com", "senha": "123" }
```

**Response (400):**
```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA"
}
```

![Resultado CT-PE-01](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-senha-invalida.png)

---

### CT-PE-02 — Cadastro com sucesso

**Request:**
```json
{ "nome": "Rodger Dias", "email": "rodger@teste.com", "senha": "123456" }
```

**Response (201):**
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

![Resultado CT-PE-02](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-sucesso.png)

---

### CT-BVA-01 — Senha com 5 caracteres (abaixo da fronteira)

**Request:**
```json
{ "nome": "Rodger Dias", "email": "rodger.bva1@teste.com", "senha": "12345" }
```

**Response (400):**
```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA"
}
```

![Resultado CT-BVA-01](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-senha-invalida.png)

---

### CT-BVA-02 — Senha com 6 caracteres (fronteira exata)

**Request:**
```json
{ "nome": "Rodger Dias", "email": "rodger.bva2@teste.com", "senha": "123456" }
```

**Response (201):**
```json
{
  "status": "sucesso",
  "mensagem": "Cadastrado com sucesso"
}
```

![Resultado CT-BVA-02](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-sucesso.png)

---

### CT-TD-01 — Nome vazio

**Request:**
```json
{ "nome": "", "email": "rodger@teste.com", "senha": "123456" }
```

**Response (400):**
```json
{
  "status": "erro",
  "mensagem": "Nome obrigatório",
  "codigoErro": "NOME_OBRIGATORIO"
}
```

---

### CT-TD-02 — Email duplicado

**Request:**
```json
{ "nome": "Rodger Dias", "email": "maria@helpage.com", "senha": "123456" }
```

**Response (409):**
```json
{
  "status": "erro",
  "mensagem": "Email já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO"
}
```

![Resultado CT-TD-02](https://raw.githubusercontent.com/matheuscmabreu/FamilyCare/main/cadastro-email-duplicado.png)

---

## Conclusão

Todos os casos de teste passaram. A API do endpoint `POST /api/cadastro` responde corretamente às três classes de entrada modeladas (válida, inválida e fronteira), validando cada campo de forma independente e retornando os códigos HTTP e mensagens esperados em cada cenário.
