<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação no Postman — Login de Usuário</h1>
<h2>Endpoint</h2>
<p><code>POST http://localhost:5000/api/login</code></p>
<h2>Configuração padrão da requisição</h2>
<h3>Headers</h3>

Key | Value
-- | --
Content-Type | application/json


<h3>Autenticação</h3>
<p>Não aplicável.</p>
<hr>
<h2>Caso de Teste 01 — Login com sucesso</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "email": "teste@teste.com",
  "senha": "123456"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Sucesso!", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});
</code></pre>
<hr>
<h2>Caso de Teste 02 — Email inválido</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "email": "testeteste.com",
  "senha": "123456"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Email inválido", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
</code></pre>
<hr>
<h2>Caso de Teste 03 — Senha vazia</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "email": "teste@teste.com",
  "senha": ""
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Senha obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha obrigatória");
});
</code></pre>
<hr>
<h2>Caso de Teste 04 — Senha incorreta</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "email": "teste@teste.com",
  "senha": "senhaerrada"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
</code></pre>
<hr>
<h2>Caso de Teste 05 — Usuário inexistente</h2>
<h3>Body (Request)</h3>
<pre><code class="language-json">{
  "email": "naoexiste@teste.com",
  "senha": "123456"
}
</code></pre>
<h3>Script (Postman — Scripts &gt; Post-res)</h3>
<pre><code class="language-javascript">pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>