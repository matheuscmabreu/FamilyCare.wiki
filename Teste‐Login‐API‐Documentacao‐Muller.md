<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Documentação da API — Login de Usuário</h1>
<h2>Endpoint</h2>
<p><code>POST /api/login</code></p>
<h2>Descrição</h2>
<p>Responsável pela autenticação de cuidadores cadastrados no sistema FamilyCare.</p>
<h2>Requisição</h2>
<h3>Headers</h3>

Key | Value
-- | --
Content-Type | application/json


<h2>Respostas</h2>
<h3>200 — Login realizado com sucesso</h3>
<pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "id": 1,
    "nome": "Teste",
    "email": "teste@teste.com",
    "ehAdmin": false
  }
}
</code></pre>
<h3>400 — Email inválido</h3>
<pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
}
</code></pre>
<h3>400 — Senha obrigatória</h3>
<pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Senha obrigatória",
  "codigoErro": "SENHA_OBRIGATORIA"
}
</code></pre>
<h3>401 — Credenciais inválidas</h3>
<pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS"
}
</code></pre></body></html><!--EndFragment-->
</body>
</html>