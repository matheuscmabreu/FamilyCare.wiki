# Evidências de Execução — Testes de API — Muller

---

## Teste 1 — POST /api/login

### CT01 — Login com sucesso

**Response Body**

<img width="871" height="791" alt="loginok" src="https://github.com/user-attachments/assets/22f3eb52-aab8-442b-9b99-44ef2f5db075" />


**Test Results**

<img width="912" height="697" alt="scriptloginok" src="https://github.com/user-attachments/assets/8a385594-0616-4f4d-8008-aeab2ec563e8" />

---

### CT02 — Email inválido

**Response Body**

<img width="870" height="805" alt="emailerrado" src="https://github.com/user-attachments/assets/409f4628-c750-4296-bf43-3ce5f6721662" />


**Test Results**

<img width="817" height="678" alt="scriptemailerrado" src="https://github.com/user-attachments/assets/e4c45866-ad50-4ed5-8234-a12a96997b87" />

---

### CT03 — Senha vazia

**Response Body**

<img width="849" height="648" alt="senhainexistente" src="https://github.com/user-attachments/assets/1184c17f-fff1-474e-a366-59be3d8de809" />


**Test Results**

<img width="841" height="710" alt="scriptsenhavazia" src="https://github.com/user-attachments/assets/32f54840-47cf-45ad-9294-8f4b7f9eb9ab" />

---

### CT04 — Senha incorreta

**Response Body**

<img width="835" height="676" alt="senhaerrada" src="https://github.com/user-attachments/assets/e8a427af-63f5-4713-a824-4f8fe28bc531" />


**Test Results**

<img width="868" height="694" alt="scriptsenhaerrada" src="https://github.com/user-attachments/assets/55d2fe69-3b9f-4db7-a0a0-a1797f8ac4d6" />

---

### CT05 — Usuário inexistente

**Response Body**

<img width="872" height="659" alt="credenciais invalidas" src="https://github.com/user-attachments/assets/6d56f887-3e23-48f4-8b20-12c57dcf4214" />


**Test Results**

<img width="841" height="710" alt="scriptcredencialinvalida" src="https://github.com/user-attachments/assets/d59491f8-0c61-4f6e-8487-9613ae463b9b" />

---

## Teste 2 — POST /api/idosos

### CT01 — Data válida no passado

**Response Body**

<img width="848" height="787" alt="idososloginokk" src="https://github.com/user-attachments/assets/727d0b17-8148-4bb1-8716-1dd95474ff87" />

**Test Results**

<img width="856" height="719" alt="scriptidosocriado" src="https://github.com/user-attachments/assets/c4601f95-0a4c-440a-8c78-cf048e26a828" />

---

### CT02 — Data exatamente hoje

**Response Body**

<img width="856" height="776" alt="idososok" src="https://github.com/user-attachments/assets/6d440441-575b-4e28-a72d-912046916bab" />

**Test Results**

<img width="839" height="699" alt="scriptidosodatahoje" src="https://github.com/user-attachments/assets/90b6c29e-98cb-45b7-896e-ac6644294030" />

---

### CT03 — Data no futuro

**Response Body**

<img width="812" height="723" alt="idososdatafutura" src="https://github.com/user-attachments/assets/2158cf24-632f-43e0-90ce-c20966dd4ef9" />

**Test Results**

<img width="847" height="684" alt="scrtipidosodatafutura" src="https://github.com/user-attachments/assets/3cd51333-736f-4ff3-8392-212b73eb38ff" />

---

### CT04 — Formato de data inválido

**Response Body**

<img width="854" height="615" alt="idososformatoinvalido" src="https://github.com/user-attachments/assets/59d88d99-a04c-434a-9e1f-efa75fdd73d6" />

**Test Results**

<img width="847" height="667" alt="iscriptidosodatainvalida" src="https://github.com/user-attachments/assets/dc8754cf-81c5-4692-9a1d-d9c5096ec31b" />

---

### CT05 — Data ausente

**Response Body**

<img width="877" height="728" alt="idososemdata" src="https://github.com/user-attachments/assets/3f3d591f-455a-47c9-bd6d-35b6350e8e15" />

**Test Results**

<img width="867" height="726" alt="image" src="https://github.com/user-attachments/assets/b40ae2f0-225d-4529-a771-1b44bfdfb99c" />

